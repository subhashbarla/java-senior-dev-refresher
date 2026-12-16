final keyword usage
   
String a = "Tata";

String b = a;

a = "Birla";

b = ?

Differece between Comparable and Comparator along with compare and compareTo.

How will you test a method that will throw exception and how will you assert its msg using junit 5 (use: assertThrows() method)

Java immutability - write a sample class and ensure fields are not modified from the outside
Design an Immutable class, a variation was also asked like if a List<String> was
added in the class and we use a getter function to obtain this list, this list can be mutated ,
how to make sure that even this list is immutable in this class(suggest a method other than
Collections.immutableList)

What's concurrentModificationException?
Many users are accessing same list (adding, removing and deleting the records). does java provides any out of the box solution for that?

2 ways to create a string? what's the difference ?

Overloading vs Overriding.

Java work as Pass by value or Pass by reference (It was tricky question)
   
Executor Service
    
countdownlatch vs cyclicbarrier
    
Types Of thread pool
     
Use of Default method in java8

Difference between Abstract class vs Interface

Ways to create thread.

Best Approach to create Thread.

Map vs FlatMap

Parallel Stream internal working

when we choose Stream over parallel Stream

Explain completablefuture.

What is Future Object

HashMap internal working

equal and hashcode method contract

If we override only equal method, will it work.

What is a connection pool in the context of database management, 
and what are the advantages of using it?


How does implement a connection pool class as a singleton, and why is it important to provide a get connection method?

What is the purpose of the double-checked locking pattern in a multithreaded environment, and how does it prevent race conditions?

 Why is it important to perform a null check before acquiring a synchronized block in a double-checked locking pattern?

Deep Cloning

Shallow Cloning

What is the use of try with resources

Use of finally







---

# BATCH 15 (part 2) — CoreJava.md: `final` + String immutability + Pass-by-Value, Immutable Class Design, Comparable vs Comparator
Follow-up answers are included inside each question (section 5). Remaining in this file for later batches: overloading/overriding, `ConcurrentModificationException` and concurrent collections, ExecutorService/thread pools/ways to create threads, CountDownLatch vs CyclicBarrier, abstract class vs interface/default methods, `map` vs `flatMap`/parallel streams/CompletableFuture/Future, HashMap internals and `equals`/`hashCode`, connection pool + singleton + double-checked locking, deep vs shallow cloning, try-with-resources and `finally`.

---

# Q1. `final` Keyword Usage; `String a = "Tata"; String b = a; a = "Birla"; b = ?`; Two Ways to Create a String; Is Java Pass-by-Value or Pass-by-Reference?

## 1. Production Outage Scenario
**Order-status pipeline, Monday 09:30.** 2,300 orders are stuck in "PROCESSING" and are never shipped, although the database says they are `SHIPPABLE`.

- **Metrics:** the shipping job's "selected for dispatch" count is 0 for all orders created through the new JSON import API, while orders created by the web UI ship normally. No errors, no exceptions. The staging environment (using literals in test data) worked perfectly.
- **A second bug the same week:** a method `resetConfig(Config c)` was supposed to restore defaults, but the configuration stayed unchanged in the caller.

## 2. Root Cause & Broken Code
- `==` compares **object references**, not content. String **literals** are interned (the same pooled object), so `status == "SHIPPABLE"` works in tests; strings built at runtime (JSON parsing, DB driver, concatenation) are *different objects* with equal content, so the comparison fails.
- The author believed Java passes objects "by reference", so reassigning the parameter inside the method would change the caller's variable.
```java
// BROKEN
if (order.getStatus() == "SHIPPABLE") dispatch(order);            // false for strings coming from Jackson/JDBC

static void resetConfig(Config c) {
    c = new Config();                                              // reassigns the LOCAL copy of the reference: the caller's variable is untouched
}
static void swap(Integer x, Integer y) { Integer t = x; x = y; y = t; }   // never works in Java
```

## 3. Staff-Level Fix
```java
if ("SHIPPABLE".equals(order.getStatus())) dispatch(order);       // content comparison, null-safe (literal on the left)
if (Objects.equals(order.getStatus(), expected)) { ... }          // both may be null
// better: model it as an enum so the compiler removes the problem
enum OrderStatus { NEW, PROCESSING, SHIPPABLE, SHIPPED }          // enums can be compared with == safely (one instance per constant)

static void resetConfig(Config c) { c.setTimeout(30); c.setRetries(3); }      // mutate the object the reference points to (or return a new one)
static Config resetConfig() { return new Config(); }                           // clearer: no hidden mutation
```
**Usage of `final` (the full answer):**
```java
final int MAX = 10;                                    // final VARIABLE: assigned once (a constant if also static)
final List<String> list = new ArrayList<>();           // the REFERENCE is fixed; the object is still mutable
list.add("x");                                         // allowed. list = new ArrayList<>() would not compile.
class A { final void m() {} }                          // final METHOD: cannot be overridden
final class Money {}                                   // final CLASS: cannot be extended (String, Integer, records are final)
void f(final int p) {}                                 // final PARAMETER: cannot be reassigned inside
// blank final: assigned exactly once in the constructor or initializer
class P { private final String id; P(String id) { this.id = id; } }
// effectively final: a local never reassigned; required for capture by lambdas/inner classes
int base = 5; Runnable r = () -> System.out.println(base);   // OK; base++ later would make this a compile error
```

