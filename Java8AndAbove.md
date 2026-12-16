New features in Java versions above 8. 

What are virtual threads 

Java 8 program to find sum of even numbers from a list of integers.


Difference between stream and parallel stream

Internal working of parallel stream

Asked to write service layer code using completable future.

How CompletableFuture is different from Future. Write code for Completable Future and how will you handle exceptions in it.

Asked to write service layer code using completable future.
   
Write code using streams to print the employee who works in Product Team and Is located in
bangalore

Difference between abstract class and interface , when to use interface and when to use abstract class

What is deadlock, how to avoid it

finally and finalize difference

garbage collector method, can we call garbage collector 

How can you maintain the keys of a Map in sorted order in Java





---

# BATCH 19 — Java8AndAbove.md: Java 9–21 Features + Virtual Threads, Streams Coding (Sum of Evens, Product Team in Bangalore), CompletableFuture Service Layer + Exception Handling, Deadlock, `finally` vs `finalize` + GC + Sorted Map Keys
Follow-up answers are included inside each question (section 5). Already answered in earlier batches, so only cross-referenced here: *stream vs parallel stream and parallel internals* (`CoreJava.md` Batch 18 Q2), *CompletableFuture vs Future* (`CoreJava.md` Batch 17 Q3), *abstract class vs interface* (`CoreJava.md` Batch 16 Q4).

---

# Q1. New Features in Java Versions Above 8; What Are Virtual Threads?

## 1. Production Outage Scenario
**Aggregator service, a 4-core pod, 5,000 concurrent requests, each calling 3 slow downstreams (200 ms each).** Throughput caps at 400 req/s although CPU is 8%.

- **Metrics:** Tomcat thread pool (200) fully busy, `tomcat.threads.busy=200`, request queue (accept count) growing, p99 8 s, every thread `TIMED_WAITING` in socket reads. Increasing to 2,000 threads gave `OutOfMemoryError: unable to create native thread` and 2 GB of thread stacks.
- **Impact:** timeouts under load although the machines are idle.

## 2. Root Cause & Broken Code
One platform (OS) thread per request is blocked for the whole call time. Threads are the scarce resource (about 1 MB stack each, context switches), not CPU.
```java
// BROKEN under high concurrency: thread-per-request with blocking I/O on a bounded platform-thread pool
ExecutorService pool = Executors.newFixedThreadPool(200);
Response handle(Req r) throws Exception {
    Future<A> a = pool.submit(() -> clientA.call(r));      // each blocked call holds a platform thread
    Future<B> b = pool.submit(() -> clientB.call(r));
    return merge(a.get(), b.get());
}
```

## 3. Staff-Level Fix
Java 21 virtual threads (JEP 444): blocking code keeps its simple style, but the thread is cheap.
```yaml
spring.threads.virtual.enabled: true        # Spring Boot 3.2+: Tomcat and @Async use virtual threads
```
```java
Response handle(Req r) throws Exception {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {              // Java 21 preview API (JEP 453)
        var a = scope.fork(() -> clientA.call(r));
        var b = scope.fork(() -> clientB.call(r));
        scope.joinUntil(Instant.now().plusSeconds(2)).throwIfFailed();            // first failure cancels the sibling
        return merge(a.get(), b.get());
    }
}
// plain virtual-thread executor
try (var ex = Executors.newVirtualThreadPerTaskExecutor()) { ex.submit(() -> clientA.call(r)); }
// protect the downstream: virtual threads remove the natural throttle
private final Semaphore downstream = new Semaphore(100);
```
Operational guardrails: JFR event `jdk.VirtualThreadPinned`, `-Djdk.tracePinnedThreads=full` to find pinning, keep `synchronized` blocks around I/O short or use `ReentrantLock`, avoid heavy `ThreadLocal` caches, still set timeouts and bulkheads.

## 4. Concepts & Internals
**Virtual threads:** lightweight threads **scheduled by the JVM** on a small pool of carrier (platform) threads (a ForkJoinPool, size = cores). When a virtual thread blocks (socket, `sleep`, `BlockingQueue`, lock), its stack is **unmounted** from the carrier (copied to the heap as a continuation) and the carrier runs another virtual thread; it is remounted when the I/O is ready. Cost: a few hundred bytes to KB each; millions are possible. Great for I/O-bound; no gain for CPU-bound. **Pinning:** a virtual thread stays on its carrier while in a `synchronized` block (before Java 24) or a native frame, so blocking there wastes a carrier.

