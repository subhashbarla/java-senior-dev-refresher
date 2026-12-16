Design a music system with the following functionalities:
1.Play a song from the song list of the music player when you provide a song name if it is
available.
2.Play a random song from the song list present in the music player
3.Play the 10 most frequently played songs from the song list in the music player.

Library Management System Design. Write pseduo code.





---

# BATCH 15 (part 1) — Design.md: Music Player System, Library Management System
Follow-up answers are included inside each question (section 5). Each answer gives requirements, design, runnable-style code or pseudo-code, complexity, concurrency, and tests.

---

# Q1. Design a Music Player System

**Requirements (clarify first, then state your assumptions):**
1. Play a song **by name** if it is available.
2. Play a **random** song from the song list.
3. Play the **10 most frequently played** songs.
Assumptions: single process first (then discuss scale), song titles may repeat across artists, songs are added rarely and played often, many threads may call `play` concurrently.

## 1. Production Outage Scenario
**Streaming-app backend, Friday 20:00 peak.** The "Top 10" widget and the play endpoint share a naive implementation.

- **Metrics:** CPU at 100% on all pods, p99 of `GET /top10` at 6 s, and the "play count" shown to users is wrong: totals are lower than the number of plays in the access logs by about 15%. A user-reported bug: "random" often plays the same song twice in a row, and sometimes `ArrayIndexOutOfBoundsException` appears after the catalog is updated.
- **Impact:** a slow home screen, incorrect royalty reports (a financial and legal problem), and intermittent 500s.

## 2. Root Cause & Broken Code
- Play counts in a plain `HashMap<String,Integer>` updated by many threads: `count++` is a read-modify-write, so **updates are lost** (and `HashMap` corruption is possible).
- Top 10 sorts the entire catalog (**O(n log n)**) on every request.
- Random uses `size()` then `get()` on a list that another thread modifies.
```java
// BROKEN
class MusicPlayer {
    private final List<Song> songs = new ArrayList<>();
    private final Map<String, Integer> plays = new HashMap<>();

    void play(String name) {
        for (Song s : songs) if (s.title().equals(name)) { plays.put(name, plays.getOrDefault(name, 0) + 1); output(s); return; }   // O(n) scan + lost updates
    }
    Song random() { return songs.get(new Random().nextInt(songs.size())); }                                    // race with add/remove, new Random per call
    List<Song> top10() {
        return songs.stream().sorted((a, b) -> plays.get(b.title()) - plays.get(a.title())).limit(10).toList();   // O(n log n); NPE if never played; int overflow trick
    }
}
```