## 4. Concepts & Internals
**`String a = "Tata"; String b = a; a = "Birla"; b = ?`** → **`b` is still `"Tata"`.**
- `String` is **immutable**. `String b = a` copies the **reference** (both point at the same "Tata" object). `a = "Birla"` makes `a` point to a *different* object (the literal "Birla"); it does not change the "Tata" object, so `b` still refers to "Tata".
```
before:  a ─┐
            ├─► "Tata"            after a = "Birla":  a ──► "Birla"
         b ─┘                                          b ──► "Tata"
```
**Two ways to create a String and the difference:**
```java
String s1 = "Tata";               // literal: goes to the String pool (interned); reused if it already exists
String s2 = "Tata";               // same pooled object
String s3 = new String("Tata");   // always a NEW object on the heap (the literal "Tata" is also in the pool)
s1 == s2;          // true  (same pooled reference)
s1 == s3;          // false (different objects)
s1.equals(s3);     // true  (same content)
s1 == s3.intern(); // true  (intern() returns the pooled instance)
```
The literal form is preferred (no extra object). `new String(...)` is rarely needed (for example to detach a small substring from a huge string in old JDKs). The **string pool** lives on the heap (since Java 7), and compile-time constants (`"Ta" + "ta"`) are folded and interned, whereas runtime concatenation creates a new object.
**Why `String` is immutable:** safety as map keys and in security-sensitive APIs (class names, file paths, URLs can't change after validation), a **cached hash code**, thread safety without locking, and the pool (sharing is only safe if immutable).

**Pass by value or pass by reference? (the tricky one):** **Java is always pass-by-value.** For primitives the *value* is copied. For objects the **value of the reference is copied** ("pass-by-value of the reference"): the callee gets its own copy of the pointer to the *same* object. Consequences: (1) the callee **can mutate** the object (`list.add`, `c.setTimeout`) and the caller sees it, (2) the callee **cannot re-point** the caller's variable (`c = new Config()` only changes the local copy). Proof: you cannot write a `swap(a, b)` method in Java.
```java
static void change(StringBuilder sb, String s) { sb.append("!"); s = s + "!"; sb = new StringBuilder("new"); }
StringBuilder sb = new StringBuilder("hi"); String str = "hi";
change(sb, str);
System.out.println(sb + " " + str);    // "hi! hi" : the appended "!" is visible (mutation), the reassignments are not
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** immutability creates garbage for repeated changes (string concatenation in loops: use `StringBuilder`), and `final` everywhere adds ceremony (but documents intent and prevents bugs). The literal pool saves memory but `intern()` on unbounded user input can bloat the pool (use it sparingly).

**Q: Does `final` make an object immutable? Show the difference between `final` and immutability.**
No. `final` fixes the **reference** (or primitive value), not the state of the object it points to. A `final List` can still be modified. Immutability is a property of the **class design** (see Q2): no setters, all fields final, defensive copies, no leaking of mutable internals.
```java
final Person p = new Person("A");     // p cannot point elsewhere...
p.setName("B");                        // ...but the object can change, unless Person is designed to be immutable
final int[] arr = {1, 2};  arr[0] = 99;   // allowed
```

**Q: `final` vs `finally` vs `finalize`.**
`final` = modifier (variable, method, class). `finally` = a block after `try/catch` that **always runs** (except on JVM exit, thread death, or infinite loop), used to release resources, so prefer try-with-resources. `finalize()` = a deprecated (Java 9+) and slated-for-removal `Object` method called by the GC before reclamation: **never rely on it** (not guaranteed to run, slow, resurrects objects, GC overhead). Use `try-with-resources`/`AutoCloseable` or `java.lang.ref.Cleaner` as a safety net.
```java
try (var in = Files.newInputStream(path)) { use(in); }      // closed automatically, even on exception; suppressed exceptions are preserved
```

---

# Q2. Java Immutability: Design an Immutable Class (and the `List<String>` Variation)

## 1. Production Outage Scenario
**Access-control service, Wednesday 11:00.** After a "small customization" in the response layer, **users from restricted countries** can suddenly use the service.

- **Metrics:** the geo-block rejection rate drops from 4% to 0% after the first request of the day; the audit shows `allowedCountries` for **all** tenants contains `"XX"` entries that were never configured.
- **Cause:** a `TenantPolicy` object is **cached and shared** across all requests. One handler called `policy.getAllowedCountries().add(userCountry)` "to customize the response", mutating the shared singleton through the getter.
- **Impact:** a compliance violation (sanctions/geo restrictions) and an emergency hotfix.

## 2. Root Cause & Broken Code
The class exposed its **internal mutable `List`**, so any caller could change a shared object's state, with no thread-safety or auditability.
```java
// BROKEN
public class TenantPolicy {
    private final String tenantId;
    private final List<String> allowedCountries;                       // final reference, mutable contents
    private final Date validUntil;                                      // Date is mutable too
    public TenantPolicy(String tenantId, List<String> countries, Date validUntil) {
        this.tenantId = tenantId; this.allowedCountries = countries; this.validUntil = validUntil;     // stores the CALLER'S list and date
    }
    public List<String> getAllowedCountries() { return allowedCountries; }       // leaks the internal list
    public Date getValidUntil() { return validUntil; }                            // leaks the internal date
}
```

## 3. Staff-Level Fix
**Rules for an immutable class:** (1) declare the class `final` (or make the constructor private); (2) all fields `private final`; (3) no setters or mutating methods; (4) **defensive copy on the way in** (constructor), (5) **defensive copy or unmodifiable view on the way out** (getters); (6) don't let `this` escape during construction; (7) for mutable components use immutable types where possible (`List.copyOf`, `Instant`).
```java
public final class TenantPolicy {
    private final String tenantId;
    private final List<String> allowedCountries;
    private final Instant validUntil;

    public TenantPolicy(String tenantId, Collection<String> allowedCountries, Instant validUntil) {
        this.tenantId = Objects.requireNonNull(tenantId);
        this.allowedCountries = List.copyOf(allowedCountries);         // defensive IMMUTABLE copy (Java 10+): rejects nulls, later changes to the source do not matter
        this.validUntil = Objects.requireNonNull(validUntil);          // Instant is immutable: no copy needed
    }
    public String tenantId() { return tenantId; }
    public List<String> allowedCountries() { return allowedCountries; }   // safe to return: it is already immutable
    public boolean allows(String country) { return allowedCountries.contains(country); }

    // "mutation" returns a NEW instance (wither)
    public TenantPolicy withCountry(String country) {
        var next = new ArrayList<>(allowedCountries); next.add(country);
        return new TenantPolicy(tenantId, next, validUntil);
    }
    @Override public boolean equals(Object o) { return o instanceof TenantPolicy p && tenantId.equals(p.tenantId) && allowedCountries.equals(p.allowedCountries) && validUntil.equals(p.validUntil); }
    @Override public int hashCode() { return Objects.hash(tenantId, allowedCountries, validUntil); }
}
```
**The variation: "the list can be mutated through the getter. How do you make it immutable, other than `Collections.unmodifiableList`?"** Options:
```java
// 1) Immutable copy at construction (the best): List.copyOf(source)  (Java 10+);  List.of(...) for literals
// 2) Stream.toList() returns an unmodifiable list (Java 16+)
this.allowedCountries = source.stream().filter(Objects::nonNull).toList();
// 3) Return a COPY from the getter (safe for any mutable type; O(n) per call)
public List<String> getAllowedCountries() { return new ArrayList<>(allowedCountries); }
// 4) Guava / Eclipse Collections immutable types
this.allowedCountries = ImmutableList.copyOf(source);
// 5) Don't expose the collection at all: expose behavior
public boolean allows(String c) { ... }   public Stream<String> countries() { return allowedCountries.stream(); }   public int countryCount() { ... }
// 6) Java records (shallowly immutable: still copy collection components in the compact constructor)
public record TenantPolicy(String tenantId, List<String> allowedCountries, Instant validUntil) {
    public TenantPolicy { allowedCountries = List.copyOf(allowedCountries); }
}
```
**Testing with JUnit 5 `assertThrows` and the exception message (the question that was asked):**
```java
class TenantPolicyTest {
    @Test void exposedListCannotBeModified() {
        var policy = new TenantPolicy("t1", List.of("IN", "US"), Instant.parse("2027-01-01T00:00:00Z"));
        assertThrows(UnsupportedOperationException.class, () -> policy.allowedCountries().add("XX"));        // a List.copyOf list rejects mutation
        assertEquals(List.of("IN", "US"), policy.allowedCountries());
    }
    @Test void laterChangesToTheSourceListDoNotLeakIn() {
        var source = new ArrayList<>(List.of("IN"));
        var policy = new TenantPolicy("t1", source, Instant.EPOCH);
        source.add("XX");
        assertFalse(policy.allows("XX"));
    }
    @Test void nullTenantIsRejectedWithMessage() {
        var ex = assertThrows(NullPointerException.class, () -> new TenantPolicy(null, List.of(), Instant.EPOCH));
        assertNotNull(ex);                                                                                   // requireNonNull(x, "tenantId") would give a custom message
    }
    @Test void messageAssertion() {                                                                           // generic pattern for "method throws, check its message"
        var ex = assertThrows(IllegalArgumentException.class, () -> service.charge(-5));
        assertEquals("amount must be positive", ex.getMessage());
        assertTrue(ex.getMessage().contains("positive"));
    }
}
```
`assertThrows(Class, Executable)` returns the thrown exception so you can assert on `getMessage()` and `getCause()`. It passes only if that type **or a subtype** is thrown; use `assertThrowsExactly` for the exact class.

## 4. Concepts & Internals
- **Why immutability matters:** **thread safety for free** (no synchronization needed to share), safe as map keys/set elements (the hash cannot change), safe caching and sharing, simpler reasoning and testing, failure atomicity (an object is valid or does not exist).
- **`Collections.unmodifiableList(list)` is a *view*, not a copy:** if someone keeps the original list and changes it, the "unmodifiable" view changes too. `List.copyOf` makes a real (immutable) snapshot. This is the key reason to prefer `copyOf`.
```java
List<String> src = new ArrayList<>(List.of("a"));
List<String> view = Collections.unmodifiableList(src);   src.add("b");   // view now shows [a, b]
List<String> copy = List.copyOf(src);                    src.add("c");   // copy stays [a, b]
```
- **Shallow vs deep immutability:** `final` fields holding references to *mutable* objects (a `Date`, a custom mutable class, a nested `List<Address>`) give only **shallow** immutability; elements must be immutable or copied (deeply) too. A `List.copyOf(listOfMutableAddresses)` protects the list structure, not the `Address` objects.
- **Immutable examples in the JDK:** `String`, wrapper classes, `BigInteger/BigDecimal`, `java.time.*`, `List.of/Set.of/Map.of`, `Optional`, records (shallow), `Enum`s.
- **Builder for many fields:** a mutable builder produces an immutable object (see Builder pattern); `with…` methods create modified copies cheaply (structure sharing is possible with persistent collections).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** every change creates a new object (allocation and GC; fine for small objects, costly for large ones changed frequently), copying in constructors/getters has O(n) cost, and APIs need `with…`/builders instead of setters (frameworks such as JPA and some serializers expect mutable beans/no-arg constructors; use records/DTOs at the boundaries and mapping layers).

**Q: What is deep cloning vs shallow cloning, and how does it relate to immutability?**
- **Shallow copy:** copies the object's fields; reference fields still point to the **same** nested objects (`Object.clone()` default, `new ArrayList<>(list)` of mutable elements). Mutating a shared nested object is visible through both copies.
- **Deep copy:** recursively copies the nested mutable objects so the copy shares nothing with the original.
- If a class is **deeply immutable**, you rarely need deep copies (sharing is safe). When you do need one: (1) a **copy constructor / copy factory** (clear and the recommended way), (2) serialization round-trip (slow, needs `Serializable`), (3) JSON/MapStruct mapping, (4) `Cloneable` + `clone()` (error-prone: avoid; `Cloneable` has a broken design).
```java
public final class Order {
    private final List<Item> items; private final Address address;
    public Order(Order other) {                                           // deep copy via copy constructor
        this.items = other.items.stream().map(Item::new).toList();       // Item has its own copy constructor
        this.address = new Address(other.address);
    }
}
// the shallow-copy trap
List<Item> shallow = new ArrayList<>(order.items());   shallow.get(0).setQty(99);   // changes the ORIGINAL order's item too
```

**Q: A `Singleton` returns a mutable object and callers modify it. How do you solve it?** (also asked in `DesignPatterns.md`)
Do not hand out the internal mutable state: return an **immutable object** (a record/immutable class), an **unmodifiable snapshot** (`List.copyOf`), or a **defensive copy**. If callers must be able to update, route changes through **methods on the singleton** that validate and replace the state atomically (replace an immutable snapshot held in a `volatile`/`AtomicReference` field), so readers always see a consistent value.
```java
public final class ConfigHolder {
    private final AtomicReference<Config> current = new AtomicReference<>(Config.defaults());   // Config is immutable
    public Config get() { return current.get(); }                                                // safe to share
    public void update(UnaryOperator<Config> change) { current.updateAndGet(change); }            // atomic replacement
}
```

---

# Q3. `Comparable` vs `Comparator` (with `compareTo` and `compare`), and Keeping Map Keys Sorted

## 1. Production Outage Scenario
**Job scheduler, Thursday 17:00.** About **12% of submitted jobs are never executed**, with no error and no log. The queue size metric matches the number of jobs *executed*, but the submit counter is higher.

- **Metrics:** `jobs_submitted_total` is 50,000, `jobs_executed_total` is 44,100, DLQ 0, and nothing is failing. It happens only when several jobs share the same priority.
- **A second incident:** after a data growth, `Collections.sort` starts throwing `IllegalArgumentException: Comparison method violates its general contract!` on some days only.

## 2. Root Cause & Broken Code
- A `TreeSet<Job>` ordered by a comparator that compared **only the priority**. A `TreeSet`/`TreeMap` decides *equality* with the comparator (`compare(a, b) == 0` means "same element"), so a job with the same priority as an existing one is treated as a **duplicate and silently dropped**.
- The comparator used subtraction (`a.priority - b.priority`), which **overflows** for large/negative values, so it is inconsistent and violates transitivity: TimSort detects this and throws on some data sets.
```java
// BROKEN
Set<Job> queue = new TreeSet<>((a, b) -> a.getPriority() - b.getPriority());   // equal priority → "equal element" → add() returns false, job lost
queue.add(new Job("A", 5));
queue.add(new Job("B", 5));       // silently ignored!

list.sort((a, b) -> a.getScore() - b.getScore());                               // overflow when scores are far apart (e.g. Integer.MIN_VALUE)
```

## 3. Staff-Level Fix
```java
// tie-breakers make the ordering TOTAL and consistent with identity; Integer.compare never overflows
Comparator<Job> order = Comparator.comparingInt(Job::priority).reversed()          // higher priority first
                                  .thenComparing(Job::createdAt)                    // FIFO within a priority
                                  .thenComparing(Job::id);                          // final unique tie-breaker
Set<Job> queue = new ConcurrentSkipListSet<>(order);                                // sorted + thread-safe; or TreeSet single-threaded
// better for a work queue: a PriorityBlockingQueue (duplicates allowed) with the same comparator
BlockingQueue<Job> q = new PriorityBlockingQueue<>(1024, order);

list.sort(Comparator.comparingInt(Employee::score));                                // no manual subtraction
list.sort(Comparator.comparing(Employee::name, Comparator.nullsLast(String.CASE_INSENSITIVE_ORDER)));   // null-safe
```
**`Comparable` (natural order, inside the class) and `Comparator` (external order):**
```java
public final class Employee implements Comparable<Employee> {
    private final int id; private final String name; private final BigDecimal salary;
    @Override public int compareTo(Employee o) { return Integer.compare(this.id, o.id); }   // THE natural ordering; consistent with equals (same id ⇔ equal)
    @Override public boolean equals(Object x) { return x instanceof Employee e && id == e.id; }
    @Override public int hashCode() { return Integer.hashCode(id); }
}
List<Employee> byId = new ArrayList<>(emps);  Collections.sort(byId);                    // uses compareTo
emps.sort(Comparator.comparing(Employee::salary).reversed().thenComparing(Employee::name));   // alternative orderings, no change to the class
```

## 4. Concepts & Internals
| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Package | `java.lang` | `java.util` |
| Method | `int compareTo(T other)` | `int compare(T a, T b)` |
| Where defined | **In the class itself** (one natural order) | **Outside**, any number of orderings |
| Changes the class? | Yes | No (works on classes you do not own: `String`, library types) |
| Used by | `Collections.sort(list)`, `TreeMap/TreeSet` default, `Arrays.sort`, `Stream.sorted()` | `list.sort(cmp)`, `new TreeMap<>(cmp)`, `PriorityQueue(cmp)`, `sorted(cmp)`, `Collections.max(c, cmp)` |
| Java 8+ helpers | — | `Comparator.comparing(...)`, `thenComparing`, `reversed()`, `nullsFirst/nullsLast`, `comparingInt` |
**Return value contract:** negative (this < other), zero (equal), positive (this > other). The contract: `sgn(a.compareTo(b)) == -sgn(b.compareTo(a))` (antisymmetry), transitivity (`a>b` and `b>c` ⇒ `a>c`), consistency (`a.compareTo(b)==0` ⇒ same sign against any third element), and **strongly recommended: consistent with `equals`** (`compareTo == 0` ⇔ `equals`). Sorted collections use the *comparator* for equality, so inconsistency causes lost elements (the incident above) and confusing `contains/remove` behavior.
**Sorting algorithm:** `Arrays.sort(Object[])`/`List.sort` use **TimSort** (a stable merge-sort hybrid, O(n log n), O(n) on nearly sorted data). It detects contract violations in some inputs and throws, which is why the failure was intermittent.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** `Comparable` allows only one natural order and couples the class to it; comparator chains with lambdas allocate and can be slower than hand-written `compare` in hot paths; sorted structures (`TreeMap`: O(log n) per operation) cost more than hash structures (O(1)).

**Q: How can you keep the keys of a `Map` in sorted order? Compare the options.**
| Option | Order | Complexity | Thread-safe | Use when |
|---|---|---|---|---|
| `TreeMap` | Sorted by key (natural or `Comparator`) | O(log n) get/put | No | Sorted iteration, range queries (`subMap`, `headMap`, `floorKey`) |
| `ConcurrentSkipListMap` | Sorted by key | O(log n) | **Yes** (lock-free) | Concurrent sorted map |
| `LinkedHashMap` | **Insertion** (or access) order, *not* sorted | O(1) | No | Preserve insertion order, LRU caches (`accessOrder`, `removeEldestEntry`) |
| `HashMap` | None | O(1) | No | Fastest lookups when order is irrelevant |
```java
Map<String, Integer> sorted = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
Map<String, Integer> desc   = new TreeMap<>(Comparator.reverseOrder());
// sort an existing HashMap by KEY, or by VALUE (a TreeMap cannot be sorted by value)
Map<String, Integer> byValueDesc = counts.entrySet().stream()
    .sorted(Map.Entry.<String, Integer>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey()))
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (a, b) -> a, LinkedHashMap::new));   // LinkedHashMap preserves the sorted order
```
Range example: `NavigableMap<Instant, Event> events = new TreeMap<>(); events.subMap(from, true, to, false)` returns the events in `[from, to)` in O(log n + k).

**Q: Why does `Collections.sort` sometimes throw "Comparison method violates its general contract!", and how do you test a comparator?**
It means the comparator is **not a consistent total order** (not antisymmetric/transitive), typically due to subtraction overflow, comparing floating-point with `<`/`>` and `NaN`, comparing only some fields inconsistently across branches (for example "null handling" that treats null as both smaller and larger), or comparing mutable fields that change during the sort. Fixes: `Integer.compare/Long.compare/Double.compare`, `Comparator.comparing…` helpers (which are correct by construction), and explicit null policies. **Test** it with property-style checks over random data:
```java
@RepeatedTest(50) void comparatorContract() {
    var r = new Random(); List<Job> js = IntStream.range(0, 200).mapToObj(i -> new Job("j" + i, r.nextInt(5) - 2, Instant.ofEpochSecond(r.nextInt(10)))).toList();
    for (Job a : js) for (Job b : js) assertEquals(Integer.signum(order.compare(a, b)), -Integer.signum(order.compare(b, a)));     // antisymmetry
    for (Job a : js) for (Job b : js) for (Job c : js)
        if (order.compare(a, b) > 0 && order.compare(b, c) > 0) assertTrue(order.compare(a, c) > 0);                                    // transitivity
    assertDoesNotThrow(() -> new ArrayList<>(js).sort(order));                                                                          // TimSort accepts it
}
```

---

**Batch 15 done: `Design.md` is complete** (music player, library management), and `CoreJava.md` has the first three questions answered (String/`final`/pass-by-value, immutable class design with `assertThrows`, `Comparable` vs `Comparator` + sorted maps).
Say "continue" for Batch 16: the rest of `CoreJava.md`: overloading vs overriding, `ConcurrentModificationException` and concurrent collections for shared lists, HashMap internals and the `equals`/`hashCode` contract, abstract class vs interface (default methods), and `try-with-resources`/`finally`. Then the concurrency items (ExecutorService, thread pools, `CountDownLatch` vs `CyclicBarrier`, `CompletableFuture`), connection pool + singleton + double-checked locking, and the streams/Java 8+ files.


---

# BATCH 16 — CoreJava.md: Overloading vs Overriding, ConcurrentModificationException + Concurrent Collections, HashMap Internals + equals/hashCode, Abstract Class vs Interface (Default Methods), try-with-resources vs finally
Follow-up answers are included inside each question (section 5). Remaining in this file for later batches: Executor service, thread pools and ways to create threads, `CountDownLatch` vs `CyclicBarrier`, `map` vs `flatMap`, parallel streams, `CompletableFuture` and `Future`, connection pool + singleton + double-checked locking.

---

# Q1. Overloading vs Overriding

## 1. Production Outage Scenario
**Order fulfilment, Tuesday 06:00.** Customers receive **two** shipments for the same order, and the warehouse is flooded with duplicates.

- **Metrics:** `orders_dispatched_total` is 31% higher than `orders_created_total`; the dedupe `HashSet<Order>` that is supposed to prevent re-dispatch of retried messages never matches; no exceptions; the issue began after a refactoring that added "type-safe equals".
- **Impact:** duplicate shipments and refunds worth lakhs, and a support backlog.

## 2. Root Cause & Broken Code
The developer wrote `equals(Order o)`, which **overloads** (adds a new method with a different parameter type) instead of **overriding** `Object.equals(Object)`. `HashSet` calls `equals(Object)`, which was still the identity comparison, so no two `Order` instances were ever equal.
```java
// BROKEN
public class Order {
    private final String id;
    public boolean equals(Order other) { return other != null && id.equals(other.id); }   // OVERLOAD, not an override: no @Override, so no compile error
    @Override public int hashCode() { return id.hashCode(); }
}
Set<Order> seen = new HashSet<>();
seen.add(new Order("A1"));
seen.contains(new Order("A1"));          // false: HashSet uses equals(Object) → Object's identity version
new Order("A1").equals(new Order("A1")); // true: the overload, selected at COMPILE time because the argument is statically an Order
Object o = new Order("A1");
new Order("A1").equals(o);               // false: the static type is Object → equals(Object) is chosen
```

## 3. Staff-Level Fix
```java
public final class Order {
    private final String id;
    @Override                                                    // the annotation turns a silent overload into a compile error
    public boolean equals(Object o) { return this == o || (o instanceof Order other && id.equals(other.id)); }
    @Override public int hashCode() { return id.hashCode(); }
}
// or simply: public record Order(String id) {}   (records generate correct equals/hashCode)
```
Enforce it in the build: Error Prone's `MissingOverride`, `-Xlint:all -Werror`, SpotBugs `EQ_OVERLOADED_EQUALS`, and a unit test of the dedupe behavior.
```java
@Test void dedupeWorks() { var s = new HashSet<Order>(); s.add(new Order("A1")); assertTrue(s.contains(new Order("A1"))); }
```

## 4. Concepts & Internals
| | **Overloading** | **Overriding** |
|---|---|---|
| Meaning | Same name, **different parameter list** (type/number/order) in the same class (or subclass) | A subclass **redefines** an inherited instance method with the **same signature** |
| Binding | **Compile time** (static): chosen from the *declared (static) types* of the arguments | **Runtime** (dynamic dispatch): chosen from the *actual object's class* |
| Polymorphism | Compile-time (ad hoc) | Runtime (subtype) |
| Return type | Can differ freely | Same or a **covariant** (subtype) return |
| Access | Any | Cannot be **more restrictive** |
| Checked exceptions | Any | Cannot throw **broader** new checked exceptions |
| `static`/`private`/`final` | Can be overloaded | `static` methods are *hidden*, `private` not inherited, `final` cannot be overridden |
```java
class Animal { String sound() { return "..."; }  String describe(Animal a) { return "animal"; } }
class Dog extends Animal {
    @Override String sound() { return "woof"; }                       // override: resolved at runtime
    String describe(Dog d) { return "dog"; }                           // OVERLOAD (different param type), not an override
}
Animal a = new Dog();
a.sound();                 // "woof": runtime type decides
a.describe(new Dog());     // "animal": compile time picks describe(Animal) from the static type Animal; the overload in Dog is invisible here
```
**Overload resolution order (JLS):** phase 1: exact/widening primitive and subtyping without boxing; phase 2: with boxing/unboxing; phase 3: varargs. Example: `m(long)` vs `m(Integer)` for `m(5)`: the `int` widens to `long` in phase 1 and wins over boxing. `m(Object)` vs `m(String)` with `null`: the **most specific** (`String`) is chosen; `m(String)` vs `m(Integer)` with `null` is an ambiguity compile error.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** heavy overloading (many look-alike signatures, boxing/varargs mixes) makes APIs confusing; prefer distinct names (`writeInt`, `writeLong`) or the builder pattern. Overriding creates coupling to the superclass's behavior (the fragile base class problem), so design for inheritance or prohibit it (`final`).

**Q: What happens with `static` methods and fields in an inheritance hierarchy (hiding), and what are the override restrictions on exceptions and return types?**
Static methods and fields are **hidden**, not overridden: the call is resolved by the **reference's static type**, with no dynamic dispatch.
```java
class A { static String who() { return "A"; }  String name = "A"; }
class B extends A { static String who() { return "B"; }  String name = "B"; }
A x = new B();
x.who();     // "A": static, resolved at compile time from the type A
x.name;      // "A": fields are never polymorphic
((B) x).who(); // "B"
```
Override rules: the return type may be a **subtype** (covariant: `Animal create()` → `Dog create()`), the overriding method can throw **fewer or narrower checked exceptions** (or any unchecked), and cannot reduce visibility. These rules exist so that code written against the superclass type remains valid for every subclass (Liskov substitution).
```java
class Repo { Number load() throws IOException { ... } }
class FileRepo extends Repo { @Override Integer load() throws FileNotFoundException { ... } }   // covariant return + narrower checked exception
```

**Q: Overload resolution puzzle: what does this print, and why does it matter?**
```java
static void m(Object o)  { System.out.println("Object"); }
static void m(String s)  { System.out.println("String"); }
static void m(Integer i) { System.out.println("Integer"); }
m("x");                 // String
Object o = "x";  m(o);  // Object: the STATIC type is Object, even though the runtime type is String
m((Object) null);       // Object
// m(null);             // compile error: ambiguous (String vs Integer)
```
It matters because "polymorphism" does **not** apply to overloads: if you want runtime-type-based behavior, use overriding (or the **Visitor** pattern/pattern matching for `switch`) instead of overloads with differently-typed arguments. Java 21 pattern-matching `switch` gives a clean runtime-type dispatch:
```java
String describe(Object o) { return switch (o) { case String s -> "string " + s; case Integer i when i > 0 -> "positive int"; case Integer i -> "int"; default -> "other"; }; }
```

---

# Q2. `ConcurrentModificationException`, and Out-of-the-Box Solutions for Many Users Reading/Modifying the Same List

## 1. Production Outage Scenario
**Session service, Wednesday 02:00 → Friday.** The heap of every pod grows slowly (about 40 MB/hour) until `OutOfMemoryError` kills them every ~2 days.

- **Metrics:** active-session count in the registry keeps rising (although logged-in users do not), GC cannot reclaim, and the logs contain exactly **one** stack trace per pod, early after startup: `java.util.ConcurrentModificationException at ArrayList$Itr.checkForComodification` in `SessionReaper.run`, and then nothing.
- **Why nothing after that:** the reaper was scheduled with `scheduleAtFixedRate`. When a scheduled task **throws**, the executor **suppresses all subsequent executions** silently. So the reaper died on the first CME and sessions were never cleaned up again.
- **Impact:** a slow memory leak turning into rolling restarts, with active users logged out at each restart.

## 2. Root Cause & Broken Code
A shared, non-thread-safe `ArrayList` was iterated by the reaper while request threads added and removed sessions. The iterator is **fail-fast**: it detects a structural modification (`modCount` changed) and throws.
```java
// BROKEN
private final List<Session> sessions = new ArrayList<>();                  // shared by request threads and the reaper