**Feature timeline (senior-level highlights):**
| Version | Features |
|---|---|
| 9 | Module system (JPMS), `List.of/Set.of/Map.of`, private interface methods, `Optional.ifPresentOrElse/or/stream`, `Stream.takeWhile/dropWhile/iterate(3-arg)`, `ProcessHandle`, `HttpClient` incubator, G1 default |
| 10 | `var` for locals, `List.copyOf`, `Collectors.toUnmodifiableList` |
| 11 (LTS) | `HttpClient` (HTTP/2, async), `String.isBlank/strip/lines/repeat`, `Files.readString/writeString`, `var` in lambdas, single-file `java File.java` |
| 12–14 | Switch expressions (`->`, `yield`), `Collectors.teeing`, helpful NPE messages |
| 13–15 | Text blocks `"""` |
| 14–16 | Records, pattern matching for `instanceof` (`o instanceof String s`) |
| 15 | ZGC production, Shenandoah |
| 17 (LTS) | **Sealed classes**, strong encapsulation of JDK internals, `RandomGenerator`, `Stream.toList()` (16) |
| 18 | UTF-8 default charset, simple web server |
| 19–20 | Virtual threads (preview), structured concurrency (incubator) |
| 21 (LTS) | **Virtual threads final**, **pattern matching for `switch`**, **record patterns**, **sequenced collections** (`getFirst/getLast/reversed`), generational ZGC |
| 22–23 | Unnamed variables `_`, Stream Gatherers (preview), Foreign Function & Memory API final (22) |
```java
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}
double area(Shape s) { return switch (s) { case Circle c -> Math.PI * c.r() * c.r(); case Rect(double w, double h) -> w * h; }; }   // exhaustive, no default needed
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** virtual threads hide capacity limits (more concurrent calls hit the DB or downstream), pinning surprises, `ThreadLocal` memory blow-up, harder to profile with tools built around platform threads; structured concurrency is still preview in 21.

**Q: Virtual threads vs reactive (WebFlux)?**
Virtual threads give a similar scalability for blocking-style code with plain stack traces and debugging, so most CRUD/aggregator services need no reactive stack. Reactive still wins for streaming/back-pressure pipelines and when the whole stack is non-blocking.

**Q: Which JDK features do you recommend for a Java 17 → 21 migration?**
Upgrade for virtual threads, pattern switch, sequenced collections, generational ZGC (`-XX:+UseZGC -XX:+ZGenerational`); first run tests on 21, check libraries (Lombok, ByteBuddy, Mockito) and `--add-opens` flags.

---

# Q2. Stream Coding: Sum of Even Numbers; Employees in the Product Team Located in Bangalore

## 1. Production Outage Scenario
**HR analytics endpoint after a "stream refactor".** `/teams/product/bangalore` returns the wrong people (and throws NPEs); the payroll summary is off by 1 crore.

- **Metrics:** 500 errors for 3% of requests (employees with `null` team or location), an `int` total overflowing for large payroll sums (negative value), and `sum of evens` returning odd values.
- **Impact:** wrong reports and a failed month-end run.

## 2. Root Cause & Broken Code
```java
// BROKEN
int sum = 0; for (Integer n : list) if (n % 2 == 1) sum += n;                          // bug: 1 matches only positive odds; negatives give -1 → evens/odds mixed
employees.stream().filter(e -> e.getTeam().equals("Product") && e.getCity().equals("Bangalore"))   // NPE when team or city is null; case sensitivity
         .forEach(e -> result.add(e));                                                   // mutates outside state (not safe in parallel)
int total = employees.stream().mapToInt(Employee::getSalary).sum();                     // int overflow
```

## 3. Staff-Level Fix
```java
// Sum of evens (works for negatives; long avoids overflow; null-safe)
long sumEvens = list.stream().filter(Objects::nonNull).filter(n -> n % 2 == 0).mapToLong(Integer::longValue).sum();
// or IntStream: list.stream().mapToInt(Integer::intValue).filter(n -> n % 2 == 0).sum();