## 3. Staff-Level Fix
**Design (data structures chosen for each operation):**
| Operation | Structure | Complexity |
|---|---|---|
| Find by name | `Map<String, List<Song>>` keyed by normalized title | O(1) average |
| Random song | Immutable array snapshot (`volatile Song[]`) + `ThreadLocalRandom` | O(1) |
| Count plays | `ConcurrentHashMap<SongId, LongAdder>` | O(1), lock-free under contention |
| Top K | Min-heap of size K over the counters | O(n log K), or cache the result for a short TTL |
```java
public record Song(String id, String title, String artist, int durationSec) {
    public Song { Objects.requireNonNull(id); Objects.requireNonNull(title); }
}

public interface AudioOutput { void play(Song s); }                       // Strategy: speaker, stream, test double

public class SongNotFoundException extends RuntimeException { public SongNotFoundException(String t) { super("Song not found: " + t); } }

public final class MusicPlayer {
    private final AudioOutput output;
    private final Map<String, List<Song>> byTitle = new ConcurrentHashMap<>();
    private final Map<String, LongAdder> plays = new ConcurrentHashMap<>();
    private volatile Song[] catalog = new Song[0];                         // immutable snapshot, replaced on change
    private final Object writeLock = new Object();

    public MusicPlayer(AudioOutput output) { this.output = output; }

    public void addSong(Song s) {                                          // rare operation: copy-on-write is fine
        synchronized (writeLock) {
            byTitle.computeIfAbsent(normalize(s.title()), k -> new CopyOnWriteArrayList<>()).add(s);
            Song[] next = Arrays.copyOf(catalog, catalog.length + 1);
            next[next.length - 1] = s;
            catalog = next;                                                // volatile write: readers see a fully built array
        }
    }

    /** 1) Play by name. If several songs share the title, play the first and report the ambiguity (or pass the artist). */
    public Song playByName(String name) {
        List<Song> matches = byTitle.getOrDefault(normalize(name), List.of());
        if (matches.isEmpty()) throw new SongNotFoundException(name);
        return start(matches.get(0));
    }

    /** 2) Play a random song. */
    public Song playRandom() {
        Song[] snap = catalog;                                             // one read: size and element access stay consistent
        if (snap.length == 0) throw new SongNotFoundException("<empty library>");
        return start(snap[ThreadLocalRandom.current().nextInt(snap.length)]);
    }

    /** 3) The K most frequently played songs, most played first (ties by title for determinism). */
    public List<Song> topPlayed(int k) {
        if (k <= 0) return List.of();
        Map<String, Song> byId = Arrays.stream(catalog).collect(Collectors.toMap(Song::id, s -> s));
        PriorityQueue<Map.Entry<Song, Long>> heap = new PriorityQueue<>(
            Comparator.<Map.Entry<Song, Long>>comparingLong(Map.Entry::getValue).thenComparing(e -> e.getKey().title(), Comparator.reverseOrder()));  // min-heap: weakest on top
        plays.forEach((id, adder) -> {
            Song s = byId.get(id); if (s == null) return;
            long c = adder.sum();
            var e = Map.entry(s, c);
            if (heap.size() < k) heap.add(e);
            else if (heap.comparator().compare(e, heap.peek()) > 0) { heap.poll(); heap.add(e); }
        });
        List<Song> out = new ArrayList<>(heap.size());
        while (!heap.isEmpty()) out.add(heap.poll().getKey());
        Collections.reverse(out);                                          // heap pops weakest first
        return out;
    }

    private Song start(Song s) {
        plays.computeIfAbsent(s.id(), k -> new LongAdder()).increment();   // atomic, no lost updates
        output.play(s);
        return s;
    }
    public long playCount(String songId) {                                  // used by tests and by the reporting endpoint
        LongAdder a = plays.get(songId);
        return a == null ? 0 : a.sum();
    }

    private static String normalize(String t) { return t.strip().toLowerCase(Locale.ROOT); }
}
```
**Tests (including the concurrency bug that existed):**
```java
@Test void playCountsAreNotLostUnderConcurrency() throws Exception {
    var player = new MusicPlayer(s -> {}); var song = new Song("1", "Imagine", "Lennon", 183); player.addSong(song);
    var pool = Executors.newFixedThreadPool(16);
    var tasks = IntStream.range(0, 100_000).mapToObj(i -> (Callable<Song>) () -> player.playByName("imagine")).toList();
    pool.invokeAll(tasks); pool.shutdown();
    assertThat(player.playCount("1")).isEqualTo(100_000);
}
@Test void topTenReturnsMostPlayedInOrder() { /* play A 5x, B 3x, C 9x → [C, A, B] */ }
@Test void unknownSongThrowsWithMessage() {
    var ex = assertThrows(SongNotFoundException.class, () -> new MusicPlayer(s -> {}).playByName("nope"));
    assertEquals("Song not found: nope", ex.getMessage());
}
```

## 4. Concepts & Internals
- **Why `LongAdder`:** it spreads increments over internal cells so many threads do not contend on one CAS; `sum()` is eventually consistent but never loses increments. `AtomicLong` also works and is simpler at low contention.
- **Top-K with a min-heap:** keep a heap of the K largest seen; each element either enters (replacing the minimum) or is skipped, so time is O(n log K) and memory O(K), better than sorting everything (O(n log n)). For K = 10 the heap operations are nearly constant.
- **Immutable snapshot (copy-on-write):** readers take one volatile reference and iterate/index a structure that never changes, so there is no locking on the read path; writers copy (expensive but rare).
- **SOLID in the design:** single responsibility (player, output, catalog), open/closed + dependency inversion via `AudioOutput` (add a `FileOutput`/`StreamingOutput` without changing the player), and a testable core.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** `topPlayed` is O(n log K) per call, so under heavy read load cache it (TTL 1–5 s) or maintain it incrementally. The counters are in memory, so counts are lost on restart unless persisted (write-behind or an event log). The array copy on `addSong` is O(n), fine for rare writes, not for a constantly changing catalog.

