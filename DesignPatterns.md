1. Need to understand when to use what design pattern.. Scenario might be given to assess what design pattern to use. For example - if you have been asked to implement the following method "public List<Flight> sortFlightsByCriteria(String criteria)" considering that criteria can be sort by time or distance, the approach should be used to deploy strategy design pattern. After that the interviewer would expect you to write the code for it. Practicing dry run for the use case would come in handy.

2. More often than not, you would be asked to come up with a use case where you have employed the design pattern. If you cant find it, you should try to put the relevant prompts in perplexity.ai or claud and come up with a credible answer. For many of the panelists, it comes as a red flag if you are not able to spot one or suggest one.

3. Common Design Patterns - Strategy, Factory, Abstract Factory, Builder, Adapter, Proxy,Delegate

4. Q21 Explain Singleton design pattern.
Q22 what is double null check in Singleton design pattern. (It was tricky question)
Q24 Suppose if one Singleton object is returning some object and if some modify that value, how to
resolve this problem. (It was tricky question)

5. Which design pattern will you use to inject dependency without using spring.
4) difference between Factory & abstract Factory Pattern. Disadvantages of Factory pattern over abstract factory?



---

# BATCH 20 — DesignPatterns.md: Strategy (`sortFlightsByCriteria`), Factory vs Abstract Factory, Builder, Adapter + Proxy + Delegate, DI Without Spring + Singleton (Mutable Return)
Follow-up answers are included inside each question (section 5). Singleton, double-checked locking and "why the null check" were answered in `CoreJava.md` Batch 18 Q4; Q5 below adds the mutable-return and DI parts only.
**Interview tip (from your notes):** always have one *real* use case per pattern from your own project (`PastProject-ExtremelyImportant.md`), and do a dry run on the whiteboard. Do not claim a pattern you cannot explain.

---

# Q1. Strategy Pattern: `public List<Flight> sortFlightsByCriteria(String criteria)`

## 1. Production Outage Scenario
**Flight search, Friday evening sale.** A new sort option "price" is added; deployment of the change breaks the *time* sort for all users and a typo in the criteria silently returns unsorted results.

- **Metrics:** search conversion down 9%, support tickets "results not sorted", 0 errors in logs; the method is a 300-line `if/else` ladder that grew a branch per release and has a `default:` that returns the list untouched.
- **Impact:** a bad sort order for ~2 hours, and every change touches the same risky method (open/closed violation).

## 2. Root Cause & Broken Code
```java
// BROKEN: the algorithm choice is hard-coded; every new criterion edits this method; unknown input is ignored; sorts the caller's list in place
public List<Flight> sortFlightsByCriteria(String criteria) {
    List<Flight> flights = repo.findAll();
    if (criteria.equals("time"))          Collections.sort(flights, (a, b) -> a.departure().compareTo(b.departure()));
    else if (criteria.equals("distance")) Collections.sort(flights, (a, b) -> a.km() - b.km());         // int subtraction overflow risk
    // "price"? typo "Time"? → silently returns unsorted
    return flights;
}
```