// Employees in Product team and in Bangalore
List<Employee> result = employees.stream()
        .filter(e -> "Product".equalsIgnoreCase(e.getTeam()))                  // constant first: null-safe
        .filter(e -> "Bangalore".equalsIgnoreCase(e.getCity()))
        .toList();                                                              // Java 16+, immutable result
result.forEach(e -> System.out.println(e.getName()));

// Printing only names, sorted
String names = employees.stream().filter(...).map(Employee::getName).sorted().collect(Collectors.joining(", "));

// Group variant: team → city → names
Map<String, Map<String, List<String>>> byTeamCity = employees.stream()
    .collect(groupingBy(Employee::getTeam, groupingBy(Employee::getCity, mapping(Employee::getName, toList()))));
```
Tests:
```java
@Test void evensIncludingNegatives() { assertEquals(4L, sumEvens(List.of(1, 2, 3, 4, -3, -2))); }   // 2 + 4 - 2
@Test void nullSafeFilter() { var e = new Employee("A", null, null); assertTrue(filterProductBangalore(List.of(e)).isEmpty()); }
```

## 4. Concepts & Internals
A stream pipeline is **lazy**: intermediate operations (`filter`, `map`) build a pipeline and nothing runs until a **terminal** operation (`sum`, `collect`, `forEach`); elements flow through the whole pipeline one at a time (loop fusion), so short-circuiting (`findFirst`, `limit`) stops early. Prefer **primitive streams** (`mapToInt`) to avoid boxing. `n % 2 == 0` is correct for negatives, whereas `n % 2 == 1` is false for `-3` (`-3 % 2 == -1`). Streams are single-use. Lambdas must not mutate external state.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** streams add allocation and indirection; for hot, tiny loops a plain `for` is faster and easier to debug; stack traces through streams are noisy.

**Q: Count and average salary of the Product team in Bangalore in one pass?**
```java
IntSummaryStatistics st = employees.stream().filter(...).mapToInt(Employee::getSalary).summaryStatistics();
st.getCount(); st.getAverage(); st.getMax();
var r = employees.stream().filter(...).collect(Collectors.teeing(counting(), averagingInt(Employee::getSalary), (c, a) -> c + " @ " + a));   // Java 12
```

**Q: Highest-paid employee per team?**
```java
Map<String, Optional<Employee>> top = employees.stream().collect(groupingBy(Employee::getTeam, maxBy(comparingInt(Employee::getSalary))));
```

---

# Q3. Service-Layer Code Using `CompletableFuture`, and How to Handle Exceptions in It

## 1. Production Outage Scenario
**Profile page service.** When the loyalty-points service fails with a 500, the whole profile call hangs for 30 s and then returns an unreadable `CompletionException` stack trace; sometimes the exception is never logged at all.

- **Metrics:** 14% of profile calls time out at 30 s, errors in logs = 0 for those, thread pool queue grows, `get()` calls block request threads.
- **Impact:** a non-critical dependency took the page down, and on-call could not see the cause.

## 2. Root Cause & Broken Code
```java
// BROKEN: swallowed failure (fire and forget), blocking get() without timeout, wrapped exceptions, no fallback
public Profile load(String id) throws Exception {
    CompletableFuture<User> u = CompletableFuture.supplyAsync(() -> userClient.get(id));
    CompletableFuture<Integer> pts = CompletableFuture.supplyAsync(() -> loyaltyClient.points(id));   // throws → stored in the future
    CompletableFuture.runAsync(() -> audit.record(id));          // exception disappears: nobody observes this future
    return new Profile(u.get(), pts.get());                       // blocks forever if the pool is saturated; throws ExecutionException(cause)
}
```

## 3. Staff-Level Fix
```java
@Service
public class ProfileService {
    private final Executor io;                       // bounded, named executor bean
    ProfileService(@Qualifier("ioExecutor") Executor io, ...) { this.io = io; }

