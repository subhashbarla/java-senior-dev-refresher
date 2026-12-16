Project Architecture

In Project what are moduled you have worked and explain me the the chalenges you faced.

Asked to draw a architecture for a project (lets say given 3 microservices and a UI component). What components you will have?

How do you optimise project from non-functions requirement.

They asked questions related to project and which is mentioned in my resume,
 like you have mentioned multithreading can you give me scenario how you have used in your project

 The discussion was primarily centered on my past experiences and projects, with both interviewers delving deeply into my contributions. The focus areas included the design, architecture, security (both service and application level), and the performance of the services I had worked on.

I was asked numerous questions about AWS, covering topics such as infrastructure, VPC, IAM roles, best practices, and trade-offs involved in decision-making.

There was also a significant emphasis on API performance, including monitoring, best practices, and debugging in production environments. This included discussions on tools and techniques like thread dumps, VisualVM, and JProfiler.







---

# BATCH 13 (part 2) — PastProject-ExtremelyImportant.md: Project Architecture + Challenges, Drawing an Architecture (3 Microservices + UI), Optimizing for Non-Functional Requirements
**How to use this file:** these questions are about *your* project, so the answers below are **frameworks plus a worked example**. Replace the example facts with your real ones. Use real numbers you can defend, say "I" for what you did and "we" for what the team did, and **do not claim anything you did not do**: Staff-level interviewers probe every sentence ("why that? what would you change? what broke?").
Still to come in this file (next batches): the multithreading scenario from your project, AWS (VPC, IAM roles, best practices, trade-offs), service and application-level security, API performance monitoring and production debugging (thread dumps, VisualVM, JProfiler). Then `Design.md` (music player, library management) and the remaining files (`CoreJava.md`, `Java8AndAbove.md`, `MultiThreading`, `Coding.md`, `DSA.md`, `DesignPatterns.md`, `build.md`, `Monitoring`).

---

# Q1. Explain Your Project Architecture, the Modules You Worked On, and the Challenges You Faced

## 1. Production Outage Scenario (the "challenge story" the interviewer is fishing for)
Prepare **2–3 incident stories** from your real work. This one is the shape of a strong answer:

**Order platform, peak sale day.** Checkout p99 went from 250 ms to 12 s and 9% of orders failed. Alerts: SLO burn-rate page, `hikaricp_connections_pending` > 100, Kafka consumer lag growing on `order-events`.
- **Root cause:** a new "recommendations" call inside the order transaction (synchronous, no timeout) exhausted the DB connection pool, which made every endpoint slow.
- **My role:** I led the diagnosis (thread dumps showed 180 threads waiting for a connection), the rollback, and the permanent fix.
- **Result:** moved the call out of the transaction and behind a circuit breaker with a 300 ms timeout, added a pool-saturation alert, and added a load test to the pipeline. p99 returned to 220 ms, and we survived the next sale at 3× the traffic.

## 2. Root Cause & Broken Code (what the weak version of the answer looks like)
Weak answers are a list of technologies ("Spring Boot, Kafka, AWS") with no *why*, no numbers, no failures, and no personal ownership.
```
WEAK: "It's a microservices project using Spring Boot, MySQL, Kafka and AWS. I developed REST APIs and fixed bugs."
```
Problems: no business context, no scale, no decisions or trade-offs, no challenges, nothing the interviewer can dig into.

## 3. Staff-Level Fix: the answer template (3–4 minutes, then let them drill)
**1) Context (30 s):** the business problem, users, and scale. *"An e-commerce order platform: 2M orders/month, peak 1,200 orders/min, 99.9% availability target, a team of 8 across 3 services."*
**2) Architecture (60–90 s):** draw it (see Q2). Name the **components, the data stores, how they communicate (sync vs async) and why**. *"Orders, Inventory and Payment services behind an API gateway; each owns its Postgres schema; events through Kafka with the outbox pattern; Redis for hot reads; deployed on EKS across 3 AZs; OpenTelemetry + Prometheus + ELK for observability."*
**3) Your modules (30 s):** *what you owned end to end*, in terms of outcomes. *"I owned the Order service and the payment saga: API design, idempotency, the outbox publisher, and its resilience configuration."*
**4) Challenges (the core, 60–90 s each):** use **STAR** with metrics: **S**ituation, **T**ask, **A**ction (technical depth: what you evaluated and rejected), **R**esult (numbers), plus **what you would do differently**.
**5) Close:** what you learned, and a pointer to something you want them to ask about.

**A worked example of a challenge (technical depth the interviewer can probe):**
```java
// Challenge: duplicate charges when clients retried POST /orders on mobile networks
// Action: idempotency key + unique constraint + stored response (see spring Batch 6 QB), with the saga for payment
@PostMapping("/orders")
ResponseEntity<OrderResponse> place(@RequestHeader("Idempotency-Key") String key, @Valid @RequestBody PlaceOrder cmd) {
    return ResponseEntity.accepted().body(orders.place(key, cmd));       // replay-safe
}
```
**Pick challenges from these families** (you probably have lived at least three of them):
| Family | Example challenge | Typical technical answer |
|---|---|---|
| Performance | Slow endpoint/DB, p99 spikes | Profiling, N+1 fix, indexes, caching, connection pool sizing |
| Reliability | Cascading failure, retry storms | Timeouts, circuit breakers, bulkheads, backpressure |
| Data consistency | Duplicates, lost updates, inconsistent state across services | Idempotency, outbox, saga, optimistic locking |
| Scale | Hot partitions, consumer lag, DB limits | Partitioning, sharding keys, autoscaling on lag, read replicas |
| Migration | Monolith → services, Java 8 → 17/21, Boot 2 → 3 | Strangler fig, expand/contract, feature flags, canary |
| Security | Token leak, IDOR, secrets in config | Authz at data level, rotation, least privilege |
| Delivery/Ops | Flaky releases, slow builds, no observability | CI/CD gating, canary + rollback, SLO-based alerts |
| Team/People | Conflicting priorities, unclear ownership | RFCs, ADRs, written trade-off analysis |

## 4. Concepts & Internals: what interviewers evaluate
- **Ownership and depth:** can you explain *every box* in your diagram and what happens when it fails?
- **Decision-making:** *why* Kafka rather than SQS, *why* a saga rather than 2PC, *why* Postgres rather than DynamoDB (name the alternatives you rejected and the evidence). Use **ADRs** (architecture decision records): context, options, decision, consequences.
- **Trade-offs and honesty:** every design has a cost; stating it signals seniority.
- **Metrics:** latency percentiles, throughput, error rate, availability, cost, deployment frequency, MTTR.
- **Quality of the incident narrative:** detection → mitigation → root cause → fix → prevention (blameless).

Typical drill-down questions to rehearse: *"What was the biggest mistake in that design?" "How did you test it?" "What happens if Kafka is down for an hour?" "How did you handle schema changes?" "What would you change with hindsight?" "How did you measure that the fix worked?"*

## 5. Trade-offs & Follow-ups (with answers)
- **Cost of this approach:** preparation time, and over-rehearsed answers sound scripted. Keep a *backup* detail for each claim, and be ready to go one level deeper than you planned.

**Q: "You say you led the design. What alternative did you reject, and why?"**
A strong answer names a real alternative, the decision criteria, and evidence. Template: *"We considered 2PC/XA, an orchestrated saga, and choreography. 2PC was out because Kafka and the payment API do not support XA and a coordinator is a SPOF. Choreography was simpler at first, but the payment flow had compensation and timeouts, and tracing a choreographed flow across 4 services was painful in a spike. We chose orchestration with persisted saga state, and accepted the cost of owning the orchestrator."* Mention what you would revisit (for example, "at 10× scale I would move the orchestrator to Temporal/Step Functions").

**Q: "What was your worst production incident, and what changed afterwards?"**
Structure: impact (users, money, duration) → detection (who noticed first: alert or customer?) → mitigation (what you did in the first 10 minutes: rollback, flag, scale) → root cause (technical + process) → corrective actions (code, alerts, tests, runbooks) with owners → what you personally changed. Never blame individuals; show that *systemic* fixes followed, such as a pool-saturation alert, a query-count test, a canary stage in the pipeline.
```yaml
# example "what changed afterwards": an SLO-based alert replacing a CPU alert
- alert: CheckoutErrorBudgetBurn
  expr: (sum(rate(http_server_requests_seconds_count{uri="/orders",status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count{uri="/orders"}[5m]))) > (14.4 * 0.001)
  for: 5m
  labels: { severity: page }
```

---

# Q2. Draw an Architecture for a Project: 3 Microservices and a UI Component. What Components Do You Have?