## 3. Staff-Level Fix
Define the algorithm family behind an interface, select it by key, keep the context ignorant of concrete strategies.
```java
public interface FlightSortStrategy extends Comparator<Flight> { String key(); }

public enum SortCriteria implements FlightSortStrategy {
    TIME("time")         { public int compare(Flight a, Flight b) { return a.departure().compareTo(b.departure()); } },
    DISTANCE("distance") { public int compare(Flight a, Flight b) { return Integer.compare(a.km(), b.km()); } },
    PRICE("price")       { public int compare(Flight a, Flight b) { return a.fare().compareTo(b.fare()); } };
    private final String key; SortCriteria(String k) { key = k; } public String key() { return key; }
    public static SortCriteria from(String s) {
        return Arrays.stream(values()).filter(c -> c.key.equalsIgnoreCase(s)).findFirst()
                .orElseThrow(() -> new IllegalArgumentException("Unsupported sort criteria: " + s));      // fail loudly
    }
}

public List<Flight> sortFlightsByCriteria(String criteria) {
    return repo.findAll().stream().sorted(SortCriteria.from(criteria)).toList();                          // no mutation of shared state
}
```
Open/closed with Spring: strategies as beans, picked from a map (no edit to the service when adding one):
```java
@Service class FlightSorter {
    private final Map<String, FlightSortStrategy> strategies;
    FlightSorter(List<FlightSortStrategy> all) { strategies = all.stream().collect(toMap(s -> s.key().toLowerCase(), identity())); }
    List<Flight> sort(List<Flight> in, String criteria) {
        var s = Optional.ofNullable(strategies.get(criteria.toLowerCase())).orElseThrow(() -> new IllegalArgumentException(criteria));
        return in.stream().sorted(s).toList();
    }
}
```
**Dry run:** `sort("distance")` on `[F1(900km), F2(300km), F3(600km)]` → `from("distance")` = DISTANCE → `Integer.compare` → `[F2, F3, F1]`. Tests:
```java
@Test void sortsByDistance() { assertEquals(List.of("F2","F3","F1"), ids(sorter.sort(flights, "distance"))); }
@Test void unknownCriteriaFails() { assertThrows(IllegalArgumentException.class, () -> sorter.sort(flights, "colour")); }
```

## 4. Concepts & Internals
**Strategy** (GoF behavioral): encapsulate interchangeable algorithms behind one interface; the **context** delegates to the chosen strategy at runtime. It replaces conditionals with polymorphism and honors **Open/Closed**. In Java 8+, a strategy is often just a lambda/`Comparator`/`Function`. Related: **State** (the object changes its own behavior), **Template Method** (inheritance-based variation), **Command**.
```
Client → Context(FlightSorter) → FlightSortStrategy ← TimeSort / DistanceSort / PriceSort
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** more types for trivial cases; clients must know which strategy to choose; with a small, stable set an `enum` or a `switch` expression is simpler.

**Q: How do you support multi-criteria (time then price) and descending order?**
Compose comparators: `SortCriteria.from("time").thenComparing(SortCriteria.from("price")).reversed()`; parse `"time,-price"` into a chain.
```java
Comparator<Flight> c = Arrays.stream(spec.split(",")).map(t -> t.startsWith("-") ? SortCriteria.from(t.substring(1)).reversed() : SortCriteria.from(t))
        .reduce(Comparator::thenComparing).orElseThrow();
```

**Q: Strategy vs Factory vs State?**
Strategy *chooses behavior* (how to sort); Factory *creates objects* (which class to instantiate); State changes behavior as the object's own state changes. A factory is often used to *pick* a strategy.

---

# Q2. Factory vs Abstract Factory; Disadvantages of Factory Over Abstract Factory

## 1. Production Outage Scenario
**Notification platform, region launch.** After adding the "EU" region, customers get **SMS from the India provider but email templates from the EU provider**, violating data-residency rules (a compliance incident).

- **Metrics:** audit finds 4% of EU notifications routed to a non-EU gateway; cause: independent `if (region==…)` factories for sender and template, one of them missed in the change.
- **Impact:** a GDPR incident, a regulatory report and a hotfix.

## 2. Root Cause & Broken Code
```java
// BROKEN: each product has its own factory with its own switch; families can get mixed
class SenderFactory   { static Sender   create(String region) { return switch (region) { case "IN" -> new IndiaSmsSender(); default -> new GlobalSender(); }; } }     // EU forgotten here
class TemplateFactory { static Template create(String region) { return switch (region) { case "IN" -> new IndiaTemplate(); case "EU" -> new EuTemplate(); default -> new GlobalTemplate(); }; } }
Sender s = SenderFactory.create(r); Template t = TemplateFactory.create(r);       // inconsistent combination possible
```

## 3. Staff-Level Fix
**Factory Method** (one product): choose the implementation by input.
```java
interface PaymentGateway { Receipt pay(Money m); }
final class GatewayFactory {
    static PaymentGateway of(String type) {
        return switch (type.toUpperCase()) {
            case "UPI"  -> new UpiGateway();
            case "CARD" -> new CardGateway();
            default -> throw new IllegalArgumentException("unknown gateway " + type);
        };
    }
}
```
**Abstract Factory** (a *family* of related products that must be used together): one factory per region creates a consistent set.
```java
interface NotificationFactory { Sender sender(); Template template(); Archiver archiver(); }     // the family
final class EuNotificationFactory implements NotificationFactory {
    public Sender sender()     { return new EuSender(); }
    public Template template() { return new EuTemplate(); }
    public Archiver archiver() { return new EuArchiver(); }                                      // all EU, guaranteed
}
final class InNotificationFactory implements NotificationFactory { /* IN versions */ }