    public Profile load(String id) {
        CompletableFuture<User> user = supplyAsync(() -> userClient.get(id), io)
                .orTimeout(800, MILLISECONDS);                                           // critical: failure propagates

        CompletableFuture<Integer> points = supplyAsync(() -> loyaltyClient.points(id), io)
                .orTimeout(300, MILLISECONDS)
                .exceptionally(ex -> { log.warn("loyalty degraded for {}: {}", id, rootCause(ex).toString()); return 0; });   // non-critical: fallback

        CompletableFuture.runAsync(() -> audit.record(id), io)
                .whenComplete((v, ex) -> { if (ex != null) log.error("audit failed", ex); });                                 // observe fire-and-forget

        try {
            return user.thenCombine(points, Profile::new).join();
        } catch (CompletionException e) {
            Throwable c = rootCause(e);
            if (c instanceof TimeoutException) throw new UpstreamTimeoutException("user service", c);
            if (c instanceof RuntimeException re) throw re;
            throw new IllegalStateException(c);
        }
    }
    private static Throwable rootCause(Throwable t) { while ((t instanceof CompletionException || t instanceof ExecutionException) && t.getCause() != null) t = t.getCause(); return t; }
}
```
**The three exception tools:**
```java
cf.exceptionally(ex -> fallback);                                     // only on failure; returns a replacement value
cf.handle((val, ex) -> ex == null ? val : fallback);                  // always runs; can transform both outcomes
cf.whenComplete((val, ex) -> log(...));                               // side effect only; the exception still propagates
cf.exceptionallyCompose(ex -> retryAsync());                          // Java 12: recover with another future
```
Test:
```java
@Test void loyaltyFailureDegradesToZeroPoints() {
    when(loyaltyClient.points("1")).thenThrow(new RuntimeException("500"));
    assertEquals(0, service.load("1").points());
}
@Test void userTimeoutFailsFast() { when(userClient.get("1")).thenAnswer(i -> { Thread.sleep(2000); return null; });
    assertThrows(UpstreamTimeoutException.class, () -> service.load("1")); }