void login(Session s)  { sessions.add(s); }                                 // request threads
void logout(Session s) { sessions.remove(s); }

scheduler.scheduleAtFixedRate(() -> {
    for (Session s : sessions) {                                            // iterator: expectedModCount = modCount
        if (s.isExpired()) sessions.remove(s);                              // structural change during iteration (even single-threaded!) → CME
    }
}, 1, 1, TimeUnit.MINUTES);                                                 // first exception cancels all future runs
```

## 3. Staff-Level Fix
```java
// 1) Pick a concurrent structure that matches the access pattern. Sessions: lookups by id + removals → a map
private final ConcurrentMap<String, Session> sessions = new ConcurrentHashMap<>();
void login(Session s)  { sessions.put(s.id(), s); }
void logout(String id) { sessions.remove(id); }

// 2) Remove safely during traversal: removeIf is atomic per element for concurrent maps, and valid for single-threaded lists
sessions.values().removeIf(Session::isExpired);                              // weakly consistent iteration, never throws CME

// 3) Never let a periodic task die silently
scheduler.scheduleWithFixedDelay(() -> {
    try { sessions.values().removeIf(Session::isExpired); metrics.counter("reaper.runs").increment(); }
    catch (Throwable t) { log.error("reaper failed", t); metrics.counter("reaper.errors").increment(); }
}, 1, 1, TimeUnit.MINUTES);
```
**The "out of the box" answer to "many users add/remove/read the same list. Does Java provide a solution?" Yes: `java.util.concurrent` and the synchronized wrappers.**
| Need | Use | Behavior |
|---|---|---|
| Read-mostly list, rare writes | `CopyOnWriteArrayList` (and `CopyOnWriteArraySet`) | Every write copies the array; iterators work on a **snapshot** and never throw CME |
| Queue (producer/consumer) | `ConcurrentLinkedQueue/Deque` (lock-free), `LinkedBlockingQueue`, `ArrayBlockingQueue`, `PriorityBlockingQueue` | Non-blocking or blocking, bounded or unbounded |
| Key lookup + updates | `ConcurrentHashMap` | Lock-free reads, fine-grained writes, atomic `compute/merge/putIfAbsent` |
| Sorted concurrent map/set | `ConcurrentSkipListMap/Set` | Sorted, O(log n), lock-free |
| Quick wrapper around any collection | `Collections.synchronizedList(list)` | Each method synchronized on the wrapper; **you must hold its lock while iterating** |
```java
List<Session> list = Collections.synchronizedList(new ArrayList<>());
synchronized (list) { for (Session s : list) use(s); }                      // iteration is NOT atomic without this
List<Event> listeners = new CopyOnWriteArrayList<>();                         // classic use: listener/observer lists
listeners.forEach(l -> l.onEvent(e));                                         // safe even if a listener (de)registers during notification
```
**Fixing single-threaded CME as well** (the exception is not only about threads):
```java
for (Iterator<Session> it = list.iterator(); it.hasNext(); ) { if (it.next().isExpired()) it.remove(); }   // Iterator.remove() updates expectedModCount
list.removeIf(Session::isExpired);                                                                          // simplest and fastest (Java 8+)
```

## 4. Concepts & Internals
- **Fail-fast iterators** (`ArrayList`, `HashMap`, `LinkedList`...): the collection keeps a `modCount` incremented on every structural change (add/remove/resize, not `set`). The iterator copies it into `expectedModCount` at creation and checks it in `next()`; a mismatch throws `ConcurrentModificationException`. It is a **best-effort bug detector, not a thread-safety mechanism**: it is not guaranteed to fire under concurrency (a data race can corrupt the list without an exception), so never rely on catching it.
- **Weakly consistent iterators** (`ConcurrentHashMap`, `ConcurrentLinkedQueue`, ...): never throw CME, traverse elements as they existed at (or after) iterator creation, and may or may not reflect later changes.
- **Snapshot iterators** (`CopyOnWriteArrayList`): iterate over an immutable array captured at creation; they do **not** support `Iterator.remove()` (throws `UnsupportedOperationException`).
- A subtle demonstration: removing the **second-to-last** element inside a for-each does *not* throw, because `hasNext()` returns false (cursor == size) before `next()` performs the check, and the last element is silently skipped, another reason not to rely on the exception.
```java
List<String> l = new ArrayList<>(List.of("a", "b", "c"));
for (String s : l) if (s.equals("b")) l.remove(s);      // no CME! and "c" is never visited
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** `CopyOnWriteArrayList` copies the whole array per write (O(n), garbage), so it is wrong for write-heavy or large lists, and readers may see stale data. `synchronizedList` serializes all access (a contention point) and needs manual locking for iteration and compound actions. `ConcurrentLinkedQueue.size()` is O(n). Weakly consistent iteration means "exact" snapshots require extra care.