@Service class NotificationService {
    private final Map<Region, NotificationFactory> factories;                                    // Spring injects all implementations
    void notify(User u, Event e) {
        NotificationFactory f = Optional.ofNullable(factories.get(u.region())).orElseThrow(() -> new IllegalStateException("no factory for " + u.region()));
        f.sender().send(u, f.template().render(e)); f.archiver().store(e);
    }
}
```
A test that every `Region` enum value has a factory prevents the original outage:
```java
@Test void everyRegionHasFactory() { for (Region r : Region.values()) assertNotNull(factories.get(r), r.name()); }
```

## 4. Concepts & Internals
| | **Factory (Method)** | **Abstract Factory** |
|---|---|---|
| Creates | **one** product type (a subclass chosen at runtime) | a **family** of related products |
| Structure | a method (static or overridable) returning an interface | an interface with several creation methods; concrete factories per family |
| Guarantee | none beyond the product | **consistency** of products in a family |
| Adding a new variant | add a class + one branch | add a concrete factory (all product classes of the family) |
| Adding a new product *type* | trivial | **hard**: change the interface and every concrete factory |
**Disadvantages of the (simple) Factory vs Abstract Factory:** (1) cannot guarantee related objects belong to the same family (the outage above); (2) the central `switch` violates Open/Closed (every new type edits it); (3) static factories are hard to mock/extend; (4) client code coupled to a type-string/enum. **Disadvantages of Abstract Factory:** more classes and indirection; adding a new product kind requires touching all factories. With Spring/DI, factories often become `Map<Key, Bean>` lookups or `@Conditional` beans.

## 5. Trade-offs & Follow-ups (with answers)
**Q: Real examples in the JDK/Spring?**
Factory method: `Calendar.getInstance()`, `List.of`, `NumberFormat.getInstance`, `BeanFactory.getBean`. Abstract factory: `DocumentBuilderFactory`, `javax.xml.transform.TransformerFactory`, JDBC `Connection` (creates `Statement`, `PreparedStatement` for one driver family), Spring `@Configuration` profile-specific bean sets.

**Q: How do you avoid the `switch` growing without edits (Open/Closed)?**
Self-registering strategy beans in a map keyed by type (see Q1), or `ServiceLoader`:
```java
ServiceLoader.load(PaymentGateway.class).stream().map(ServiceLoader.Provider::get).collect(toMap(PaymentGateway::type, identity()));
```

---

# Q3. Builder Pattern

## 1. Production Outage Scenario
**Loan service.** After a field was added to a 12-argument constructor, loan offers are issued with **interest rate and fee swapped**: both are `double`, so the compiler accepted it.

- **Metrics:** 1,100 loan offers with `processingFee=11.5` and `rate=2000`, customers' APR shows 200,000%, the compliance team blocks the product.
- **Impact:** an incorrect financial disclosure and a recall of offers.

## 2. Root Cause & Broken Code
```java
// BROKEN: telescoping constructor with same-typed args; mutable setters create half-built objects
new LoanOffer("L1", 500000, 11.5, 2000, 24, true, false, null, "IN", "RETAIL", 0, "X");   // which is rate? which is fee?
LoanOffer o = new LoanOffer(); o.setRate(11.5); /* threads may see o before setFee() and validation */
```

## 3. Staff-Level Fix
```java
public final class LoanOffer {
    private final String id; private final BigDecimal principal, ratePercent, fee; private final int months; private final Set<String> tags;
    private LoanOffer(Builder b) { id = b.id; principal = b.principal; ratePercent = b.ratePercent; fee = b.fee; months = b.months; tags = Set.copyOf(b.tags); }
    public static Builder builder() { return new Builder(); }
    public static final class Builder {
        private String id; private BigDecimal principal, ratePercent, fee = BigDecimal.ZERO; private int months; private final Set<String> tags = new HashSet<>();
        public Builder id(String v) { id = v; return this; }
        public Builder principal(BigDecimal v) { principal = v; return this; }
        public Builder ratePercent(BigDecimal v) { ratePercent = v; return this; }
        public Builder fee(BigDecimal v) { fee = v; return this; }
        public Builder months(int v) { months = v; return this; }
        public Builder tag(String t) { tags.add(t); return this; }
        public LoanOffer build() {
            Objects.requireNonNull(id, "id"); Objects.requireNonNull(principal, "principal"); Objects.requireNonNull(ratePercent, "rate");
            if (months <= 0) throw new IllegalStateException("months must be > 0");
            if (ratePercent.compareTo(BigDecimal.valueOf(60)) > 0) throw new IllegalStateException("rate unrealistic: " + ratePercent);   // invariants validated in one place
            return new LoanOffer(this);
        }
    }
}
LoanOffer o = LoanOffer.builder().id("L1").principal(new BigDecimal("500000")).ratePercent(new BigDecimal("11.5")).fee(new BigDecimal("2000")).months(24).build();   // named, readable
```
Lombok `@Builder` + `@Value` generate this; for records (Java 16+) use a compact constructor for validation plus a builder when there are many optional fields. Test: `assertThrows(IllegalStateException.class, () -> LoanOffer.builder().id("x").build());`.

## 4. Concepts & Internals
**Builder** (creational): separates **construction** of a complex object from its representation, enabling step-by-step creation, named optional parameters, validation at `build()`, and **immutable** results (the builder is the mutable staging area). Variants: fluent builders, step builders (type-state, compile-time ordering), `StringBuilder`, `Stream.Builder`, `HttpRequest.newBuilder()`, `Stream.builder()`. Copying mutable inputs inside the private constructor (`Set.copyOf`) keeps immutability.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** boilerplate (mitigated by Lombok/records), an extra object per construction, runtime (not compile-time) detection of missing required fields unless you use a step builder.

**Q: Builder vs telescoping constructors vs JavaBeans setters vs static factories?**
Telescoping: unreadable beyond ~4 params. JavaBeans: object is mutable/inconsistent during construction and not thread-safe. Static factory: good for few args or named intent (`Money.of`). Builder: best for many optional parameters and invariants.

**Q: How do you make required fields compile-time enforced?**
Step (type-state) builder:
```java
interface NeedsId { NeedsPrincipal id(String id); } interface NeedsPrincipal { OptionalSteps principal(BigDecimal p); } interface OptionalSteps { OptionalSteps months(int m); LoanOffer build(); }
```

---

# Q4. Adapter, Proxy and Delegate Patterns

## 1. Production Outage Scenario
**Integration with a new KYC vendor + cross-cutting concerns.** (a) The new vendor's SDK returns `VendorResult` with different field names and error codes; each service interprets them differently, causing inconsistent approvals. (b) A slow `ReportService` is called thousands of times; a developer pasted caching/auditing/timing code into 40 methods, and one copy forgot to release a lock.

- **Metrics:** 2% of KYC results mapped to the wrong status; `ReportService` p99 9 s with duplicated try/finally timing code in 40 places; a missed `finally` leaked a permit.
- **Impact:** wrong customer onboarding decisions and an hour-long freeze.

## 2. Root Cause & Broken Code
```java
// BROKEN (a): the vendor's types and error codes leak everywhere
VendorResult r = vendorSdk.verify(req);              // each caller interprets r.getCd() ("00","17",...) differently
// BROKEN (b): cross-cutting code duplicated in every method
public Report monthly() { long t = System.nanoTime(); lock.acquire(); try { audit(); return compute(); } finally { metrics.record(System.nanoTime() - t); } }   // × 40, one forgot release()
```

## 3. Staff-Level Fix
**Adapter**: convert an incompatible interface to the one your code expects (translate and isolate the vendor).
```java
public interface KycProvider { KycStatus verify(KycRequest req); }                       // OUR contract

