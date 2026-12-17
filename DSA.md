1. Breadth First Search - Data Structure to implement it (Queue). Need to understand it to the level where you can code on it. Example -

Q2: Implement def shortestPath(fromStationName, toStationName) method to find shortest
path between 2 stations
/*
* Visual representation of the Train map used
*
* King's Cross St Pancras --- Angel ---- Old Street
* | \ |
* | \ |
* | \ |
* Russell Square Farringdon --- Barbican --- Moorgate
* | /
* | /
* | /
* Holborn --- Chancery Lane --- St Paul's --- Bank
*/
Used BFS approach to get the solution and asked why BFS.
The code was working for all the scenarios.





   
3. Depth First Search - Data Structure to implement it (Stack)
4. HashMap - Internals, Why HashMap is able to achive O(1) time complexity for both get and put operations ? In what scenario do you think the time complexity would decrease to O(n) time complexity ? What improvements have been done in java8 to fix this ? What is loadFactor in HashMap and how it is used ?
5. LinkedHashMap - use case where we can use it. Example - LRU Cache
6. Internal Implementation of TreeMap - RedBlackTree. Understand at high level how red black tree corresponds to balanced binary search tree
7. What is binary search tree ? What would be the time complexity of searching an element in binary serach Tree ?
8. ConcurrentHashMap - where would you use it ? Able to explain internal implementation
9. HashMap vs HashTable
10. LinkedHashMap - use where we can use it
11. Synchronized HashMap vs Concurrent HashMap ?
12. What happen if we add duplicate key, value records into concurrent HashMap ?
13. Binary Search Questions Can be tricky. Need to see how to use it. Example usage - Find first and last positions of an element in a sorted array - https://www.geeksforgeeks.org/find-first-and-last-positions-of-an-element-in-a-sorted-array/
14. Question on equals() and hashcode() contract
Can we override only hashcode and if yes then what will be the effect
15. BinaryTree - InOrder, PreOrder, PostOrder traversals

16. what is priorityqueue
	d. what is min heap
	e. how to implement min heap without priorityqueue.
	f. what is the tree structure of heap.
	g. How to create tree.
	f. how to create tree without Node.


Can we use Employee object as Key of Hashmap. If so how

Difference between LinkedHashMap and HashMap. Internal working


9. concurrenthashmap

10. print a hashMap in sorted order of keys






---

# BATCH 23 — DSA.md: BFS Shortest Path (Tube Map) + DFS, HashMap / LinkedHashMap (LRU) / Employee as Key / Hashtable, TreeMap + BST + Binary Search (First/Last Position) + Sorted Printing, ConcurrentHashMap, Tree Traversals + Min-Heap/PriorityQueue
The BFS/DFS, LRU, binary search, traversal and min-heap code below was compiled and run on the sample inputs shown. Snippets under follow-up answers were not run. Follow-up answers are inside each question (section 5). Already covered in depth elsewhere, so only cross-referenced: HashMap internals and the `equals`/`hashCode` contract (`CoreJava.md` Batch 16 Q3), synchronized map locking (`Database.md` Q7/Q8).

---

# Q1. Breadth-First Search: `shortestPath(fromStation, toStation)` on the Tube Map; Depth-First Search

## 1. Production Outage Scenario
**Journey-planner API, Monday rush hour.** `shortestPath` is implemented with recursive DFS that returns the *first* path found. Users get 19-stop routes where 4 stops are enough; on a larger network the service throws `StackOverflowError`, and on a graph with a cycle it never returns.

- **Metrics:** average route length 4.6× optimal, p99 latency 11 s, `StackOverflowError` 3% of requests, thread pool saturated by looping requests.
- **Impact:** wrong routes, an API outage, and an app-store rating drop.

## 2. Root Cause & Broken Code
DFS does not find shortest paths in an unweighted graph, there is no visited set (cycles), and recursion depth is bounded by the stack.
```java
// BROKEN: recursive DFS, no visited set, returns the first path found, not the shortest
List<String> path(String cur, String to, List<String> acc) {
    acc.add(cur);
    if (cur.equals(to)) return acc;
    for (String n : adj.get(cur)) { List<String> r = path(n, to, new ArrayList<>(acc)); if (r != null) return r; }   // infinite recursion on a cycle; copies per call
    return null;
}
```