**Q: When is `CopyOnWriteArrayList` the right choice, and when is it a trap?**
Right: **listener/observer lists, configuration lists, routing tables, small collections that are read on every request and changed rarely** (writes < ~1% of operations): reads are lock-free and iteration is consistent. Trap: a list that receives frequent `add`/`remove` (a queue of jobs, a log buffer, a session list under churn): each write is O(n) and allocates a new array, causing GC pressure and quadratic behavior. Alternatives: `ConcurrentLinkedQueue` for queues, `ConcurrentHashMap.newKeySet()` for sets with high churn, or an immutable snapshot swapped through an `AtomicReference` with batch updates.
```java
Set<String> online = ConcurrentHashMap.newKeySet();                     // concurrent Set with O(1) add/remove
AtomicReference<List<Rule>> rules = new AtomicReference<>(List.of());   // snapshot swap: build the new list off to the side
rules.set(List.copyOf(loadRulesFromDb()));                                // readers always see a complete list
```

**Q: How do you make a "check then modify" sequence on a shared collection atomic (the classic compound-action bug)?**
Thread-safe collections make **individual** operations atomic, not sequences. `if (!list.contains(x)) list.add(x)` has a race between the check and the add. Use the atomic operation the structure offers (`putIfAbsent`, `computeIfAbsent`, `Set.add` returning a boolean, `merge`), or hold a lock around the whole sequence.
```java
// broken even with a thread-safe list
if (!safeList.contains(id)) safeList.add(id);                  // two threads can both add
// correct
boolean first = concurrentSet.add(id);                          // atomic: returns true for exactly one caller
map.merge(key, 1, Integer::sum);                                // atomic counter increment
synchronized (lock) { if (!list.contains(id)) list.add(id); }   // or a ReentrantLock for the whole compound action
```

---

# Q3. HashMap Internal Working; the `equals`/`hashCode` Contract; "If We Override Only `equals`, Will It Work?"

## 1. Production Outage Scenario
**Pricing cache, Monday 10:00 after a deployment.** Cache hit ratio drops from 96% to 0%, DB load triples, and heap usage grows until pods are OOM-killed after 3 hours.

- **Metrics:** `cache.size` increases at the request rate (every request adds a new entry), `cache.hit` is 0, GC time 40%. The cache key is a new class `PriceKey(sku, region)` written as a quick DTO.
- **Impact:** a self-inflicted DB overload plus a memory leak: a "cache" that cannot find anything and never evicts.

## 2. Root Cause & Broken Code
`PriceKey` overrides `equals` but **not `hashCode`**, so equal keys have different (identity-based) hash codes and land in **different buckets**: `HashMap.get()` never reaches the `equals` check for the earlier entry.
```java
// BROKEN
public class PriceKey {
    final String sku; final String region;
    PriceKey(String sku, String region) { this.sku = sku; this.region = region; }
    @Override public boolean equals(Object o) { return o instanceof PriceKey k && sku.equals(k.sku) && region.equals(k.region); }
    // hashCode() NOT overridden → Object.hashCode() (identity-based)
}
Map<PriceKey, Price> cache = new HashMap<>();
cache.put(new PriceKey("S1", "IN"), p);
cache.get(new PriceKey("S1", "IN"));          // null: different hash → different bucket (usually) → equals never even called
```
A second classic: using a **mutable key** whose fields change after insertion changes its hash, so the entry becomes unreachable (and unremovable): a leak.

## 3. Staff-Level Fix
```java
public record PriceKey(String sku, String region) {}                    // immutable key; equals/hashCode generated and consistent

// hand-written version
public final class PriceKey {
    private final String sku, region;
    public PriceKey(String sku, String region) { this.sku = Objects.requireNonNull(sku); this.region = Objects.requireNonNull(region); }
    @Override public boolean equals(Object o) { return this == o || (o instanceof PriceKey k && sku.equals(k.sku) && region.equals(k.region)); }
    @Override public int hashCode() { return Objects.hash(sku, region); }   // same fields as equals
}
// and a bounded cache instead of an unbounded HashMap
Cache<PriceKey, Price> cache = Caffeine.newBuilder().maximumSize(100_000).expireAfterWrite(Duration.ofMinutes(10)).recordStats().build();
```
Test the contract, not just the happy path:
```java
@Test void equalKeysFindEachOther() {
    var m = new HashMap<PriceKey, String>(); m.put(new PriceKey("S1", "IN"), "x");
    assertEquals("x", m.get(new PriceKey("S1", "IN")));
    assertEquals(new PriceKey("S1", "IN").hashCode(), new PriceKey("S1", "IN").hashCode());
}
// EqualsVerifier (library) checks reflexive/symmetric/transitive/consistent + hashCode: EqualsVerifier.forClass(PriceKey.class).verify();
```

## 4. Concepts & Internals
**HashMap internals (Java 8+):**
- Storage: an array `Node<K,V>[] table` whose length is always a **power of two** (default 16). Each slot is a **bucket**.
- **`put(k, v)`:** compute `h = k.hashCode()`, spread it with `h ^ (h >>> 16)` (mixes the high bits into the low bits, since the index uses only the low bits), then **index = `(n - 1) & hash`** (a cheap modulo for power-of-two sizes). If the bucket is empty, place a new node. Otherwise walk the bucket: if a node has the same hash **and** (same reference or `equals`) → replace the value; else append. If the chain reaches **8 nodes and the table has ≥ 64 slots**, the chain is converted to a **red-black tree** (O(log n) instead of O(n)); with fewer slots the table **resizes** instead; trees shrink back at ≤ 6 nodes.
- **`get(k)`:** same hash → index → compare hash first (a cheap filter), then reference/`equals`.
- **Resize:** when `size > capacity × loadFactor` (default **0.75**), the table doubles. Each node either stays at index `i` or moves to `i + oldCapacity` (decided by one extra hash bit), preserving relative order (the Java 8 split `lo/hi` lists), so no full rehash computation is needed.
- **Null key:** allowed (one), stored in bucket 0. **Not thread-safe**: concurrent resize could cause infinite loops in Java 7 and lost updates/corruption in Java 8+.
- Complexity: O(1) average for get/put; O(log n) worst case per bucket (treeified); O(n) iteration over the capacity + size.
```
key "S1|IN" → hashCode h → h ^ (h>>>16) → & (16-1) → bucket 5 → [ ("S1|IN", p1) ] → (collision) → ( "S7|US", p2 ) …
```
**The contract (`Object` Javadoc):**
1. **Consistency:** `hashCode()` returns the same value during one execution as long as the fields used in `equals` do not change.
2. **If `a.equals(b)` then `a.hashCode() == b.hashCode()`** (the rule people break).
3. If `a.hashCode() == b.hashCode()`, `a.equals(b)` need **not** be true (collisions are allowed; they only cost performance).
4. `equals` must be **reflexive, symmetric, transitive, consistent**, and `a.equals(null)` is `false`.
**"If we override only `equals`, will it work?"** No. Hash-based collections (`HashMap`, `HashSet`, `Hashtable`, `ConcurrentHashMap`) will misbehave (duplicates in a `Set`, failed lookups). `List.contains/indexOf/remove` would still work since they use only `equals`. **Overriding only `hashCode`** is legal but pointless: equal hashes with identity `equals` still treat objects as different (poor performance, no logical equality).
**Putting objects in a `HashMap`: sizing.** To avoid resizes for `n` expected entries, use capacity `n / 0.75 + 1` (or `HashMap.newHashMap(n)` in Java 19+).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** hash maps use more memory than tree maps or arrays (node objects, load-factor headroom). Treeification needs keys to be `Comparable` (or falls back to `hashCode` ordering and identity tie-breaking). A poor `hashCode` (constant, or few distinct values) degrades to O(n)/O(log n). `LinkedHashMap` adds two references per entry for ordering.

**Q: How can an attacker exploit HashMap collisions (HashDoS), and what protects you?**
If an attacker can choose keys (for example JSON object keys or query parameters) that **all hash to the same bucket**, each operation scans a long chain: processing N keys costs O(N²) in old Java versions. Java 8+ mitigates it by **treeifying** long buckets (O(log n), when keys are `Comparable`, such as `String`). Additional protections: cap request sizes and the number of parameters/keys (Tomcat `maxParameterCount`, Jackson `StreamReadConstraints`), randomized/seeded hashes in other runtimes, and rate limiting. In Java, `String.hashCode()` is deterministic and collisions are easy to craft (`"Aa"` and `"BB"` collide), so limit input.
```java
"Aa".hashCode() == "BB".hashCode();      // true: both 2112 → a constructible family of colliding strings
```
```yaml
server.tomcat.max-parameter-count: 200
spring.jackson.constraints.read.max-nesting-depth: 100     # Jackson 2.15+ StreamReadConstraints (property names vary by Boot version)
```

**Q: Why is the capacity a power of two, and what is the cost of resizing under load?**
A power of two makes the index calculation `hash & (n-1)` (a single AND instead of a division) and makes **resize cheap and uniform**: each entry either stays or moves by exactly `oldCapacity`. The cost of a resize is O(n) work and a temporary allocation of double the table; during it, the map is unusable for other writers, which causes **latency spikes** on huge maps. Mitigations: presize the map, avoid giant single maps in latency-critical paths (shard them), and use `ConcurrentHashMap`, which resizes cooperatively with other threads' help.
```java
Map<String, Order> m = new HashMap<>((int) (expected / 0.75f) + 1);   // no rehash while loading `expected` entries
Map<String, Order> m19 = HashMap.newHashMap(expected);                 // Java 19+
```

---

# Q4. Abstract Class vs Interface; Use of `default` Methods (Java 8); When to Use Which

## 1. Production Outage Scenario
**Platform library, Thursday 14:00.** The platform team releases `payments-sdk` **1.4.0** (a "minor" version) adding a method `void audit(Payment p)` to the widely implemented `PaymentProcessor` interface.