```

## 4. Concepts & Internals
A failure inside a stage completes that future exceptionally; **dependent stages are skipped** and complete exceptionally with the exception wrapped in `CompletionException` (so `exceptionally` placed after a `thenApply` receives the wrapper, but one placed directly on the failing stage receives the raw exception: always unwrap). `join()` throws unchecked `CompletionException`; `get()` throws checked `ExecutionException`; `cancel()` completes with `CancellationException` and does **not** interrupt the running task; `orTimeout` completes with `TimeoutException` but the underlying call keeps running (also set client timeouts). Without a terminal observer (`join`, `handle`, `whenComplete`) failures vanish.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** callbacks lose the caller's stack; MDC/security context needs propagation; retries and timeouts must be layered deliberately.

**Q: How do you wait for N futures and still keep partial results when some fail?**
```java
List<CompletableFuture<Result>> fs = ids.stream().map(id -> supplyAsync(() -> call(id), io).handle((r, ex) -> ex == null ? r : Result.failed(id, ex))).toList();
List<Result> all = CompletableFuture.allOf(fs.toArray(CompletableFuture[]::new)).thenApply(v -> fs.stream().map(CompletableFuture::join).toList()).join();
```

**Q: Retry with delay without blocking a thread?**
```java
<T> CompletableFuture<T> retry(Supplier<CompletableFuture<T>> op, int attempts) {
    return op.get().handle((r, ex) -> ex == null ? CompletableFuture.completedFuture(r)
            : attempts > 1 ? CompletableFuture.supplyAsync(() -> null, CompletableFuture.delayedExecutor(200, MILLISECONDS)).thenCompose(x -> retry(op, attempts - 1))
            : CompletableFuture.<T>failedFuture(ex)).thenCompose(Function.identity());
}
```

---

# Q4. What Is Deadlock and How Do You Avoid It?

## 1. Production Outage Scenario
**Wallet service, transfers.** Every few days the service stops processing transfers; CPU is 0%, health checks pass, and the number of stuck requests only goes up.

- **Metrics:** `jstack` shows "Found one Java-level deadlock": thread A holds lock on account 7 waiting for 9, thread B holds 9 waiting for 7; the request pool saturates; later all 200 threads are blocked.
- **Impact:** 50 minutes of failed transfers until restart.

## 2. Root Cause & Broken Code
Two threads acquire the same locks in **opposite order**.
```java
// BROKEN
void transfer(Account from, Account to, long amt) {
    synchronized (from) { synchronized (to) { from.debit(amt); to.credit(amt); } }
}
// T1: transfer(a, b)   T2: transfer(b, a)   → circular wait
```

## 3. Staff-Level Fix
```java
// 1) Global lock ordering (by a unique id)
void transfer(Account from, Account to, long amt) {
    Account first = from.id() < to.id() ? from : to, second = first == from ? to : from;
    synchronized (first) { synchronized (second) { from.debit(amt); to.credit(amt); } }
}
// 2) tryLock with timeout and back-off (detect instead of hang)
boolean done = false;
while (!done) {
    if (from.lock.tryLock(50, MILLISECONDS)) {
        try { if (to.lock.tryLock(50, MILLISECONDS)) { try { move(from, to, amt); done = true; } finally { to.lock.unlock(); } } }
        finally { from.lock.unlock(); }
    }
    if (!done) Thread.sleep(ThreadLocalRandom.current().nextInt(5, 20));       // randomized back-off prevents livelock
}
// 3) In a database: lock rows in a consistent order and retry on deadlock (SQLState 40001/40P01)
//    SELECT ... FROM account WHERE id IN (?, ?) ORDER BY id FOR UPDATE
```
Detect in production: `ThreadMXBean.findDeadlockedThreads()` in a watchdog, thread dumps (`jcmd <pid> Thread.print`), alert on stuck request counts.
```java
ThreadMXBean mx = ManagementFactory.getThreadMXBean();
scheduler.scheduleWithFixedDelay(() -> { long[] ids = mx.findDeadlockedThreads(); if (ids != null) alert(mx.getThreadInfo(ids)); }, 30, 30, SECONDS);
```

## 4. Concepts & Internals
Deadlock needs all four **Coffman conditions**: (1) mutual exclusion, (2) hold and wait, (3) no preemption, (4) circular wait. Break any one: ordered acquisition (breaks circular wait), `tryLock` with timeout (breaks hold-and-wait/no preemption), acquire everything at once, avoid nested locks, use lock-free/immutable or single-threaded ownership (actor/partition by account). Related: **livelock** (threads keep reacting but make no progress) and **starvation**. Database deadlocks are detected and one transaction is rolled back, so the application must retry.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** lock ordering needs a total order and discipline; `tryLock` adds complexity and retry storms; coarser locks reduce concurrency.

**Q: Write a minimal deadlock demo and fix it.**
```java
Object a = new Object(), b = new Object();
new Thread(() -> { synchronized (a) { sleep(100); synchronized (b) { } } }).start();
new Thread(() -> { synchronized (b) { sleep(100); synchronized (a) { } } }).start();   // deadlock; fix: both lock a then b
```

**Q: How does a thread dump show it, and what about deadlocks across a thread pool (no locks)?**
`jstack` prints "Found one Java-level deadlock". **Pool starvation deadlock**: tasks in a pool wait for subtasks submitted to the same full pool; use separate pools or non-blocking composition.

---

# Q5. `finally` vs `finalize`; Garbage Collector and `System.gc()`; Keeping Map Keys Sorted

## 1. Production Outage Scenario
**Batch service.** A developer added `System.gc()` after each file to "free memory" and `finalize()` to close file handles. Result: pauses of 2–5 s every minute and, later, `Too many open files`.

- **Metrics:** GC logs show `Pause Full (System.gc())` every 40 s, 3 s each; p99 latency spikes; file descriptors 65,000 of 65,536 (`lsof`), `Finalizer` thread backlog (`jstack`: `Finalizer` busy), heap retained by objects awaiting finalization.
- **Impact:** periodic freezes and a crash once the descriptors ran out.

## 2. Root Cause & Broken Code
```java
// BROKEN
class Reader { FileInputStream in = open();
  @Override protected void finalize() { in.close(); }          // runs at an unknown time, maybe never; objects survive an extra GC cycle
}
void process() { for (File f : files) { new Reader(f).read(); System.gc(); } }      // forces stop-the-world full collections
```

## 3. Staff-Level Fix
```java
try (var in = new FileInputStream(f)) { read(in); }                  // deterministic close (see CoreJava Batch 16 Q5)
// Remove System.gc(); tune the collector instead and observe with logs
// JVM flags: -XX:+DisableExplicitGC (ignore System.gc()), or -XX:+ExplicitGCInvokesConcurrent
// -Xlog:gc*:file=gc.log   -XX:+UseG1GC -XX:MaxGCPauseMillis=200   (or -XX:+UseZGC for low latency)
// If you need cleanup as a safety net, use java.lang.ref.Cleaner (Java 9+) instead of finalize:
private static final Cleaner CLEANER = Cleaner.create();
final class NativeBuf implements AutoCloseable {
    private final Cleaner.Cleanable cleanable; private final State state;
    NativeBuf() { state = new State(allocate()); cleanable = CLEANER.register(this, state); }   // State must NOT reference NativeBuf
    public void close() { cleanable.clean(); }
    private record State(long addr) implements Runnable { public void run() { free(addr); } }
}
```
**Sorted map keys:**
```java
Map<String, Integer> sorted = new TreeMap<>();                              // sorted by natural order; O(log n)
Map<String, Integer> desc = new TreeMap<>(Comparator.reverseOrder());
ConcurrentNavigableMap<String, Integer> cm = new ConcurrentSkipListMap<>(); // thread-safe sorted
Map<String, Integer> byKey = hashMap.entrySet().stream().sorted(Map.Entry.comparingByKey())
        .collect(toMap(Map.Entry::getKey, Map.Entry::getValue, (a, b) -> a, LinkedHashMap::new));   // LinkedHashMap keeps the sorted order