## 3. Staff-Level Fix
BFS explores stations in order of distance (number of stops) using a **queue**, so the first time the target is reached is by a shortest path; store each node's parent and rebuild the path.
```java
public class TubeMap {
    private final Map<String, List<String>> adj = new HashMap<>();
    public void connect(String a, String b) {                               // undirected edge
        adj.computeIfAbsent(a, k -> new ArrayList<>()).add(b);
        adj.computeIfAbsent(b, k -> new ArrayList<>()).add(a);
    }
    public List<String> shortestPath(String from, String to) {
        if (!adj.containsKey(from) || !adj.containsKey(to)) throw new IllegalArgumentException("unknown station");
        Map<String, String> parent = new HashMap<>(); parent.put(from, null);      // doubles as the visited set
        Deque<String> q = new ArrayDeque<>(); q.add(from);
        while (!q.isEmpty()) {
            String cur = q.poll();
            if (cur.equals(to)) break;                                              // first arrival = shortest
            for (String n : adj.getOrDefault(cur, List.of()))
                if (!parent.containsKey(n)) { parent.put(n, cur); q.add(n); }       // mark when ENQUEUED, not dequeued
        }
        if (!parent.containsKey(to)) return List.of();                              // unreachable
        LinkedList<String> path = new LinkedList<>();
        for (String at = to; at != null; at = parent.get(at)) path.addFirst(at);
        return path;
    }
    // DFS: an explicit STACK, iterative (no StackOverflowError); neighbours pushed in reverse to visit in listed order
    public List<String> dfs(String start) {
        List<String> order = new ArrayList<>(); Set<String> seen = new HashSet<>(); Deque<String> st = new ArrayDeque<>(); st.push(start);
        while (!st.isEmpty()) {
            String c = st.pop(); if (!seen.add(c)) continue; order.add(c);
            List<String> ns = adj.getOrDefault(c, List.of());
            for (int i = ns.size() - 1; i >= 0; i--) if (!seen.contains(ns.get(i))) st.push(ns.get(i));
        }
        return order;
    }
}
```
The ASCII diagram in your notes lost some lines, so I **assumed** these links: King's Cross–Angel, Angel–Old Street, King's Cross–Russell Square, King's Cross–Farringdon, Farringdon–Barbican, Barbican–Moorgate, Old Street–Moorgate, Russell Square–Holborn, Holborn–Chancery Lane, Chancery Lane–St Paul's, St Paul's–Bank, Bank–Moorgate. The algorithm does not depend on them. Results on that map: `King's Cross → Bank` = `[King's Cross, Angel, Old Street, Moorgate, Bank]`; `Holborn → Moorgate` = `[Holborn, Chancery Lane, St Paul's, Bank, Moorgate]`; `Angel → Angel` = `[Angel]`; DFS from King's Cross visits `[King's Cross, Angel, Old Street, Moorgate, Barbican, Farringdon, Bank, St Paul's, Chancery Lane, Holborn, Russell Square]`.
Tests: same station, unknown station (exception), unreachable (disconnected component → empty), a cycle, and tie paths.

## 4. Concepts & Internals
**Why BFS:** in an **unweighted** graph, BFS visits nodes in non-decreasing distance order (level by level), so the first discovery of the target is a minimum-hop path. Complexity O(V + E) time, O(V) space. **Why a queue:** FIFO preserves the level order; DFS uses a **stack** (or recursion) to go deep first, so it finds *a* path and is good for connectivity, cycle detection, topological sort, backtracking and components. Mark nodes visited when **enqueued** to avoid duplicates in the queue. Use `ArrayDeque` for both queue and stack (faster than `Stack`/`LinkedList`).
```
level 0: King's Cross → level 1: Angel, Russell Square, Farringdon → level 2: Old Street, Holborn, Barbican → level 3: Moorgate, Chancery Lane → level 4: Bank ...
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** BFS keeps a whole frontier in memory (wide graphs); DFS can be deep. Neither handles weights.