**Q: Scale it: 100M songs, 50M users, global "top 10", and many app servers. What changes?**
Move state out of the process. Play events go to a stream (Kafka/Kinesis) and counters live in a shared store; reads are served from precomputed results.
- **Redis sorted set:** `ZINCRBY plays 1 <songId>` per play; `ZREVRANGE plays 0 9 WITHSCORES` returns the Top 10 in O(log n + 10). Shard by region/time window if a single key becomes hot, and merge.
- **Windowed rankings ("top this week"):** keep per-hour sorted sets and union them (`ZUNIONSTORE`) on a schedule, or aggregate in a stream processor (Kafka Streams/Flink tumbling/hopping windows) and publish the result to a cache.
- **Exactness vs approximation:** for huge cardinality use a **Count-Min Sketch + heavy-hitters** structure (small memory, bounded over-count) when approximate counts are acceptable. Billing/royalty counts must be exact, so aggregate from the immutable event log.
- **Durability:** the event log is the source of truth; Redis/caches are derived and rebuildable.
```java
// per-play: fire-and-forget event + cheap counter
redis.opsForZSet().incrementScore("plays:2026-12-16", songId, 1);
kafka.send("play-events", songId, new PlayEvent(songId, userId, Instant.now()));    // exact accounting downstream
// Top 10 read path (cached in-process for 2 s)
Set<TypedTuple<String>> top = redis.opsForZSet().reverseRangeWithScores("plays:2026-12-16", 0, 9);
```

**Q: How do you implement "shuffle" so a random song does not repeat until all have played, and keep it thread-safe?**
Use a **shuffle bag**: shuffle the list once (Fisher–Yates), play in order, and reshuffle after the last song. Keep the bag **per listener session** (not shared), so concurrent users do not interfere. Avoid an immediate repeat across the reshuffle boundary.
```java
public final class ShuffleSession {
    private final List<Song> bag; private int pos;
    public ShuffleSession(Collection<Song> songs) { this.bag = new ArrayList<>(songs); reshuffle(null); }
    public synchronized Song next() {                                   // a session is used by one listener; the lock only guards accidental sharing
        if (pos == bag.size()) reshuffle(bag.get(bag.size() - 1));
        return bag.get(pos++);
    }
    private void reshuffle(Song last) {
        Collections.shuffle(bag, ThreadLocalRandom.current());          // Fisher–Yates
        if (last != null && bag.size() > 1 && bag.get(0).equals(last)) Collections.swap(bag, 0, 1 + ThreadLocalRandom.current().nextInt(bag.size() - 1));
        pos = 0;
    }
}
```
`ThreadLocalRandom` avoids contention (a shared `Random` is a CAS hot spot), and use `SecureRandom` only if unpredictability matters.

---

# Q2. Library Management System Design (with Pseudo-code)

**Requirements (state and confirm):** members borrow and return **physical copies** of books (a *book* may have several *copies*); limits (for example 5 active loans, 14-day loan period); **fines** for late returns; **reservations** when no copy is available; **search** by title/author/ISBN; librarians add/remove books; notifications.

## 1. Production Outage Scenario
**New-term rush, Monday 09:05.** 6,000 students use the self-service kiosks and the mobile app within minutes.

- **Metrics:** the last copy of a prescribed textbook is **issued to 3 different students** (the same copy id is in 3 open loans). The "available copies" counter goes negative (`-2`), and the DB shows lock-wait timeouts on `book` rows (the whole book row is locked for each checkout). Support receives 140 tickets in an hour.
- **Another bug:** returns after the due date sometimes show a fine of zero, because the fine calculation used `new Date()` arithmetic across the daylight/timezone boundary.

## 2. Root Cause & Broken Code
A **check-then-act race** on availability, and counting copies in a mutable integer on the `Book` row.
```java
// BROKEN
class LibraryService {
    Loan checkout(long memberId, String isbn) {
        Book b = bookRepo.find(isbn);
        if (b.getAvailableCopies() > 0) {                       // T1, T2, T3 all see 1
            b.setAvailableCopies(b.getAvailableCopies() - 1);   // all write 0 (or lose updates)
            bookRepo.save(b);
            return loanRepo.save(new Loan(memberId, isbn, new Date()));   // no copy identity: you cannot tell WHICH copy is out
        }
        throw new RuntimeException("not available");
    }
}
```