final class VendorXKycAdapter implements KycProvider {
    private final VendorSdk sdk;
    public KycStatus verify(KycRequest req) {
        VendorResult r = sdk.verify(new VendorRequest(req.pan(), req.name()));           // translate input
        return switch (r.getCd()) {                                                      // translate output & errors in ONE place
            case "00" -> KycStatus.APPROVED; case "17" -> KycStatus.MANUAL_REVIEW; case "99" -> throw new KycUnavailableException();
            default -> KycStatus.REJECTED;
        };
    }
}
```
**Proxy**: same interface, controls access (caching, security, lazy loading, remote call, metrics) without changing the target.
```java
public interface ReportService { Report monthly(YearMonth m); }
final class CachingReportProxy implements ReportService {
    private final ReportService target; private final Cache<YearMonth, Report> cache = Caffeine.newBuilder().maximumSize(100).expireAfterWrite(Duration.ofMinutes(30)).build();
    public Report monthly(YearMonth m) { return cache.get(m, target::monthly); }
}
// Dynamic proxy (JDK): one handler for all methods
ReportService timed = (ReportService) Proxy.newProxyInstance(cl, new Class[]{ReportService.class}, (p, method, args) -> {
    long t = System.nanoTime(); try { return method.invoke(real, args); } catch (InvocationTargetException e) { throw e.getCause(); }
    finally { metrics.record(method.getName(), System.nanoTime() - t); } });