**Q: What if edges have weights (travel time) or line changes cost extra?**
Use **Dijkstra** (non-negative weights) with a priority queue, or A* with a heuristic (geographic distance). For changes, model the graph with (station, line) nodes.
```java
PriorityQueue<long[]> pq = new PriorityQueue<>(Comparator.comparingLong(a -> a[1]));   // {nodeId, dist}
dist[src] = 0; pq.add(new long[]{src, 0});
while (!pq.isEmpty()) { long[] t = pq.poll(); int u = (int) t[0]; if (t[1] > dist[u]) continue;
    for (Edge e : adj[u]) if (dist[u] + e.w < dist[e.to]) { dist[e.to] = dist[u] + e.w; pq.add(new long[]{e.to, dist[e.to]}); } }
```

**Q: BFS vs DFS, when each?**
BFS: shortest path in unweighted graphs, nearest-neighbour, level-order, "minimum steps". DFS: exhaustive search, cycle detection, topological order, connected components, maze/backtracking, uses less memory on wide graphs.

---

# Q2. HashMap: Why O(1), When O(n), Java 8 Improvements, Load Factor; `LinkedHashMap` and LRU Cache; Employee as a Key; `HashMap` vs `Hashtable`

## 1. Production Outage Scenario
**Session cache, a promotional campaign.** The in-memory "LRU" cache is a plain `HashMap` that is never evicted; the key is a mutable `Employee` object whose `salary` field is part of `hashCode`. After an appraisal cycle updates salaries, lookups return null for employees that are still in the map, and the map grows to 9 GB.

- **Metrics:** cache hit ratio 97% → 0% right after the salary update batch; heap growth to OOM; thread dump shows long chains in a bucket (a poor `hashCode` returning `dept.length()`): get() takes 800 ms.
- **Impact:** a DB overload (every miss goes to the DB) and an OOM crash.

## 2. Root Cause & Broken Code
```java
// BROKEN
class Employee { String id; String name; double salary;
    @Override public int hashCode() { return Objects.hash(name, salary); }               // includes a MUTABLE field
    @Override public boolean equals(Object o) { return o instanceof Employee e && id.equals(e.id) && salary == e.salary; }   // equals/hashCode use different fields (contract broken)
}
Map<Employee, Session> cache = new HashMap<>();
cache.put(emp, s);  emp.salary += 5000;  cache.get(emp);       // null: the bucket was chosen with the OLD hash; the entry is now unreachable (a leak)
// "LRU" with no eviction: grows forever
```

## 3. Staff-Level Fix
```java
// Immutable key identified by a stable business id (equals/hashCode on the SAME fields)
public final class EmployeeKey { private final String id; public EmployeeKey(String id) { this.id = Objects.requireNonNull(id); }
    @Override public boolean equals(Object o) { return o instanceof EmployeeKey k && id.equals(k.id); }
    @Override public int hashCode() { return id.hashCode(); } }
// or simply use the id as the key: Map<String, Employee>, or a record: record EmployeeId(String value) {}

// LRU cache with LinkedHashMap in access order. Tested: cap 2, put a,b, get a, put c → keys [a, c] (b evicted)
class LRU<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LRU(int capacity) { super(16, 0.75f, true); this.capacity = capacity; }              // true = access order
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) { return size() > capacity; }
}
Map<String, Session> safe = Collections.synchronizedMap(new LRU<>(10_000));              // or use Caffeine for production caches
Cache<String, Session> cache = Caffeine.newBuilder().maximumSize(10_000).expireAfterAccess(Duration.ofMinutes(30)).build();   // preferred: concurrent, bounded, stats
```
**Can `Employee` be a key? Yes, if** (1) `equals` and `hashCode` use the **same** fields, (2) those fields are **immutable** (or at least never change while the object is in the map), (3) the class is ideally immutable/final.