- **Metrics:** services that upgraded *only* the SDK jar (not their own implementation modules, built against 1.3) start throwing `java.lang.AbstractMethodError: com.acme.legacy.CardProcessor.audit` on the first payment; 3 of 40 services fail at runtime, others fail to compile in the next build.
- **Impact:** payment failures in three services, an emergency rollback, and teams blocked from upgrading.

## 2. Root Cause & Broken Code
Before Java 8, adding an abstract method to an interface was a **breaking change** for every implementation, at compile time and (for previously compiled classes) at runtime.
```java
// payments-sdk 1.3.0
public interface PaymentProcessor { Receipt charge(Payment p); }
// payments-sdk 1.4.0: BREAKING
public interface PaymentProcessor { Receipt charge(Payment p); void audit(Payment p); }   // every implementor must now implement audit()
```

## 3. Staff-Level Fix
A **`default` method** gives implementors a working behavior, so adding it is source- and binary-compatible.
```java
public interface PaymentProcessor {
    Receipt charge(Payment p);
    default void audit(Payment p) { AuditLog.record("charge", p.id()); }       // safe default; implementors may override
    default Receipt chargeWithRetry(Payment p, int attempts) {                  // behavior built on the abstract method
        RuntimeException last = null;
        for (int i = 0; i < attempts; i++) { try { return charge(p); } catch (RuntimeException e) { last = e; } }
        throw last;
    }
    static PaymentProcessor noop() { return p -> Receipt.empty(); }             // static factory method on the interface
}
```
**When a class inherits the same default from two interfaces (the diamond), you must resolve it explicitly:**
```java
interface A { default String hello() { return "A"; } }
interface B { default String hello() { return "B"; } }
class C implements A, B {
    @Override public String hello() { return A.super.hello() + B.super.hello(); }   // compile error without this override
}
```
**Abstract class + interface together (the skeletal implementation pattern, as in `AbstractList` + `List`):**
```java
public interface Notifier { void send(Message m); boolean supports(Channel c); }
public abstract class AbstractNotifier implements Notifier {                // shared state + template method
    protected final Clock clock; private final RateLimiter limiter;
    protected AbstractNotifier(Clock clock, RateLimiter limiter) { this.clock = clock; this.limiter = limiter; }
    @Override public final void send(Message m) {                           // template method: the algorithm is fixed
        if (!limiter.tryAcquire()) throw new RateLimitedException();
        doSend(enrich(m));
    }
    protected Message enrich(Message m) { return m.withTimestamp(clock.instant()); }     // hook with a default
    protected abstract void doSend(Message m);                               // the variable step
}
```

## 4. Concepts & Internals
| | **Abstract class** | **Interface** |
|---|---|---|
| Purpose | A *partial implementation* and shared state for a family of closely related classes ("is-a") | A *contract* / capability that unrelated classes can implement ("can-do") |
| Inheritance | **Single** (a class extends one class) | **Multiple** (a class implements many; interfaces extend many) |
| State | Instance fields (any visibility), constructors | Only `public static final` constants; **no instance state** |
| Methods | Abstract + concrete, any access modifier | Abstract (implicitly public), `default`, `static`, `private` (Java 9+) |
| Constructors | Yes | No |
| Evolution | Adding a concrete method is safe | Adding an abstract method breaks implementors; **adding a default method is safe** |
| Java 8+ lambdas | Not usable as a lambda target | **Functional interfaces** (one abstract method) can be lambdas |
| Sealed (Java 17) | `sealed abstract class` | `sealed interface ... permits` |
**Default method resolution rules:** (1) a method from the **class hierarchy wins** over any interface default ("class wins"); (2) otherwise the **most specific interface** wins (a sub-interface overriding a default of its parent); (3) otherwise the class must **override explicitly** (and may call `X.super.m()`).
**Why default methods exist:** to evolve interfaces (the Java 8 `Collection.stream()`, `Map.getOrDefault`, `Iterable.forEach`, `Comparator.reversed()` were added without breaking every existing implementation) and to enable **trait-like composition**.
**Choosing:** use an **interface** to define a role/API, to allow many implementations, mocking, and multiple inheritance of type; use an **abstract class** when subclasses share **state or constructor logic** and a fixed algorithm skeleton (template method), and you control the hierarchy. Prefer composition + interfaces over deep inheritance. A default `Object` method (`equals`/`hashCode`/`toString`) **cannot** be given as an interface default.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** default methods blur the line between interfaces and classes ("interface pollution", hidden behavior, diamond conflicts), cannot hold state, and a default's behavior may not suit every implementor; a later change to a default silently changes all implementors that did not override it. Abstract classes consume your single inheritance slot and couple subclasses to the base's internals.

**Q: Can an interface have a constructor or instance variables? What are `static` and `private` interface methods (Java 8/9)?**
No constructors or instance state; fields are implicitly `public static final`. **`static` methods** (Java 8) are utility/factory methods called as `Interface.m()` and are **not inherited** by implementing classes. **`private` methods** (Java 9) let default/static methods share code without exposing it.
```java
public interface Validator<T> {
    boolean validate(T t);
    default Validator<T> and(Validator<T> other) { return t -> check(t) && other.validate(t); }
    private boolean check(T t) { return t != null && validate(t); }                // shared helper, hidden from implementors (Java 9+)
    static <T> Validator<T> notNull() { return t -> t != null; }
}
```

**Q: What is a functional interface, and how do `default` methods fit?**
An interface with **exactly one abstract method** (SAM), optionally annotated `@FunctionalInterface` (the compiler then enforces it), can be implemented by a lambda or method reference. It may have any number of `default`/`static` methods (as `Comparator` has `compare` plus many defaults such as `thenComparing`).
```java
@FunctionalInterface interface Discount { Money apply(Money m); default Discount then(Discount d) { return m -> d.apply(apply(m)); } }
Discount festive = m -> m.times(0.9), loyalty = m -> m.minus(Money.of(50));
Money price = festive.then(loyalty).apply(Money.of(1000));      // composition via default methods
```

---

# Q5. Use of `try`-with-resources and of `finally`

## 1. Production Outage Scenario
**Reporting service, runs fine for hours, dies at night.** After 6–8 hours, every request fails with `HikariPool-1 - Connection is not available, request timed out after 30000ms`, and the DB shows 30 connections `idle in transaction` held by the service.

- **Metrics:** `hikaricp_connections_active` climbs by about 4/hour and never goes down, even at zero traffic; the logs also show a *different* exception from the one the developers expected in the failing requests ("rs close failed" masking "SQL syntax error").
- **Impact:** a nightly outage until restarts; the real SQL error was hidden, delaying diagnosis by days.

## 2. Root Cause & Broken Code
Manual resource cleanup in `finally` where **one `close()` threw and prevented the next from running**, and the exception from `finally` **replaced** the original exception.
```java
// BROKEN
public List<Row> report(String sql) throws SQLException {
    Connection conn = null; Statement st = null; ResultSet rs = null;
    try {
        conn = ds.getConnection(); st = conn.createStatement(); rs = st.executeQuery(sql);
        return map(rs);
    } finally {
        if (rs != null) rs.close();      // if this throws, st and conn are NEVER closed → connection leak
        if (st != null) st.close();      // and the exception from the try block (the real SQL error) is lost
        if (conn != null) conn.close();
    }
}
```
Also, `return` inside `finally` would swallow exceptions entirely:
```java
static int bad() { try { throw new IllegalStateException("boom"); } finally { return 1; } }   // returns 1, the exception vanishes
```

## 3. Staff-Level Fix
```java
public List<Row> report(String sql) throws SQLException {
    try (Connection conn = ds.getConnection();                       // resources are closed automatically, in REVERSE order of declaration
         Statement st = conn.createStatement();
         ResultSet rs = st.executeQuery(sql)) {
        return map(rs);
    }                                                                // each close() runs even if another close() or the body throws
}
```
- The **primary exception** (from the body) is thrown; exceptions from `close()` are attached as **suppressed** exceptions (`e.getSuppressed()`), so nothing is lost and nothing masks the root cause.
- Java 9+: an already-declared **effectively final** variable can be used directly: `try (conn; st) { ... }`.
**Your own resources: implement `AutoCloseable`:**
```java
final class TempFileLock implements AutoCloseable {
    private final FileChannel ch; private final FileLock lock;
    TempFileLock(Path p) throws IOException { ch = FileChannel.open(p, CREATE, WRITE); lock = ch.lock(); }
    @Override public void close() throws IOException { try { lock.release(); } finally { ch.close(); } }    // idempotent, never throws twice
}
try (var l = new TempFileLock(path)) { doWork(); }
```
**Where `finally` is still appropriate:** things that are not `AutoCloseable` or need custom cleanup logic: restoring state, removing a `ThreadLocal`, releasing a `Lock`, metrics.
```java
lock.lock();
try { critical(); } finally { lock.unlock(); }               // the canonical Lock idiom
try { MDC.put("tx", id); work(); } finally { MDC.remove("tx"); ctx.remove(); }
```
Add a detector: Hikari `leak-detection-threshold: 10000` logs the stack trace of the code that borrowed a connection and did not return it within 10 s.

## 4. Concepts & Internals
- **try-with-resources (Java 7)** compiles to a `try/finally` that closes each resource in reverse order and uses `Throwable.addSuppressed` so the **first (primary) exception wins** and close failures are recorded as suppressed. The resource must implement `AutoCloseable` (`close() throws Exception`) or `Closeable` (`close() throws IOException`, and by contract idempotent).
```java
try (var a = new Res("A"); var b = new Res("B")) { throw new RuntimeException("body"); }
// closes B then A. If B.close() also throws, the caught exception is "body" with getSuppressed()[0] == B's exception.
```
- **`finally` semantics:** runs after the try/catch whether the block completes normally, via `return`/`break`/`continue`, or by exception; it does **not** run if the JVM exits (`System.exit`, a crash/kill), the thread is killed, or the try never terminates. A `return` or `throw` **in** `finally` overrides the pending result/exception (avoid it). A value returned from `try` is **computed before** `finally` runs (so changing a primitive in `finally` does not change the returned value; mutating a returned object does).
```java
static int f() { int x = 1; try { return x; } finally { x = 2; } }      // returns 1: the return value was captured before finally
static StringBuilder g() { StringBuilder sb = new StringBuilder("a"); try { return sb; } finally { sb.append("b"); } }   // returns "ab": same object mutated
```
- **`finally` vs `finalize`:** `finalize()` is a deprecated GC hook (see `CoreJava.md` Q1), unrelated to `finally`.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** try-with-resources handles only `AutoCloseable` types and scoped lifetimes: resources that outlive a method (pools, long-lived clients) need explicit lifecycle management (`@PreDestroy`, `DisposableBean`, Spring bean destroy methods). Suppressed exceptions are easy to ignore in logs unless your logging prints them (most frameworks do print `Suppressed:` in stack traces).

**Q: What is the order of `close()` calls, what happens when both the body and `close()` throw, and what about a `null` resource?**
Resources close in the **reverse order of declaration**, as if nested `try`/`finally` blocks. If the body throws `E1` and `close()` throws `E2`, `E1` propagates with `E2` in `E1.getSuppressed()`. If the body completes normally and `close()` throws, that exception propagates (and later resources are still closed, with their exceptions suppressed into the first). A **`null` resource is allowed** (it is simply skipped on close), which helps with conditional resources: `try (var in = cond ? open() : null) { ... }`.
```java
try (var r1 = new Res("1"); var r2 = new Res("2")) { throw new RuntimeException("body"); }
catch (RuntimeException e) { System.out.println(e.getMessage() + " suppressed=" + Arrays.toString(e.getSuppressed())); }
```