## 1. Production Outage Scenario
**Launch week of a product built as "UI + 3 services" (Orders, Inventory, Payments), where the single-page UI calls each service directly.**
- **Symptoms:** the product page makes **7 browser→service calls** (slow on mobile, p95 3.8 s). A CORS misconfiguration on one service breaks checkout in Safari only. A token with broad scope is accepted by all three services (the confused deputy). When `payments` is slow, the whole page hangs because the UI waits on it. Every service team re-implemented rate limiting and auth differently, and one forgot.
- **Metrics:** mobile conversion falls 22%, `4xx` spikes from CORS preflights, and a security review blocks launch.

## 2. Root Cause & Broken Code
Missing **edge and cross-cutting infrastructure**: no single entry point, no composition layer, no consistent security, no resilience policy, and no observability across services.
```
UI (SPA) ──────► orders-svc      (own login handling)
   │  ├────────► inventory-svc   (CORS config differs)
   │  └────────► payments-svc    (public IP, no rate limit)
   └─ every service ─► one shared database (!)
```

## 3. Staff-Level Fix: the architecture and the components
```
                         ┌──────────────────────────────── Observability ────────────────────────────────┐
                         │  OpenTelemetry → Collector → Tempo/Jaeger │ Prometheus/Grafana │ ELK/Loki     │
                         └────────────────────────────────────────────────────────────────────────────────┘
 Users ──► DNS (Route 53) ──► CDN + WAF (CloudFront)
                               │  static assets                     │ /api/*
                               ▼                                    ▼
                      UI SPA (S3 + CloudFront)           API Gateway / BFF  (TLS, JWT validation, rate limit, routing, CORS, request id)
                                                                    │  ↑ validates tokens against the IdP (OIDC: Keycloak/Cognito/Okta)
                    ┌───────────────────────────────────────────────┼──────────────────────────────────────────┐
                    ▼                                               ▼                                          ▼
             Orders service                                  Inventory service                          Payments service
             (Spring Boot, K8s pods ×N)                      (Spring Boot)                              (Spring Boot, PCI-isolated)
               │   │                                           │   │                                       │   │
          Orders DB  └──outbox──┐                         Inventory DB └──outbox──┐                    Payments DB └──outbox──┐
          (Postgres)            ▼                         (Postgres/DynamoDB)     ▼                    (Postgres)              ▼
                         ┌────────────────────────── Event backbone: Kafka (MSK) / SNS+SQS ───────────────────────────┐
                         └──────── OrderPlaced · InventoryReserved · PaymentSucceeded · …  (+ DLQ per consumer) ───────┘
   Shared platform: Redis (cache, rate-limit counters, idempotency), Secrets Manager/Vault, Config (GitOps/Config Server),
                    Service discovery (K8s DNS), Container platform (EKS, HPA/KEDA, 3 AZs), CI/CD (build → test → scan → canary → promote)
```
**Request flow (place an order):** UI → Gateway (authenticate, rate limit) → **Orders** (validates, writes order `PENDING` + outbox in one transaction, returns `202` with the order id) → outbox relay publishes `OrderPlaced` → **Inventory** reserves stock and publishes `InventoryReserved` → **Payments** charges (idempotent) and publishes `PaymentSucceeded/Failed` → Orders confirms or cancels (saga with compensation; see `microservices.md` Batch 11 QA) → UI polls or receives an SSE/WebSocket update.
**Read flow (product page):** UI → Gateway/BFF → parallel calls (with per-call timeouts) to Orders/Inventory (or a precomputed read model in Redis) → one aggregated response.
```yaml
# Gateway route + resilience for each service (see microservices.md Batch 11 QB)
- id: orders  uri: lb://orders  predicates: [ "Path=/api/orders/**" ]
  filters: [ { name: CircuitBreaker, args: { name: orders, fallbackUri: "forward:/fallback" } }, { name: RequestRateLimiter, args: {...} } ]
```
```java
// BFF composition with timeouts and graceful degradation
CompletableFuture<Product> p = supplyAsync(() -> catalog.get(id), io).orTimeout(400, MILLISECONDS);
CompletableFuture<Stock>   s = supplyAsync(() -> inventory.get(id), io).orTimeout(400, MILLISECONDS).exceptionally(e -> Stock.unknown());
return p.thenCombine(s, ProductView::of).join();
```

## 4. Concepts & Internals: what each component is for (the checklist to say out loud)
| Component | Purpose | Notes |
|---|---|---|
| **UI (SPA/MPA)** | User experience | Static hosting + CDN; calls the **gateway only**; no secrets; tokens via a BFF/OIDC (`microservices.md` Batch 13 QA) |
| **CDN + WAF** | Caching, DDoS and OWASP filtering, TLS | CloudFront + AWS WAF |
| **API Gateway / BFF** | Single entry: routing, authn, rate limiting, CORS, aggregation | Keep thin (Batch 11 QB) |
| **Identity Provider** | OIDC/OAuth2 (login, MFA, tokens) | Keycloak/Cognito/Okta; services are *resource servers* |
| **Microservices** (Orders, Inventory, Payments) | One bounded context each, **own database**, independently deployable | Stateless, 12-factor, health probes |
| **Databases** | Per-service stores matched to access patterns | Postgres for transactional; DynamoDB/Redis for key-value/hot data |
| **Messaging / event backbone** | Async integration, decoupling, buffering | Kafka/SQS/SNS + **outbox**, idempotent consumers, DLQs |
| **Cache** | Latency and DB offload | Redis/Caffeine; TTL + jitter + stampede control |
| **Config & secrets** | Externalized config, rotation | GitOps/Config Server, Secrets Manager/Vault |
| **Service discovery & LB** | Locate and balance instances | K8s Services/DNS, ALB/NLB, mesh optionally |
| **Resilience layer** | Timeouts, retries, circuit breakers, bulkheads | Resilience4j, mesh policies |
| **Observability** | Logs, metrics, traces, alerts, SLOs | ELK/Loki, Prometheus/Grafana, OTel |
| **CI/CD & IaC** | Repeatable, safe delivery | Pipeline with tests, scans, canary/blue-green, Terraform |
| **Security** | Defense in depth | TLS/mTLS, least-privilege IAM/DB users, network policies, SAST/DAST, dependency scanning |
**Sync vs async rule used here:** synchronous only where the caller needs the answer to respond (reads, validation); everything else is event-driven (`NoSql.md` Batch 9 QC).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** this is a significant platform (gateway, broker, observability, IdP) for three services. For a small team a **modular monolith + one database + a queue** may be the right start. The event-driven design brings eventual consistency, duplicates, and debugging complexity; the gateway is a critical path that needs HA; and per-service databases complicate reporting.

**Q: The interviewer says "draw it for 3 microservices and a UI". What do you ask *before* drawing?**
Clarify requirements first, because the architecture follows them: (1) **Functional scope and domain boundaries:** what do the 3 services own, and what are the key user journeys? (2) **Scale:** users, requests per second, data volume, growth. (3) **Non-functional requirements:** availability (99.9%?), latency targets, consistency needs (can an order be eventually confirmed?), RPO/RTO, compliance (PCI, GDPR), multi-region? (4) **Team and constraints:** team size, existing cloud/skills, budget, timelines. (5) **Integration:** third parties, sync vs async expectations. Then state assumptions explicitly ("I'll assume 500 rps peak, 99.9%, single region with 3 AZs"), draw the **simplest design that meets them**, call out the **top 3 risks** and the trade-offs, and offer evolution paths ("if we need multi-region we would add...").

**Q: Where would you put authentication and authorization in this design, and where not?**
**Authentication** at the edge (the gateway validates the JWT: signature, issuer, expiry; rejects early, offloads services) *and* each service still validates the token as a resource server (defense in depth, zero-trust: do not trust the network). **Authorization** at the service where the data lives (ownership/tenant checks, scopes): the gateway can do coarse route-level checks only. Service-to-service calls use mTLS plus exchanged or client-credentials tokens with narrow audiences. Secrets in a secret manager, DB users per service with least privilege, and security groups/network policies so only the gateway can reach the services.
```java
http.authorizeHttpRequests(a -> a.requestMatchers(POST, "/orders").hasAuthority("SCOPE_orders.write").anyRequest().denyAll())
    .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));        // every service validates; the gateway validates too
```

---

# Q3. How Do You Optimize a Project for Non-Functional Requirements?

## 1. Production Outage Scenario
**Product requirement: "the site must be fast and always available."** Nothing more specific.
- **Black Friday:** p99 climbs to 9 s, error rate 6%, and the team argues for 3 hours about whether this is "an outage" because nobody defined what "fast" means. The post-mortem finds no load test, no capacity model, no SLOs, alerts only on CPU, and no way to tell whether a fix worked.
- **Impact:** lost revenue, and an unfocused scramble (random optimizations: more pods, a bigger DB, a new cache) with no measured effect.