## 4. Concepts & Internals
- **Why get/put is O(1):** `index = (n-1) & spread(hashCode)` is a direct array access; with a good hash and load factor ≤ 0.75 the average bucket holds < 1 element, so work does not grow with map size (amortized; resize is O(n) occasionally).
- **When it degrades to O(n):** many keys in one bucket: constant/poor `hashCode`, maliciously chosen colliding keys (HashDoS), or a **mutable key**; a long chain is scanned linearly.
- **Java 8 improvements:** a bucket with ≥ 8 nodes (and table ≥ 64) becomes a **red-black tree** → worst case O(log n) (needs `Comparable` keys for ordering, else uses `hashCode`/identity tie-breaks); a cheaper hash spread; resize preserves order via lo/hi split with no rehash; `computeIfAbsent`, `merge`, `getOrDefault`.
- **Load factor (default 0.75):** the ratio `size / capacity` at which the table **doubles** (threshold = capacity × loadFactor). Lower = fewer collisions, more memory; higher = less memory, more collisions. Initial capacity 16 → resizes at 12, 24, 48…; presize to avoid resizes.
**HashMap vs `LinkedHashMap`:** `LinkedHashMap` extends `HashMap` and adds a **doubly linked list** through the entries (`before`/`after` pointers) → predictable iteration order (insertion or access), slightly more memory (+2 refs/entry), same O(1) get/put; hooks `afterNodeAccess/afterNodeInsertion` enable LRU via `removeEldestEntry`. `HashMap` iteration order is unspecified and can change after a resize.
**`HashMap` vs `Hashtable`:** `Hashtable` (legacy, Java 1.0) synchronizes **every method** on one lock (poor concurrency), disallows `null` keys/values, uses a different hash/`%` indexing and prime-ish capacities, has fail-fast `Enumerator`; `HashMap` is unsynchronized, allows one null key and null values, faster. Neither is the right tool for concurrency → `ConcurrentHashMap`.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** hash maps trade memory for speed, give no ordering, and need correct key design; `LinkedHashMap` adds memory; an LRU via `LinkedHashMap` is **not thread-safe** (access order mutates on `get`, so even reads need a lock).

**Q: "Can we override only `hashCode` and not `equals`? What happens?"**
It compiles and does not break the contract rule "equal ⇒ same hash" (nothing is equal but identity). But two logically equal objects are still different keys (`equals` is identity), so lookups with a new-but-equal object fail; you only get better bucket distribution, no logical equality. See `CoreJava.md` Batch 16 Q3 for the opposite (only `equals`) failure.

**Q: How would you implement an LRU cache from scratch (no `LinkedHashMap`)?**
HashMap + doubly linked list: map for O(1) lookup, list order for recency; move node to head on access, evict the tail.
```java
class LRUCache {
    private static class N { int k, v; N prev, next; }
    private final Map<Integer, N> map = new HashMap<>(); private final N head = new N(), tail = new N(); private final int cap;
    LRUCache(int cap) { this.cap = cap; head.next = tail; tail.prev = head; }
    int get(int k) { N n = map.get(k); if (n == null) return -1; unlink(n); addFront(n); return n.v; }
    void put(int k, int v) { N n = map.get(k); if (n != null) { n.v = v; unlink(n); addFront(n); return; }
        if (map.size() == cap) { N lru = tail.prev; unlink(lru); map.remove(lru.k); }
        n = new N(); n.k = k; n.v = v; map.put(k, n); addFront(n); }
    private void unlink(N n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFront(N n) { n.next = head.next; n.prev = head; head.next.prev = n; head.next = n; }
}
```

---

# Q3. TreeMap and Red-Black Trees; Binary Search Tree and Search Complexity; Binary Search (First/Last Position); Printing a Map in Sorted Key Order

## 1. Production Outage Scenario
**Order-book / price-tier service.** A `BinarySearchTree` built from sorted incoming prices degenerates into a linked list (every insert goes right). Lookups, which were O(log n), become O(n): 2M levels deep, `StackOverflowError` in recursive search, latency from 2 ms to 3 s. Another endpoint scans a sorted array linearly to find "first and last occurrence" of a price.