**Q: What other resources should you manage with try-with-resources in modern Java, and how do you test for leaks?**
`InputStream/OutputStream/Reader/Writer`, JDBC objects, `Scanner`, `ZipFile`, `HttpClient` responses/streams, **`Stream` from `Files.lines`/`Files.list`/`Files.walk` (they hold file handles)**, and in Java 19+ **`ExecutorService` itself is `AutoCloseable`** (`close()` waits for tasks to finish). Test for leaks with: an assertion that the pool's active count returns to zero after the operation, Hikari's leak detection in tests, and a fake resource that records `close()` calls.
```java
try (Stream<String> lines = Files.lines(path)) { return lines.filter(l -> l.startsWith("ERROR")).count(); }   // the stream closes the file
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) { executor.submit(task1); executor.submit(task2); }   // Java 21: close() = shutdown + await termination

class TrackingResource implements AutoCloseable { static final AtomicInteger OPEN = new AtomicInteger(); TrackingResource() { OPEN.incrementAndGet(); } public void close() { OPEN.decrementAndGet(); } }
@Test void noLeakWhenBodyThrows() { assertThrows(RuntimeException.class, () -> { try (var r = new TrackingResource()) { throw new RuntimeException(); } }); assertEquals(0, TrackingResource.OPEN.get()); }
```

---

**Batch 16 done (CoreJava.md: overloading vs overriding, CME + concurrent collections, HashMap + equals/hashCode, abstract class vs interface, try-with-resources + finally).**
Say "continue" for Batch 17: the concurrency questions in `CoreJava.md` and `MultiThreading` (ExecutorService, types of thread pools, ways to create threads and the best approach, `CountDownLatch` vs `CyclicBarrier`, `Future` vs `CompletableFuture`, producer-consumer, the "add 1 to every number using N threads" program, and the order-placement `CompletableFuture` flow).


---

# BATCH 17 — CoreJava.md: ExecutorService + Thread Pool Types + Ways to Create Threads, CountDownLatch vs CyclicBarrier, Future vs CompletableFuture
Follow-up answers are included inside each question (section 5). Producer-consumer, "add 1 using N threads" and the order flow are in the `MultiThreading` file (same batch, appended there).

---

# Q1. ExecutorService, Types of Thread Pools, Ways to Create a Thread and the Best Approach

## 1. Production Outage Scenario
**Image-thumbnail service, Saturday 20:00 traffic spike.** Latency goes from 80 ms to timeouts, then pods are OOM-killed.

- **Metrics:** thread count 14,000 per pod (`jvm_threads_live`), `unable to create native thread` errors, RSS grows ~1 MB per thread; at the same time another service shows queue depth 2M and heap exhausted.
- **Impact:** a full outage for 25 minutes. The two services used `new Thread(...)` per request and `Executors.newFixedThreadPool` (unbounded queue) respectively.

## 2. Root Cause & Broken Code
```java
// BROKEN 1: a thread per task, unbounded thread creation
void onUpload(Image img) { new Thread(() -> resize(img)).start(); }

// BROKEN 2: fixed pool = LinkedBlockingQueue with NO bound, so tasks pile up in memory (OOM) and latency grows without limit
ExecutorService pool = Executors.newFixedThreadPool(8);
void onEvent(Event e) { pool.submit(() -> handle(e)); }       // producers are never slowed down

// BROKEN 3: newCachedThreadPool = unbounded threads (SynchronousQueue, max = Integer.MAX_VALUE)
// BROKEN 4: exceptions swallowed in submit(): the Future holds the exception, nobody calls get()
pool.submit(() -> { throw new IllegalStateException("lost"); });
```

## 3. Staff-Level Fix
```java
@Bean(destroyMethod = "shutdown")
ThreadPoolExecutor thumbnailPool(MeterRegistry reg) {
    var pool = new ThreadPoolExecutor(
        8, 16, 60, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(200),                                    // BOUNDED queue = back-pressure
        new ThreadFactoryBuilder().setNameFormat("thumb-%d").setUncaughtExceptionHandler((t, e) -> log.error("uncaught in {}", t, e)).build(),
        new ThreadPoolExecutor.CallerRunsPolicy());                       // saturation: the caller does the work → producers slow down
    new ExecutorServiceMetrics(pool, "thumb", List.of()).bindTo(reg);     // queue size, active, completed
    return pool;
}

// Graceful shutdown
pool.shutdown();
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) pool.shutdownNow();

// Java 21: blocking I/O work → virtual threads, bounded by a semaphore for downstream protection
try (var ex = Executors.newVirtualThreadPerTaskExecutor()) {
    Semaphore permits = new Semaphore(200);
    for (Task t : tasks) ex.submit(() -> { permits.acquire(); try { call(t); } finally { permits.release(); } return null; });
}
```