## 2. Root Cause & Broken Code
Non-functional requirements (NFRs) were vague, unmeasured and untested; optimization was guesswork.
```yaml
# BROKEN "NFR": a wish, not a requirement
nfr: "System should be fast, secure and highly available"
alerts: [ "CPU > 80%" ]
```

## 3. Staff-Level Fix: make NFRs measurable, then optimize the bottleneck, systematically
**Step 1: write NFRs as testable targets (SLIs/SLOs):**
| NFR | Measurable target (example) |
|---|---|
| Performance | `POST /orders` p95 < 300 ms, p99 < 800 ms at 1,200 rps |
| Availability | 99.9% monthly (43 min error budget), measured as successful responses / total |
| Scalability | Linear to 3× peak by adding pods; no single shared bottleneck |
| Reliability | No data loss (RPO 0 for orders), RTO < 15 min, graceful degradation when recommendations fail |
| Security | OWASP ASVS L2, no critical CVEs > 7 days, all data encrypted in transit/at rest |
| Observability | 100% requests traced with ids, an alert for every SLO, runbooks linked |
| Maintainability | Build < 10 min, deploy < 15 min, change failure rate < 15%, test coverage on critical paths |
| Cost | < $X per 1,000 orders |
**Step 2: measure (a baseline) with a load test that mirrors production traffic:**
```javascript
// k6: realistic mix, ramping arrival rate, thresholds = the SLO. The build fails when the budget is exceeded.
import http from 'k6/http'; import { check } from 'k6';
export const options = {
  scenarios: { peak: { executor: 'ramping-arrival-rate', startRate: 100, timeUnit: '1s', preAllocatedVUs: 500, maxVUs: 3000,
                       stages: [{ target: 600, duration: '5m' }, { target: 1200, duration: '10m' }, { target: 1800, duration: '5m' }] } },   // up to 1.5× peak
  thresholds: { http_req_duration: ['p(95)<300', 'p(99)<800'], http_req_failed: ['rate<0.001'] },
};
export default function () {
  const r = http.post(`${__ENV.BASE}/api/orders`, JSON.stringify(order()), { headers: { 'Content-Type': 'application/json', 'Idempotency-Key': uuid() } });
  check(r, { 'accepted': (x) => x.status === 202 });
}
```
**Step 3: find the bottleneck, not the cheapest thing to scale** (USE per resource, RED per service; profiler/traces). Apply the optimization ladder and **re-measure after each change**:
1. **Fix the algorithm/queries:** N+1, indexes, projections, batching (`Database.md` Batch 8), remove work from the request path.
2. **Cache** hot reads (Caffeine + Redis, TTL jitter, stampede control: `spring` Q34), HTTP caching/CDN.
3. **Go asynchronous** for non-critical work (queue it: outbox → Kafka/SQS), return `202`.
4. **Right-size pools and threads** (Hikari, HTTP clients, Tomcat/virtual threads) using Little's law: `concurrency = throughput × latency`.
5. **JVM and container tuning:** heap ≈ 65% of the limit, GC choice (G1/ZGC), AppCDS for startup, avoid CPU throttling.
6. **Scale out** stateless services (HPA on in-flight requests/lag), then the data tier (replicas → partitioning → sharding).
7. **Resilience:** timeouts, circuit breakers, bulkheads, load shedding, graceful degradation, so overload degrades instead of collapsing.
8. **Cost optimization last:** right-size, Spot/Graviton, autoscaling floors, storage tiering, log sampling.
```java
// capacity check from Little's law, run as a test or a spreadsheet
// 1,200 rps × 0.25 s avg latency = 300 concurrent requests → with 100 Tomcat threads/pod ⇒ ≥ 3 pods + 50% headroom ⇒ 5 pods
// DB: 300 concurrent × 40% touching DB = 120 connections ⇒ pool 12/pod × 10 pods = 120 (≤ 80% of max_connections)
```
**Step 4: protect the targets in production with SLO alerts (burn rate), not resource alerts:**
```yaml
# Prometheus: multi-window burn-rate alert for a 99.9% SLO (page when the 30-day budget would be gone in ~2 days)
- alert: OrdersAvailabilityBurnRate
  expr: |
    (sum(rate(http_server_requests_seconds_count{uri="/orders",status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count{uri="/orders"}[5m])) > (14.4 * 0.001))
    and
    (sum(rate(http_server_requests_seconds_count{uri="/orders",status=~"5.."}[1h])) / sum(rate(http_server_requests_seconds_count{uri="/orders"}[1h])) > (14.4 * 0.001))
  labels: { severity: page }
- alert: OrdersLatencyP99
  expr: histogram_quantile(0.99, sum by (le) (rate(http_server_requests_seconds_bucket{uri="/orders"}[5m]))) > 0.8
  for: 10m
```
**Step 5: make it a habit:** a performance budget in CI (the k6 thresholds above on every release candidate), canary releases with automatic rollback on SLO regression, capacity reviews before known peaks (game days), and a **chaos/failure test** of each dependency.

## 4. Concepts & Internals
- **Functional vs non-functional:** functional = *what* the system does; NFRs (quality attributes) = *how well*: performance, scalability, availability, reliability, security, maintainability, observability, usability, portability, cost.
- **SLI / SLO / SLA / error budget:** SLI = a measured indicator (successful-request ratio); SLO = the internal target (99.9%); SLA = the contract with consequences; **error budget** = `1 − SLO` (43.2 min/month at 99.9%). Spend it on releases; if burned, freeze features and fix reliability.
- **Latency percentiles:** averages hide tail latency. p99 matters because a page that makes 20 backend calls hits a p99 outlier in ~18% of page loads (`1 − 0.99²⁰`).
- **Amdahl's law and the bottleneck principle:** speeding up a part that is 10% of the time yields at most a 10% gain, so measure first. **Little's law:** `L = λ × W`.
- **Throughput vs latency, and queueing:** utilization above ~70–80% makes latency grow nonlinearly (queueing theory), so keep headroom.
- **Availability math:** serial dependencies multiply (`0.999 × 0.999 × 0.999 ≈ 99.7%`), redundancy across AZs raises it, and graceful degradation avoids hard dependencies.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** every NFR competes with the others and with delivery speed: higher availability costs money (multi-AZ, multi-region), stronger consistency costs latency, more security adds friction, caching adds staleness, and load testing/observability need engineering time. The skill is *choosing explicit targets per feature* (a payment needs 99.99%, a recommendation widget 99%) instead of maximizing everything.

**Q: How do you choose and defend an SLO, and what do you do when the error budget is exhausted?**
Start from **user-visible journeys** (checkout, search) and **historical data**: measure the current SLI for a month, pick an SLO slightly **below what users already tolerate and you can sustain** (not 100%), and review with product (cost vs value of each extra nine: 99.9% → 99.99% means 43 min → 4.3 min of monthly downtime and typically multi-region active-active). Alert on **burn rate** (above) rather than on instantaneous blips. When the budget is exhausted: pause risky releases, prioritize reliability work (the top contributors from the post-mortems), run a postmortem on the biggest burns, and only resume when the budget recovers. Document it in an error-budget policy agreed by engineering and product *in advance*.

**Q: How do you find the bottleneck during a load test? Walk through a concrete case.**
Run the test at increasing load and watch where latency "knees" upward. Then check, in order: (1) **client/load generator saturation** (so the test itself is valid), (2) **app CPU/throttling and GC** (`container_cpu_cfs_throttled_*`, GC logs), (3) **thread pools and queues** (Tomcat busy threads, executor queue length), (4) **connection pools** (`hikaricp_connections_pending`, HTTP client leases), (5) **downstream latency** (trace spans, circuit breaker metrics), (6) **the database** (`pg_stat_statements`, lock waits, CPU, IOPS, replica lag). Example outcome: at 800 rps the p99 jumps; CPU is 40%, but `hikaricp_connections_pending` is 60 and traces show 70% of time waiting for a connection, so the fix is to shorten transactions (remove a remote call from the transaction) and tune the pool, *not* to add pods (which would multiply the connections and overload the DB).
```bash
# during the test: the four numbers to watch, per pod
kubectl top pod -l app=orders
curl -s :8080/actuator/prometheus | egrep 'hikaricp_connections_(active|pending)|tomcat_threads_busy|jvm_gc_pause_seconds_max'
```

---