- **Metrics:** tree height = n (instead of ~21 for 2M nodes), recursion `StackOverflowError`, p99 3 s, CPU on one core pegged.
- **Impact:** quotes served late and rejected orders.

## 2. Root Cause & Broken Code
An **unbalanced** BST has O(n) worst-case height for sorted input; a linear scan ignores sortedness.
```java
// BROKEN: unbalanced BST (sorted input → a linked list) + linear scan for the range
for (int p : sortedPrices) root = insert(root, p);          // right, right, right...: height n
int first = -1; for (int i = 0; i < a.length; i++) if (a[i] == t) { first = i; break; }     // O(n)
```

## 3. Staff-Level Fix
```java
// Self-balancing tree from the JDK: TreeMap (red-black) → O(log n) guaranteed for get/put/remove, plus navigation
NavigableMap<Integer, Tier> tiers = new TreeMap<>();
tiers.floorEntry(2500);  tiers.ceilingKey(2500);  tiers.headMap(1000, true);  tiers.subMap(1000, true, 5000, false);  tiers.firstKey();  tiers.pollFirstEntry();

// Binary search for first and last positions in a sorted array (duplicates). Tested: [1,2,2,2,3,5], target 2 → first 1, last 3; target 4 → -1
static int firstPos(int[] a, int t) { int lo = 0, hi = a.length - 1, r = -1;
    while (lo <= hi) { int mid = lo + (hi - lo) / 2;                     // lo + (hi-lo)/2 avoids int overflow of (lo+hi)/2
        if (a[mid] == t) { r = mid; hi = mid - 1; }                      // keep searching LEFT for the first
        else if (a[mid] < t) lo = mid + 1; else hi = mid - 1; }
    return r; }
static int lastPos(int[] a, int t) { int lo = 0, hi = a.length - 1, r = -1;
    while (lo <= hi) { int mid = lo + (hi - lo) / 2;
        if (a[mid] == t) { r = mid; lo = mid + 1; }                      // keep searching RIGHT for the last
        else if (a[mid] < t) lo = mid + 1; else hi = mid - 1; }
    return r; }
// count of occurrences = lastPos - firstPos + 1 (when found); JDK: Arrays.binarySearch (no first/last guarantee with duplicates)

// Print a HashMap in sorted key order. Tested: {b=2, c=3, a=1} → {a=1, b=2, c=3}
Map<String, Integer> sorted = new TreeMap<>(hashMap);                                            // O(n log n)
hashMap.entrySet().stream().sorted(Map.Entry.comparingByKey()).forEach(e -> System.out.println(e.getKey() + "=" + e.getValue()));
hashMap.entrySet().stream().sorted(Map.Entry.<String,Integer>comparingByValue().reversed()).forEach(System.out::println);   // by value, descending
```
Tests: target absent, single element, all elements equal (first 0, last n−1), target at the ends, empty array.

## 4. Concepts & Internals
- **BST:** each node's left subtree < node < right subtree. Search/insert/delete are **O(h)** where `h` is the height: **O(log n)** when balanced, **O(n)** when degenerate (sorted insertion). In-order traversal yields sorted order.
- **Red-black tree** (used by `TreeMap`, `TreeSet`, HashMap bins): a BST with a color per node and invariants: root is black; red nodes have black children; every root-to-null path has the same number of black nodes. These guarantee height ≤ 2·log₂(n+1) → **O(log n)** for all operations via at most a few **rotations/recolorings** per update. (AVL trees are stricter: faster lookups, more rotations on writes.) `TreeMap` compares keys with `compareTo`/`Comparator` (not `equals`); no `null` keys with natural ordering.
- **Binary search** requires a sorted (or monotonic-predicate) space and halves the range each step: O(log n); the "first/last" variants continue after finding a match to find the boundary. The same template solves "first true" problems (search on the answer).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** `TreeMap` O(log n) vs `HashMap` O(1); more memory (parent/left/right/color per node); poorer cache locality than arrays (for read-mostly sorted data, a sorted array + binary search can be faster); not thread-safe (`ConcurrentSkipListMap` for concurrent sorted access).