## 4. Concepts & Internals
**Ways to create a thread:**
1. `extends Thread`: ties the task to the thread, and uses up your single inheritance slot. Avoid.
2. `implements Runnable`: separates task from thread; no result, no checked exception.
3. `Callable<V>` with `ExecutorService.submit`: returns a `Future<V>`, may throw checked exceptions.
4. `ExecutorService`/`CompletableFuture.supplyAsync`: pooled threads, lifecycle management.
5. Virtual threads (Java 21): `Thread.ofVirtual().start(r)` or `newVirtualThreadPerTaskExecutor()`.
**Best approach:** never create raw threads in production; submit tasks (Runnable/Callable) to a **named, bounded, monitored** `ExecutorService`.
**Pool types (`Executors`):**
| Factory | Behavior | Danger |
|---|---|---|
| `newFixedThreadPool(n)` | n threads, unbounded `LinkedBlockingQueue` | queue OOM |
| `newCachedThreadPool()` | 0..∞ threads, `SynchronousQueue`, 60 s idle | thread explosion |
| `newSingleThreadExecutor()` | 1 thread, ordered tasks, unbounded queue | queue OOM, one stuck task blocks everything |
| `newScheduledThreadPool(n)` | delayed/periodic tasks | a throwing periodic task is cancelled silently |
| `newWorkStealingPool()` | ForkJoinPool, work stealing, daemon threads | uncontrolled blocking |
| `newVirtualThreadPerTaskExecutor()` | a virtual thread per task | needs downstream limits |
**`ThreadPoolExecutor` task flow:** (1) fewer than `core` threads → start a new thread; (2) otherwise try to **enqueue**; (3) queue full and fewer than `max` threads → start an extra thread; (4) otherwise the **RejectedExecutionHandler** (`AbortPolicy` throws, `CallerRunsPolicy`, `DiscardPolicy`, `DiscardOldestPolicy`). Note: threads beyond core are only created **after the queue is full**, so an unbounded queue means `max` is never used.
**Sizing:** CPU-bound: `N_cpu + 1`; I/O-bound: `N_cpu × (1 + wait/compute)`, then verify under load (Little's law: threads ≈ throughput × latency).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** bounded queues mean you must decide what to do on rejection (fail, slow producers, drop). More pools = better isolation (bulkhead) but more tuning. Platform threads cost ~1 MB stack plus context switches.

**Q: `execute()` vs `submit()`: what happens to exceptions?**
`execute(Runnable)` lets an exception reach the thread's uncaught-exception handler (and kills that worker, which is replaced). `submit` wraps the task in a `FutureTask` and **captures** the exception inside the `Future`; if you never call `get()` it is silently lost.
```java
Future<?> f = pool.submit(() -> { throw new IllegalStateException("x"); });
try { f.get(); } catch (ExecutionException e) { log.error("task failed", e.getCause()); }
```

**Q: Platform threads vs virtual threads: when would you not use virtual threads?**
Not for CPU-bound work (no gain, there are only N cores), and be careful with code that pins the carrier thread (`synchronized` blocks doing blocking I/O on Java 21, native calls) and with `ThreadLocal` heavy caching. Use them for many concurrent blocking calls (HTTP/JDBC); limit concurrency to downstreams with a `Semaphore`, because virtual threads remove the natural throttle of a small pool.
```java
Thread.startVirtualThread(() -> callDownstream());
```

---

# Q2. `CountDownLatch` vs `CyclicBarrier`

## 1. Production Outage Scenario
**Startup warm-up, every deploy.** The app waits for 4 caches to load before declaring ready. After a change, pods hang forever in `Starting` and the rollout is stuck.

- **Metrics:** readiness never true, thread dump shows `main` in `CountDownLatch.await()`; one loader thread had thrown an exception and never counted down.
- **Impact:** 40-minute blocked deployment; a hotfix could not ship.

## 2. Root Cause & Broken Code
```java
// BROKEN: countDown() is not in finally, and await has no timeout
CountDownLatch ready = new CountDownLatch(4);
for (Loader l : loaders) pool.submit(() -> { l.load(); ready.countDown(); });   // load() throws → never counted down
ready.await();                                                                    // waits forever
```

## 3. Staff-Level Fix
```java
CountDownLatch ready = new CountDownLatch(loaders.size());
for (Loader l : loaders) pool.submit(() -> {
    try { l.load(); } catch (Exception e) { failed.add(l.name()); log.error("load failed", e); }
    finally { ready.countDown(); }                                                // always count down
});
if (!ready.await(2, TimeUnit.MINUTES) || !failed.isEmpty()) throw new IllegalStateException("warm-up failed " + failed);
```
**CyclicBarrier example:** N workers each compute a phase and must all finish phase k before any starts k+1, with a merge action at each barrier.
```java
CyclicBarrier barrier = new CyclicBarrier(4, () -> mergePartials());             // barrier action runs once per trip
Runnable worker = () -> {
    try { for (int phase = 0; phase < 10; phase++) { computePartial(phase); barrier.await(30, TimeUnit.SECONDS); } }
    catch (BrokenBarrierException | TimeoutException | InterruptedException e) { Thread.currentThread().interrupt(); }
};
```

## 4. Concepts & Internals
| | **CountDownLatch** | **CyclicBarrier** |
|---|---|---|
| Idea | One or more threads **wait for N events** | N threads **wait for each other** |
| Who waits | Waiters call `await()`, signallers call `countDown()` (different roles) | All participants call `await()` |
| Reuse | **One-shot**; the count cannot be reset | **Reusable** (cyclic) after each trip |
| Failure | Nothing breaks, the count is just not reached | If one thread times out or is interrupted the barrier is **broken** for all (`BrokenBarrierException`) |
| Action | none | Optional barrier action when the last party arrives |
Use a latch for "start gate / completion gate" (start signal for all workers, wait for all to finish). Use a barrier for iterative parallel algorithms. For dynamic party counts use `Phaser`. Both are built on `AbstractQueuedSynchronizer` / `ReentrantLock` + `Condition`.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** both can deadlock without timeouts; a latch cannot be reused; a barrier ties the speed to the slowest party.

**Q: How do you make all threads start at the same instant in a test (start gate)?**
```java
CountDownLatch start = new CountDownLatch(1), done = new CountDownLatch(50);
for (int i = 0; i < 50; i++) new Thread(() -> { start.await(); try { hit(); } finally { done.countDown(); } }).start();
start.countDown();                       // release all at once
assertTrue(done.await(10, TimeUnit.SECONDS));
```

**Q: What replaces these in modern code?**
`CompletableFuture.allOf(...)` for "wait for all tasks", `ExecutorService.invokeAll`, and in Java 21 (preview) `StructuredTaskScope.ShutdownOnFailure`, which cancels siblings on the first failure.
```java
CompletableFuture.allOf(loaders.stream().map(l -> CompletableFuture.runAsync(l::load, pool)).toArray(CompletableFuture[]::new))
                 .orTimeout(2, TimeUnit.MINUTES).join();
```

---

# Q3. `Future` vs `CompletableFuture` (and "Explain CompletableFuture")

## 1. Production Outage Scenario
**Product page aggregator, Black Friday.** Page p99 jumps from 300 ms to 25 s, and the whole service stops responding although CPU is 5%.

- **Metrics:** `ForkJoinPool.commonPool` threads all `WAITING` in `CompletableFuture.get`; downstream `reviews` service slowed to 20 s.
- **Impact:** the common pool was shared by the whole JVM (parallel streams, other async calls), so everything stalled.

## 2. Root Cause & Broken Code
```java
// BROKEN: blocking calls on the common pool, no timeout, blocking get() inside async stages
CompletableFuture<Reviews> r = CompletableFuture.supplyAsync(() -> reviewsClient.fetch(id));        // common pool, blocking I/O
CompletableFuture<Price>   p = CompletableFuture.supplyAsync(() -> priceClient.fetch(id));
Page page = new Page(p.get(), r.get());                                                              // no timeout; errors escape as ExecutionException
```

## 3. Staff-Level Fix
```java
ExecutorService io = new ThreadPoolExecutor(32, 32, 0, TimeUnit.SECONDS, new ArrayBlockingQueue<>(500), new CallerRunsPolicy());

CompletableFuture<Reviews> r = CompletableFuture.supplyAsync(() -> reviewsClient.fetch(id), io)
        .orTimeout(500, TimeUnit.MILLISECONDS)                              // Java 9+
        .exceptionally(ex -> Reviews.empty());                              // graceful degradation
CompletableFuture<Price> p = CompletableFuture.supplyAsync(() -> priceClient.fetch(id), io)
        .orTimeout(300, TimeUnit.MILLISECONDS);                             // a critical dependency: failure propagates

Page page = p.thenCombine(r, Page::new).join();                             // both run in parallel; combine without blocking each other
```

## 4. Concepts & Internals
| | **Future** (Java 5) | **CompletableFuture** (Java 8) |
|---|---|---|
| Get result | blocking `get()` only | blocking `join/get` **or** callbacks |
| Composition | none | `thenApply`, `thenCompose` (flatMap), `thenCombine`, `allOf`, `anyOf` |
| Exceptions | `ExecutionException` on `get` | `exceptionally`, `handle`, `whenComplete` |
| Manual completion | no | `complete()`, `completeExceptionally()` |
| Timeout | `get(timeout)` only | `orTimeout`, `completeOnTimeout` |
| Cancellation | `cancel` | `cancel` does **not** interrupt the running task |
Key rules: `thenApply` = map, `thenCompose` = flatMap (a function returning a future), `*Async` variants run on a pool (default common pool: **always pass your own executor** for blocking I/O), non-async callbacks run on the completing thread or the caller. `handle(result, ex)` always runs; `exceptionally` only on error; `get()` throws checked `ExecutionException`, `join()` throws unchecked `CompletionException`.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** async chains are harder to debug (stack traces lose the caller context), exceptions are wrapped, and thread-context (MDC, security context) is **not propagated** automatically. With virtual threads, simple blocking code is often clearer.

**Q: `thenApply` vs `thenCompose`?**
```java
CompletableFuture<User> u = getUserId().thenCompose(id -> loadUser(id));   // loadUser returns CompletableFuture<User> (flat)
CompletableFuture<CompletableFuture<User>> nested = getUserId().thenApply(id -> loadUser(id));   // wrong shape
```

**Q: How do you propagate MDC/security context into async stages?**
Wrap the executor: Spring's `TaskDecorator` or Micrometer `ContextExecutorService`.
```java
executor.setTaskDecorator(r -> { var mdc = MDC.getCopyOfContextMap(); var sc = SecurityContextHolder.getContext();
    return () -> { try { MDC.setContextMap(mdc); SecurityContextHolder.setContext(sc); r.run(); } finally { MDC.clear(); SecurityContextHolder.clearContext(); } }; });
```

---

**Batch 17 (CoreJava.md part) done.** Producer-consumer, "add 1 with N threads" and the order flow follow in `MultiThreading`.


---

# BATCH 18 — CoreJava.md: map vs flatMap, Parallel Stream Internals + Stream vs Parallel Stream, Connection Pool (+ Singleton Pool), Double-Checked Locking (+ the Null Check), Deep vs Shallow Cloning
Follow-up answers are included inside each question (section 5). This completes `CoreJava.md`.

---

# Q1. `map` vs `flatMap`

## 1. Production Outage Scenario
**Recommendation API, Monday 09:00.** A "top tags" endpoint returns `[["java","spring"],["kafka"]]` (nested lists) to the UI, which crashes; a second endpoint throws `NullPointerException` for users with no orders; a third one counts 0 for users whose `Optional` was nested.

- **Metrics:** UI error rate 38%, 5xx 6% on `/users/orders`, a dashboard "active buyers" shows 0.
- **Impact:** broken home page for 3 hours after a stream refactor.

## 2. Root Cause & Broken Code
`map` is one-to-one; when the mapper itself returns a collection, stream or `Optional`, `map` **nests** it instead of flattening.
```java
// BROKEN
List<List<String>> tags = users.stream().map(User::getTags).toList();                       // nested: Stream<List<String>>
long buyers = users.stream().map(u -> Optional.ofNullable(u.getLastOrder()))                 // Stream<Optional<Order>>: every element is non-null → count is wrong
                   .filter(Objects::nonNull).count();                                          // counts empty Optionals too
String city = Optional.of(user).map(User::getAddress).map(Address::getCity).get();             // fine
Optional<Optional<String>> bad = Optional.of(user).map(u -> Optional.ofNullable(u.nick()));    // Optional<Optional<String>>
```

## 3. Staff-Level Fix
```java
List<String> tags = users.stream().flatMap(u -> u.getTags().stream()).distinct().toList();     // Stream<String>, flat

long buyers = users.stream().map(User::getLastOrder).filter(Objects::nonNull).count();         // or:
long buyers2 = users.stream().map(u -> Optional.ofNullable(u.getLastOrder())).flatMap(Optional::stream).count();   // Java 9+: Optional.stream()

Optional<String> nick = Optional.of(user).flatMap(u -> Optional.ofNullable(u.nick()));         // flat Optional<String>

// Null-safe nested collections (users may have null or empty order lists)
List<Order> orders = users.stream().flatMap(u -> Optional.ofNullable(u.getOrders()).orElse(List.of()).stream()).toList();
```
Test: `assertEquals(List.of("java","spring","kafka"), result)` with a user that has `null` tags and one with empty tags.

## 4. Concepts & Internals
- `map(Function<T,R>)`: **1 → 1** transformation. `Stream<T>` → `Stream<R>`.
- `flatMap(Function<T, Stream<R>>)`: **1 → 0..n** transformation, then the resulting streams are concatenated ("flattened") into one stream. `Optional.flatMap` and `CompletableFuture.thenCompose` are the same concept (monadic bind).
- `mapMulti` (Java 16) avoids creating a small stream per element when the fan-out is small:
```java
Stream.of(1, 2, 3).<Integer>mapMulti((n, sink) -> { sink.accept(n); sink.accept(n * 10); }).toList();   // [1,10,2,20,3,30]
```
- `flatMapToInt`, `flatMapToLong` avoid boxing. Inner streams are closed after their contents are placed in the pipeline. In older Java (before 10) `flatMap` was not fully lazy with short-circuiting (`findFirst` could consume the whole inner stream).
```
[ [a,b], [c], [] ]  --map(List::stream)-->  Stream<Stream<>> (nested)
[ [a,b], [c], [] ]  --flatMap(List::stream)--> a, b, c
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** each element allocates an inner stream (overhead for tiny collections; use `mapMulti` or a plain loop), harder debugging than a loop, and null results from the mapper throw (`flatMap` treats a null stream as empty, but a null *element* later still propagates).

**Q: Convert a `Map<String, List<Order>>` to the list of all orders sorted by amount, and the reverse: group them back.**
```java
List<Order> all = byUser.values().stream().flatMap(List::stream).sorted(Comparator.comparing(Order::amount).reversed()).toList();
Map<String, List<Order>> regrouped = all.stream().collect(Collectors.groupingBy(Order::userId));
```

**Q: `Collectors.flatMapping` — when?**
Downstream of `groupingBy`, to flatten per group:
```java
Map<String, Set<String>> tagsByTeam = users.stream().collect(groupingBy(User::team, flatMapping(u -> u.getTags().stream(), toSet())));
```

---

# Q2. Parallel Stream Internal Working; When to Choose `Stream` over `parallelStream`

## 1. Production Outage Scenario
**Reporting endpoint, month-end.** Adding `.parallelStream()` "to speed things up" made the service **slower** and then froze unrelated endpoints (health checks, a different async feature) for minutes.

- **Metrics:** p99 from 400 ms to 12 s under load; `ForkJoinPool.commonPool-worker-*` threads all `BLOCKED/WAITING` on JDBC and HTTP; CPU 10%; results occasionally wrong (a counter 9,873 instead of 10,000) and a `ConcurrentModificationException` once.
- **Impact:** all `CompletableFuture.supplyAsync` (default pool) and parallel streams in the JVM shared the same starved common pool.

## 2. Root Cause & Broken Code
```java
// BROKEN: blocking I/O in the common pool, a shared mutable accumulator, and a LinkedList source
List<Invoice> out = new ArrayList<>(); int[] total = {0};
ids.parallelStream().forEach(id -> {                      // runs on the shared ForkJoinPool.commonPool (cores-1 threads)
    Invoice inv = billingClient.fetch(id);                // blocking HTTP call: starves the pool for the whole JVM
    out.add(inv);                                         // ArrayList is not thread-safe: lost elements
    total[0] += inv.amount();                             // data race: lost updates
});
```

## 3. Staff-Level Fix
```java
// 1) I/O-bound → an explicit bounded executor (or virtual threads), not parallel streams
try (var ex = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Invoice>> fs = ids.stream().map(id -> ex.submit(() -> billingClient.fetch(id))).toList();
    List<Invoice> invoices = new ArrayList<>(); for (var f : fs) invoices.add(f.get());
}
// 2) CPU-bound, big, splittable, stateless → parallel stream with a reduction (no shared mutation)
long total = invoices.parallelStream().mapToLong(Invoice::amount).sum();
List<Invoice> big = invoices.parallelStream().filter(i -> i.amount() > 1000).collect(Collectors.toList());   // thread-safe collect
// 3) If you must isolate a parallel stream from the common pool
ForkJoinPool pool = new ForkJoinPool(4);
long r = pool.submit(() -> data.parallelStream().mapToLong(Main::heavy).sum()).get();    // runs in `pool`, widely used (not formally guaranteed)
```
Measure first: JMH or a load test for sequential vs parallel; watch `commonPool` size with `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N`.

## 4. Concepts & Internals
- A parallel stream splits its **Spliterator** recursively (`trySplit`) into chunks, submits them as **ForkJoinTask**s to the **common ForkJoinPool** (size = cores − 1, plus the calling thread), each worker processes its chunk, and the partial results are **combined** (`combiner`) in encounter order if the stream is ordered. Idle workers **steal** tasks from busy workers' deques (work stealing).
- **Good sources** split well: `ArrayList`, arrays, `IntStream.range`, `HashSet` (fair). **Bad:** `LinkedList`, `Stream.iterate`, `BufferedReader.lines()`, `Files.lines` (poorly splittable).
- **Pitfalls:** shared mutable state; `forEach` ordering (use `forEachOrdered`, which kills parallelism); stateful ops (`sorted`, `distinct`, `limit` on ordered streams) need buffering; the reduction must be **associative**, with an identity; blocking tasks in the common pool; ThreadLocal/security/MDC context is not propagated; nested parallel streams share one pool.
```java
// reduce correctness: identity must be neutral, op associative
int sum = IntStream.rangeClosed(1, 100).parallel().reduce(0, Integer::sum);       // OK
int bad = IntStream.rangeClosed(1, 100).parallel().reduce(10, Integer::sum);      // WRONG: identity 10 is added once per chunk
```
**Rule of thumb (Doug Lea / Brian Goetz "NQ model"):** parallel pays off when `N × Q` is large (N elements, Q cost per element), roughly > 10,000 for CPU-bound work, with a splittable source and no contention.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** parallelism adds fork/join, merge and cache overhead; for small data or cheap per-element work it is slower; results can differ in ordering; debugging is harder. **Choose a sequential `Stream`** when: data is small, work per element is trivial, source is a linked/IO source, operations are order-dependent or blocking, running inside a server where request threads should not compete for the common pool, or you need deterministic behavior.

**Q: How do you find out if parallel is helping?**
JMH benchmark both, with realistic sizes and warm-up.
```java
@Benchmark public long seq() { return data.stream().mapToLong(Main::heavy).sum(); }
@Benchmark public long par() { return data.parallelStream().mapToLong(Main::heavy).sum(); }
```

**Q: Parallel streams vs `CompletableFuture`/executors?**
Parallel streams: data-parallel CPU-bound transforms. Executors/`CompletableFuture`/virtual threads: task-parallel and I/O-bound work with your own pool, timeouts and error handling.

---

# Q3. Connection Pool; Implementing It as a Singleton; Why a `getConnection` Method Matters

## 1. Production Outage Scenario
**Payments API, 12:00 lunch peak.** p99 latency 40 s, then `SQLTransientConnectionException`, while the DB CPU is 20%.

- **Metrics:** DB shows 1,800 connections (max 2,000) from 60 pods, each pod running a pool of 30 *plus* ad hoc `DriverManager.getConnection` calls; `pg_stat_activity`: many `idle in transaction`; Hikari `pending threads` 200; connection creation 150 ms each (TLS).
- **Impact:** payment failures for 20 minutes, DB `too many connections`.

## 2. Root Cause & Broken Code
```java
// BROKEN: a connection per request, created in a "singleton" that is not thread-safe, and never returned
public class DbPool {
    private static DbPool instance;
    private final List<Connection> pool = new ArrayList<>();
    public static DbPool getInstance() { if (instance == null) instance = new DbPool(); return instance; }   // race → two pools
    public Connection getConnection() { return pool.isEmpty() ? DriverManager.getConnection(URL, U, P) : pool.remove(0); }   // not thread-safe, no limit
    // no release(), no validation, no timeout, no health check
}
```

## 3. Staff-Level Fix
Use a proven pool (**HikariCP**), exactly **one pool per DataSource per JVM** (Spring bean singleton), sized with the DB budget:
```yaml
spring.datasource.hikari:
  maximum-pool-size: 20          # total across pods must stay < DB max_connections (60 pods × 20 = 1200 < 2000, reserve for admin)
  minimum-idle: 20               # fixed-size pool recommended
  connection-timeout: 3000       # fail fast instead of 30 s
  max-lifetime: 1500000          # < DB/network idle kill (25 min)
  idle-timeout: 600000
  leak-detection-threshold: 10000
  validation-timeout: 1000
```
```java
@Bean(destroyMethod = "close") DataSource ds() { var c = new HikariConfig(); c.setJdbcUrl(url); c.setUsername(u); c.setPassword(p); c.setMaximumPoolSize(20); return new HikariDataSource(c); }
public List<Row> query() throws SQLException { try (Connection c = ds.getConnection(); var st = c.prepareStatement(SQL); var rs = st.executeQuery()) { return map(rs); } }  // close() RETURNS it to the pool
```
**If an interviewer wants the hand-written singleton pool:**
```java
public final class ConnectionPool {
    private static final ConnectionPool INSTANCE = new ConnectionPool();              // eager, thread-safe via class loading
    private final BlockingQueue<Connection> idle;
    private ConnectionPool() { idle = new ArrayBlockingQueue<>(10); for (int i = 0; i < 10; i++) idle.add(create()); }
    public static ConnectionPool getInstance() { return INSTANCE; }
    public Connection getConnection() throws InterruptedException, TimeoutException {
        Connection c = idle.poll(3, TimeUnit.SECONDS);                                // blocks with a timeout: bounded concurrency
        if (c == null) throw new TimeoutException("pool exhausted");
        return proxy(c);                                                              // proxy whose close() calls release(c)
    }
    void release(Connection c) { if (isValid(c)) idle.offer(c); else idle.offer(create()); }
}
```

## 4. Concepts & Internals
Opening a connection costs TCP + TLS + authentication (tens to hundreds of ms) and server memory (Postgres ≈ 10 MB per backend). A **pool** keeps N open connections and lends them: **advantages:** lower latency, bounded load on the DB, reuse, centralized timeouts/validation/leak detection/metrics. `getConnection()` is the single choke point that enforces the cap, timeout and wrapping: without it callers bypass the limit. A pooled `Connection.close()` returns the connection (a proxy), it does not close the socket. **Sizing:** Hikari's formula starting point `connections = (core_count × 2) + effective_spindle_count`; a small pool with a queue beats a big pool. Little's law: pool ≈ TPS × avg query time. A **singleton** is needed because two pools doubles the connections and splits the budget; with Spring one `DataSource` bean gives this without a static.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** a pool hides slow queries (they hold connections), a too-large pool overloads the DB, a too-small one queues; a static singleton is hard to test and to close. Pooled connections can be stale (firewall idle kill) hence `max-lifetime`.

**Q: How do you handle many pods exceeding DB connections?**
Budget `pods × maxPool`, use an external pooler (**PgBouncer / RDS Proxy**) in transaction mode, set pods' max conservatively, and put HPA max replicas in the equation.

**Q: What causes pool exhaustion even when queries are fast?**
Holding a connection across a remote call (`@Transactional` around an HTTP call), unclosed connections (leak), `open-in-view` keeping the connection for the whole request, or long transactions. Fix by narrowing transaction scope and `spring.jpa.open-in-view=false`.
```java
@Transactional(readOnly = true) public Order load(long id) { return repo.findById(id).orElseThrow(); }   // short; the HTTP call happens OUTSIDE the transaction
```

---

# Q4. Double-Checked Locking: Purpose, How It Prevents Races, and Why Null-Check Before `synchronized`

## 1. Production Outage Scenario
**Config service, startup under load.** Once in a few hundred deploys, a pod serves requests with `NullPointerException` deep inside `ConfigHolder` even though initialization completed, and another pod loads the config twice (two DB hits, two different instances).

- **Metrics:** startup lock contention: `synchronized getInstance()` shows 90% of 400 threads `BLOCKED` at every request later (after the "fix" of synchronizing the whole method); the intermittent NPE only on weakly ordered hardware (ARM).

## 2. Root Cause & Broken Code
```java
// BROKEN 1: unsynchronized check-then-act → two instances
public static Config get() { if (inst == null) inst = new Config(); return inst; }

// BROKEN 2: synchronized method → correct but a global lock on EVERY call forever
public static synchronized Config get() { if (inst == null) inst = new Config(); return inst; }

// BROKEN 3: DCL without volatile → publishes a partially constructed object
private static Config inst;
public static Config get() {
    if (inst == null) {                                  // 1st check (no lock)
        synchronized (Config.class) {
            if (inst == null) inst = new Config();       // 'inst = new' = allocate, assign reference, run constructor (may be reordered!)
        }
    }
    return inst;                                          // another thread may see inst != null but fields not yet initialized
}
```

## 3. Staff-Level Fix
```java
// Correct DCL: volatile
public final class Config {
    private static volatile Config inst;
    private final Map<String, String> values;
    private Config() { values = Map.copyOf(loadFromDb()); }
    public static Config get() {
        Config local = inst;                              // read the volatile once
        if (local == null) {
            synchronized (Config.class) {
                local = inst;
                if (local == null) inst = local = new Config();
            }
        }
        return local;
    }
}
// Better 1: initialization-on-demand holder (lazy, lock-free, safe by class-init guarantee)
public final class Config2 { private Config2() {}
    private static class Holder { static final Config2 INSTANCE = new Config2(); }
    public static Config2 get() { return Holder.INSTANCE; } }
// Better 2: enum singleton (also safe against reflection and serialization)
public enum Config3 { INSTANCE; public String get(String k) { return ...; } }
// Best in Spring: a @Bean/@Component (singleton scope), no static at all.
```

## 4. Concepts & Internals
- **Purpose:** lazy initialization of a singleton with synchronization cost paid only **during initialization**, not on every call.
- **Why the first null check (outside `synchronized`):** after the instance exists, all callers pass through a cheap **unlocked volatile read** and return; without it every call acquires the monitor (contention, as in Broken 2). Why the **second** check inside: two threads can both see `null` at the first check and queue for the lock; the second one must re-check, or it creates a second instance.
- **Why `volatile`:** `inst = new Config()` is not atomic; the JIT/CPU may reorder "assign the reference" before "run the constructor". A volatile write establishes **happens-before** and forbids this reordering (guaranteed since the Java 5 memory model, JSR-133). Without it another thread can see a non-null but half-built object.
- Class-loading–based approaches (holder idiom, enum) get the same guarantee from JVM class-initialization locking.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** DCL is subtle; easily wrong; reduces testability (global state); a singleton hides dependencies. Prefer DI-managed singletons.

**Q: How can a singleton still be broken?**
Reflection (call the private constructor via `setAccessible`), serialization (deserialization creates a new object: implement `readResolve`), cloning, and multiple class loaders. Enum singletons are immune to the first three.
```java
private Object readResolve() { return INSTANCE; }
if (INSTANCE != null) throw new IllegalStateException("already created");   // inside the constructor, guards reflection
```

**Q: A singleton that returns a mutable object: what's the risk?**
Callers mutate shared state without synchronization. Return immutable copies/views (`Map.copyOf`, `Collections.unmodifiableList`) or make the object immutable.

---

# Q5. Shallow vs Deep Cloning

## 1. Production Outage Scenario
**Pricing engine, "what-if" simulation.** Users run a scenario on a *copy* of the portfolio; afterwards the **live** portfolio's prices change by themselves and traders see wrong P&L.

- **Metrics:** after each simulation 12% of live positions have modified quantities; intermittent and only after a simulation ran; audit logs show writes made through the "copy".
- **Impact:** wrong risk numbers for 2 hours and a reconciliation exercise.

## 2. Root Cause & Broken Code
`clone()` (and copy constructors that copy references) performs a **shallow copy**: primitive fields are copied, but **object fields share the same referenced object** between original and copy.
```java
// BROKEN
class Portfolio implements Cloneable {
    String name; List<Position> positions = new ArrayList<>();
    @Override public Portfolio clone() { try { return (Portfolio) super.clone(); } catch (CloneNotSupportedException e) { throw new AssertionError(); } }
}
Portfolio sim = live.clone();
sim.positions.get(0).setQty(0);          // live.positions is the SAME list holding the SAME Position objects → the live data changed
sim.positions.add(new Position(...));    // also visible in live
```

## 3. Staff-Level Fix
```java
// 1) Copy constructor / static factory (preferred: Effective Java Item 13)
public Portfolio(Portfolio other) { this.name = other.name; this.positions = other.positions.stream().map(Position::new).collect(Collectors.toCollection(ArrayList::new)); }
public record Position(String sym, int qty) {}           // 2) make the data immutable → sharing is safe, copy is just List.copyOf(...)

// 3) Deep clone through serialization (works for a graph, but slow and needs Serializable)
static <T extends Serializable> T deepCopy(T o) throws Exception {
    var bos = new ByteArrayOutputStream(); try (var out = new ObjectOutputStream(bos)) { out.writeObject(o); }
    try (var in = new ObjectInputStream(new ByteArrayInputStream(bos.toByteArray()))) { return (T) in.readObject(); } }
// 4) Via JSON mapper (no Serializable needed): objectMapper.readValue(objectMapper.writeValueAsBytes(o), Portfolio.class)

@Test void simulationDoesNotAffectLive() { Portfolio sim = new Portfolio(live); sim.positions.get(0).setQty(0); assertNotEquals(0, live.positions.get(0).qty()); }
```
Avoid ObjectInputStream on untrusted data (deserialization attacks).

## 4. Concepts & Internals
| | **Shallow clone** | **Deep clone** |
|---|---|---|
| Copies | the object and its field values; references still point to the **same** child objects | the object **and recursively all reachable mutable children** |
| Cost | cheap | proportional to the graph size |
| Risk | aliasing bugs | cycles, shared nodes (needs an identity map), unserializable fields |
`Object.clone()` is `protected` native: requires `Cloneable` (a marker interface), creates the object **without calling a constructor**, is shallow, bypasses `final` field initialization, and its contract is weak: considered a design mistake. Arrays: `arr.clone()` is shallow for object arrays. `String`, `Integer` and records of immutables are safe to share.
```java
int[][] a = {{1,2},{3}}; int[][] shallow = a.clone(); shallow[0][0] = 99;     // a[0][0] is also 99
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** deep copies cost time and memory (copy-on-write or persistent/immutable structures can avoid them). Serialization-based copy is slow (~10–100×) and drags in `Serializable` constraints; JSON copy loses types/identity.

**Q: How do you deep-copy a subclass hierarchy correctly with a copy constructor?**
Copy constructors don't dispatch polymorphically, so add a virtual `copy()` method.
```java
abstract class Shape { abstract Shape copy(); }
final class Circle extends Shape { double r; Circle(Circle o) { this.r = o.r; } @Override Circle copy() { return new Circle(this); } }
```

**Q: When is a shallow copy the right choice?**
When children are immutable (strings, records, value objects) or intentionally shared (flyweights, references to services/caches). Document it explicitly.

---

**Batch 18 done. `CoreJava.md` is complete.**
Say "continue" for Batch 19: `Java8AndAbove.md` (Java 9+ features, virtual threads, sum of evens, stream vs parallel stream, `CompletableFuture` service layer, product-team filter, deadlock, `finally` vs `finalize`, GC and `System.gc`, sorted map keys).