**Batch 13 done: `microservices.md` is complete, and `PastProject-ExtremelyImportant.md` has Q1–Q3 (architecture + challenges framework, 3 microservices + UI diagram, NFR optimization).**
Say "continue" for Batch 14: the remaining `PastProject` items: the multithreading scenario from your project, AWS (VPC, IAM roles, best practices, trade-offs), service-level and application-level security, and API performance monitoring/production debugging with thread dumps, VisualVM and JProfiler. After that: `Design.md` (music system, library management with pseudo code), then `CoreJava.md`, `Java8AndAbove.md`, `MultiThreading`, `Coding.md`, `DSA.md`, `DesignPatterns.md`, `build.md`, and `Monitoring`.


---

# BATCH 14 — PastProject-ExtremelyImportant.md: Multithreading Scenario, AWS (VPC/IAM/Best Practices/Trade-offs), Service + Application Security, API Performance Monitoring & Production Debugging
Frameworks plus worked examples: replace with your real project facts. Follow-up answers are included inside each question (section 5).
Still to come after this batch: `Design.md`, then `CoreJava.md`, `Java8AndAbove.md`, `MultiThreading`, `Coding.md`, `DSA.md`, `DesignPatterns.md`, `build.md`, `Monitoring`.

---

# Q4. "You Mentioned Multithreading on Your Resume: Give Me a Scenario of How You Used It in Your Project"

## 1. Production Outage Scenario
**Reporting endpoint, Tuesday 10:00.** `GET /dashboard` fans out to 20 downstream services in parallel with `parallelStream()` (and `CompletableFuture.supplyAsync` with no executor). It worked in staging (16 cores).

- **Metrics:** in production (pods limited to **2 vCPU**) p99 goes from 400 ms to 22 s. The pod CPU is at 8%. Other, unrelated features also slow down: a nightly `parallelStream` aggregation and the cache-warmer stall during the day.
- **Thread dump:** all `ForkJoinPool.commonPool-worker-1` threads (just **one** worker) are blocked in `SocketInputStream.read`. Elsewhere a different service using `Executors.newCachedThreadPool()` hit `OutOfMemoryError: unable to create native thread` after a traffic spike (11,000 threads).

## 2. Root Cause & Broken Code
- `parallelStream()` and `CompletableFuture.supplyAsync(supplier)` use the **JVM-wide `ForkJoinPool.commonPool()`**, sized `availableProcessors() − 1`. It is meant for **CPU-bound, non-blocking** tasks. With 2 vCPUs the pool has **1 worker**, so 20 blocking HTTP calls ran *serially*, and every other user of the common pool was starved.
- `newCachedThreadPool()` creates an **unbounded number of threads**, so a spike creates thousands of them (memory + context switching), and then OOM.
```java
// BROKEN
List<Widget> widgets = services.parallelStream()                           // common pool: 1 worker on a 2-vCPU container
        .map(s -> s.fetchWidget(userId))                                    // blocking HTTP, no timeout
        .toList();

ExecutorService pool = Executors.newCachedThreadPool();                     // unbounded threads
Future<Report> f = pool.submit(() -> buildReport(id));                      // no timeout on f.get(), exceptions swallowed in the Future
```

## 3. Staff-Level Fix
**A bounded, named, dedicated executor per kind of work, timeouts on every wait, and explicit failure handling.**
```java
@Configuration
class ExecutorConfig {
    @Bean(destroyMethod = "shutdown")
    ThreadPoolExecutor widgetExecutor() {
        var tp = new ThreadPoolExecutor(
            16, 32,                                                           // core, max (I/O-bound work: more threads than cores)
            60, TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(200),                                    // BOUNDED queue = back-pressure
            Thread.ofPlatform().name("widget-", 0).daemon(false).factory(),   // named threads show up in dumps (Java 21)
            new ThreadPoolExecutor.CallerRunsPolicy());                       // when saturated, slow the caller instead of dropping/exploding
        tp.allowCoreThreadTimeOut(true);
        return tp;
    }
}

@Service
class DashboardService {
    private final ThreadPoolExecutor ex; private final List<WidgetClient> clients;

    Dashboard build(String userId) {
        List<CompletableFuture<Widget>> futures = clients.stream()
            .map(c -> CompletableFuture.supplyAsync(() -> c.fetch(userId), ex)           // explicit executor, never the common pool for I/O
                      .orTimeout(500, TimeUnit.MILLISECONDS)                              // per-call budget
                      .exceptionally(t -> { metrics.counter("widget.failed", "w", c.name()).increment(); return Widget.unavailable(c.name()); }))   // partial results
            .toList();
        CompletableFuture.allOf(futures.toArray(CompletableFuture[]::new)).orTimeout(800, TimeUnit.MILLISECONDS).exceptionally(t -> null).join();   // overall deadline
        return new Dashboard(futures.stream().map(f -> f.getNow(Widget.timedOut())).toList());
    }
}
```
**`@Async` with a configured pool, and context propagation:**
```java
@Bean TaskExecutor asyncExecutor() {
    var e = new ThreadPoolTaskExecutor(); e.setCorePoolSize(8); e.setMaxPoolSize(16); e.setQueueCapacity(500); e.setThreadNamePrefix("async-");
    e.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy()); e.setTaskDecorator(new ContextPropagatingTaskDecorator()); e.initialize(); return e;
}
@Async("asyncExecutor") public CompletableFuture<Void> sendEmail(Mail m) { ...; return completedFuture(null); }
```
**Thread-safety fixes that usually accompany this story:**
```java
// shared mutable state: use the right primitive
private final LongAdder hits = new LongAdder();                         // contended counter
private final ConcurrentHashMap<String, Quote> cache = new ConcurrentHashMap<>();
private volatile Config config;                                         // safe publication of an immutable snapshot, replaced atomically
private final ReentrantLock lock = new ReentrantLock();                 // explicit lock with tryLock(timeout) to avoid deadlocks
```
**Java 21 alternative for blocking I/O fan-out: virtual threads** (cheap threads that park on blocking I/O):
```java
try (var vt = Executors.newVirtualThreadPerTaskExecutor()) {            // final in Java 21
    var futures = clients.stream().map(c -> vt.submit(() -> c.fetch(userId))).toList();
    // still bound concurrency per downstream (Semaphore/bulkhead), still set timeouts
}
```