**Q: Time complexity of searching in a BST, and how do you keep it balanced?**
Average O(log n) with random inserts; worst O(n). Use a self-balancing tree (red-black, AVL, B-tree for disk/DB indexes) or shuffle inputs.

**Q: Validate a BST and find the k-th smallest element?**
```java
boolean isBst(Node n, long lo, long hi) { return n == null || (n.v > lo && n.v < hi && isBst(n.l, lo, n.v) && isBst(n.r, n.v, hi)); }   // call isBst(root, Long.MIN_VALUE, Long.MAX_VALUE)
```
The k-th smallest = the k-th element of an iterative in-order traversal (O(h + k)).

---

# Q4. `ConcurrentHashMap`: Where, Internals; Synchronized `HashMap` vs `ConcurrentHashMap`; Adding Duplicate Key/Value Records

## 1. Production Outage Scenario
**Rate-limiter and session registry, flash sale.** A `Collections.synchronizedMap(new HashMap<>())` counts requests per user. Throughput plateaus at 9k req/s with 90% of threads `BLOCKED` on one monitor; also counters are wrong (lost updates) because the code does `get` → `put`.

- **Metrics:** thread dump: 180 of 200 threads `BLOCKED` on `SynchronizedMap.mutex`; CPU 30%; counters under-count by 15%; one iteration over `keySet()` threw `ConcurrentModificationException`.
- **Impact:** limiter ineffective (abusers pass), latency spikes.

## 2. Root Cause & Broken Code
```java
// BROKEN: one global lock, and a non-atomic check-then-act on top of it
Map<String, Integer> counts = Collections.synchronizedMap(new HashMap<>());
int c = counts.getOrDefault(user, 0);      // each call is atomic by itself ...
counts.put(user, c + 1);                    // ... but two threads can read the same c → lost update
for (String k : counts.keySet()) { ... }    // iteration is NOT protected → CME unless you synchronize on the map manually
```

## 3. Staff-Level Fix
```java
ConcurrentMap<String, LongAdder> counts = new ConcurrentHashMap<>();
counts.computeIfAbsent(user, k -> new LongAdder()).increment();        // atomic create + low-contention increment
// or: ConcurrentHashMap<String, Integer> m; m.merge(user, 1, Integer::sum);   // atomic read-modify-write per key
counts.forEach(1_000, (k, v) -> report(k, v.sum()));                    // bulk ops with a parallelism threshold; weakly consistent, never CME
// the check-then-act forms to AVOID:  if (!m.containsKey(k)) m.put(k, v);  →  m.putIfAbsent(k, v);
```
Test: 100 threads × 10,000 `merge` calls → exactly 1,000,000 (with `getOrDefault`/`put` the test fails).

## 4. Concepts & Internals
**`ConcurrentHashMap` (Java 8+):** table of bins; **reads are lock-free** (volatile reads of `Node.val/next`); a **write locks only the head node of one bin** (`synchronized` on it) after a CAS fast path for inserting into an empty bin; long bins become trees (`TreeBin`); the size is tracked by a striped counter (`CounterCell`s, like `LongAdder`); **resize is cooperative** (other writers help transfer bins). Java 7 used 16 lock-striped `Segment`s (replaced). Null keys/values are **not allowed** (a `null` from `get` must unambiguously mean "absent").
| | `Collections.synchronizedMap(HashMap)` | `ConcurrentHashMap` | `Hashtable` |
|---|---|---|---|
| Locking | one mutex for the whole map | per-bin CAS/synchronized, lock-free reads | one lock per call on the table |
| Iteration | fail-fast, must lock manually | weakly consistent, no CME | fail-fast enumerator |
| Null key/value | allowed (as HashMap) | **not allowed** | not allowed |
| Compound ops | external locking | `compute`, `merge`, `putIfAbsent`, `computeIfAbsent` atomic per key | external locking |
| Scalability | poor | high | poor |
**"What happens if we add duplicate key/value records into ConcurrentHashMap?"** Keys are unique: `put(k, v2)` for an existing key **replaces** the value and returns the old one (value duplicates are fine); `putIfAbsent(k, v)` keeps the existing and returns it; `merge`/`compute` combine atomically. The operation is atomic per key, so concurrent puts of the same key serialize on that bin and the last one wins.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** only per-key atomicity: no multi-key transactions or consistent snapshots (`size()` is an estimate under concurrent updates); `computeIfAbsent` mapping functions must be short and must not modify the map (risk of deadlock/`IllegalStateException`); slightly higher memory than `HashMap`.