// Spring AOP does the same: @Cacheable, @Transactional, @Async, @Retryable are proxies
```
**Delegate**: an object hands a task to a helper object that does the work (composition instead of inheritance); callers only see the delegating object.
```java
final class ReportFacade implements ReportService {
    private final ReportService delegate;                                                // composition
    ReportFacade(ReportService d) { delegate = d; }
    public Report monthly(YearMonth m) { audit.log("monthly " + m); return delegate.monthly(m); }     // decorates/forwards
}
```

## 4. Concepts & Internals
| | **Adapter** | **Proxy** | **Decorator** | **Delegate/Facade** |
|---|---|---|---|---|
| Intent | make an incompatible interface fit | control access to the *same* interface | add behavior to the same interface (stackable) | forward/simplify; composition |
| Interface | **changes** (adapts A to B) | **same** | **same** | same or simplified |
Spring proxies: JDK dynamic proxy (interface-based) or CGLIB (subclass); consequences: **self-invocation bypasses the proxy** (`this.cached()` is not cached), `final`/private methods are not intercepted. Adapter examples: `Arrays.asList`, `InputStreamReader` (bytes→chars), `Collections.enumeration`; Proxy: `java.lang.reflect.Proxy`, Hibernate lazy entities, Feign clients.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** adapters add a layer and need contract tests with the vendor; proxies add indirection, hide latency (a remote proxy looks like a local call), and make debugging stack traces longer.

**Q: Why does `@Transactional`/`@Cacheable` not work when I call another method of the same class?**
The call goes through `this`, not the proxy. Fix: move the method to another bean, inject self (`@Lazy`), or use AspectJ weaving.
```java
@Service class A { @Autowired @Lazy A self; void outer() { self.cachedInner(); } @Cacheable("x") String cachedInner() { ... } }
```

**Q: Decorator vs Proxy?** Same structure; Decorator adds *responsibilities* (compression, logging) chosen by the client, Proxy controls *access* to the object (and usually creates/manages the real one).

---

# Q5. Dependency Injection Without Spring; Singleton Returning a Mutable Object

## 1. Production Outage Scenario
**Internal tool without a framework (a CLI / Lambda).** (a) Services are created with `new` inside other classes, so tests hit the production DB. (b) A shared `ConfigProvider` singleton returns its internal `List<String> allowedIps`; one caller adds a test IP and **everyone** now allows it, a security incident.

- **Metrics:** unit tests taking 90 s and writing to the real DB; audit log shows a non-whitelisted IP accepted after a code path called `getAllowedIps().add("0.0.0.0/0")`.
- **Impact:** a security exposure for a day; unreliable tests.

## 2. Root Cause & Broken Code
```java
// BROKEN (a): hard-wired dependency
class OrderService { private final OrderRepo repo = new JdbcOrderRepo("jdbc:prod..."); }          // cannot substitute in tests
// BROKEN (b): singleton leaks its mutable internal state
enum ConfigProvider { INSTANCE; private final List<String> allowedIps = new ArrayList<>(List.of("10.0.0.0/8"));
    public List<String> getAllowedIps() { return allowedIps; } }                                  // callers can mutate shared state