## 4. Concepts & Internals
- **`ThreadPoolExecutor` task flow:** a new task goes to a **new thread while `poolSize < corePoolSize`**; else it is **queued**; only when the queue is **full** does the pool grow up to `maximumPoolSize`; when both are full the **rejection policy** applies (`Abort` throws, `CallerRuns` runs on the caller's thread, `Discard`, `DiscardOldest`). With an **unbounded** queue (`newFixedThreadPool`) the pool never exceeds `core` and the queue can grow until OOM; with a `SynchronousQueue` (`newCachedThreadPool`) it spawns threads without limit.
- **ForkJoinPool/common pool:** work-stealing, for divide-and-conquer CPU work. Blocking inside it starves it (use `ManagedBlocker` or a separate executor).
- **Java Memory Model:** *happens-before* edges (`synchronized`, `volatile`, `Lock`, `Thread.start/join`, concurrent collections, `final` fields) make writes visible across threads. `volatile` gives visibility and ordering for a single variable but **not atomicity** of `count++` (use `AtomicInteger`/`LongAdder`). Check-then-act and read-modify-write sequences need atomic operations or locks.
- **Failure modes:** race conditions, **deadlock** (circular lock waits), **livelock**, **starvation**, thread leaks, pool exhaustion, lost exceptions in futures/`Runnable`s, and `ThreadLocal` leakage on pooled threads (always `remove()`).
- **Virtual threads (Java 21):** user-mode threads scheduled on a small pool of carrier (platform) threads; blocking calls unmount them. They make "thread per request" cheap, but do **not** raise the limits of downstream pools; `synchronized` blocking pins the carrier (before JDK 24).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** more concurrency means more complexity (visibility bugs, deadlocks, non-determinism, harder debugging and tests), more load on downstreams, and context-switch/memory overhead. Bounded queues and `CallerRuns` trade throughput for stability (callers slow down). Timeouts and partial results trade completeness for latency.

**Q: How do you size a thread pool?**
- **CPU-bound** work: `threads ≈ cores` (or `cores + 1`).
- **I/O-bound** work: `threads ≈ cores × targetUtilization × (1 + waitTime / computeTime)`. Example: 4 cores, 80% target, 50 ms waiting on I/O and 5 ms of CPU → `4 × 0.8 × (1 + 10) ≈ 35` threads.
- **Cross-check with Little's law:** concurrency = throughput × latency; 400 rps × 0.25 s = 100 in-flight requests ⇒ that many threads (or fewer with async I/O) *if* downstreams can take it.
- **Always bound** the queue, and make the *downstream* capacity (DB pool, partner rate limits) the real cap, using a `Semaphore`/bulkhead per dependency.
```java
int cores = Runtime.getRuntime().availableProcessors();           // container-aware in modern JVMs; check with -XX:ActiveProcessorCount if needed
int ioThreads = (int) (cores * 0.8 * (1 + 50.0 / 5.0));
```
Then **measure**: executor queue size, active threads, rejected count, task wait time, and tune against a load test (Micrometer's `ExecutorServiceMetrics.monitor(registry, executor, "widget")`).

**Q: Show how you would write the same fan-out with structured concurrency, and what are the caveats?**
Structured concurrency treats a group of subtasks as one unit: if one fails the others are cancelled, and the scope cannot outlive its block, which removes leaked tasks. In Java 21 it is a **preview API** (`--enable-preview`) and the API has been evolving through later releases, so check the version you target before relying on it.
```java
// Java 21 (preview): StructuredTaskScope
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var user  = scope.fork(() -> users.get(id));
    var cart  = scope.fork(() -> carts.get(id));
    scope.joinUntil(Instant.now().plusMillis(800));       // overall deadline
    scope.throwIfFailed();                                // first failure cancels siblings
    return new Page(user.get(), cart.get());
}
```
Caveats: preview status, you still need per-dependency concurrency limits and timeouts, `ThreadLocal`s are not inherited the way you might expect (ScopedValue is the companion API), and the "partial results on failure" policy needs a custom scope (`ShutdownOnSuccess`/own subclass) rather than `ShutdownOnFailure`.

**How to pitch your own scenario in the interview:** state the concurrency problem (for example "20 independent downstream calls dominating latency"), the primitive you chose and why (executor + `CompletableFuture`, `@Async`, a Kafka consumer concurrency setting, `parallelStream` for CPU-only work), how you bounded it (pool, queue, rejection, timeouts), how you made shared state safe, how you tested it (a stress test with `jcstress`/repeated runs, a load test), and the metrics before/after (for example "p95 from 1.9 s to 420 ms").

---

# Q5. AWS: Infrastructure, VPC, IAM Roles, Best Practices and the Trade-offs You Made

## 1. Production Outage Scenario
**Saturday 03:12, a cost and security alert.** The AWS Budgets alarm fires: **$38,000 spent in 6 hours** (normal: $400/day). GuardDuty reports `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration` and CloudTrail shows `RunInstances` for 400 GPU instances in `us-east-2` (a region the company never uses).

- **Root cause found:** a developer's **long-lived IAM access key** (with `AdministratorAccess`) was committed to a public GitHub repo 2 days earlier and found by a scanner. The attacker also listed and downloaded objects from an S3 bucket (`s3:*` on `*`).
- **Impact:** a huge bill, a data-exposure investigation, a mandatory breach notification assessment, and 2 weeks of credential rotation.

## 2. Root Cause & Broken Code
Over-privileged, long-lived credentials; no guardrails at the organization level; no region restrictions; no detection of leaked keys.
```json
// BROKEN: an identity policy attached to a developer user and to the EC2 instance role
{ "Version": "2012-10-17", "Statement": [ { "Effect": "Allow", "Action": "*", "Resource": "*" } ] }
```
```hcl
resource "aws_iam_user" "ci" { name = "ci-deployer" }                          # long-lived access key stored in CI secrets and in a .env file
resource "aws_s3_bucket_acl" "b" { bucket = aws_s3_bucket.data.id  acl = "public-read" }   # (a separate finding) a public bucket
```

## 3. Staff-Level Fix
**1) No long-lived keys: workloads use IAM roles; people use SSO; CI uses OIDC federation.**
```hcl
# GitHub Actions → AWS via OIDC (no stored secrets)
resource "aws_iam_role" "ci" {
  name = "ci-deployer"
  assume_role_policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow",
    Principal = { Federated = aws_iam_openid_connect_provider.github.arn }, Action = "sts:AssumeRoleWithWebIdentity",
    Condition = { StringEquals = { "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com" },
                  StringLike   = { "token.actions.githubusercontent.com:sub" = "repo:acme/orders:ref:refs/heads/main" } } }] })
}
```
```json
// EKS pods: IAM Roles for Service Accounts (IRSA) trust policy, one role per service account
{ "Effect": "Allow", "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLE" },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": { "StringEquals": { "oidc.eks.ap-south-1.amazonaws.com/id/EXAMPLE:sub": "system:serviceaccount:prod:orders" } } }
```
(Alternatives: **EKS Pod Identity**, ECS **task roles**, EC2 **instance profiles**, Lambda **execution roles**. The AWS SDK's default credential provider chain picks these up automatically, so application code contains no keys.)

**2) Least-privilege identity policy (specific actions, resources and conditions):**
```json
{ "Version": "2012-10-17", "Statement": [
  { "Sid": "ReadInvoices", "Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::acme-invoices-prod/orders/*",
    "Condition": { "Bool": { "aws:SecureTransport": "true" } } },
  { "Sid": "OrdersTable", "Effect": "Allow", "Action": ["dynamodb:GetItem","dynamodb:PutItem","dynamodb:Query","dynamodb:UpdateItem"],
    "Resource": ["arn:aws:dynamodb:ap-south-1:111122223333:table/orders","arn:aws:dynamodb:ap-south-1:111122223333:table/orders/index/*"] },
  { "Sid": "PublishEvents", "Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "arn:aws:sqs:ap-south-1:111122223333:order-events" } ] }
```
**3) Organization guardrails (SCPs) that even admins cannot bypass, plus detection:**
```json
{ "Version": "2012-10-17", "Statement": [ { "Sid": "DenyUnapprovedRegions", "Effect": "Deny", "NotAction": ["iam:*","organizations:*","route53:*","cloudfront:*","support:*"],
  "Resource": "*", "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1","ap-southeast-1"] } } } ] }
```
```hcl
resource "aws_s3_account_public_access_block" "all" { block_public_acls = true  block_public_policy = true  ignore_public_acls = true  restrict_public_buckets = true }
resource "aws_budgets_budget" "daily" { name = "daily-spend" budget_type = "COST" limit_amount = "1000" limit_unit = "USD" time_unit = "DAILY"
  notification { comparison_operator = "GREATER_THAN" threshold = 150 threshold_type = "PERCENTAGE" notification_type = "ACTUAL" subscriber_email_addresses = ["oncall@acme.com"] } }
```
Plus: **CloudTrail** (all regions, to an immutable S3 bucket), **GuardDuty**, **Security Hub**, **IAM Access Analyzer** (finds external access and unused permissions), **AWS Config** rules, **secret scanning** (GitHub push protection, git-secrets/gitleaks in CI), MFA everywhere, and a runbook "leaked key": deactivate the key, review CloudTrail for its use, revoke sessions (an inline deny with `aws:TokenIssueTime`), and rotate dependent secrets.

**4) The rest of the "infrastructure" answer, in one structured pass (for the interview):**
| Concern | Typical design and best practice |
|---|---|
| Accounts | Multi-account with AWS Organizations (prod/non-prod/security/logging/shared), SSO, SCPs |
| Network | VPC with 3 tiers across 3 AZs, private data, VPC endpoints, WAF + CloudFront at the edge (see `microservices.md` Batch 12 QD) |
| Compute | EKS/ECS (steady services), Lambda (event-driven, spiky), EC2/ASG (special needs); Spot for fault-tolerant work |
| Data | RDS/Aurora (relational), DynamoDB (key-value at scale), ElastiCache (cache), S3 (objects), OpenSearch (search) |
| Integration | SQS/SNS/EventBridge/Kinesis/MSK (see `NoSql.md` Batch 9 QC) |
| Security | IAM roles + least privilege, KMS encryption at rest (CMKs), TLS in transit, Secrets Manager/Parameter Store, Security Hub |
| Reliability | Multi-AZ, health checks, autoscaling, backups + tested restores, DR strategy (backup/restore, pilot light, warm standby, active-active) |
| Operations | IaC (Terraform/CDK), CI/CD with OIDC, CloudWatch + X-Ray/OTel, runbooks, tagging for cost allocation |
| Cost | Budgets, right-sizing, Savings Plans/Reserved for baseline, Spot, S3 lifecycle, VPC endpoints to avoid NAT charges, log retention |