**Q: Is `ConcurrentHashMap` enough to keep two maps (or two keys) consistent?**
No. Compound updates across keys need a lock around the whole operation or a different design (a single owner thread, an immutable snapshot swapped via `AtomicReference`, or a DB transaction).
```java
AtomicReference<Map<String, Rule>> rules = new AtomicReference<>(Map.of());
rules.updateAndGet(old -> { var n = new HashMap<>(old); n.put(k, r); return Map.copyOf(n); });   // publish a consistent snapshot atomically
```

**Q: Which `ConcurrentHashMap` method would you use for "load once, many callers" (cache)?**
`computeIfAbsent(key, loader)`: the loader runs at most once per key while others block on that key, with the stampede caveat that slow loaders block the bin; for production caches use Caffeine (`cache.get(key, loader)`, async loading, expiry).

---

# Q5. Binary Tree Traversals (In/Pre/Post-Order); PriorityQueue, Min-Heap, Heap Structure, Implementing a Min-Heap Without `PriorityQueue` or Node Objects

## 1. Production Outage Scenario
**Job scheduler, month-end.** The scheduler picks the next job by scanning a `List<Job>` for the earliest deadline (O(n) per poll) and re-sorting after each insert (O(n log n)). With 500k pending jobs the scheduler loop takes 20 s per cycle, jobs miss deadlines, and the tree-based rule-engine traversal throws `StackOverflowError` on deeply nested rules.

- **Metrics:** scheduler tick 20 s (target 50 ms); deadline misses 38%; recursion depth > 10,000 → `StackOverflowError`.
- **Impact:** SLA breaches for batch jobs.

## 2. Root Cause & Broken Code
```java
// BROKEN: sort on every insert / linear scan on every poll
jobs.add(job); Collections.sort(jobs, byDeadline);        // O(n log n) per insert
Job next = jobs.remove(0);                                  // O(n) shift on ArrayList
// recursive traversal on a skewed 100k-deep tree → StackOverflowError
```