## 3. Staff-Level Fix
**Domain model (class design):**
```
Book(isbn, title, authors, category)                     1 ──── * BookCopy(copyId, isbn, branchId, status: AVAILABLE|ON_LOAN|RESERVED|LOST|DAMAGED)
Member(memberId, name, type: STUDENT|STAFF, status, maxLoans)
Loan(loanId, copyId, memberId, issuedAt, dueAt, returnedAt)     ← one OPEN loan per copy at most
Reservation(resId, isbn, memberId, createdAt, status: WAITING|READY|FULFILLED|EXPIRED)
Fine(fineId, loanId, memberId, amount, paidAt)
Policies (Strategy): LoanPolicy (limits, period by member type), FinePolicy (per-day rate, cap)
Events (Observer): BookReturned, ReservationReady, LoanOverdue → NotificationService
```
**Schema with the invariants enforced by the database (so no race can break them):**
```sql
CREATE TABLE book_copy (copy_id BIGSERIAL PRIMARY KEY, isbn TEXT NOT NULL REFERENCES book(isbn),
                        status TEXT NOT NULL CHECK (status IN ('AVAILABLE','ON_LOAN','RESERVED','LOST','DAMAGED')), version BIGINT NOT NULL DEFAULT 0);
CREATE INDEX ix_copy_isbn_status ON book_copy (isbn, status);

CREATE TABLE loan (loan_id BIGSERIAL PRIMARY KEY, copy_id BIGINT NOT NULL REFERENCES book_copy, member_id BIGINT NOT NULL REFERENCES member,
                   issued_at TIMESTAMPTZ NOT NULL, due_at TIMESTAMPTZ NOT NULL, returned_at TIMESTAMPTZ);
CREATE UNIQUE INDEX ux_one_open_loan_per_copy ON loan (copy_id) WHERE returned_at IS NULL;         -- a copy cannot be on loan twice, ever
CREATE INDEX ix_loan_member_open ON loan (member_id) WHERE returned_at IS NULL;
CREATE TABLE reservation (res_id BIGSERIAL PRIMARY KEY, isbn TEXT NOT NULL, member_id BIGINT NOT NULL, created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
                          status TEXT NOT NULL, UNIQUE (isbn, member_id, status));
```
**Checkout: claim a specific copy atomically (the key fix):**
```sql
-- picks ONE available copy, skipping rows other transactions are claiming; no blocking, no double-issue
UPDATE book_copy SET status = 'ON_LOAN', version = version + 1
WHERE copy_id = (SELECT copy_id FROM book_copy WHERE isbn = :isbn AND status = 'AVAILABLE' ORDER BY copy_id LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING copy_id;
```
**Service (Java; the pseudo-code the interviewer asked for, in real syntax):**
```java
public class LibraryService {
    private final MemberRepository members; private final CopyRepository copies; private final LoanRepository loans;
    private final ReservationRepository reservations; private final LoanPolicy loanPolicy; private final FinePolicy finePolicy;
    private final ApplicationEventPublisher events; private final Clock clock;

    @Transactional
    public Loan checkout(long memberId, String isbn) {
        Member m = members.findActive(memberId).orElseThrow(() -> new MemberNotAllowedException("inactive member"));
        if (loans.countOpenByMember(memberId) >= loanPolicy.maxLoans(m)) throw new LoanLimitExceededException(m.id());
        if (fines.unpaidTotal(memberId).compareTo(loanPolicy.blockingFineThreshold()) > 0) throw new MemberNotAllowedException("unpaid fines");

        // if someone is waiting ahead of this member, only the reserved flow may take the copy
        if (reservations.hasWaitingAhead(isbn, memberId)) throw new CopyReservedException(isbn);

        long copyId = copies.claimAvailable(isbn)                                    // the atomic SQL above
                            .orElseThrow(() -> new NoCopyAvailableException(isbn));  // → client may call reserve()
        Instant now = clock.instant();
        Loan loan = loans.save(Loan.open(copyId, memberId, now, loanPolicy.dueDate(m, now)));   // unique index is the last line of defense
        return loan;
    }

    @Transactional
    public ReturnReceipt returnBook(long copyId) {
        Loan loan = loans.findOpenByCopy(copyId).orElseThrow(() -> new NotOnLoanException(copyId));   // idempotent: a second call finds no open loan
        Instant now = clock.instant();
        loan.close(now);
        Money fine = finePolicy.fineFor(loan.dueAt(), now);                          // Strategy: per-day rate with cap
        if (!fine.isZero()) fines.save(Fine.of(loan.id(), loan.memberId(), fine));
        Optional<Reservation> next = reservations.firstWaiting(copies.isbnOf(copyId));
        if (next.isPresent()) { copies.markReserved(copyId); next.get().ready(now.plus(Duration.ofDays(2))); events.publishEvent(new ReservationReady(next.get())); }
        else copies.markAvailable(copyId);
        return new ReturnReceipt(loan.id(), fine);
    }

    @Transactional
    public Reservation reserve(long memberId, String isbn) {
        if (copies.anyAvailable(isbn)) throw new CopyAvailableException(isbn);       // do not queue when you can just borrow
        return reservations.save(Reservation.waiting(memberId, isbn, clock.instant()));   // UNIQUE(isbn, member, status) prevents duplicates
    }
}

// Strategy: swap fine rules without touching the service
public interface FinePolicy { Money fineFor(Instant due, Instant returned); }
public class PerDayCappedFine implements FinePolicy {
    private final Money perDay, cap;
    public Money fineFor(Instant due, Instant returned) {
        long days = Math.max(0, ChronoUnit.DAYS.between(due.atZone(ZoneOffset.UTC).toLocalDate(), returned.atZone(ZoneOffset.UTC).toLocalDate()));   // calendar days in one fixed zone
        return perDay.times(days).min(cap);
    }
}
```
**Search:** `GET /books?query=...` backed by indexes (ISBN exact, trigram/full-text on title and author in Postgres, or OpenSearch for large catalogs), paginated, with availability computed from `book_copy` counts grouped by status.
**Tests:** a concurrency test with N threads checking out the last copy: exactly 1 succeeds and N−1 receive `NoCopyAvailableException`; a fine test with a fixed `Clock` around DST/timezone boundaries; a reservation test (return → ready → notify, FIFO order).