```

## 3. Staff-Level Fix
**(a) Constructor injection + a composition root (poor man's DI), with the pattern names: Dependency Injection / Inversion of Control, Factory/Builder for wiring, Service Locator (avoid).**
```java
class OrderService { private final OrderRepo repo; private final Clock clock;
    OrderService(OrderRepo repo, Clock clock) { this.repo = Objects.requireNonNull(repo); this.clock = clock; } }

public final class AppModule {                                                  // composition root: the ONLY place that calls `new` for services
    private final DataSource ds = createPool();
    private final OrderRepo repo = new JdbcOrderRepo(ds);
    public OrderService orderService() { return new OrderService(repo, Clock.systemUTC()); }
}
public static void main(String[] a) { new App(new AppModule().orderService()).run(); }
// Tests: new OrderService(new InMemoryOrderRepo(), Clock.fixed(...)): no framework needed
```
Alternatives without Spring: Dagger/Guice/Micronaut/Quarkus (compile-time DI), `ServiceLoader`, or functional wiring with `Supplier<T>`.
**(b) Protect the singleton's state:**
```java
public enum ConfigProvider { INSTANCE;
    private volatile List<String> allowedIps = List.of("10.0.0.0/8");                     // immutable value
    public List<String> getAllowedIps() { return allowedIps; }                             // safe: List.of is unmodifiable
    public void reload(List<String> fresh) { allowedIps = List.copyOf(fresh); }            // replace atomically, never mutate in place
}
// If the returned object is a mutable domain object: return a defensive copy or an unmodifiable view
public Settings settings() { return new Settings(settings); }                              // copy constructor
public Date created() { return new Date(created.getTime()); }                               // legacy mutable type
```
Test: `assertThrows(UnsupportedOperationException.class, () -> ConfigProvider.INSTANCE.getAllowedIps().add("x"));`

## 4. Concepts & Internals
**Singleton:** one instance per JVM/classloader (enum or holder idiom, see `CoreJava.md` Batch 18). A singleton is shared by many threads, so its state must be **immutable or properly synchronized**; returning internal mutable references breaks encapsulation (**defensive copy / unmodifiable view / immutable type**). `Collections.unmodifiableList` is a *view* (changes in the backing list show through) whereas `List.copyOf` is a true immutable copy. **Dependency Injection** = passing collaborators in rather than creating them; **constructor injection** makes dependencies explicit, final and testable.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** manual wiring grows with the app (use a DI library at scale); defensive copies cost allocation per call (choose immutable types to make copies free); singletons remain global state that complicates tests (prefer DI-managed singletons).

**Q: Singleton vs Spring `@Scope("singleton")`?**
A GoF singleton enforces one instance via the class itself (static); Spring's singleton scope is **one instance per container** (you can have several containers), without static access, easily replaced in tests.

**Q: Service Locator vs Dependency Injection?**
A locator is looked up (`Locator.get(Repo.class)`): hidden dependencies, global state. DI pushes dependencies in: explicit and testable. Prefer DI.

---

**Batch 20 done (Strategy, Factory vs Abstract Factory, Builder, Adapter/Proxy/Delegate, DI without Spring + singleton mutable return). `DesignPatterns.md` is complete.**
Say "continue" for Batch 21: `build.md` (Maven: `dependencyManagement` vs `dependencies`, internal repository, parent POM, forcing transitive versions) and `Monitoring` (Prometheus/Grafana, what to do when a production node goes down).