## 3. Staff-Level Fix
**Traversals** (binary tree: `left`, `right`). Tested on the BST built from `5,3,8,1,4,7,9`:
```java
static void inOrder(Node n, List<Integer> o)   { if (n == null) return; inOrder(n.l, o);   o.add(n.v); inOrder(n.r, o); }   // L, root, R → [1, 3, 4, 5, 7, 8, 9] (sorted for a BST)
static void preOrder(Node n, List<Integer> o)  { if (n == null) return; o.add(n.v); preOrder(n.l, o);  preOrder(n.r, o); } // root, L, R → [5, 3, 1, 4, 8, 7, 9] (copy/serialize a tree)
static void postOrder(Node n, List<Integer> o) { if (n == null) return; postOrder(n.l, o); postOrder(n.r, o); o.add(n.v); } // L, R, root → [1, 4, 3, 7, 9, 8, 5] (delete tree, evaluate expressions)
// Iterative in-order with an explicit stack: no StackOverflowError (tested: same result as recursive)
static List<Integer> inOrderIter(Node root) { List<Integer> o = new ArrayList<>(); Deque<Node> st = new ArrayDeque<>(); Node c = root;
    while (c != null || !st.isEmpty()) { while (c != null) { st.push(c); c = c.l; } c = st.pop(); o.add(c.v); c = c.r; } return o; }
// Level-order (BFS) uses a queue: [5, 3, 8, 1, 4, 7, 9]
```
**`PriorityQueue`** (JDK) = a binary **min-heap** by default: `offer/poll` O(log n), `peek` O(1), `remove(Object)` O(n); **iteration order is not sorted**; not thread-safe (`PriorityBlockingQueue`).
```java
PriorityQueue<Job> pq = new PriorityQueue<>(Comparator.comparing(Job::deadline).thenComparing(Job::id));
PriorityQueue<Integer> max = new PriorityQueue<>(Comparator.reverseOrder());      // max-heap
```
**Min-heap without `PriorityQueue` and without Node objects: an array.** A complete binary tree stored level by level: for index `i`, parent = `(i-1)/2`, left = `2i+1`, right = `2i+2`. Tested: inserting `5,3,8,1,4,7,9,2` and polling all yields `1 2 3 4 5 7 8 9`.
```java
class MinHeap {
    private int[] a = new int[8]; private int n;
    void add(int x) {                                                            // sift UP, O(log n)
        if (n == a.length) a = Arrays.copyOf(a, n * 2);
        a[n] = x; int i = n++;
        while (i > 0 && a[(i - 1) / 2] > a[i]) { int p = (i - 1) / 2; int t = a[p]; a[p] = a[i]; a[i] = t; i = p; }
    }
    int peek() { if (n == 0) throw new NoSuchElementException(); return a[0]; }
    int poll() {                                                                 // swap last into root and sift DOWN, O(log n)
        if (n == 0) throw new NoSuchElementException();
        int r = a[0]; a[0] = a[--n]; int i = 0;
        while (true) { int l = 2 * i + 1, rr = 2 * i + 2, s = i;
            if (l < n && a[l] < a[s]) s = l; if (rr < n && a[rr] < a[s]) s = rr;
            if (s == i) break; int t = a[s]; a[s] = a[i]; a[i] = t; i = s; }
        return r;
    }
    int size() { return n; }
}
```
Tests: poll on empty throws, duplicates, growth beyond 8 elements, ascending/descending inputs, comparison with `PriorityQueue` on random data.

## 4. Concepts & Internals
- **Traversals:** DFS orders (pre/in/post) differ only in when the root is visited; BFS is level-order. In-order on a BST is sorted. Time O(n); recursion space O(h) (O(n) worst case), so deep trees need an explicit stack.
- **Heap:** a **complete** binary tree (all levels full except possibly the last, filled left to right) satisfying the **heap property** (min-heap: each parent ≤ its children; the minimum is at the root). Completeness lets it live in an **array** with index arithmetic, which is why no `Node` objects are needed ("how to create the tree without Node" / "tree structure of a heap"). It is **not** sorted and not a BST (siblings have no order). **Build-heap** from an unsorted array is O(n) (sift down from `n/2−1` to 0), better than n inserts (O(n log n)); heap sort is O(n log n) in place.
- **Creating a tree with nodes:** `class Node { int v; Node l, r; }` plus insertion (BST: compare and descend; heap: use the array, not nodes). Recursion needs a base case; iterative code needs an explicit stack/queue.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** heaps give O(log n) priority operations but no fast search/arbitrary removal (O(n)); array growth causes occasional copies; `PriorityQueue` iteration is not ordered; `TreeMap` can serve as a priority queue with cheap removal at O(log n) but more memory.

**Q: Find the k largest elements in a large stream?**
Keep a **min-heap of size k**: for each element, if the heap has fewer than k add it, else if it's larger than the root replace the root. O(n log k), O(k) space.
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
for (int x : stream) { pq.offer(x); if (pq.size() > k) pq.poll(); }     // pq now holds the k largest
```

**Q: Iterator over a tree in pre-order or post-order without recursion?**
Pre-order: push root; pop → visit → push right then left. Post-order: do the modified pre-order (root, right, left) into a list and reverse it (or use two stacks).
```java
Deque<Node> st = new ArrayDeque<>(); st.push(root);
while (!st.isEmpty()) { Node c = st.pop(); out.add(c.v); if (c.r != null) st.push(c.r); if (c.l != null) st.push(c.l); }   // pre-order
```

---

**Batch 23 done. `DSA.md` is complete, and with it every file in the repo has been answered.**