## 4. Concepts & Internals
**IAM building blocks:** **Users** (people or legacy), **Groups**, **Roles** (assumed temporarily via STS: workloads, cross-account, federation), **Policies** (JSON permissions): identity-based, resource-based (S3 bucket policy, KMS key policy), **permission boundaries**, **SCPs** (org-level maximum), **session policies**.
**Policy evaluation (simplified):** by default **deny** → an **explicit Deny anywhere wins** → an Allow is needed from the combination of identity and resource policies (same account) → and must also be within any SCP and permission boundary (the *intersection*). **Cross-account** access needs the Allow on **both** sides (the role's identity policy and the target's resource/trust policy).
**STS and temporary credentials:** `AssumeRole` returns short-lived credentials (access key + secret + session token), which is why roles beat long-lived keys. A role has a **trust policy** (who may assume it) and **permissions policies** (what it can do).
**Well-Architected pillars:** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability. Name them and give one example each.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** least privilege takes effort (policies must be maintained as the application changes, with `AccessDenied` troubleshooting); SCPs and guardrails slow experimentation; multi-account adds setup and cross-account complexity; stronger encryption (customer-managed KMS keys) adds cost and key-policy complexity; multi-AZ and multi-region duplicate infrastructure.

**Q: Walk through the trade-offs of your key AWS decisions (compute, database, availability). How would you defend them?**
| Decision | Option A | Option B | How to choose |
|---|---|---|---|
| **Compute** | **Lambda**: zero ops, scales to zero, pay per use; limits: 15 min, cold starts (Java: use SnapStart/native), per-invocation cost at high steady load | **ECS/EKS**: predictable latency, long-running, richer control; you manage more (cluster ops, upgrades) | Spiky/event-driven/low-volume → Lambda; steady high throughput or latency-sensitive JVM services → containers; consider **Fargate** to avoid managing nodes |
| **Database** | **Aurora/RDS**: SQL, joins, transactions, flexible queries; vertical scaling limits, connection limits | **DynamoDB**: single-digit ms at any scale, serverless; needs access patterns designed up front, limited ad-hoc queries | Relational integrity and ad-hoc queries → Aurora; known key-based access at huge scale → DynamoDB (see `NoSql.md` Batch 9) |
| **Availability** | **Multi-AZ**: survives an AZ failure, cheap-ish, same-region latency | **Multi-region**: survives a regional outage; 2×+ cost, data replication/consistency complexity | Match to RTO/RPO and business impact; most systems need multi-AZ, few need active-active multi-region |
| **Messaging** | SQS/SNS: simple, managed, no ordering/replay (SQS standard) | MSK/Kafka: ordering, replay, throughput; more ops | Simple decoupling → SQS/SNS; streaming/replay/many consumers → Kafka/Kinesis |
| **Pricing** | On-demand: flexible | Savings Plans/Reserved/Spot: 30–70% cheaper for baseline/fault-tolerant | Commit for the stable baseline, Spot for batch/stateless, on-demand for the rest |
A strong answer always includes: the *requirement* driving the choice, the *alternative you rejected*, the *cost you accepted*, and *how you would revisit it* at 10× scale.

**Q: Explain cross-account access, and how do you prevent the confused-deputy problem?**
Account B creates a role that **trusts** account A's role; A's workload calls `sts:AssumeRole` and uses the temporary credentials. When a **third party** (a SaaS vendor) assumes a role in your account, require an **ExternalId** condition so another customer of that vendor cannot trick the vendor into acting on your account (the confused deputy). For AWS service principals, use `aws:SourceArn`/`aws:SourceAccount` conditions.
```json
{ "Effect": "Allow", "Principal": { "AWS": "arn:aws:iam::999988887777:role/vendor-integration" }, "Action": "sts:AssumeRole",
  "Condition": { "StringEquals": { "sts:ExternalId": "7f3c-acme-2026" } } }
```
```java
StsAssumeRoleCredentialsProvider p = StsAssumeRoleCredentialsProvider.builder().stsClient(sts)
    .refreshRequest(r -> r.roleArn("arn:aws:iam::111122223333:role/orders-reader").roleSessionName("orders-" + podName).externalId("7f3c-acme-2026")).build();
S3Client s3 = S3Client.builder().credentialsProvider(p).region(Region.AP_SOUTH_1).build();     // refreshed automatically before expiry
```
Audit with CloudTrail (`AssumeRole` events show who assumed what), and use IAM Access Analyzer to find unintended external trust.

---

# Q6. Security: Service-Level and Application-Level

## 1. Production Outage Scenario
**"Link preview" feature, Friday 22:30.** A user-supplied URL is fetched server-side to show a thumbnail. An attacker submits `http://169.254.169.254/latest/meta-data/iam/security-credentials/orders-role`.

- **Detection:** GuardDuty finding `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS`: the instance role's temporary credentials were used from an external IP. CloudTrail shows `ListBuckets` / `GetObject` on customer-document buckets.
- **Impact:** data theft via **SSRF → cloud metadata service → IAM role credentials** (the same pattern as several well-known breaches).

## 2. Root Cause & Broken Code
The service fetched any URL the user gave it, from a network position with access to the instance metadata service (IMDSv1: a simple GET), using a role that had broad S3 permissions.
```java
// BROKEN
@GetMapping("/preview")
String preview(@RequestParam String url) throws Exception {
    return new String(new URL(url).openStream().readAllBytes());       // fetches http://169.254.169.254/..., file://, internal admin URLs, redirects...
}
```
```hcl
resource "aws_instance" "app" { metadata_options { http_tokens = "optional" } }   # IMDSv1 enabled
```

## 3. Staff-Level Fix: defense in depth across the layers
**Application layer: validate and constrain outbound fetches:**
```java
@Component
class SafeFetcher {
    private static final Set<String> ALLOWED_SCHEMES = Set.of("https");
    private final HttpClient client = HttpClient.newBuilder().followRedirects(HttpClient.Redirect.NEVER)          // redirects can bounce to internal targets
                                       .connectTimeout(Duration.ofSeconds(2)).build();

    String fetch(String raw) throws Exception {
        URI uri = URI.create(raw);
        if (!ALLOWED_SCHEMES.contains(uri.getScheme()) || uri.getHost() == null || uri.getUserInfo() != null) throw new BadUrlException();
        for (InetAddress a : InetAddress.getAllByName(uri.getHost())) {                                              // check EVERY resolved address
            if (a.isAnyLocalAddress() || a.isLoopbackAddress() || a.isLinkLocalAddress() || a.isSiteLocalAddress() || a.isMulticastAddress()
                || isUniqueLocalIpv6(a)) throw new BadUrlException("blocked address");                               // 127/8, 169.254/16, 10/8, 172.16/12, 192.168/16, fc00::/7
        }
        var res = client.send(HttpRequest.newBuilder(uri).timeout(Duration.ofSeconds(3)).GET().build(),
                              HttpResponse.BodyHandlers.ofInputStream());
        return readAtMost(res.body(), 1_000_000);                                                                    // size cap
    }
}
```
**Infrastructure layer: make the metadata service and the network unhelpful to attackers:**
```hcl
resource "aws_instance" "app" { metadata_options { http_tokens = "required"  http_put_response_hop_limit = 1 } }      # IMDSv2 only; a container/proxy hop cannot reach it
```
```yaml
# Kubernetes: default-deny egress, then allow only what the service needs (blocks 169.254.169.254 and the internal network)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: preview-egress, namespace: prod }
spec:
  podSelector: { matchLabels: { app: preview } }
  policyTypes: [ Egress ]
  egress:
  - to: [ { ipBlock: { cidr: 0.0.0.0/0, except: [ 169.254.0.0/16, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 ] } } ]
    ports: [ { protocol: TCP, port: 443 } ]
```
Best control: route user-directed fetches through a dedicated **egress proxy** (Smokescreen-style) that enforces allow/deny lists and resolves DNS itself (which defeats DNS rebinding), and run the fetcher with an **IAM role that has no data permissions at all** (least privilege).