## 4. Concepts & Internals
- **Modeling:** *Book* (the title, metadata) vs *BookCopy* (the physical, trackable item) is the key insight, since loans, fines and availability attach to **copies**, not titles.
- **Where invariants live:** "one open loan per copy" and "member limit" are **business invariants**. Put the unbreakable ones in the **database** (unique partial index, constraints), and the policy ones (limits, fines) in the **domain/service** layer.
- **Patterns:** **Strategy** (`LoanPolicy`, `FinePolicy`), **Observer/Domain events** (`ReservationReady` → email/SMS), **Repository** (persistence abstraction), **State** (copy status transitions: `AVAILABLE → ON_LOAN → AVAILABLE/RESERVED`), **Factory** (`Loan.open`).
- **`FOR UPDATE SKIP LOCKED`:** each transaction locks the first *unlocked* qualifying row and ignores rows other transactions hold, so 3 concurrent checkouts get 3 *different* copies or fail cleanly.
- **Time handling:** use `java.time` with an injected `Clock` for tests, store `TIMESTAMPTZ`/UTC, and compute day differences on dates in a defined zone (not `Date` millisecond arithmetic).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** per-copy rows are more data than a counter (negligible for a library). Database-enforced invariants make the service dependent on a particular DB feature set (partial indexes, `SKIP LOCKED`), but that is the right place for correctness. Reservations add a queue state machine and expiry jobs.

**Q: Walk through the concurrency design: two members reserve and borrow the last copy at the same time. What are all the guards?**
(1) The atomic `claimAvailable` statement ensures only one transaction gets the single `AVAILABLE` copy; the other gets none. (2) The **partial unique index** on open loans per copy would reject a duplicate even if a bug bypassed the claim. (3) For fairness, the `hasWaitingAhead` check stops "queue jumping", and when a copy is returned with waiters it moves to `RESERVED` and cannot be claimed by walk-ins, but only fulfilled by the first reservation (a `fulfillReservation` path that checks `status = READY` and the member). (4) **Idempotency** on the API (an `Idempotency-Key` per checkout, see `spring` Batch 6 QB) so a kiosk retry does not borrow two copies. (5) Optimistic `version` on the copy row for updates outside the claim path. Test it with a stress test: 50 threads, 5 copies, assert 5 loans and 45 clean failures.
```java
@Test void onlyAsManyLoansAsCopies() throws Exception {
    seedCopies("978-0134685991", 5);
    var results = runConcurrently(50, i -> { try { service.checkout(100 + i, "978-0134685991"); return true; } catch (NoCopyAvailableException e) { return false; } });
    assertThat(results.stream().filter(b -> b).count()).isEqualTo(5);
    assertThat(jdbc.queryForObject("select count(*) from loan where returned_at is null", Integer.class)).isEqualTo(5);
}
```

**Q: How do you extend it to multiple branches, different loan rules per member type, and inter-branch transfers?**
Add `branch_id` to `book_copy`, make availability queries branch-aware (or "any branch with transfer"), and model `Transfer(copyId, fromBranch, toBranch, status)` as another state of the copy (`IN_TRANSIT`). Policies become data/strategy-driven: a `LoanPolicy` implementation per member type chosen by a **factory** (or a rules table `(member_type, max_loans, loan_days, fine_per_day)`), so new rules need configuration, not code changes (open/closed principle). Reads that cross branches use a read model or search index. Keep the claim-by-copy invariant unchanged: a copy is only ever claimed through the same atomic statement.
```java
public interface LoanPolicy { int maxLoans(Member m); Instant dueDate(Member m, Instant from); Money blockingFineThreshold(); }
@Component class LoanPolicyFactory {
    private final Map<MemberType, LoanPolicy> byType;
    LoanPolicy forMember(Member m) { return byType.getOrDefault(m.type(), byType.get(MemberType.STUDENT)); }
}
```

---