```

## 4. Concepts & Internals
**`finally` vs `finalize` (vs `final`):**
| | `final` | `finally` | `finalize()` |
|---|---|---|---|
| What | modifier (variable, method, class) | block in try/catch | `Object` method called by the GC before reclaiming an object |
| When | compile time | always after try (except `System.exit`/crash) | **unpredictable, maybe never**; deprecated for removal since Java 18 (JEP 421) |
**Garbage collection:** the JVM reclaims objects unreachable from GC roots (thread stacks, statics, JNI). Generational heap: young (eden + survivors, minor GC) and old (major/mixed); collectors: Serial, Parallel (throughput), **G1** (default, regions, pause target), **ZGC/Shenandoah** (concurrent, sub-ms pauses). `System.gc()` and `Runtime.getRuntime().gc()` are only a **request**: the JVM may ignore it (or with default settings do a stop-the-world Full GC), so **we can request but cannot force or schedule** collection. Legit uses: tests/benchmarks, tools. Memory leaks in Java come from reachable-but-unused objects (static maps, caches without eviction, listeners, ThreadLocals), not from forgetting to free. References: strong, `SoftReference` (cleared under memory pressure), `WeakReference` (cleared at next GC; `WeakHashMap`), `PhantomReference` (with `Cleaner`).
**Sorted keys:** `HashMap` has no order; `LinkedHashMap` = insertion/access order; `TreeMap` = sorted by `Comparable` or `Comparator` (red-black tree, no null keys with natural ordering); `ConcurrentSkipListMap` for concurrent sorted use. `TreeMap` uses `compareTo`/`compare` for equality, not `equals` (consistency matters, see `CoreJava.md` Batch 15 Q3).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** `TreeMap` O(log n) per operation and more memory than `HashMap`; concurrent GCs (ZGC) trade throughput and memory overhead for low latency; `Cleaner` is still non-deterministic, so `AutoCloseable` remains the primary mechanism.

**Q: How do you diagnose a memory leak in production?**
Enable `-XX:+HeapDumpOnOutOfMemoryError`, take a heap dump (`jcmd <pid> GC.heap_dump`), open in Eclipse MAT, find the dominator tree and GC-root path; compare two dumps over time; watch old-gen after full GC trending upward; JFR allocation profiling.
```
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps -Xlog:gc*:file=/logs/gc.log:time,uptime
```

**Q: Navigating a sorted map: floor/ceiling/range queries?**
```java
TreeMap<Integer, String> tiers = new TreeMap<>(Map.of(0, "bronze", 1000, "silver", 5000, "gold"));
tiers.floorEntry(2500).getValue();        // "silver": the greatest key ≤ 2500
tiers.headMap(1000, true);                // keys ≤ 1000 (a view)
tiers.firstKey(); tiers.pollFirstEntry();
```

---

**Batch 19 done (Java 9–21 features + virtual threads, stream coding, CompletableFuture service layer, deadlock, `finally`/`finalize`/GC/sorted maps). `Java8AndAbove.md` is complete.**
Say "continue" for Batch 20: `DesignPatterns.md` (Strategy, Factory, Abstract Factory, Builder, Adapter, Proxy, Delegate, Singleton).