**The complete layered checklist (what to say when asked "service-level vs application-level security"):**
| Layer | Controls |
|---|---|
| **Application level** (inside your code) | **AuthN/AuthZ** at the object level (BOLA/IDOR: `spring` Batch 5 QC), input validation (Bean Validation, allow-lists), output encoding (XSS), **parameterized queries** (SQL injection), safe deserialization, no mass assignment (DTOs), CSRF protection for cookie sessions, secure headers (CSP, HSTS, `X-Content-Type-Options`), file upload limits and content checks, SSRF protection (above), error handling without leaks, rate limiting/abuse controls, **secrets not in code**, audit logging without secrets/PII, secure session/token handling (`microservices.md` Batch 13 QA) |
| **Service level** (between and around services) | **mTLS** and workload identity, authorization policies between services, an API gateway/WAF (rate limits, schema validation), **network segmentation** (security groups, NetworkPolicies), least-privilege **IAM roles** per service, **secrets management** and rotation, encryption at rest (KMS) and in transit, DB users per service, container hardening (non-root, read-only filesystem, no privileged), image scanning, admission policies, runtime detection |
| **Supply chain / pipeline** | Dependency scanning (OWASP Dependency-Check, Dependabot, Trivy), **SBOM**, pinned versions, signed images (cosign), SAST/DAST, secret scanning, reviewed IaC, protected branches |
| **Detection & response** | Centralized logs, CloudTrail/GuardDuty, alerting on anomalies, an incident runbook, regular access reviews, pen tests |
```java
// examples of application-level controls
@Query("select u from User u where u.email = :email")                    // parameter binding: never string concatenation
Optional<User> byEmail(@Param("email") String email);

public record CreateUser(@NotBlank @Email String email, @NotBlank @Size(min = 12) String password) {}   // DTO: no mass assignment of "role"/"admin"

http.headers(h -> h.contentSecurityPolicy(c -> c.policyDirectives("default-src 'self'")).httpStrictTransportSecurity(s -> s.includeSubDomains(true).maxAgeInSeconds(31536000)));
```
```dockerfile
# service-level: hardened container
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S app && adduser -S app -G app
USER app                                                   # non-root
COPY --chown=app:app app.jar /app/app.jar
ENTRYPOINT ["java","-jar","/app/app.jar"]
```
```yaml
securityContext: { runAsNonRoot: true, readOnlyRootFilesystem: true, allowPrivilegeEscalation: false, capabilities: { drop: [ "ALL" ] } }
```

## 4. Concepts & Internals
- **Threat modeling (STRIDE):** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege; apply per trust boundary on your architecture diagram. **OWASP Top 10** (web) and **OWASP API Security Top 10** (BOLA, broken authentication, excessive data exposure, lack of rate limiting, BFLA, mass assignment, SSRF, security misconfiguration, improper inventory, unsafe consumption of third-party APIs).
- **Principles:** least privilege, defense in depth, **zero trust** (never trust the network position; authenticate and authorize every call), fail closed, secure by default, minimize attack surface, separation of duties.
- **SSRF mechanics:** the server makes a request to an attacker-chosen target; cloud metadata endpoints (`169.254.169.254`) and internal services trust "internal" callers. **IMDSv2** requires a session token obtained with a `PUT` and a hop limit, which blocks the simple GET-based theft.
- **Encryption:** TLS in transit (1.2+/1.3), AES-256 at rest with **envelope encryption** (KMS data keys), key rotation, and keeping keys separate from data.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** security controls add friction (developer experience, latency from mTLS/sidecars, false positives from WAF/scanners), operational burden (certificate and secret rotation, policy upkeep), and cost (WAF, GuardDuty, KMS requests). Prioritize with a risk model rather than doing everything at once.

**Q: DNS rebinding and redirects can defeat an SSRF check that only validates the hostname once. How do you close those gaps?**
A hostname can resolve to a public IP at validation time and to `127.0.0.1` a second later (rebinding), and a validated URL can **redirect** to an internal address. Mitigations: (1) **resolve once, validate the resolved IP, and connect to that exact IP** (pass the validated address to the HTTP client while keeping the original `Host`/SNI), (2) **disable automatic redirects** or re-validate each hop, (3) enforce the same rules at the **network layer** (egress policy/proxy), which holds even if the application check has a bug, (4) allow-list destinations where the business case allows it (known domains), and (5) cap response size and time.
```java
// pin the validated IP for the actual connection (Java 18+ custom resolver for this client only is not available; use an egress proxy,
// or an HttpClient built per request around the already-validated InetAddress via a custom SocketFactory/ProxySelector)
HttpClient pinned = HttpClient.newBuilder().proxy(ProxySelector.of(new InetSocketAddress("egress-proxy.internal", 3128))).followRedirects(Redirect.NEVER).build();
```
Test with known tricks: `http://127.1/`, decimal/octal IPs (`http://2130706433/`), IPv6 (`http://[::1]/`), `http://169.254.169.254.nip.io/`, and `@` in URLs. Parse with `URI` and validate the **resolved addresses**, not the string.

**Q: What does a secure supply chain look like in CI/CD, and what do you do about a critical CVE (for example in a logging library) in production?**
**Pipeline controls:** dependency scanning on every build (fail on critical CVEs with a documented exception process), an **SBOM** per build (CycloneDX/SPDX) so you can answer "where do we use library X?" in minutes, container image scanning (Trivy/Grype) and minimal base images, **signed artifacts and images** verified at deploy time (cosign + admission controller), pinned dependency versions with automated update PRs, and secret scanning.
```yaml
# CI excerpt
- run: ./mvnw -B verify org.owasp:dependency-check-maven:check -DfailBuildOnCVSS=9
- run: trivy image --exit-code 1 --severity CRITICAL,HIGH acme/orders:${GIT_SHA}
- run: syft acme/orders:${GIT_SHA} -o cyclonedx-json > sbom.json && cosign sign --yes acme/orders:${GIT_SHA}
```
**Response to a critical CVE:** (1) *triage*: use the SBOM to find affected services and check exposure (reachable? internet-facing?); (2) *mitigate immediately* where possible (WAF rule, feature flag, config workaround, network isolation); (3) *patch*: bump the dependency, build, run the tests, and release via the normal pipeline with a prioritized lane; (4) *verify* in production (scan the running image); (5) *hunt*: check logs for exploitation signs; (6) *post-mortem*: shorten the time to patch. Measure **time-to-remediate** as a security KPI.

---

# Q7. API Performance: Monitoring, Best Practices and Debugging in Production (Thread Dumps, VisualVM, JProfiler)

## 1. Production Outage Scenario
**`pricing-api`, every ~15 minutes.** p99 jumps from 90 ms to 2.3 s for about 8 seconds, then recovers. Averages look fine, so the dashboards show nothing and the problem is dismissed as "network noise" for two weeks until a customer's SLA review.

- **Metrics when finally examined with percentiles:** a sawtooth p99 aligned with a scheduled cache refresh; `jvm_gc_pause_seconds_max` = 1.8 s at the same instants; the container's memory usage spikes by 1.5 GB.
- **Finding with a JFR recording:** the refresh builds a 400 MB `List` in one go; G1 treats it as **humongous allocations**, triggers a concurrent cycle, and a mixed collection that pauses for 1.8 s.

## 2. Root Cause & Broken Code
```java
@Scheduled(fixedRate = 900_000)
void refreshPrices() {
    List<PriceRow> all = jdbc.query("select * from price", rowMapper);        // loads millions of rows into one list
    this.cache = all.stream().collect(Collectors.toMap(PriceRow::sku, Function.identity()));   // plus a second full copy
}
```
And the monitoring only had average latency and CPU, so the tail was invisible.

## 3. Staff-Level Fix
**Monitoring that exposes tail latency and saturation (Micrometer + Prometheus):**
```yaml
management:
  endpoints.web.exposure.include: health,info,prometheus,loggers,threaddump,heapdump   # heapdump/threaddump only on a secured management port
  server.port: 9090                                                                      # separate, non-public management port
  metrics:
    distribution:
      percentiles-histogram: { http.server.requests: true }                             # histogram buckets → p95/p99 aggregated across pods
      slo: { http.server.requests: 50ms,100ms,250ms,500ms,1s }
    tags: { application: ${spring.application.name} }
```
```java
@Bean TimedAspect timedAspect(MeterRegistry r) { return new TimedAspect(r); }
@Timed(value = "pricing.compute", histogram = true) public Price compute(Cart c) { ... }       // business-level timers
// Golden signals per endpoint: latency (histograms), traffic (rate), errors (rate by status), saturation (pools, queues, CPU, memory, GC)
```
```yaml
# Alerts on symptoms users feel (SLO burn) AND on saturation causes
- alert: ApiP99High
  expr: histogram_quantile(0.99, sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m]))) > 0.5
  for: 10m
- alert: GcPauseLong
  expr: max_over_time(jvm_gc_pause_seconds_max[5m]) > 0.5
- alert: DbPoolSaturated
  expr: hikaricp_connections_pending > 0
  for: 2m
```
**The code fix (stream and swap atomically):**
```java
@Scheduled(fixedDelay = 900_000)
void refreshPrices() {
    Map<String, PriceRow> fresh = new HashMap<>(1 << 20);
    jdbc.query("select sku, amount, currency from price", rs -> { fresh.put(rs.getString(1), new PriceRow(rs)); });   // streaming RowCallbackHandler, only needed columns
    this.cache = Map.copyOf(fresh);                                                                                    // swap a reference: readers never see a half-built map
}
// better still: Caffeine with refreshAfterWrite, or a Redis-backed cache, so each pod does not hold 400 MB
```
**Production debugging toolbox (choose by safety and overhead):**
```bash
# 0) Live, no restart, low risk
kubectl logs -f deploy/pricing --since=10m | jq 'select(.level=="ERROR")'
curl -s localhost:9090/actuator/prometheus | egrep 'jvm_gc_pause|hikaricp|tomcat_threads|http_server_requests_seconds_count'
curl -X POST localhost:9090/actuator/loggers/com.acme.pricing -H 'Content-Type: application/json' -d '{"configuredLevel":"DEBUG"}'   # raise ONE logger temporarily; revert after

# 1) Thread dumps (3 in a row, 10 s apart) → what are the threads doing? (analysis guide in microservices.md Batch 11 QE)
for i in 1 2 3; do kubectl exec $POD -- jcmd 1 Thread.print -l > td_$i.txt; sleep 10; done

# 2) JFR: always-safe, low-overhead (≈1–2%), the best first profiler for production
kubectl exec $POD -- jcmd 1 JFR.start name=p settings=profile duration=300s filename=/tmp/p.jfr
kubectl cp $POD:/tmp/p.jfr ./p.jfr            # open in JDK Mission Control (hot methods, allocation, GC, locks, I/O, exceptions)

# 3) Flame graphs with async-profiler (CPU, alloc, lock, wall-clock)
kubectl exec $POD -- ./asprof -d 60 -e cpu -f /tmp/flame.html 1

# 4) GC and heap
kubectl exec $POD -- jcmd 1 GC.heap_info ; kubectl exec $POD -- jcmd 1 GC.class_histogram | head -30
kubectl exec $POD -- jcmd 1 GC.heap_dump /tmp/heap.hprof          # pauses the JVM; take it from ONE pod that is out of rotation

# 5) A pod without tools? An ephemeral debug container sharing the process namespace
kubectl debug -it $POD --image=eclipse-temurin:21-jdk --target=app -- jcmd 1 Thread.print
```
**Remote JMX for VisualVM/JProfiler without exposing it publicly:**
```bash
# JVM flags (internal, authenticated; never an open port on the internet)
-Dcom.sun.management.jmxremote.port=9010 -Dcom.sun.management.jmxremote.rmi.port=9010 -Dcom.sun.management.jmxremote.authenticate=true
-Dcom.sun.management.jmxremote.ssl=true -Djava.rmi.server.hostname=127.0.0.1
kubectl port-forward $POD 9010:9010          # then connect VisualVM → localhost:9010
```

## 4. Concepts & Internals: the tools, and when each is right
| Tool | What it does | Overhead / safety | Use it when |
|---|---|---|---|
| **Actuator + Micrometer + Prometheus/Grafana** | Metrics, histograms, health, thread dump endpoint | Very low | Always on: detection and trend |
| **Distributed tracing (OTel/Zipkin/X-Ray)** | Which hop/span is slow | Low with sampling | Cross-service latency (`microservices.md` Batch 12 QC) |
| **Thread dump (`jstack`/`jcmd Thread.print`)** | A snapshot of all threads, locks, deadlocks | Negligible (a brief safepoint) | Hangs, pool exhaustion, blocked threads, deadlocks (take 3) |
| **JFR + JDK Mission Control** | Continuous low-overhead profiling: CPU samples, allocations, GC, locks, I/O, exceptions | ~1–2%, designed for production | **First choice** for "why is it slow/allocating" in prod |
| **async-profiler** | Sampling CPU/alloc/lock/wall flame graphs, no safepoint bias | Low | Precise CPU/allocation hotspots (native included) |
| **VisualVM** (free, JDK-ecosystem) | Local/remote JMX: monitor CPU/heap/threads, sampler (CPU/memory), thread dump, heap dump, MBeans | Monitoring light; **profiler (instrumentation) heavy**; sampler moderate | Dev/staging analysis, quick look at a JVM, heap dump inspection |
| **JProfiler** (commercial) | Deep CPU/memory/thread profiling, JDBC/JPA/HTTP probes, lock analysis, allocation recording, remote agent | Sampling is light; instrumentation and allocation recording can be heavy | In-depth investigations (usually staging/perf env or a short prod window) when you need rich views such as "which SQL from which call path" |
| **Eclipse MAT / heap dump analyzers** | Leak suspects, dominator tree, retained size, path to GC roots | Offline; the dump itself pauses the JVM | Memory leaks and OOMs |
| **GC logs (`-Xlog:gc*`) + GCeasy** | Pause times, allocation rate, promotion | Negligible | Latency spikes aligned with GC |
| **Arthas / BTrace / dynamic tracing** | Attach and trace method calls and arguments live | Moderate; use with care | A specific unknown behavior in prod, short sessions |
**Safe production-debugging rules:** prefer **observing** (metrics, traces, JFR) to **changing** (debug logging, attaching profilers); **never** use a remote debugger that suspends threads on a production node; take heap dumps from **one** pod removed from the load balancer; set `-XX:+HeapDumpOnOutOfMemoryError`; time-box and revert any change (log level); mask PII in dumps/logs; and record what you did in the incident timeline.
**API performance best practices:** budget latency per hop (deadline propagation), paginate and bound all collections, use **DTO projections** and avoid N+1, enable compression and HTTP caching/ETags, keep payloads small, use connection pooling with timeouts, avoid blocking calls on event loops, offload heavy work asynchronously, apply caching with stampede protection, protect with rate limits and load shedding, and load-test before release (`Q3` above).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** high-cardinality metrics and full tracing cost storage and money (limit labels, sample traces); profilers add overhead and risk (some modes pause the JVM); heap dumps contain sensitive data and need secure handling; extra management ports/endpoints enlarge the attack surface unless secured.

**Q: VisualVM vs JProfiler vs JFR vs async-profiler: how do you choose, and what is the difference between sampling and instrumentation?**
**Sampling** profilers periodically capture stack traces (e.g., every 10–20 ms): low overhead, statistically accurate for hot paths, good for production (JFR, async-profiler, VisualVM sampler, JProfiler sampling). **Instrumentation** profilers rewrite bytecode to time every method entry/exit: exact call counts and timings, but heavy overhead that **distorts** results (tiny methods look expensive) and is unsuitable for production (VisualVM profiler, JProfiler instrumentation mode). Choose: **production** → JFR (then async-profiler for flame graphs), **staging/perf environment** → JProfiler or VisualVM for interactive exploration (SQL/JDBC probes, memory allocation views), **memory leak** → heap dump + MAT, **hang/deadlock** → thread dumps. Always profile under **realistic load** (a load test), and change one thing at a time.

**Q: Walk through diagnosing a memory leak (heap grows until `OutOfMemoryError`) from symptoms to fix.**
1. **Confirm** it is a leak: the old-gen occupancy **after full GC** trends upward over hours (not just allocation churn); `-Xlog:gc` or `jvm_memory_used_bytes{area="heap"}` after GC. Check it is heap (not metaspace/direct memory/threads: `jcmd NMT`, thread count).
2. **Capture:** `-XX:+HeapDumpOnOutOfMemoryError` or `jcmd <pid> GC.heap_dump`, plus `jcmd <pid> GC.class_histogram` twice, 10 minutes apart, to see which class counts grow.
3. **Analyze** in MAT: *Leak Suspects* report, the **dominator tree** (largest retained sizes), and **Path to GC Roots (excluding weak/soft refs)** for a suspicious object: it shows *what keeps it alive*.
4. **Typical culprits:** a **static/long-lived map or list that only grows** (a cache without eviction), `ThreadLocal` values on pooled threads never removed, listeners/callbacks never deregistered, unbounded queues, session objects, `String.intern`/classloader leaks on hot redeploys, and connection/statement objects not closed.
5. **Fix and prove:** bound or evict (Caffeine `maximumSize` + expiry), `remove()` the ThreadLocal in a `finally`, deregister listeners, close resources with try-with-resources; then re-run the soak test and show a **flat after-GC heap line**.
```java
// classic leaks and fixes
static final Map<String, Session> SESSIONS = new HashMap<>();                              // LEAK: grows forever
static final Cache<String, Session> SESSIONS_OK = Caffeine.newBuilder().maximumSize(50_000).expireAfterAccess(Duration.ofMinutes(30)).build();

private static final ThreadLocal<Buffer> BUF = ThreadLocal.withInitial(Buffer::new);
void handle() { try { use(BUF.get()); } finally { BUF.remove(); } }                       // pooled threads keep their ThreadLocals
```

---

**Batch 14 done: `PastProject-ExtremelyImportant.md` is complete** (architecture and challenges, architecture drawing, NFR optimization, multithreading scenario, AWS, security, performance monitoring and production debugging).
Say "continue" for Batch 15: `Design.md` (a music player system: play by name, random song, top 10 most played; a library management system with pseudo-code) with full class designs and code, and the first items of `CoreJava.md`.
