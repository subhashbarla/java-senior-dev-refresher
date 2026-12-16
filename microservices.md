Microservices vs Monoliths

What are the key differences between TLS and mTLS, and when would you use each?

When to go for microservices and when to go for monolith. Wanted some practical examples.

Having a shared DB between microservices, is it good or workable?

How to scale a DB?

How do you scale a microservice?

AWS Autoscaling how it works. Scenario based questions

Elastic Load Balancers - its use and working

Message Queue - AWS SQS and SNS, How you implemented them in your previous project and for what purpose.

Optimization of Application - Cacheing , Cron-Jobs (Scheduling)

Difference between Spring Data JPA and Hibernate.

What's saga pattern? why you are using it? Give an example (e-commerce, or any example)

Explain API Gateway

Advantages of feign client

Asked about Circuit Breaker design
pattern, how to implement using resilience4j?

Hystrix - I mentioned that I am using Hystrix for fallBackMethods and we have to add the dependency  Spring-cloud-starter-hystrix and we have to do some stuffs in yml file
	    Spring:
		  cloud:
		     gateway: 
			    filters:
				   - name : CircuitBreaker
				     args : name : Order_Service (suppose)
					 fallbackUri: forward: /orderFallBack
		
Suppose any service is down so we have to send fall-back response to client 


Spring cloud Config Server - It is used to storing and serving, distributed configuration across Multiple Application. 
     So rather then defining common properties in each individual application, we will keep it one single place.
				 To enable it we have to add dependency ConfigServer
				 Changes in yml file like
				 
				 Spring: 
				   application:
				      name : CONFIG_SERVER
				   cloud:
				      config:
					    server: 
						   git:
						     url: "provide git repo url"

What to do if microservice becomes slow and how to remeidate it ?

ELK Stack- We are using centralize ELK Stack for centralise logging machanism.
E stand for Elastic Search (No SQL database), L stands for Log Stash (log pipeline tool) and k stands for Kibana (Visualization)
			   
how to use Spring Sleuth + Zipkin ?

Can you explain the concepts of VPC and DNS in AWS, and their roles in cloud infrastructure?

What strategies would you use to test a third-party service that is located outside of a VPC?

In token-based REST authentication, how does the mechanism for token exchange work, and what are its security considerations?

Write a Rest API endpoint for PUT mapping and think of a scenario where you will use PUT mapping so implement the Model and service classes.
			   
Spring cloud gateway- It enable single entry point to access our application. we can define predicates to redirect client request to different microservices. 
To enable it, we have to add dependency Spring-cloud-gateway
Spring: 
	cloud:
	gateway:
	 routes:
	    -id : Order_Service
	     url:
	     predicates:
	       path=/order/**


---

# BATCH 10 — microservices.md: Monolith vs Microservices + Shared DB, TLS vs mTLS, Scaling DB and Services, AWS Auto Scaling + ELB, SQS/SNS
Follow-up answers are included inside each question (section 5).
Remaining items in this file are answered in later batches: Saga, API Gateway / Spring Cloud Gateway, Feign, Circuit Breaker (Resilience4j / Hystrix), slow-microservice remediation, optimization (caching, cron jobs), ELK, Sleuth/Zipkin, VPC and DNS, testing third-party services outside a VPC, token-based REST authentication and token exchange, PUT endpoint, Spring Data JPA vs Hibernate (answered in `Database.md` Batch 8).

---

# QA. Monolith vs Microservices, and Is a Shared Database Between Microservices OK?

## 1. Production Outage Scenario
**Friday 16:40, "harmless" migration.** The Customer team runs `ALTER TABLE customer DROP COLUMN legacy_id` on the shared `core` database. The Billing, Shipping and Reporting services read that table directly.

- **Metrics:** Billing 5xx 0% → 100% in 2 minutes (`column "legacy_id" does not exist`), invoicing stops, Shipping label creation fails.
- **Second incident the same month:** a Reporting service full-scan of `orders` (an ad-hoc query) saturated IOPS and the *checkout* service (same DB) hit 30s timeouts. Neither team knew the other was affected, and nobody owned the schema.
- **Impact:** the "independently deployable" microservices had to be deployed and rolled back together, which is a **distributed monolith**.

## 2. Root Cause & Broken Code
The database was a **shared integration point**: the schema became an undocumented public API with unknown consumers, and the DB's resources (locks, IOPS, connections) were a shared failure domain.
```java
// Billing service reading another service's table directly
@Query(value = "select c.id, c.legacy_id, c.credit_limit from customer c where c.id = :id", nativeQuery = true)
CustomerRow findCustomer(long id);                  // coupled to the Customer service's internal schema
```
```
core-db  ←  customer-svc (owner)  ←  billing-svc  ←  shipping-svc  ←  reporting-svc  (all with read/write grants on all tables)
```

## 3. Staff-Level Fix
**1) Each service owns its data; others go through an API or events.**
```java
// Billing keeps its OWN read model of the customer data it needs, fed by events
@KafkaListener(topics = "customer.events")
@Transactional
void on(CustomerChanged e) {
    customerSnapshotRepo.upsert(e.id(), e.creditLimit(), e.version());      // idempotent; ignore older versions
}
// or synchronous query via a versioned API with timeouts/circuit breaker
CustomerDto c = customerClient.get(id);      // GET /v1/customers/{id}
```
**2) Publish changes reliably** (outbox + CDC) so consumers do not read the owner's tables:
```json
{ "name": "customer-outbox",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.dbname": "customer", "table.include.list": "public.outbox",
    "transforms": "outbox", "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.route.by.field": "aggregate_type" } }
```
**3) Safe schema evolution (expand/contract)** so consumers never break:
```sql
-- step 1 (expand): add the new column, keep the old one; deploy producers that write both
ALTER TABLE customer ADD COLUMN external_ref text;
-- step 2: migrate consumers one by one; step 3 (contract) only when no consumer reads legacy_id (check query logs + contract tests)
ALTER TABLE customer DROP COLUMN legacy_id;
```
**4) If you must share a database temporarily (the migration stage):** separate **schemas per service** and **least-privilege DB users**, with views as the only cross-schema contract.
```sql
CREATE SCHEMA customer;  CREATE SCHEMA billing;
CREATE ROLE billing_svc LOGIN;
GRANT USAGE ON SCHEMA billing TO billing_svc;   GRANT ALL ON ALL TABLES IN SCHEMA billing TO billing_svc;
CREATE VIEW customer.v_customer_for_billing AS SELECT id, credit_limit FROM customer.customer;   -- the contract
GRANT SELECT ON customer.v_customer_for_billing TO billing_svc;                                   -- nothing else
```
**5) Isolate reporting** from OLTP: a read replica or CDC into a warehouse/lake (Athena/Redshift/Snowflake), never ad-hoc queries on the primary.

## 4. Concepts & Internals
**Monolith vs microservices: practical decision guide**
| | Monolith (ideally *modular*) | Microservices |
|---|---|---|
| Deploy | One unit, simple pipeline | Many units, independent release |
| Team fit | One team, < ~10–15 engineers, early product | Many teams that need autonomy |
| Data | One ACID database, joins and transactions are easy | Database per service, eventual consistency, sagas |
| Scaling | Scale everything together | Scale hot services independently |
| Failure isolation | One bad module can take down all | Bulkheads between services (if designed properly) |
| Ops cost | Low | High: service discovery, tracing, CI/CD per service, versioned APIs, on-call |
| Latency | In-process calls | Network calls, retries, partial failure |

**Go monolith (modular) when:** a startup or new domain whose boundaries are unclear, one small team, low scale, strong consistency needs across features (banking core ledger). Example: a 6-person team building an internal HR app should use a modular monolith (packages with enforced boundaries via ArchUnit or Spring Modulith).
**Go microservices when:** distinct bounded contexts with different scaling or release cadence, many teams blocked on each other, parts with different tech or compliance needs. Examples: an e-commerce platform where *search* needs 20× the capacity of *checkout*; payments with PCI isolation; a video pipeline that scales workers independently.
**The common failure:** microservices without the organizational and platform maturity produce a **distributed monolith**, which has all the cost of both. A popular path: *modular monolith → extract the first service where scaling or team autonomy demands it* (strangler fig).

**Is a shared database good or workable?** It *works* in the short term (simple joins, one transaction) but it is an **anti-pattern** for microservices: it couples schemas (breaking changes), couples runtime (shared locks, IOPS, connections), blocks independent deploys, and hides ownership. Acceptable only as a transitional state, for a single team owning several tightly related services, or for read-only reference data with a strict contract.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** database-per-service gives up cross-service joins and ACID transactions. You need sagas, eventual consistency, data duplication (read models), an event backbone, and tooling for reporting. Operating N databases costs more than one.

**Q: How do you split a shared database incrementally, without a big-bang migration and without downtime?**
1. **Find the seams:** map which tables each service reads/writes (query logs, `pg_stat_statements`, DB audit). Tables with a single writer become owned by that service.
2. **Put an API/facade in front** of the owner. Move consumers off direct SQL to the API, one at a time (contract tests, the expand/contract pattern).
3. **Replicate, do not dual-write:** copy data to the new service's DB using **CDC (Debezium) or the outbox**, keep the old table as the source of truth until the new service is verified (shadow reads, compare).
4. **Cut over per table:** flip writes to the new owner (feature flag), keep CDC flowing the other way temporarily if legacy code still needs it, then drop the old grants and finally the table.
5. **Dual-write from application code is dangerous** (partial failure leaves the stores inconsistent), so use CDC/outbox. Verify with continuous reconciliation queries.
```sql
-- reconciliation job: counts and checksums must agree before cutover
SELECT count(*), sum(hashtext(id::text || coalesce(email,''))) FROM customer.customer;      -- old
SELECT count(*), sum(hashtext(id::text || coalesce(email,''))) FROM customer_svc.customer;    -- new
```

**Q: With a DB per service, how do you do joins, reporting and consistent reads across services?**
- **Queries that need data from several services:** (a) **API composition** (the API gateway or a BFF calls the services in parallel and merges the result), (b) a **CQRS read model** built from events (denormalized, owned by the querying service, eventually consistent), (c) a **GraphQL federation** layer.
- **Reporting/analytics:** stream events/CDC into a warehouse or lake, never run cross-service SQL on production OLTP databases.
- **Consistency:** accept eventual consistency, make operations idempotent, use sagas for multi-service business transactions, and show "processing" states in the UI.
```java
// API composition with bounded parallelism and per-call timeouts
CompletableFuture<Customer> c = supplyAsync(() -> customers.get(id), io).orTimeout(500, MILLISECONDS);
CompletableFuture<List<Order>> o = supplyAsync(() -> orders.recent(id), io).orTimeout(500, MILLISECONDS);
return c.thenCombine(o, CustomerView::of).exceptionally(ex -> CustomerView.partial(id));   // degrade, do not fail everything
```

---

# QB. What Are the Key Differences Between TLS and mTLS, and When to Use Each?

## 1. Production Outage Scenario
**02:07, a quiet Sunday.** Every call from `orders` to `payments` fails with `javax.net.ssl.SSLHandshakeException: Received fatal alert: certificate_expired`.

- **Metrics:** payments inbound 2xx falls to 0%, `ssl_handshake_failures_total` spikes, orders queue backs up to 1.4M messages. The pods are healthy and the readiness probes (which use plain HTTP on another port) are green, so nothing restarted.
- **Cause:** the mTLS **client certificate** (manually issued with a 1-year validity) expired. Rotation was a calendar reminder owned by an engineer who had left.
- **Earlier finding (the reason mTLS was introduced):** a compromised pod in the cluster could call `payments` directly, because the internal network was "trusted" and the only protection was TLS server authentication.

## 2. Root Cause & Broken Code
Manual, long-lived certificate management, with no expiry monitoring or automated reload (the app read the keystore once at startup).
```yaml
# BROKEN
server:
  ssl:
    key-store: classpath:server.p12            # baked into the image, valid 1 year, loaded once
    key-store-password: changeit
    client-auth: need                          # mTLS on, but with a hand-managed CA and client certs
```
```bash
keytool -genkeypair -alias client -validity 365 ...   # nobody remembers the next date
```

## 3. Staff-Level Fix
**Automate issuance, use short-lived certificates, and reload without restart.**
```yaml
# cert-manager issues and renews certificates (e.g., 24h–90d lifetime, renewed at 2/3 of life)
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: payments-tls, namespace: prod }
spec:
  secretName: payments-tls
  duration: 720h            # 30 days
  renewBefore: 240h         # renew 10 days before expiry
  issuerRef: { name: internal-ca, kind: ClusterIssuer }
  dnsNames: [ payments.prod.svc.cluster.local ]
  usages: [ server auth, client auth ]
```
```yaml
# Spring Boot 3.2+: SSL bundles that reload when the mounted files change
spring:
  ssl.bundle.pem.svc:
    keystore:   { certificate: file:/tls/tls.crt, private-key: file:/tls/tls.key }
    truststore: { certificate: file:/tls/ca.crt }
    reload-on-update: true
server.ssl: { bundle: svc, client-auth: need }
```
```java
// Outbound mTLS client using the same bundle (hot-reloads too)
@Bean RestClient paymentsClient(RestClient.Builder b, SslBundles bundles) {
    return b.baseUrl("https://payments.prod.svc.cluster.local")
            .requestFactory(ClientHttpRequestFactories.get(ClientHttpRequestFactorySettings.DEFAULTS.withSslBundle(bundles.getBundle("svc"))))
            .build();
}
```
**Or move mTLS out of the app into a service mesh (Istio/Linkerd):** the sidecars do the handshakes with automatically rotated, very short-lived (about 24h) certificates, and you get identity-based authorization.
```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default, namespace: prod }
spec: { mtls: { mode: STRICT } }                    # plaintext between workloads is rejected
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: payments-allow-orders, namespace: prod }
spec:
  selector: { matchLabels: { app: payments } }
  action: ALLOW
  rules:
  - from: [ { source: { principals: [ "cluster.local/ns/prod/sa/orders" ] } } ]     # SPIFFE identity of the caller
    to:   [ { operation: { methods: [ "POST" ], paths: [ "/v1/charges" ] } } ]
```
Monitoring: alert at 14/7/3 days to expiry, on handshake failure rate, and on certificate `NotAfter` (cert-manager exports `certmanager_certificate_expiration_timestamp_seconds`).

## 4. Concepts & Internals
| | **TLS (one-way)** | **mTLS (mutual TLS)** |
|---|---|---|
| Who proves identity | The **server** only (certificate signed by a trusted CA) | **Both** server and client present certificates |
| Typical use | Browsers → websites, public APIs (client auth via passwords/tokens at the app layer) | Service-to-service, zero-trust internal traffic, B2B/partner APIs, IoT devices, banking APIs (PSD2 style) |
| Client identity | Established later (login, API key, JWT) | Established at the **transport layer** by the client certificate |
| Operational cost | Low (a public cert on the load balancer) | Higher: a private CA, issuing and rotating certs for every workload |

**Handshake (TLS 1.3):** ClientHello (supported ciphers, key share) → ServerHello + server certificate + `Finished` → (mTLS only: the server sent a `CertificateRequest`, and the client sends its certificate + `CertificateVerify`, a signature proving possession of the private key) → both derive session keys with ephemeral Diffie-Hellman (forward secrecy) → encrypted application data. TLS 1.3 needs one round trip (TLS 1.2 needs two); session resumption and 0-RTT reduce cost further.
- The server validates the client certificate chain against its **truststore**, checks validity dates, key usage (`clientAuth`), and optionally revocation (CRL/OCSP; short-lived certs mostly avoid needing revocation).
- TLS provides **confidentiality** (encryption), **integrity**, and **authentication** of the endpoint(s). It does **not** provide authorization: you still decide *what* an authenticated caller may do.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** a private PKI to run and secure (the CA key is crown jewels), certificate lifecycle automation, harder local debugging (curl needs `--cert/--key`), CPU for handshakes (mitigated by connection reuse and session resumption), and sidecar overhead (latency of about 1–3 ms and memory) if you use a mesh.

**Q: mTLS already authenticates the caller. Why would you still use JWTs?**
They answer different questions and live at different layers. **mTLS** proves *which workload* (service identity) is connecting, hop by hop (the transport is terminated at each proxy). A **JWT** carries *end-user identity and permissions* (`sub`, scopes, tenant) **end to end** across several hops, so `payments` knows which customer the request is acting for, and not only that `orders` called it. Use both: mTLS (workload identity, encryption, network-level allow-lists) plus a propagated JWT (user-level authorization), and validate `aud`/scopes at each service (see `spring` QA on OAuth2 audience validation).
```java
// service-to-service call: mTLS secures the channel; the user's token is propagated for authorization
restClient.get().uri("/v1/accounts/{id}", id)
          .header(HttpHeaders.AUTHORIZATION, "Bearer " + currentUserJwt)     // or token exchange (RFC 8693) for a narrower token
          .retrieve().body(Account.class);
```

**Q: How do you decide where TLS terminates (ALB, ingress, sidecar, or the app), and what changes for compliance?**
- **Edge termination at the ALB/ingress** (public cert from ACM): simple and cheap, but traffic inside the VPC is plaintext unless you re-encrypt.
- **End-to-end TLS (re-encrypt to the pod):** needed for PCI/HIPAA-style requirements or zero-trust; the ALB can re-encrypt to HTTPS targets.
- **NLB TLS passthrough:** the backend terminates TLS, which is required if you need the **client certificate** to reach the app (ALB mTLS "verify" or "passthrough" modes are available now, but with NLB passthrough you keep full control).
- **Mesh sidecar:** the app speaks plaintext on localhost, and the sidecar handles mTLS everywhere.
Decision: public traffic → TLS at the edge plus re-encryption; internal east-west traffic → mTLS by mesh or SSL bundles; regulated data → end-to-end with documented key management (KMS/HSM for CA keys), TLS ≥ 1.2 (prefer 1.3), strong ciphers only, and HSTS at the edge.

---

# QC. How to Scale a Database, and How to Scale a Microservice

## 1. Production Outage Scenario
**Flash sale, 12:00.** Traffic is 8× normal. Autoscaling takes `checkout` from 10 to 80 pods in 3 minutes.

- **Metrics:** DB CPU 100%, `pg_stat_activity` shows 2,400 connections (limit 500: `too many clients already`), replica lag 90s, p99 up from 120ms to 40s, and error rate 70%. **More pods made it worse**, because each new pod opened its pool of 30 connections and ran the same slow queries.
- **Impact:** a self-inflicted outage: the app tier scaled and the data tier could not.

## 2. Root Cause & Broken Code
Scaling the **stateless tier** without a plan for the **stateful tier**: connection amplification, no read offload, no caching, an unbounded query, and the HPA scaling on CPU only (not on the real bottleneck).
```yaml
# BROKEN
spring.datasource.hikari.maximum-pool-size: 30      # × 80 pods = 2,400 connections
```
```java
@Query("select o from Order o where o.customerId = :c order by o.createdAt desc")   // unbounded, runs on the primary
List<Order> history(String c);
```
```yaml
# HPA: CPU only, min 10, max 200, no scale-down stabilization, no connection budget
```

## 3. Staff-Level Fix
**Scale the DB in the right order (cheapest and safest first):**
1. **Measure and fix queries and indexes** (see `Database.md` Q2): the biggest wins are usually here. `pg_stat_statements`, `EXPLAIN (ANALYZE, BUFFERS)`.
2. **Cache** hot reads (Caffeine/Redis) with stampede protection (see `spring` Q34).
3. **Connection pooling/budgeting:** a pooler (PgBouncer, RDS Proxy) and `pool size × max pods ≤ ~80% of max_connections`.
4. **Read replicas** for read-heavy traffic, with read/write routing and awareness of replica lag (see `spring` Q10 for `AbstractRoutingDataSource`).
5. **Vertical scaling** (bigger instance, more IOPS): quick, has a ceiling.
6. **Partitioning** (one table split into partitions by range/hash inside a single database) for manageability and pruning.
7. **Sharding** (data split across multiple databases) for write scale beyond one node: the last resort because it complicates everything.
8. **CQRS/read models, archival of cold data, and an analytics store** to remove non-OLTP load.
```sql
-- declarative partitioning (Postgres): old partitions are dropped instantly, queries prune by date
CREATE TABLE orders (id uuid, customer_id uuid, created_at timestamptz NOT NULL, total numeric) PARTITION BY RANGE (created_at);
CREATE TABLE orders_2026_12 PARTITION OF orders FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
CREATE INDEX ON orders (customer_id, created_at DESC);
```
```yaml
spring.datasource.hikari: { maximum-pool-size: 8, connection-timeout: 1500 }      # 8 × 60 pods = 480 < 500... with a pooler in front
```
**Scale the microservice:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: checkout }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: checkout }
  minReplicas: 6
  maxReplicas: 40                                   # capped by what the DB can take
  metrics:
  - type: Resource
    resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
  - type: Pods
    pods: { metric: { name: http_server_requests_in_flight }, target: { type: AverageValue, averageValue: "40" } }
  behavior:
    scaleUp:   { stabilizationWindowSeconds: 0,   policies: [ { type: Percent, value: 100, periodSeconds: 30 } ] }
    scaleDown: { stabilizationWindowSeconds: 300, policies: [ { type: Pods, value: 2, periodSeconds: 60 } ] }
```
Service-level protections: **rate limiting and load shedding** at the gateway, **bulkheads and timeouts** (`spring` Q30), a **queue** to absorb write bursts (accept the order, process asynchronously), and **graceful degradation** (turn off recommendations first).
**Make it stateless:** sessions in Redis or JWT, files in S3, config externalized, no local scheduler state (ShedLock/CronJob), idempotent handlers. Readiness probes and `preStop` (see `spring` Q5), PodDisruptionBudget, and topology spread across AZs.

## 4. Concepts & Internals
**Scaling dimensions:** vertical (scale up: a bigger machine) vs horizontal (scale out: more instances). Stateless services scale horizontally almost freely; stateful stores need replication or partitioning.
- **Read replicas:** asynchronous replication ships the WAL/binlog to followers. Scale **reads** only, with replica lag (stale reads) and failover complexity.
- **Sharding (horizontal partitioning across nodes):** each shard holds a subset of rows chosen by a **shard key** (`hash(customer_id) % N`, a range, or a directory lookup). Writes scale linearly, but cross-shard queries/joins/transactions become hard, and resharding is painful. NoSQL stores (DynamoDB, Cassandra, Mongo) shard natively.
- **Amdahl/Universal Scalability Law:** adding instances gives diminishing returns once a shared resource (the DB, a lock, a connection pool) is the bottleneck, so scale the *bottleneck*, not what is cheap to scale.
- **Autoscaling signals:** CPU is a poor proxy for I/O-bound services. Better: requests in flight per pod, p95 latency, queue depth/consumer lag (KEDA), or RPS per pod.

Example: 100k rps read-heavy, 99% reads → add a cache (95% hit) and 3 replicas, and the primary sees 5k read rps + the writes, instead of sharding.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** every step adds operational complexity. Replicas add cost and stale reads; sharding adds routing logic and loses cross-shard joins/transactions; caches add invalidation bugs; aggressive autoscaling adds flapping and cold-start load (JIT warm-up, connection storms).

**Q: How do you choose a shard key, and how do you reshard without downtime? (Show consistent hashing.)**
A good shard key has **high cardinality, even distribution, and is present in most queries** (so a query hits one shard). `tenant_id` or `customer_id` is typical; avoid monotonically increasing keys (`created_at`, auto-increment) which create a hot shard, and keys with skew (one giant tenant: give it a dedicated shard). **Consistent hashing** with virtual nodes means adding a shard moves only about 1/N of the keys, instead of re-mapping everything as `hash % N` does.
```java
final class ConsistentHashRing {
    private final TreeMap<Long, String> ring = new TreeMap<>();
    private static final int VNODES = 200;
    void addShard(String shard)    { for (int i = 0; i < VNODES; i++) ring.put(hash(shard + "#" + i), shard); }
    void removeShard(String shard) { for (int i = 0; i < VNODES; i++) ring.remove(hash(shard + "#" + i)); }
    String shardFor(String key) {
        Map.Entry<Long, String> e = ring.ceilingEntry(hash(key));                // first vnode clockwise
        return (e != null ? e : ring.firstEntry()).getValue();
    }
    private static long hash(String s) { return Hashing.murmur3_128().hashString(s, UTF_8).asLong(); }
}
```
Online resharding recipe: (1) add the new shard and start **double-reading** (new first, then old), (2) **backfill** by copying keys whose owner changed (CDC for ongoing changes), (3) **verify** with checksums, (4) flip writes per key range behind a flag, (5) delete the moved data from the old shard after a safe period. Managed options (Vitess for MySQL, Citus for Postgres, Aurora Limitless, DynamoDB) do most of this for you.

**Q: HPA flaps (scales up and down every few minutes) and each scale-up causes latency spikes. What do you change?**
Causes and fixes: (1) a noisy or lagging metric, so use a smoothed metric and a `scaleDown.stabilizationWindowSeconds` (5–10 minutes) so a short dip does not remove capacity; (2) **cold starts**: new pods are not ready for 40–90 seconds (JVM warm-up, class loading, connection pools), so tune `startupProbe`, use CDS/AppCDS, keep a higher `minReplicas`, scale up earlier (a 50–60% CPU target) and use **predictive/scheduled scaling** for known peaks; (3) the **readiness gate**: only add the pod to the load balancer when it is warm (a warm-up endpoint or a gradual traffic ramp, `slow_start` on the ALB target group); (4) scale on a better signal (in-flight requests, queue lag); (5) cap `maxReplicas` by downstream capacity.
```yaml
# ALB target group slow start: a new target receives a linearly increasing share of traffic for 120s
slow_start: 120
```

---

# QD. AWS Auto Scaling (How It Works, Scenarios) and Elastic Load Balancers

## 1. Production Outage Scenario
**Marketing campaign, 18:00 traffic spike (3×).** The EC2 Auto Scaling Group (ASG) launches 12 new instances. Spring Boot takes about 4 minutes to start and pass the application health check.

- **Metrics:** ALB `HealthyHostCount` oscillates 6 → 0 → 6, `HTTPCode_ELB_503_Count` and `TargetResponseTime` spike. The ASG activity history reads "terminating instance: failed ELB health check", and the same instances are replaced over and over (a **launch-terminate death spiral**).
- **Secondary:** during scale-in at night, 0.4% of requests fail with 502 as instances are terminated with in-flight requests.

## 2. Root Cause & Broken Code
`health_check_grace_period` (60s) was shorter than the application's start-up time, so the ASG judged still-booting instances unhealthy and terminated them. Scale-in killed instances without draining. The scaling policy reacted to CPU averaged over 5 minutes, too slowly for a spike.
```hcl
# BROKEN (Terraform)
resource "aws_autoscaling_group" "app" {
  min_size = 2  max_size = 30  desired_capacity = 2
  health_check_type         = "ELB"
  health_check_grace_period = 60            # app needs ~240s
  target_group_arns         = [aws_lb_target_group.app.arn]
}
resource "aws_autoscaling_policy" "cpu" {
  policy_type = "TargetTrackingScaling"
  target_tracking_configuration { predefined_metric_specification { predefined_metric_type = "ASGAverageCPUUtilization" } target_value = 80 }
}
resource "aws_lb_target_group" "app" { deregistration_delay = 0 ... }       # no draining
```

## 3. Staff-Level Fix
```hcl
resource "aws_autoscaling_group" "app" {
  min_size = 4  max_size = 40
  health_check_type         = "ELB"
  health_check_grace_period = 300                           # > worst-case boot time
  default_instance_warmup   = 180                           # metrics from new instances ignored until warm
  vpc_zone_identifier       = var.private_subnets_3_azs     # spread across AZs
  target_group_arns         = [aws_lb_target_group.app.arn]
  launch_template { id = aws_launch_template.app.id  version = "$Latest" }   # baked AMI / container image
  warm_pool { pool_state = "Stopped"  min_size = 4 }        # pre-initialized instances: faster scale-out
  instance_refresh { strategy = "Rolling"  preferences { min_healthy_percentage = 90 } }
  initial_lifecycle_hook {                                  # run a drain/deregister script before termination
    name = "drain" lifecycle_transition = "autoscaling:EC2_INSTANCE_TERMINATING" heartbeat_timeout = 120 default_result = "CONTINUE" }
}

resource "aws_autoscaling_policy" "rps" {                   # scale on load per target, a leading indicator
  name = "rps-per-target" autoscaling_group_name = aws_autoscaling_group.app.name policy_type = "TargetTrackingScaling"
  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label = "${aws_lb.app.arn_suffix}/${aws_lb_target_group.app.arn_suffix}" }
    target_value = 300
  }
}
resource "aws_autoscaling_schedule" "campaign" {            # known peak: scale ahead of time
  scheduled_action_name = "campaign" autoscaling_group_name = aws_autoscaling_group.app.name
  recurrence = "30 17 * * *" min_size = 12 max_size = 40 desired_capacity = 12
}

resource "aws_lb_target_group" "app" {
  deregistration_delay = 60                                 # connection draining for in-flight requests
  slow_start           = 60
  health_check { path = "/actuator/health/readiness" interval = 10 healthy_threshold = 2 unhealthy_threshold = 3 timeout = 5 }
}
```
Application side: `server.shutdown=graceful`, a short `preStop`/lifecycle hook, and readiness that turns false on SIGTERM (see `spring` Q5). For containers (ECS/EKS) the same ideas apply: ECS service auto scaling (target tracking on `ALBRequestCountPerTarget`), `healthCheckGracePeriodSeconds`, `deregistration_delay`, and for EKS the HPA/Cluster Autoscaler or Karpenter.

## 4. Concepts & Internals
**How EC2 Auto Scaling works:**
- A **Launch Template** (AMI, instance type, user data, security groups, IAM role) and an **Auto Scaling Group** with `min / desired / max` capacity, spanning multiple AZs (it rebalances across AZs).
- **Health checks:** EC2 status checks (instance dead) and optionally **ELB health checks** (app unhealthy). An unhealthy instance is terminated and replaced. The **grace period** delays the first check after launch.
- **Scaling policies:** **Target tracking** (keep a metric near a target: CPU, `ALBRequestCountPerTarget`, a custom metric; the simplest, best default), **Step scaling** (alarm thresholds with graduated steps), **Simple scaling** (with a cooldown), **Scheduled** (known events), **Predictive** (ML forecasts from 14 days of history, pre-scales).
- **Warm-up / cooldown:** avoid counting not-yet-ready instances (and avoid thrashing). **Lifecycle hooks** pause launch/termination so you can run bootstrap or drain scripts. **Instance refresh** performs rolling replacement for new AMIs. **Scale-in protection** protects specific instances. **Termination policy** chooses which instance goes first (default: balance AZs, then oldest launch template/config).

**Elastic Load Balancing:**
| Type | Layer | Strengths | Use |
|---|---|---|---|
| **ALB** | 7 (HTTP/HTTPS/gRPC, WebSocket) | Host/path/header routing, redirects, auth (OIDC/Cognito), WAF, target groups for EC2/IP/Lambda/ECS | Web apps and microservices |
| **NLB** | 4 (TCP/UDP/TLS) | Millions of requests/s, ultra-low latency, **static/Elastic IPs**, TLS passthrough, preserves the client IP | Non-HTTP protocols, extreme throughput, PrivateLink, fixed IP allow-listing |
| **GWLB** | 3 | Insert third-party appliances (firewalls, IDS) transparently | Network security virtual appliances |
| CLB | 4/7 (legacy) | | Avoid for new designs |
How it works: DNS resolves the load balancer name to one IP per enabled AZ node. The listener (port/protocol) applies **rules** (conditions → forward/redirect/fixed response). It picks a healthy target from the **target group** (round robin, or **least outstanding requests** for ALB), and active **health checks** remove failing targets. **Cross-zone load balancing** spreads evenly across AZs (on by default for ALB), **stickiness** (cookie) pins a client to a target, **deregistration delay** drains in-flight requests, and **idle timeout** (ALB default 60s) closes idle connections.

Example flow: user → Route 53 → ALB (TLS terminated with an ACM certificate) → rule `/api/orders/*` → target group `orders` → healthy instance in AZ-b → response.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** over-provisioning for safety costs money; aggressive scale-in risks capacity shortfalls; warm pools and predictive scaling add configuration and cost; ALB charges per hour plus LCUs; cross-AZ data transfer is billed; target tracking can overshoot during flapping metrics.

**Q: The ALB returns sporadic 502s even with healthy targets. What is a classic cause, and how do you fix it?**
**Keep-alive mismatch:** the ALB idle timeout (default 60 s) is *longer* than the backend's keep-alive timeout (Tomcat default 20 s / Node 5 s). The backend closes an idle connection at the same moment the ALB reuses it for a new request, so the request hits a closed socket and the ALB returns 502. Rule: **backend keep-alive timeout > ALB idle timeout** (for example 65–75 s vs 60 s).
```yaml
server:
  tomcat:
    keep-alive-timeout: 75s            # > ALB idle timeout (60s)
    max-keep-alive-requests: 1000
    connection-timeout: 20s
```
Other 502/504 causes: the app closing connections on shutdown without draining (fix: graceful shutdown + deregistration delay), an app timeout longer than the ALB timeout (504; set the client/app timeout below the ALB's), and security-group/health-check path misconfiguration. Check the ALB access logs (`elb_status_code` vs `target_status_code`) to see whether the ALB or the target generated the error.

**Q: Choose a scaling policy for each scenario: (a) steady daytime traffic with gentle growth, (b) a known 6 pm flash sale, (c) a queue-driven worker fleet, (d) unpredictable bursts with a slow-starting app.**
| Scenario | Policy | Why |
|---|---|---|
| (a) Gentle growth | **Target tracking** on `ALBRequestCountPerTarget` (or CPU ~60%) | Self-adjusting, minimal tuning |
| (b) Known flash sale | **Scheduled** (raise min before the event) + target tracking for the overshoot | Capacity is ready *before* the spike (no boot delay) |
| (c) Queue workers | Target tracking on a **backlog-per-instance** custom metric = `ApproximateNumberOfMessagesVisible / instance count` | Scales on work waiting, not CPU |
| (d) Bursty + slow start | **Warm pool** + **step scaling** with aggressive scale-out, a higher `min`, a lower target (50%), and **predictive** scaling if patterns exist | Hides the boot time and over-provisions slightly |
```bash
# backlog-per-instance metric for workers (CloudWatch): publish every minute
aws cloudwatch put-metric-data --namespace App --metric-name BacklogPerInstance --value $(( visible / instances ))
# target value = acceptable backlog = (target latency) / (average processing time per message)
# e.g. latency target 60 s, 2 s per message → backlog per instance target ≈ 30
```

---

# QE. Message Queues: AWS SQS and SNS (How Used, for What Purpose)

## 1. Production Outage Scenario
**Invoice generation, month-end.** Each customer invoice is generated by a worker that consumes SQS messages.

- **Metrics:** `ApproximateNumberOfMessagesNotVisible` (in flight) oscillates, the same invoice appears 2–4 times in S3, and customers get duplicate emails. The queue's `NumberOfMessagesReceived` is 3× `NumberOfMessagesSent`, and the bill for SQS requests triples.
- **A single malformed message** is received more than 1,400 times (poison pill), consuming workers continuously.

## 2. Root Cause & Broken Code
- The **visibility timeout** (30s default) is shorter than the processing time (about 90s for large customers), so SQS makes the message visible again while the first worker is still processing it. A second worker picks it up: **concurrent duplicate processing**.
- No **dead-letter queue (DLQ)**: the poison message is retried forever.
- The consumer acknowledges (deletes) *before* completing the work in one code path, and is not idempotent.
```java
// BROKEN
@SqsListener("invoice-queue")                                  // default visibility 30s, no DLQ, no idempotency
public void on(String body) {
    sqs.deleteMessage(...);                                     // ack first: a crash after this loses the invoice
    invoiceService.generate(parse(body));                       // 90s
}
```

## 3. Staff-Level Fix
**Queue configuration (Terraform):**
```hcl
resource "aws_sqs_queue" "invoice_dlq" { name = "invoice-dlq"  message_retention_seconds = 1209600 }          # 14 days to investigate
resource "aws_sqs_queue" "invoice" {
  name                       = "invoice-queue"
  visibility_timeout_seconds = 300                                   # >= 6 × typical processing time (and >= Lambda timeout if used)
  receive_wait_time_seconds  = 20                                    # long polling: fewer empty receives, lower cost
  message_retention_seconds  = 345600
  redrive_policy = jsonencode({ deadLetterTargetArn = aws_sqs_queue.invoice_dlq.arn, maxReceiveCount = 5 })
}
```
**Consumer (Spring Cloud AWS 3.x):**
```java
@SqsListener(value = "invoice-queue", maxConcurrentMessages = "10", maxMessagesPerPoll = "5",
             acknowledgementMode = "ON_SUCCESS")                     // delete only after the method returns normally
public void on(@Payload InvoiceRequested msg, Visibility visibility) {
    if (!processed.claim("invoice:" + msg.invoiceId())) return;      // idempotency (unique key); duplicates are harmless
    var heartbeat = scheduler.scheduleAtFixedRate(() -> visibility.changeTo(120), 60, 60, SECONDS);   // extend visibility while working
    try { invoiceService.generate(msg); }
    finally { heartbeat.cancel(false); }                             // exception → no ack → retry → DLQ after maxReceiveCount
}
```
```yaml
spring.cloud.aws.sqs.listener: { poll-timeout: 20s, max-messages-per-poll: 5 }
```
**SNS → SQS fan-out (publish once, many independent consumers):**
```hcl
resource "aws_sns_topic" "orders" { name = "order-events" }
resource "aws_sns_topic_subscription" "invoice" {
  topic_arn = aws_sns_topic.orders.arn  protocol = "sqs"  endpoint = aws_sqs_queue.invoice.arn
  raw_message_delivery = true                                          # no SNS envelope
  filter_policy = jsonencode({ eventType = ["OrderPaid"] })            # only the events this consumer needs
}
# plus an aws_sqs_queue_policy allowing sns.amazonaws.com to SendMessage from that topic ARN
```
```java
snsClient.publish(PublishRequest.builder().topicArn(topic).message(json)
    .messageAttributes(Map.of("eventType", attr("OrderPaid"))).build());   // consumers filter on attributes
```
**Large payloads (> 256 KB):** use the *SQS Extended Client* (payload to S3, pointer in the message) or the claim-check pattern (see `Kafka.md` Q4). **Outbox pattern:** publish to SNS/SQS from an outbox relay, never directly inside the DB transaction (see `Kafka.md` Q9).

**How to answer "how did you use it in your project":** state the use case (async invoice/email/notification generation, buffering write bursts, decoupling the order service from fulfillment, fan-out of an order-paid event to billing, shipping, analytics), the queue type chosen (Standard vs FIFO) and why, the configuration you tuned (visibility timeout, DLQ, long polling, batch size, concurrency), the idempotency strategy, monitoring (`ApproximateAgeOfOldestMessage`, DLQ depth alarms) and a failure story with the fix.

## 4. Concepts & Internals
| | **SQS** (Simple Queue Service) | **SNS** (Simple Notification Service) |
|---|---|---|
| Model | **Queue**: messages stored until a consumer processes and deletes them (pull) | **Pub/sub topic**: pushes copies to all subscribers (SQS, Lambda, HTTP, email, SMS, Firehose) |
| Delivery | One consumer per message (competing consumers) | Fan-out: every subscriber gets each message |
| Persistence | Retained up to 14 days | No storage: delivery with retries (use SQS subscriptions for durability) |
| Typical use | Work queues, buffering, decoupling | Event broadcast, notifications, fan-out |

**Queue types:** *Standard* (nearly unlimited throughput, **at-least-once**, best-effort ordering), *FIFO* (exactly-once *processing within a 5-minute dedup window*, strict order per `MessageGroupId`, throughput up to 300 msg/s per API action (3,000 with batching), higher in high-throughput mode).
**Mechanics:** a consumer calls `ReceiveMessage` (long polling up to 20s); the message becomes **invisible** for the visibility timeout; the consumer `DeleteMessage` on success; if it does not, the message reappears and its `ReceiveCount` increases; at `maxReceiveCount` the **redrive policy** moves it to the DLQ. Delay queues and per-message `DelaySeconds` (max 15 min) postpone delivery.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** at-least-once delivery forces idempotent consumers. Standard queues give no ordering guarantee. FIFO has throughput limits and per-group head-of-line blocking (a failing message blocks its group). SQS has no replay once deleted (Kafka/Kinesis do) and a 256 KB message limit. SNS fan-out needs queue policies and filter-policy governance. You pay per request, so tune long polling and batching.

**Q: Standard vs FIFO: when do you pick FIFO, and how do `MessageGroupId` and deduplication work?**
Pick FIFO only when **ordering per entity** or **deduplication** is a hard requirement (for example account ledger updates, per-order state transitions). `MessageGroupId` defines the ordering lane (use the entity id, so different orders process in parallel while one order's events stay in order). Within a group, messages are delivered **one at a time in order**: while one is in flight (or failing), later messages of that group wait, so a poison message blocks only its own group, and a DLQ is essential. `MessageDeduplicationId` (or content-based dedup) makes a repeated send within 5 minutes a no-op, which handles producer retries but is **not** a substitute for consumer idempotency.
```java
sqs.sendMessage(SendMessageRequest.builder().queueUrl(fifoUrl).messageBody(json)
    .messageGroupId(orderId)                        // order per order
    .messageDeduplicationId(eventId)                // producer-retry dedup (5 min)
    .build());
```
If throughput is the priority and the consumer can tolerate reordering, use Standard with version numbers in the payload and idempotent state transitions.

**Q: A job runs for 40 minutes. How do you handle it with SQS (the maximum visibility timeout is 12 hours, but long timeouts delay retries after a crash)?**
Use a **short visibility timeout plus a heartbeat** that extends it while the worker is alive: if the worker dies, the message becomes visible again within the short window (fast failover), and if it is alive the heartbeat keeps extending. Also checkpoint progress (so a retry resumes, not restarts), and consider whether SQS is the right tool: for long-running multi-step work use **Step Functions** or AWS Batch, with SQS only as the trigger.
```java
// manual heartbeat using the SQS API (works with any client)
ScheduledFuture<?> hb = scheduler.scheduleAtFixedRate(() ->
    sqs.changeMessageVisibility(r -> r.queueUrl(url).receiptHandle(handle).visibilityTimeout(120)), 60, 60, SECONDS);
try { runJob(); sqs.deleteMessage(r -> r.queueUrl(url).receiptHandle(handle)); }
finally { hb.cancel(false); }
```
Keep the total below the 12-hour cap per receive (each extension is counted from now, and the sum is capped at 12 hours), and alert if `ApproximateAgeOfOldestMessage` grows.

---

**Batch 10 done (microservices.md: monolith vs microservices + shared DB, TLS vs mTLS, scaling DB and services, AWS Auto Scaling + ELB, SQS/SNS).**
Say "continue" for Batch 11: Saga pattern, API Gateway and Spring Cloud Gateway, Feign client, circuit breaker with Resilience4j (and Hystrix, which is deprecated), and the slow-microservice remediation question.


---

# BATCH 11 — microservices.md: Saga, API Gateway + Spring Cloud Gateway, Feign, Circuit Breaker (Resilience4j / Hystrix), Slow-Microservice Remediation
Follow-up answers are included inside each question (section 5).
Still to come in this file: optimization (caching, cron jobs), ELK, Sleuth/Zipkin (now Micrometer Tracing), VPC and DNS, testing a third-party service outside a VPC, token-based REST authentication and token exchange, the PUT endpoint. (`Spring Cloud Config Server` was answered in `spring` Batch 7.)

---

# QA. What Is the Saga Pattern? Why Use It? Example (E-commerce)

## 1. Production Outage Scenario
**Checkout, Tuesday 14:10.** The inventory service has a 6-minute brown-out. During it, `order-service` charged customers, then failed to reserve stock.

- **Metrics:** 2,700 orders in state `PAYMENT_DONE` that never progress, customer-support tickets "charged but no order", payment-provider settlement is ₹58 lakh higher than confirmed orders. No alert: every service looked individually healthy, and the failure was in the **gap between steps**.
- **Impact:** manual refunds, reconciliation work for finance, and chargebacks.

## 2. Root Cause & Broken Code
A multi-service business transaction was implemented as a sequence of calls with **no recovery plan**: no compensation for the earlier steps, no persisted progress, no timeout.
```java
// BROKEN
public void placeOrder(Cart c) {
    Order o = orderRepo.save(Order.pending(c));
    paymentClient.charge(o);                      // succeeds
    inventoryClient.reserve(o);                   // times out → exception → payment is never reversed
    orderRepo.markConfirmed(o);                   // never reached; the order stays PENDING forever
}
```
A distributed (2PC/XA) transaction is not an option: the services have different databases, a coordinator is a bottleneck and single point of failure, locks are held across the network, and most modern stores/APIs (Kafka, DynamoDB, payment gateways) do not support XA.

## 3. Staff-Level Fix: an orchestrated saga with persisted state, timeouts and idempotent compensations
```sql
CREATE TABLE saga (
  saga_id uuid PRIMARY KEY, order_id uuid NOT NULL, state text NOT NULL,        -- STARTED|INVENTORY_RESERVED|PAID|COMPLETED|COMPENSATING|CANCELLED|NEEDS_ATTENTION
  step_deadline timestamptz NOT NULL, attempts int NOT NULL DEFAULT 0, version bigint NOT NULL DEFAULT 0, updated_at timestamptz DEFAULT now());
CREATE INDEX ON saga (state, step_deadline) WHERE state NOT IN ('COMPLETED','CANCELLED');
```
```java
@Service
class OrderSagaOrchestrator {

    @Transactional
    public void start(Order o) {
        sagaRepo.save(Saga.started(o.id(), now().plusSeconds(30)));
        outbox.command("inventory.commands", new ReserveInventory(o.id(), o.items()));      // step 1 (reversible)
    }

    @KafkaListener(topics = "saga.replies", groupId = "order-saga")
    @Transactional
    public void on(SagaReply r) {
        Saga s = sagaRepo.findByOrderId(r.orderId()).orElseThrow();
        if (s.alreadyHandled(r.messageId())) return;                                        // idempotent consumer
        switch (s.state() + ":" + r.type()) {
            case "STARTED:INVENTORY_RESERVED" -> { s.to(INVENTORY_RESERVED, 60);  outbox.command("payment.commands", new ChargePayment(r.orderId(), r.amount())); }   // step 2
            case "INVENTORY_RESERVED:PAYMENT_SUCCEEDED" -> { s.to(PAID, 30);       outbox.command("order.commands", new ConfirmOrder(r.orderId())); }                  // pivot passed
            case "PAID:ORDER_CONFIRMED" -> s.to(COMPLETED, 0);
            case "STARTED:INVENTORY_FAILED" -> s.to(CANCELLED, 0);                                                                      // nothing to undo
            case "INVENTORY_RESERVED:PAYMENT_FAILED" -> { s.to(COMPENSATING, 60); outbox.command("inventory.commands", new ReleaseInventory(r.orderId())); }          // compensate step 1
            case "COMPENSATING:INVENTORY_RELEASED" -> s.to(CANCELLED, 0);
            default -> log.warn("ignored {} in {}", r.type(), s.state());
        }
        sagaRepo.save(s);
    }

    @Scheduled(fixedDelay = 10_000) @SchedulerLock(name = "sagaTimeouts", lockAtMostFor = "PT30S")
    @Transactional
    public void timeouts() {
        sagaRepo.findOverdue(now(), 100).forEach(s -> {
            if (s.attempts() >= 5) { s.to(NEEDS_ATTENTION, 0); alerts.page("saga stuck " + s.sagaId()); }     // human escalation
            else { s.retry(backoff(s.attempts())); outbox.command(s.currentCommandTopic(), s.currentCommand()); }       // re-send the SAME command (idempotent)
        });
    }
}
// Every participant dedupes by (sagaId, step): reserve/charge/release are idempotent, and compensations are retried until they succeed.
```
**Alternative on AWS: Step Functions** as the orchestrator, with built-in retries, catch and compensation:
```json
{ "StartAt": "ReserveInventory",
  "States": {
    "ReserveInventory": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "Parameters": {"FunctionName": "reserve"},
        "Retry": [ { "ErrorEquals": ["States.Timeout","Lambda.ServiceException"], "IntervalSeconds": 2, "MaxAttempts": 4, "BackoffRate": 2 } ],
        "Catch": [ { "ErrorEquals": ["States.ALL"], "Next": "CancelOrder" } ], "Next": "ChargePayment" },
    "ChargePayment": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "Parameters": {"FunctionName": "charge"},
        "Catch": [ { "ErrorEquals": ["States.ALL"], "Next": "ReleaseInventory" } ], "Next": "ConfirmOrder" },
    "ReleaseInventory": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "Parameters": {"FunctionName": "release"}, "Next": "CancelOrder" },
    "ConfirmOrder": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "Parameters": {"FunctionName": "confirm"}, "End": true },
    "CancelOrder":  { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "Parameters": {"FunctionName": "cancel"},  "End": true } } }
```
Other engines: Temporal/Cadence (durable code-based workflows), Camunda/Zeebe, Axon, Eventuate Tram.

## 4. Concepts & Internals
**Saga:** a sequence of **local ACID transactions**, one per service. After each one the service publishes an event/reply. If a step fails, the saga runs **compensating transactions** (semantic undo) for the steps already completed. It trades *atomicity + isolation* for *availability + autonomy*, which gives **eventual consistency (BASE)**.

**E-commerce example:** `CreateOrder (PENDING)` → `ReserveInventory` → `ChargePayment` → `ConfirmOrder`. Failure at payment → compensate: `ReleaseInventory` → `CancelOrder`.
| Step | Local transaction | Compensation |
|---|---|---|
| 1 | Order service: create order `PENDING` | Mark order `CANCELLED` |
| 2 | Inventory: reserve stock | Release reservation |
| 3 | Payment: authorize/charge | Void/refund |
| 4 | Order service: `CONFIRMED` (final) | none (cannot fail business-wise) |

**Two coordination styles:**
| | **Choreography** | **Orchestration** |
|---|---|---|
| Control | Each service reacts to events and emits the next one | A central orchestrator sends commands and tracks state |
| Pros | No central component, loose coupling, simple for 2–3 steps | Explicit flow, easy to monitor/debug/change, compensation in one place, no cyclic dependencies |
| Cons | Flow is implicit (hard to see/trace), cyclic dependencies, hard to evolve | Orchestrator is an additional component to build/run (but not a distributed lock) |
**Transaction types in a saga:** *compensable* (can be undone), the **pivot** (the point of no return: the step after which the saga must complete: for example payment captured), and *retriable* steps after the pivot (must eventually succeed, so retry until they do).
**Isolation problem:** sagas have no isolation, so other transactions can see intermediate states (a reserved item that is later released). Countermeasures: **semantic lock** (a `PENDING` flag on the record), **commutative updates**, **pessimistic view** (reorder steps so risk is low), **re-read value** before updating, and **versioning**.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** more code and moving parts (state, timeouts, compensations), eventual consistency visible to users, hard to test all failure interleavings, and the need for idempotency everywhere and for the outbox pattern (`Kafka.md` Q9). 2PC would be simpler to reason about but is not viable across independent services.

**Q: What if a compensation itself fails, or an action cannot be undone (an email was sent, a parcel shipped)?**
(1) **Order the steps** so irreversible/external actions come **last** (after the pivot), and use *reservations/authorizations* (reversible) before captures. (2) Make compensations **idempotent and retried indefinitely** with backoff, because a compensation must eventually succeed. (3) If it keeps failing, move the saga to `NEEDS_ATTENTION` and **escalate to a human work queue** with full context. (4) For non-undoable effects, use a **compensating business action** (an apology email, a refund, a return label), not a technical rollback.
```java
@Retryable(retryFor = TransientException.class, maxAttempts = 8, backoff = @Backoff(delay = 500, multiplier = 2, maxDelay = 60_000, random = true))
void releaseInventory(UUID orderId) { inventory.release(orderId); }      // idempotent: releasing twice is a no-op
@Recover void giveUp(TransientException e, UUID orderId) { manualQueue.enqueue("RELEASE_INVENTORY", orderId, e.getMessage()); alerts.page(...); }
```

**Q: Choreography or orchestration for this system? How do you decide?**
Use **choreography** for simple, stable flows with 2–3 services where services are owned by different teams that should not depend on a central coordinator (for example "OrderPlaced" fanned out to email, analytics, loyalty, which are not part of a rollback). Use **orchestration** when the flow has more than ~3 steps, conditional branches, compensation, timeouts, or needs auditability (payments, onboarding, booking). The orchestrator holds *process* knowledge only, never business rules, which stay in the services. Whichever you choose: persist saga state, correlate with a `sagaId`/trace id, set timeouts per step, and expose a "where is my order" status API.

---

# QB. API Gateway (and Spring Cloud Gateway)

## 1. Production Outage Scenario
**Mobile launch day, 10:00.** All 40 routes behind the gateway slow to a crawl at the same time, although only the `/recommendations` backend is slow.

- **Metrics:** gateway p99 from 60ms to 29s on **every** route, Netty event-loop threads at 100% "busy" but CPU only 20%, connection-pool pending acquisitions growing, 504s. Backends (other than recommendations) are idle and healthy.
- **Root signal in the thread dump:** event-loop threads `reactor-http-nio-*` blocked in `JdbcTemplate.queryForObject` (an API-key lookup in a custom filter).

## 2. Root Cause & Broken Code
Spring Cloud Gateway is built on **Spring WebFlux/Netty**, a small fixed set of event-loop threads (≈ number of cores). A custom global filter made a **blocking JDBC call** on an event-loop thread, so every in-flight request on that thread stalled. In addition, there were no per-route timeouts and no circuit breaker, so one slow backend consumed connections for everyone.
```java
// BROKEN
@Component
class ApiKeyFilter implements GlobalFilter {
    public Mono<Void> filter(ServerWebExchange ex, GatewayFilterChain chain) {
        String key = ex.getRequest().getHeaders().getFirst("X-Api-Key");
        boolean ok = jdbc.queryForObject("select count(*) from api_keys where k=?", Integer.class, key) > 0;   // BLOCKS the event loop
        return ok ? chain.filter(ex) : unauthorized(ex);
    }
}
```
```yaml
# BROKEN (also the shape shown in the notes: invalid keys such as "-id", "path=" and a Hystrix-style filter)
spring.cloud.gateway.routes:
  - id: Order_Service
    uri: http://order-service:8080            # no timeouts, no load-balancing, no fallback
```

## 3. Staff-Level Fix
```java
@Component
class ApiKeyFilter implements GlobalFilter, Ordered {
    private final ReactiveStringRedisTemplate redis;                                 // non-blocking cache of valid key hashes
    public Mono<Void> filter(ServerWebExchange ex, GatewayFilterChain chain) {
        String key = ex.getRequest().getHeaders().getFirst("X-Api-Key");
        if (key == null) return reject(ex, 401);
        return redis.opsForSet().isMember("api-keys", sha256(key))
            .timeout(Duration.ofMillis(100)).onErrorReturn(false)                    // fail closed on cache trouble
            .flatMap(ok -> ok ? chain.filter(ex) : reject(ex, 401));
    }
    public int getOrder() { return -10; }
}
// If a blocking call is unavoidable: Mono.fromCallable(() -> blocking()).subscribeOn(Schedulers.boundedElastic())
```
**Correct, production-shaped route configuration:**
```yaml
spring:
  cloud:
    gateway:
      httpclient:
        connect-timeout: 500
        response-timeout: 3s                      # default for all routes
        pool: { type: elastic, max-idle-time: 30s, max-connections: 500 }
      default-filters:
        - DedupeResponseHeader=Access-Control-Allow-Origin
        - RemoveRequestHeader=Cookie
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE                 # load-balanced through discovery (K8s service name / Eureka)
          predicates:
            - Path=/order/**
            - Method=GET,POST
          filters:
            - StripPrefix=0
            - name: CircuitBreaker                # Resilience4j (Hystrix is gone)
              args: { name: orderCb, fallbackUri: "forward:/fallback/orders" }
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
                key-resolver: "#{@userKeyResolver}"
            - name: Retry
              args: { retries: 2, statuses: BAD_GATEWAY, methods: GET, backoff: { firstBackoff: 50ms, maxBackoff: 500ms, factor: 2 } }   # idempotent methods only
          metadata: { response-timeout: 2000, connect-timeout: 300 }              # per-route override
        - id: recommendations
          uri: lb://RECS
          predicates: [ "Path=/recs/**" ]
          metadata: { response-timeout: 800 }                                      # a slow, non-critical backend gets a tight budget
```
```java
@RestController class FallbackController {
    @GetMapping("/fallback/orders")
    ResponseEntity<ProblemDetail> orders() {
        return ResponseEntity.status(503).header("Retry-After", "5").body(ProblemDetail.forStatusAndDetail(HttpStatus.SERVICE_UNAVAILABLE, "Orders temporarily unavailable"));
    }
}
```
Authentication at the edge (resource server):
```java
@Bean SecurityWebFilterChain security(ServerHttpSecurity http) {
    return http.authorizeExchange(a -> a.pathMatchers("/actuator/health/**").permitAll().anyExchange().authenticated())
               .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults())).csrf(ServerHttpSecurity.CsrfSpec::disable).build();
}
```
Run **multiple replicas** behind an NLB/ALB, size memory for Netty buffers, and keep the gateway **free of business logic**.

## 4. Concepts & Internals
**API Gateway:** a single entry point that sits between clients and the microservices. Responsibilities: **routing** (path/host/header predicates), **authentication/authorization** (JWT validation, API keys), **rate limiting/throttling**, **TLS termination**, **request/response transformation**, **aggregation** (compose several backend calls), **resilience** (timeouts, circuit breaker, retry), **observability** (access logs, metrics, trace-id injection), **canary/weighted routing**, **caching**, and **protocol translation** (REST ↔ gRPC/WebSocket).
**Spring Cloud Gateway concepts:** a **Route** (id, uri, predicates, filters); a **Predicate** decides whether a route matches (`Path`, `Host`, `Method`, `Header`, `Query`, `Weight`, `After`); a **Filter** modifies the request/response (**GatewayFilter** per route, **GlobalFilter** for all). The request goes through `DispatcherHandler → RoutePredicateHandlerMapping → FilteringWebHandler (filter chain) → Netty HTTP client → backend`.
**Options:** Spring Cloud Gateway (JVM, code-extensible; there is also a servlet-based "Gateway MVC" variant), **AWS API Gateway** (managed: REST/HTTP/WebSocket APIs, usage plans, authorizers (Cognito/Lambda/JWT), stage variables, caching, WAF integration, Lambda proxy; limits: 29 s integration timeout, 10 MB payload), Kong/NGINX/Envoy/Traefik (high-performance, plugin ecosystems), Istio ingress gateway (mesh edge).
**Pattern variants:** **BFF (Backend for Frontend)**: a gateway/service per client type (web, mobile) that shapes responses for that client. **Gateway vs service mesh:** the gateway handles **north-south** (client → cluster) traffic; the mesh handles **east-west** (service ↔ service) with mTLS, retries and telemetry.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** the gateway is a **critical path and a potential single point of failure/bottleneck** (run it HA, load-test it, keep it thin). It adds a network hop (about 1–5 ms). Putting business logic or heavy aggregation in it creates a "god gateway" owned by nobody. Reactive programming is hard to debug (a single blocking call hurts everyone).

**Q: Implement per-user rate limiting at the gateway. What happens if Redis is down?**
Spring Cloud Gateway's `RequestRateLimiter` uses a **token bucket** in Redis (a Lua script, atomic): `replenishRate` tokens/second, `burstCapacity` bucket size. The `KeyResolver` picks the bucket key.
```java
@Bean KeyResolver userKeyResolver() {
    return ex -> ex.getPrincipal().map(p -> p.getName())                         // per authenticated user
                   .switchIfEmpty(Mono.just(Optional.ofNullable(ex.getRequest().getRemoteAddress()).map(a -> a.getAddress().getHostAddress()).orElse("anon")));
}
```
Behavior on Redis failure: by default the filter **fails open** (it allows requests; `spring.cloud.gateway.redis-rate-limiter.deny-empty-key` and `empty-key-status-code` govern *missing keys*, not an outage). Decide deliberately: for protection against abuse, keep fail-open for availability but add a **local fallback limiter** (an in-memory Resilience4j `RateLimiter` or Bucket4j per instance with a generous limit) and alert on Redis errors. Return `429` with `Retry-After` and `X-RateLimit-*` headers, and give different limits per plan (a resolver that maps API key → tier).

**Q: AWS API Gateway vs Spring Cloud Gateway (or an ALB): how do you choose?**
| | AWS API Gateway | Spring Cloud Gateway | ALB |
|---|---|---|---|
| Ops | Fully managed, scales automatically | You run and scale it (K8s/ECS) | Managed |
| Auth | Built-in Cognito/JWT/Lambda authorizers, API keys + usage plans | Code/filters (Spring Security) | OIDC/Cognito listener auth |
| Customization | Mapping templates/limits | Full Java extensibility | Rule-based routing only |
| Limits | 29 s timeout, 10 MB payload, per-request pricing | Your limits | 60 s idle default, no per-API throttling |
| Best for | Serverless/Lambda backends, public APIs with monetization/throttling | Complex custom edge logic, JVM shops | Simple L7 routing to services |
Common combination: CloudFront/WAF → ALB → Spring Cloud Gateway (or API Gateway for the public developer API) → services. Avoid stacking multiple gateways unless each has a distinct role, since each adds latency and failure modes.

---

# QC. Advantages of the Feign Client (and How to Use It Well)

## 1. Production Outage Scenario
**Order service, 16:30.** The `inventory` service degrades (p99 25s). `order-service` threads all end up blocked and the service stops responding, including endpoints that do not call inventory.

- **Metrics:** Tomcat busy threads 200/200, response time of every endpoint above 60s, then the pods are killed by liveness probes. The Feign client logs show `Read timed out` only **after** 60 seconds.
- **Second incident:** a "retry for resilience" `Retryer` was added to `POST /payments` through Feign and produced duplicate charges.

## 2. Root Cause & Broken Code
Feign's **default timeouts are long** (connect 10 s, read 60 s), no circuit breaker, no bulkhead, and retries enabled on a non-idempotent call.
```java
// BROKEN
@FeignClient(name = "inventory")                                   // defaults: connect 10s, read 60s; no fallback
interface InventoryClient { @GetMapping("/stock/{sku}") Stock get(@PathVariable String sku); }

@Bean Retryer retryer() { return new Retryer.Default(100, 1000, 5); }   // global: retries POST /payments too
```
```java
catch (FeignException e) { throw new RuntimeException("failed"); }   // loses the status and body: callers cannot tell 404 from 503
```

## 3. Staff-Level Fix
```java
@FeignClient(name = "inventory", url = "${clients.inventory.url}", configuration = InventoryFeignConfig.class,
             fallbackFactory = InventoryFallbackFactory.class)
interface InventoryClient {
    @GetMapping("/v1/stock/{sku}") Stock get(@PathVariable String sku);
    @PostMapping("/v1/reservations") Reservation reserve(@RequestHeader("Idempotency-Key") String key, @RequestBody ReserveRequest r);
}

@Configuration
class InventoryFeignConfig {
    @Bean Request.Options options() { return new Request.Options(300, TimeUnit.MILLISECONDS, 800, TimeUnit.MILLISECONDS, true); }   // connect 300ms, read 800ms
    @Bean Retryer retryer() { return Retryer.NEVER_RETRY; }                                // retries belong to Resilience4j, and only for idempotent calls
    @Bean ErrorDecoder errors() {
        return (key, res) -> switch (res.status()) {
            case 404 -> new StockNotFoundException(key);
            case 409 -> new ReservationConflictException(key);
            case 429, 503 -> new RetryableUpstreamException(res.status(), retryAfter(res));  // distinguishable, retryable
            default -> new UpstreamException(res.status(), key);
        };
    }
    @Bean RequestInterceptor propagate() {                                                  // auth + tracing headers on every call
        return t -> { t.header("Authorization", "Bearer " + tokens.current()); t.header("X-Correlation-Id", MDC.get("traceId")); };
    }
    @Bean Logger.Level level() { return Logger.Level.BASIC; }                               // never FULL in prod (bodies, secrets)
}

@Component
class InventoryFallbackFactory implements FallbackFactory<InventoryClient> {
    public InventoryClient create(Throwable cause) {
        return new InventoryClient() {
            public Stock get(String sku) { log.warn("inventory down: {}", cause.toString()); return Stock.unknown(sku); }   // degrade
            public Reservation reserve(String k, ReserveRequest r) { throw new ServiceUnavailableException("inventory", cause); }   // a write must fail, not fake success
        };
    }
}
```
```yaml
spring.cloud.openfeign:
  circuitbreaker: { enabled: true }                  # wraps each method in a Resilience4j circuit breaker
  httpclient: { hc5.enabled: true, max-connections: 200, max-connections-per-route: 50 }
  client.config.inventory: { connect-timeout: 300, read-timeout: 800, logger-level: basic }
resilience4j:
  circuitbreaker.instances.InventoryClient#get(String): { sliding-window-size: 50, failure-rate-threshold: 50, wait-duration-in-open-state: 20s }
  bulkhead.instances.inventory: { max-concurrent-calls: 25, max-wait-duration: 0 }
```
**Contract safety:** test the interface against the provider with **consumer-driven contracts** (Pact or Spring Cloud Contract), so a provider change that breaks `InventoryClient` fails the provider's build.

## 4. Concepts & Internals
**What Feign is:** a **declarative HTTP client**. You write an interface with annotations, and at startup Spring creates a **dynamic proxy** that builds the HTTP request (method, URL, headers, body via `Encoder`), calls it via a client (JDK/Apache HC5/OkHttp), and decodes the response (`Decoder`/`ErrorDecoder`).
**Advantages (the interview answer):**
1. **Less boilerplate and readable code:** no manual `RestTemplate` URL building and parsing; the interface *is* the contract.
2. **Integrates with Spring Cloud:** service discovery and **client-side load balancing** (Spring Cloud LoadBalancer), **Resilience4j** circuit breaker/bulkhead/retry, tracing headers, config-based per-client settings.
3. **Pluggable:** interceptors (auth, correlation ids), custom encoders/decoders, error decoders, clients, loggers.
4. **Testable:** mock the interface, or use WireMock/contract stubs.
5. **Consistent** way of calling services across the codebase.
**Disadvantages:** hides network costs (it looks like a local method call, which encourages chatty designs and forgetting timeouts), the maintenance mode of some parts of the Netflix stack (Spring Cloud OpenFeign is still maintained), reflection-based (extra startup, native-image hints), and error handling needs deliberate design.
**Modern alternative (Spring 6.1+):** HTTP Interface clients (`@HttpExchange`) on top of `RestClient`/`WebClient`, with the same declarative style and no extra Spring Cloud dependency.
```java
interface InventoryApi { @GetExchange("/v1/stock/{sku}") Stock get(@PathVariable String sku); }
InventoryApi api = HttpServiceProxyFactory.builderFor(RestClientAdapter.create(restClient)).build().createClient(InventoryApi.class);
```

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** another abstraction layer to learn and debug (proxies, config hierarchy: per-client config overrides global, with Spring properties vs `@Configuration` precedence). The declarative style makes remote calls too easy to add in loops (N+1 across the network), so batch endpoints (`GET /stock?skus=a,b,c`) are needed.

**Q: Feign vs `RestClient`/`WebClient`/`@HttpExchange`: what do you pick today?**
For **new blocking code on Boot 3.2+**, use `RestClient` with an `@HttpExchange` interface (no extra framework, supports interceptors, observation/tracing, SSL bundles). Keep **OpenFeign** where you already use Spring Cloud features (discovery + load balancing + Resilience4j integration via configuration) and the codebase is consistent. Use **WebClient** for reactive stacks and streaming. Whichever you choose: explicit timeouts, one pooled HTTP client, an error decoder mapping statuses to domain exceptions, circuit breaker + bulkhead around it, and propagation of auth and trace context.

**Q: How do you propagate the caller's JWT and trace context through Feign, and avoid leaking tokens?**
Use a `RequestInterceptor` that reads the current security context (and the trace id) and sets headers. For calls made from async threads, propagate context explicitly (see `spring` Q9 follow-up on `TaskDecorator`). Use a **token-exchange or client-credentials token** instead of forwarding a user token to every downstream (least privilege and correct audience), and never log `Authorization`.
```java
@Bean RequestInterceptor relayJwt() {
    return t -> {
        var auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth instanceof JwtAuthenticationToken jwt) t.header(HttpHeaders.AUTHORIZATION, "Bearer " + jwt.getToken().getTokenValue());
    };
}
// Logger.Level.BASIC and a header allow-list for logs; Micrometer Tracing adds traceparent automatically when the client is created from the instrumented builder.
```

---

# QD. Circuit Breaker Design Pattern: Resilience4j (and Hystrix)

## 1. Production Outage Scenario
**Support portal, 11:45.** A partner uploads 3,000 malformed records through a bulk API. Within 30 seconds, `address-validation` calls start failing fast with `CallNotPermittedException` for **all** users, including valid requests.

- **Metrics:** circuit breaker state `OPEN`, `failure_rate` 100%, the downstream (address service) is perfectly healthy and its error rate is 0%. Error budget burned, and the partner's issue became everyone's outage.
- **Another issue:** at night with 3 requests per hour, the breaker opens after one failed call and stays open.

## 2. Root Cause & Broken Code
The breaker counted **client errors (HTTP 400/404 from bad input)** as failures, and the config had no minimum call volume, so a handful of calls could open it.
```java
// BROKEN
@CircuitBreaker(name = "address", fallbackMethod = "fallback")           // default config applies to ALL exceptions
public Address validate(String raw) { return client.validate(raw); }     // throws HttpClientErrorException (4xx) for bad input
```
```yaml
resilience4j.circuitbreaker.instances.address:
  sliding-window-size: 5
  failure-rate-threshold: 50
  minimum-number-of-calls: 1                   # opens on a single failure
  wait-duration-in-open-state: 10m             # far too long
```

## 3. Staff-Level Fix
```yaml
resilience4j:
  circuitbreaker:
    instances:
      address:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 50
        minimum-number-of-calls: 20                    # no decision on too little data
        failure-rate-threshold: 50
        slow-call-duration-threshold: 800ms
        slow-call-rate-threshold: 60                   # slowness is a failure mode too
        wait-duration-in-open-state: 20s
        permitted-number-of-calls-in-half-open-state: 5
        automatic-transition-from-open-to-half-open-enabled: true
        record-exceptions: [ java.io.IOException, java.util.concurrent.TimeoutException, org.springframework.web.client.HttpServerErrorException ]
        ignore-exceptions: [ org.springframework.web.client.HttpClientErrorException, com.acme.ValidationException ]   # 4xx = caller's fault: neither success nor failure
  timelimiter.instances.address: { timeout-duration: 1s, cancel-running-future: true }
  bulkhead.instances.address: { max-concurrent-calls: 25, max-wait-duration: 0 }
  retry.instances.address: { max-attempts: 2, wait-duration: 100ms, enable-exponential-backoff: true, enable-randomized-wait: true,
                              retry-exceptions: [ java.io.IOException ] }
```
```java
@Service
class AddressService {
    @Retry(name = "address")                                   // aspect order (outer → inner): Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead
    @CircuitBreaker(name = "address", fallbackMethod = "fallback")
    @Bulkhead(name = "address")
    public Address validate(String raw) { return client.validate(raw); }

    private Address fallback(String raw, CallNotPermittedException e) { return Address.unverified(raw); }                // circuit open → degrade
    private Address fallback(String raw, Throwable t) { throw new ServiceUnavailableException("address", t); }            // other failures: do not hide them
}
```
Observability: `management.endpoints.web.exposure.include=health,circuitbreakers,prometheus`, alert on state transitions (`resilience4j_circuitbreaker_state`), failure and slow-call rate, and `not_permitted_calls`. Register an event consumer for logging:
```java
registry.circuitBreaker("address").getEventPublisher().onStateTransition(e -> log.warn("CB {} {}", e.getCircuitBreakerName(), e.getStateTransition()));
```
**Hystrix → Resilience4j migration (from the notes):** Hystrix is in **maintenance mode since 2018 and removed from Spring Cloud (2020.0+)**. The notes mention `spring-cloud-starter-hystrix` and the gateway `Hystrix` filter, which no longer exist.
| Hystrix | Resilience4j |
|---|---|
| `@HystrixCommand(fallbackMethod = "f")` | `@CircuitBreaker(name = "x", fallbackMethod = "f")` |
| Thread-pool isolation (default) | `@Bulkhead` (semaphore) or `@Bulkhead(type = THREADPOOL)` |
| `execution.isolation.thread.timeoutInMilliseconds` | `@TimeLimiter` (needs `CompletableFuture`/reactive) or HTTP-client timeouts |
| Hystrix Dashboard / Turbine | Micrometer + Prometheus/Grafana, Actuator `circuitbreakers` |
| Gateway filter `Hystrix` | Gateway filter `CircuitBreaker` (+ `spring-cloud-starter-circuitbreaker-reactor-resilience4j`) |
| `spring-cloud-starter-netflix-hystrix` | `spring-cloud-starter-circuitbreaker-resilience4j` (or `resilience4j-spring-boot3`) |

## 4. Concepts & Internals
**Circuit breaker:** a proxy that monitors calls to a remote dependency and **fails fast** when it is unhealthy, protecting both the caller (no thread pile-up) and the callee (time to recover).
- **States:** **CLOSED** (normal; outcomes recorded in a sliding window) → when failure or slow-call rate crosses the threshold (with enough calls) → **OPEN** (calls rejected immediately with `CallNotPermittedException` for `waitDuration`) → **HALF-OPEN** (a limited number of probe calls) → success rate OK → CLOSED; still failing → OPEN. Resilience4j also has `DISABLED` and `FORCED_OPEN`.
- **Window types:** count-based (the last N calls) or time-based (the last N seconds).
- **Companion patterns:** **timeout** (bounded wait), **retry** (with backoff + jitter, idempotent calls only), **bulkhead** (concurrency isolation), **rate limiter**, **fallback** (cached value, default, degraded feature, queue for later). Order matters: retry outside the breaker means each retry attempt is counted by the breaker.
- **Fallback design:** the fallback must not depend on the same failing resource, must be fast, and for *writes* should fail or queue rather than pretend success.

Example timeline: 50 calls, 30 fail → failure rate 60% ≥ 50% → OPEN for 20 s (callers get the fallback in microseconds) → HALF-OPEN allows 5 probes → 5 succeed → CLOSED.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** tuning (wrong thresholds cause flapping or never-opening), fallbacks can hide real outages (silent degradation) so they need metrics/alerts, per-instance breaker state (each pod decides alone), and testing complexity.

**Q: How do you choose thresholds, and how do you test that the breaker really works?**
Derive them from data: `slow-call-duration-threshold` ≈ p99 of healthy latency × 1.5; `minimum-number-of-calls` high enough that a decision is statistically meaningful at your *lowest* traffic (or use a time-based window); `failure-rate-threshold` 50% is a common start; `wait-duration` about the dependency's typical recovery time (10–60 s) with a small number of half-open probes. Verify with **fault injection** (WireMock delays and 5xx, Toxiproxy, Chaos Mesh/Gremlin/AWS FIS) in an integration test and in game days.
```java
@Test void opensOnServerErrorsButNotOnClientErrors() {
    CircuitBreaker cb = registry.circuitBreaker("address");
    stubFor(get(anyUrl()).willReturn(aResponse().withStatus(400)));
    IntStream.range(0, 30).forEach(i -> assertThatThrownBy(() -> svc.validate("x")).isInstanceOf(HttpClientErrorException.class));
    assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.CLOSED);          // 4xx ignored
    stubFor(get(anyUrl()).willReturn(aResponse().withStatus(503)));
    IntStream.range(0, 30).forEach(i -> { try { svc.validate("x"); } catch (Exception ignored) {} });
    assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.OPEN);
}
```

**Q: Each pod has its own breaker state. Is that a problem? Would you share it?**
Usually **no**: per-instance breakers react independently with no coordination or shared-state dependency, and with many pods each trips within seconds of its own failures. Sharing state (Redis) adds a dependency and latency, which can itself fail. Where per-instance state *is* a problem (few calls per pod, a dependency failing for specific pods only, rolling restarts resetting state), use a **time-based window** with a lower `minimum-number-of-calls`, aggregate with a **service mesh** (Envoy outlier detection ejects unhealthy upstream hosts at the proxy level, using fleet-wide knowledge per proxy), or put the breaker at the **gateway** for shared-edge protection.
```yaml
# Istio outlier detection (mesh-level circuit breaking)
trafficPolicy:
  connectionPool: { http: { http1MaxPendingRequests: 100, maxRequestsPerConnection: 50 } }
  outlierDetection: { consecutive5xxErrors: 5, interval: 10s, baseEjectionTime: 30s, maxEjectionPercent: 50 }
```

---

# QE. What Do You Do If a Microservice Becomes Slow, and How Do You Remediate It?

## 1. Production Outage Scenario
**`orders-service`, Thursday 15:20, 40 minutes after a release.** p99 latency climbs from 180ms to 14s; 8% of requests time out; the HPA scales from 6 to 20 pods and nothing improves.

- **Alerts:** SLO burn-rate alert (error budget gone in 1 hour), `http_server_requests_seconds` p99 and `hikaricp_connections_pending` > 150.
- **Initial wrong theories:** "the network", "RDS is too small". CPU at 35% on the pods, DB CPU at 30%.
- **Actual finding:** 190 of 200 Tomcat threads `WAITING` in `HikariPool.getConnection`, caused by a new endpoint with an N+1 query and a 2 s remote call inside a `@Transactional` method.

## 2. Root Cause & Broken Code
```java
// BROKEN: new release
@Transactional                                                         // connection acquired at method entry and held throughout
public List<OrderView> history(String customerId) {
    List<Order> orders = repo.findByCustomerId(customerId);            // 1 query
    return orders.stream().map(o -> new OrderView(o,
            o.getItems().size(),                                       // N lazy-load queries
            loyaltyClient.points(o.getId())))                          // 2 s HTTP call per order, still holding the connection
        .toList();
}
```
Connection-pool exhaustion converted a slow endpoint into a service-wide slowdown, since all endpoints share the pool and the thread pool.

## 3. Staff-Level Fix and the Runbook
**Phase 1: Stabilize first (minutes).** Mitigation before diagnosis: *rollback the release* (the fastest, safest action), or disable the feature flag, shed load/rate-limit the offending route, scale if (and only if) the bottleneck is scalable, and open circuit breakers/serve degraded responses. Declare the incident, assign roles, and communicate.
```bash
kubectl rollout undo deployment/orders-service              # fastest remediation when a release correlates with the start
kubectl rollout status deployment/orders-service
```
**Phase 2: Triage by signals (RED + USE).** *RED* per endpoint (Rate, Errors, Duration), *USE* per resource (Utilization, Saturation, Errors): CPU/throttling, memory/GC, threads, connection pools, DB, network.
```bash
# What changed? deploy, config, traffic mix, dependency, infrastructure
kubectl top pod -l app=orders-service
kubectl exec <pod> -- curl -s localhost:8080/actuator/metrics/hikaricp.connections.pending
# Trace-based view: which span is slow? (Tempo/Jaeger/Zipkin/X-Ray), slowest endpoints in Grafana
```
**Phase 3: Find the root cause with evidence (thread dumps, profiling, GC).**
```bash
# 3 thread dumps, 10 s apart: compare what the threads are doing
for i in 1 2 3; do kubectl exec <pod> -- jcmd 1 Thread.print > td_$i.txt; sleep 10; done
grep -c "HikariPool.getConnection" td_1.txt                         # how many threads wait for a connection
# Continuous profiling in prod with low overhead
kubectl exec <pod> -- jcmd 1 JFR.start duration=120s filename=/tmp/rec.jfr settings=profile
kubectl cp <pod>:/tmp/rec.jfr ./rec.jfr                             # open in JDK Mission Control / IntelliJ
# CPU/allocation flame graph (async-profiler)
./asprof -d 60 -e cpu -f flame.html <pid>
# GC behavior
kubectl exec <pod> -- jcmd 1 GC.heap_info ;  # or -Xlog:gc*:file=/tmp/gc.log with jfr/GCViewer/GCeasy analysis
```
**Phase 4: Fix the cause.**
```java
@Transactional(readOnly = true)
public List<OrderView> history(String customerId) {
    List<Order> orders = repo.findWithItemCountByCustomerId(customerId, PageRequest.of(0, 50));   // one query, DTO projection, bounded
    return orders.stream().map(OrderView::basic).toList();                                         // DB work ends here: the connection is released
}
public List<OrderView> historyWithLoyalty(String customerId) {                                      // NOT transactional
    var views = history(customerId);
    var points = loyaltyClient.pointsBatch(views.stream().map(OrderView::id).toList());              // one batch call with timeout + circuit breaker
    return views.stream().map(v -> v.withPoints(points.getOrDefault(v.id(), 0))).toList();
}
```
```yaml
spring.jpa.open-in-view: false
spring.datasource.hikari: { maximum-pool-size: 20, connection-timeout: 1500, leak-detection-threshold: 10000 }
server.tomcat.threads.max: 100
```
**Phase 5: Prevent recurrence.** Add a **query-count assertion** to the test, performance (load) tests in CI (Gatling/k6) with a latency budget, canary releases with automatic rollback on SLO regression, alerts on saturation (pool pending, thread usage) and not only CPU, and write a blameless post-mortem with actions.

## 4. Concepts & Internals: a systematic checklist of why a service is slow
| Layer | Typical causes | How to confirm |
|---|---|---|
| **Application code** | N+1 queries, large payloads/serialization, inefficient loops, synchronous remote calls in loops, lock contention (`synchronized`, shared maps), regex backtracking | Profiler (JFR, async-profiler, JProfiler/VisualVM), traces |
| **Thread/connection pools** | Tomcat threads exhausted, Hikari pool exhausted (pending > 0), downstream HTTP pool exhausted, unbounded queues | Thread dumps, pool metrics |
| **JVM** | GC pauses (full GC, humongous allocations), too-small heap, memory leaks, metaspace, JIT warm-up after deploy | GC logs, `jstat`, heap dump (MAT), JFR allocation events |
| **Container/infra** | **CPU throttling** (low CPU limit), OOM kills, noisy neighbors, DNS latency (`ndots`), cross-AZ calls, connection resets | `container_cpu_cfs_throttled_*`, `kubectl describe` events, node metrics |
| **Database** | Slow queries/missing indexes, lock waits, connection saturation, replica lag, bad plans | `pg_stat_statements`, `EXPLAIN`, slow query log, `Database.md` Q2 |
| **Dependencies** | A slow downstream, retries amplifying, no timeouts | Distributed trace spans, circuit-breaker metrics |
| **Traffic** | A spike, a bot, a new heavy client, a cache stampede, a retry storm | Request rate by route/client, WAF logs |
| **Change** | Release, config change, feature flag, infrastructure change | Deployment timeline vs the latency graph |
Principles: **look at percentiles (p95/p99), not averages**; compare *with versus without* the suspected change; **measure, do not guess**; follow the **USE method** for resources and **RED** for services; make one change at a time.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** profiling in production has overhead (JFR is about 1–2%, async-profiler is low, heap dumps pause the JVM and need disk), rollbacks lose features and can be non-trivial with schema changes (hence expand/contract), over-provisioning to hide the problem raises cost, and thorough observability (traces, metrics, logs) costs storage and money (sampling is a trade-off).

**Q: Read a thread dump: how do you recognize deadlocks, lock contention, pool exhaustion and CPU burners?**
- Take **several** dumps (3–5, a few seconds apart): one dump is a snapshot, the *pattern* across dumps tells the story. `jcmd <pid> Thread.print -l` (includes locks), or `kill -3 <pid>` / `jstack <pid>`. Analyze with fastThread.io, IntelliJ or Spotify's `jstack-analyzer`.
- **Deadlock:** `jstack` prints `Found one Java-level deadlock:` with the cycle of threads and monitors. Fix with a consistent lock order or `tryLock` with a timeout.
- **Lock contention:** many threads `BLOCKED` waiting `to lock <0x...>` on the **same** monitor, held by one thread, which is itself busy or waiting on I/O. Look at the owner's stack.
- **Pool exhaustion:** many `WAITING`/`TIMED_WAITING` threads in `HikariPool.getConnection` / `PoolingHttpClientConnectionManager.lease` / `SynchronousQueue.poll`. The cause is usually *holding* connections too long elsewhere, so look for threads **inside** a transaction doing slow work.
- **CPU burner:** `RUNNABLE` threads (top consumers per `top -H -p <pid>`, convert the TID to hex and match `nid=0x...`) in the same method across dumps (regex, serialization, a tight loop, GC threads).
- **I/O wait:** `RUNNABLE` in `socketRead0` / `epollWait` = blocked on a network read (a slow dependency); check the timeouts.
```bash
top -H -p <pid>                       # find the hottest native thread id (decimal)
printf '%x\n' <tid>                   # → hex, look for nid=0x<hex> in the thread dump
jcmd <pid> Thread.print | grep -A15 'nid=0x1a2b'
```

**Q: GC: how do you tell if GC is the problem, and what do you do about it?**
Signals: long pauses in the GC log (`Pause Full`, pauses above 200 ms with G1), high **allocation rate** (GB/s), old-gen occupancy after GC trending up (a leak), `GC overhead` above ~5–10% of wall time, and p99 latency spikes that align with pauses. Steps: (1) **Right-size the heap** and the container (heap ≈ 60–70% of the limit, see `spring` Q3 follow-up), (2) **reduce allocation** (avoid large temporary lists, serialize streams, reuse buffers, DTO projections), (3) fix **leaks** with a heap dump (`jcmd <pid> GC.heap_dump`) analyzed in Eclipse MAT (dominator tree, leak suspects), (4) choose the collector for the goal: **G1** (the default: balanced), **ZGC/Generational ZGC** (Java 21+: sub-millisecond pauses for latency-critical services with large heaps, some throughput/CPU cost), **Parallel** (batch/throughput).
```bash
java -XX:+UseZGC -XX:+ZGenerational -Xlog:gc*,safepoint:file=/var/log/gc.log:time,uptime:filecount=5,filesize=20m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps ...
```
```bash
jcmd <pid> JFR.start name=alloc settings=profile duration=120s    # the JFR "Allocation by class/site" views show who allocates the most
```
Always change one thing at a time and compare p99 and GC metrics before and after under the same load.

---

**Batch 11 done (microservices.md: Saga, API Gateway, Feign, Circuit Breaker/Hystrix, slow-microservice remediation).**
Say "continue" for Batch 12: optimization (caching, cron jobs/scheduling), ELK stack, Spring Sleuth + Zipkin (now Micrometer Tracing), VPC and DNS in AWS, and testing a third-party service outside a VPC. After that: token-based REST authentication and token exchange, the PUT endpoint, then `PastProject-ExtremelyImportant.md`.


---

# BATCH 12 — microservices.md: Optimization (Caching, Cron Jobs), ELK, Sleuth + Zipkin (Micrometer Tracing), VPC + DNS, Testing a Third-Party Service Outside the VPC
Follow-up answers are included inside each question (section 5).
Still to come in this file: token-based REST authentication and token exchange, the PUT endpoint (Model + Service + Controller). Then `PastProject-ExtremelyImportant.md` and `Design.md`.

---

# QA. Optimization of the Application: Caching and Cron Jobs (Scheduling)

## 1. Production Outage Scenario
**Month-end billing, 02:30.** The nightly `generateInvoices` job (`@Scheduled`) runs on a service with **12 replicas**.

- **Metrics:** 12× the normal DB write load at 02:30, `invoice` table gets 12 rows per customer, customers receive 12 emails, payment-provider calls 12× (some customers are charged twice), and the DB CPU is at 100% for 25 minutes.
- **The same week:** a long-running cleanup job made the other scheduled tasks (a token refresher, a health pinger) start 40 minutes late, because all `@Scheduled` methods share **one thread** by default.
- **Impact:** duplicate charges and refunds, plus stale tokens causing integration errors.

## 2. Root Cause & Broken Code
`@Scheduled` is **per JVM**, not per cluster, so every replica runs every job. The scheduler uses a single-thread pool by default (`spring.task.scheduling.pool.size=1`), so long tasks starve the others. The job is not idempotent.
```java
// BROKEN
@Component
class BillingJobs {
    @Scheduled(cron = "0 30 2 * * *")                       // server timezone (UTC in the container), runs on EVERY pod
    public void generateInvoices() {
        customerRepo.findAll().forEach(c -> invoiceService.createAndCharge(c));   // loads everything, not idempotent
    }
    @Scheduled(fixedRate = 1000)                            // overlaps itself if a run takes longer than 1 s
    public void refreshTokens() { tokenService.refresh(); }
}
```

## 3. Staff-Level Fix
**Pick the right scheduler for the job's weight, and make each run idempotent.**
```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT30M")
class SchedulingConfig {
    @Bean LockProvider lockProvider(DataSource ds) {
        return new JdbcTemplateLockProvider(JdbcTemplateLockProvider.Configuration.builder()
            .withJdbcTemplate(new JdbcTemplate(ds)).usingDbTime().build());              // DB clock: no clock skew between pods
    }
    @Bean ThreadPoolTaskScheduler taskScheduler() {                                       // several threads, named, with a graceful shutdown
        var s = new ThreadPoolTaskScheduler(); s.setPoolSize(4); s.setThreadNamePrefix("sched-");
        s.setWaitForTasksToCompleteOnShutdown(true); s.setAwaitTerminationSeconds(30); return s;
    }
}

@Component
class BillingJobs {
    @Scheduled(cron = "0 30 2 * * *", zone = "Asia/Kolkata")                              // explicit timezone
    @SchedulerLock(name = "generateInvoices", lockAtMostFor = "PT2H", lockAtLeastFor = "PT5M")   // only ONE pod runs it
    public void generateInvoices() {
        LocalDate period = LocalDate.now(ZoneId.of("Asia/Kolkata")).withDayOfMonth(1).minusMonths(1);
        try (Stream<Long> ids = customerRepo.streamBillableIds(period)) {                 // stream in pages, never findAll()
            Lists.partition(ids.toList(), 500).forEach(batch -> batch.forEach(id -> {
                if (invoiceRepo.insertIfAbsent(id, period) == 1) invoiceService.chargeAndNotify(id, period);   // UNIQUE(customer_id, period): re-runs are safe
            }));
        }
        metrics.gauge("job.invoices.last_success", Clock.systemUTC().millis());           // alert if stale
    }

    @Scheduled(fixedDelay = 1000)                                                         // fixedDelay: next run starts AFTER the previous one finished
    public void refreshTokens() { tokenService.refresh(); }
}
```
**Prefer an external scheduler for heavy, business-critical batch work:**
```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: generate-invoices }
spec:
  schedule: "30 21 * * *"                  # CronJob uses UTC by default (spec.timeZone available in K8s 1.27+)
  timeZone: "Asia/Kolkata"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 900
  successfulJobsHistoryLimit: 3
  jobTemplate: { spec: { backoffLimit: 2, activeDeadlineSeconds: 7200, template: { spec: { restartPolicy: OnFailure,
      containers: [ { name: job, image: acme/billing:1.4.2, args: ["--spring.main.web-application-type=none", "--job=generateInvoices"] } ] } } } }
```
On AWS: **EventBridge Scheduler** → ECS task/Lambda/Step Functions (managed, timezone-aware, retries, DLQ).

**Caching as part of optimization (where it fits):** reference data and read-heavy lookups (Caffeine L1 + Redis L2) with TTL jitter and stampede protection (see `spring` Q34), HTTP caching (`ETag`/`Cache-Control`) for GET APIs, access-token caching (see `Caching`), and database-side caches (the buffer pool). Always measure the hit ratio and the staleness you accept.

## 4. Concepts & Internals
- **`@Scheduled` modes:** `fixedRate` (start times every N ms regardless of duration; can overlap if tasks run in parallel, otherwise runs are delayed), `fixedDelay` (N ms after the *end* of the previous run: no overlap), `initialDelay`, `cron` (6 fields: `second minute hour day-of-month month day-of-week`, with `zone`).
- **Cluster-safe scheduling options:**
| Option | How | Best for |
|---|---|---|
| **ShedLock** | A DB/Redis lock row so only one node runs the job at a time | Existing `@Scheduled` code, light/medium jobs |
| **Quartz (JDBC store, clustered)** | Persistent job store, misfire handling, fire-once across the cluster, dynamic scheduling | Many dynamic jobs, calendars, persistence |
| **K8s CronJob / ECS scheduled task / EventBridge** | The platform starts a *new* job process per run | Heavy batch, resource isolation, observability per run |
| **Spring Batch** | Chunked, restartable jobs with a job repository | Large data processing |
| **Leader election** (K8s Lease, ZooKeeper) | One elected pod runs scheduled work | Singleton loops |
- **Misfire** (the process was down at the fire time): fire now, skip, or run once for all missed triggers. Decide per job.
- **Timezones/DST:** in zones with daylight-saving, `02:30` may not exist (spring forward) or occur twice (fall back). Use UTC for system jobs, or schedule outside the 01:00–03:00 window.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** ShedLock is **not** a strict mutex (a lease: see the `spring` Q6 follow-up on `lockAtMostFor` and fencing). A CronJob has pod start-up latency and no in-app visibility unless you add metrics. Quartz adds tables and operational overhead. Every scheduler needs monitoring (last success, duration, failures) because a silently stopped job is the real risk.

**Q: `fixedRate` vs `fixedDelay` vs `cron`: which when, and what about overlapping runs?**
- `cron` for wall-clock times ("every day at 02:30"). `fixedDelay` for polling loops where the next iteration must wait for the previous one to finish (queue polling, token refresh): **never overlaps**. `fixedRate` for cadence-sensitive periodic work (heartbeats) where tasks are short; with the default single-thread scheduler a long run just delays the following runs, while with a multi-threaded scheduler runs **can overlap**, so guard shared state or use `fixedDelay`.
- Protect against overlap within a pod with a try-lock, across pods with ShedLock, and make the work **idempotent**, so a rerun or overlap cannot cause harm.
```java
private final AtomicBoolean running = new AtomicBoolean();
@Scheduled(fixedRate = 5000)
void poll() { if (!running.compareAndSet(false, true)) return; try { doWork(); } finally { running.set(false); } }
```

**Q: How do you choose between ShedLock, Quartz and a Kubernetes CronJob?**
Use **ShedLock** when you have a handful of simple periodic tasks in a service already running 24/7 and a missed run is cheap to catch up. Use **Quartz clustered** when you need **dynamic/user-defined schedules**, misfire policies, job persistence and history. Use a **CronJob/EventBridge + container** when the job is heavy (CPU/memory spikes that should not disturb the API pods), needs its own resource limits, retries and logs per run, or runs rarely. Rule: *API pods serve requests; batch runs elsewhere.* In all cases: idempotent business keys, an alert on "no successful run in N hours", and a runbook for backfills.

---

# QB. ELK Stack for Centralized Logging

## 1. Production Outage Scenario
**Checkout, 19:20.** Latency rises on all services from 120 ms to 6 s although the DB and the network are healthy.

- **Metrics:** thread dumps show 180 threads `BLOCKED` in `LogstashTcpSocketAppender` → `SocketOutputStream.write`. The Elasticsearch cluster is **RED**: disks reached the flood-stage watermark (95%), so indices became **read-only** (`cluster_block_exception`), Logstash backpressure built up, and the blocking TCP appender stalled application threads.
- **Impact:** a logging outage turned into a business outage, and the logs needed to debug it were missing for the 40 minutes of the incident.

## 2. Root Cause & Broken Code
The application shipped logs **synchronously over TCP** straight to Logstash, with no buffering, no drop policy, and no storage lifecycle on Elasticsearch (indices kept forever, a huge number of tiny shards, free-text debug logging).
```xml
<!-- BROKEN logback.xml -->
<appender name="LOGSTASH" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
  <destination>logstash:5000</destination>                       <!-- blocking, synchronous -->
  <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
</appender>
<root level="DEBUG"><appender-ref ref="LOGSTASH"/></root>        <!-- DEBUG in prod, including full request bodies -->
```
```
Index: logs-* daily, 5 shards × 1 replica each, never deleted, dynamic mapping on user-supplied field names
```

## 3. Staff-Level Fix
**Decouple the app from the logging pipeline:** write structured logs to **stdout**; an agent ships them; a buffer absorbs backpressure; storage has a lifecycle.
```
Pods (JSON logs to stdout) → Fluent Bit / Filebeat (DaemonSet) → Kafka (buffer) → Logstash (parse/enrich) → Elasticsearch (ILM) → Kibana
```
```yaml
# Spring Boot 3.4+: structured JSON logging with no extra library
logging:
  structured.format.console: ecs                 # Elastic Common Schema; (logstash format also available)
  level: { root: INFO, com.acme: INFO }
  pattern.correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```
```xml
<!-- If you must use a logging library appender, never block the app -->
<appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
  <queueSize>8192</queueSize>
  <discardingThreshold>20</discardingThreshold>      <!-- drop TRACE/DEBUG/INFO when the queue is 80% full -->
  <neverBlock>true</neverBlock>                      <!-- never block application threads: drop instead -->
  <appender-ref ref="LOGSTASH"/>
</appender>
```
```yaml
# filebeat.yml (DaemonSet): read container logs, add K8s metadata, ship to Kafka
filebeat.inputs:
- type: container
  paths: [ /var/log/containers/*.log ]
  processors:
    - add_kubernetes_metadata: ~
    - decode_json_fields: { fields: ["message"], target: "", overwrite_keys: true }
output.kafka: { hosts: ["kafka:9092"], topic: "app-logs", compression: lz4, required_acks: 1 }
```
```json
// Elasticsearch ILM: hot → warm → delete, rollover by size to keep shards healthy (10–50 GB)
{ "policy": { "phases": {
  "hot":    { "actions": { "rollover": { "max_primary_shard_size": "30gb", "max_age": "1d" } } },
  "warm":   { "min_age": "3d",  "actions": { "shrink": { "number_of_shards": 1 }, "forcemerge": { "max_num_segments": 1 } } },
  "delete": { "min_age": "14d", "actions": { "delete": {} } } } } }
```
```json
// index template: strict mappings prevent mapping explosion; keyword vs text chosen deliberately
{ "index_patterns": ["logs-app-*"], "template": { "settings": { "number_of_shards": 3, "number_of_replicas": 1, "index.lifecycle.name": "logs-policy" },
  "mappings": { "dynamic": "strict", "properties": { "@timestamp": {"type":"date"}, "level": {"type":"keyword"}, "service": {"type":"keyword"},
     "traceId": {"type":"keyword"}, "message": {"type":"text"}, "http": {"type":"object","dynamic":true}, "userId": {"type":"keyword"} } } } }
```
**Logging hygiene:** JSON with a stable schema, `traceId`/`spanId` on every line, **mask PII/secrets** (card numbers, tokens, emails) with a Logback converter, log at INFO by default and sample or rate-limit noisy logs, **no stack trace spam** in loops, and set retention by data classification (compliance).
Alerting: disk watermark alerts at 75–80%, cluster health, ingest lag (Kafka consumer lag of the Logstash group), and rejected bulk requests.

## 4. Concepts & Internals
**ELK:** **E**lasticsearch (a distributed search and analytics engine built on Lucene: it stores JSON *documents* in an **inverted index**; it is often described as a NoSQL document store, but it is a *search engine*, not a primary system of record), **L**ogstash (a server-side pipeline: `input → filter (grok, mutate, geoip, date) → output`), **K**ibana (visualization, Discover, dashboards, alerting). **Beats** (Filebeat, Metricbeat) are lightweight shippers, which is why the stack is often called **Elastic Stack**. Alternatives: OpenSearch (AWS-managed fork), **Loki** (indexes only labels: cheaper), CloudWatch Logs, Datadog, Splunk.
**Elasticsearch internals (how to explain it simply):**
- An **index** is split into **primary shards** (units of parallelism and storage), each with **replicas** (HA + read throughput). Each shard is a Lucene index made of immutable **segments**; new documents go to an in-memory buffer, become searchable on **refresh** (default 1 s: "near real time"), and are merged in the background.
- The **inverted index** maps *term → list of documents*, so full-text search is fast. `text` fields are analyzed (tokenized); `keyword` fields are exact (aggregations, filters).
- **Too many small shards** waste heap (each shard has overhead): prefer a few shards of 10–50 GB. **Mapping explosion**: dynamic mapping of arbitrary keys creates thousands of fields and destabilizes the cluster, so use `dynamic: strict` or flattened fields.
- **Disk watermarks:** low (85%: no new shards allocated to the node), high (90%: shards relocated away), **flood stage (95%): indices become read-only**. 
**The three pillars:** logs (events), **metrics** (aggregated numbers: Prometheus/Grafana), **traces** (request paths: see the next question). Correlate through the `traceId`.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** Elasticsearch is memory/disk hungry and operationally demanding (shard management, upgrades, capacity), licensing considerations (Elastic license vs OpenSearch), and ingest + storage cost grows with log volume. A buffer (Kafka) adds another component but protects the app and survives ES outages. Dropping logs under pressure trades completeness for availability.

**Q: Why not just have the app write directly to Elasticsearch/Logstash?**
It couples the application's availability and latency to the logging backend (the incident above). Writing to **stdout** is the 12-factor approach: the platform collects it, backpressure is handled outside the app, and the same mechanism works for any language. Direct appenders are acceptable only if asynchronous, bounded, and with a drop policy, and even then you lose logs in a crash before flush.

**Q: Compare ELK, Loki and CloudWatch Logs for a 50-service system. How do you control cost?**
| | ELK/OpenSearch | Grafana Loki | CloudWatch Logs |
|---|---|---|---|
| Indexing | Full-text inverted index (powerful, expensive) | Only labels indexed; content is grep-scanned | Managed; Logs Insights queries |
| Strength | Rich search/aggregations, Kibana | Cheap storage, pairs with Grafana/Prometheus | Zero ops on AWS, native integration |
| Weakness | Cost and ops | Slow ad-hoc full-text over huge ranges | Per-GB ingestion/query cost, limited analytics |
Cost control: log less (levels, sampling), **shorter hot retention** with cold/frozen tiers or S3 archive, drop noisy health-check/access logs, avoid high-cardinality labels in Loki, compress, aggregate repetitive errors, and use **metrics and traces** for the numbers you currently derive from logs.
```java
// rate-limit a repeated error so it cannot flood the pipeline
private static final RateLimiter LOG_LIMIT = RateLimiter.create(1.0);          // Guava: 1 per second
catch (Exception e) { if (LOG_LIMIT.tryAcquire()) log.error("payment gateway failed", e); else errorCounter.increment(); }
```

---

# QC. How to Use Spring Sleuth + Zipkin (and What Replaced Sleuth)

## 1. Production Outage Scenario
**After the Spring Boot 3 upgrade, Tuesday 10:15.** An incident: checkout is slow for some customers. On-call tries to find the culprit among the 7 services involved.

- **Findings:** logs no longer contain trace ids (`[checkout,,]`), Zipkin shows **no new traces** since the release, and nobody can tell which hop adds 4 seconds. It takes 3 hours of manual log correlation by timestamp to find a slow `loyalty-service` call.
- **Cause:** **Spring Cloud Sleuth does not support Spring Boot 3**. It was removed, and the dependency simply stopped doing anything after the upgrade (it had been left on the classpath).

## 2. Root Cause & Broken Code
```xml
<!-- Boot 2.x setup that silently dies on Boot 3 -->
<dependency><groupId>org.springframework.cloud</groupId><artifactId>spring-cloud-starter-sleuth</artifactId></dependency>
<dependency><groupId>org.springframework.cloud</groupId><artifactId>spring-cloud-sleuth-zipkin</artifactId></dependency>
```
```yaml
spring:
  zipkin.base-url: http://zipkin:9411
  sleuth.sampler.probability: 1.0
```
Also a common mistake: 100% sampling in production, which adds overhead and storage cost.

## 3. Staff-Level Fix
**Boot 2.x with Sleuth + Zipkin (the setup asked about in the notes):**
1. Add `spring-cloud-starter-sleuth` and `spring-cloud-sleuth-zipkin` (version managed by the Spring Cloud BOM).
2. Run Zipkin: `docker run -d -p 9411:9411 openzipkin/zipkin`.
3. `spring.zipkin.base-url=http://localhost:9411`, `spring.sleuth.sampler.probability=0.1`.
4. Sleuth auto-instruments `RestTemplate`/`WebClient`/Feign/Kafka/`@Async`/`@Scheduled`, adds `[app,traceId,spanId]` to the log pattern, and propagates `X-B3-*` headers.

**Boot 3.x: Micrometer Tracing (the replacement) + OpenTelemetry/Brave:**
```xml
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
<dependency><groupId>io.micrometer</groupId><artifactId>micrometer-tracing-bridge-otel</artifactId></dependency>   <!-- or micrometer-tracing-bridge-brave -->
<dependency><groupId>io.opentelemetry</groupId><artifactId>opentelemetry-exporter-otlp</artifactId></dependency>   <!-- OTLP to a collector/Tempo/Jaeger -->
<!-- Zipkin directly: opentelemetry-exporter-zipkin (OTel bridge) or zipkin-reporter-brave (Brave bridge) -->
```
```yaml
management:
  tracing:
    sampling.probability: 0.1                               # 10% head sampling in prod; 1.0 in dev
  otlp.tracing.endpoint: http://otel-collector:4318/v1/traces
  # zipkin.tracing.endpoint: http://zipkin:9411/api/v2/spans   # when exporting straight to Zipkin
logging.pattern.level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
spring.kafka:
  template.observation-enabled: true                          # propagate the trace through Kafka headers
  listener.observation-enabled: true
```
```java
// Always build clients from the auto-configured builders so they are instrumented
@Bean RestClient restClient(RestClient.Builder builder) { return builder.build(); }

// Custom span around important business work
@Service
class PricingService {
    private final ObservationRegistry registry;
    Price price(Cart c) {
        return Observation.createNotStarted("pricing.compute", registry)
            .lowCardinalityKeyValue("channel", c.channel())          // low cardinality: becomes a span tag AND a metric tag
            .highCardinalityKeyValue("cartId", c.id())               // high cardinality: span only
            .observe(() -> engine.compute(c));
    }
}
```
**Production topology:** `services → OpenTelemetry Collector (batching, tail sampling, redaction) → Tempo / Jaeger / Zipkin / AWS X-Ray`, with `traceId` links between Grafana logs, metrics (exemplars) and traces.
**Guardrail:** an integration test that asserts the trace headers are propagated (a `traceparent` header on the outbound call) and a smoke check after every release ("did new traces arrive?").

## 4. Concepts & Internals
- **Trace:** the whole journey of one request through many services (a tree/DAG of spans), identified by a **trace id**. **Span:** one unit of work (an HTTP call, a DB query, a Kafka consume) with a **span id**, parent id, start/duration, tags and events. 
- **Context propagation:** the trace id and parent span id travel in headers between services: **W3C Trace Context** (`traceparent: 00-<traceId>-<spanId>-01`) is the default in Micrometer/OTel; **B3** (`X-B3-TraceId`...) in Sleuth/Brave. Inside a service, the context lives in a thread-local (and the logging MDC), so the log line carries `traceId` automatically.
- **Baggage:** key-value pairs that propagate with the trace (use sparingly; they travel on every call).
- **Zipkin:** collects spans (via HTTP/Kafka), stores them (in memory, Elasticsearch, Cassandra, MySQL), and offers a UI for the trace timeline and a service dependency graph. Sleuth/Brave **reports spans asynchronously and batched**, so the overhead on requests is small.
- **Sampling:** *head sampling* decides at the start of the trace (cheap, but may miss rare slow/error traces); *tail sampling* (in the Collector) decides after the trace completes (keeps all errors and slow traces, but needs buffering).
Example: `GET /checkout` creates trace `4bf9…` with span A (gateway) → span B (order-service, `POST /orders`) → spans C (DB insert), D (HTTP to payment) → E (Kafka publish) → consumer span F in the notification service. Zipkin shows D took 3.8 s, so the culprit is payment.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** instrumentation overhead (small with sampling), storage and Collector infrastructure, cardinality limits on tags, a risk of leaking PII in span attributes, and incomplete traces if any hop does not propagate headers (a broken chain shows as separate traces).

**Q: Head vs tail sampling: what do you choose and why?**
With 10% head sampling you keep 10% of everything, so the one rare failing request is usually lost (90% chance). **Tail sampling** in the OpenTelemetry Collector keeps **100% of error and slow traces plus a small percentage of normal ones**, at the price of memory (it buffers spans until the trace completes) and the need to route all spans of a trace to the same collector instance (load-balancing exporter keyed by trace id).
```yaml
# otel-collector: tail_sampling processor
processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      - { name: errors,  type: status_code, status_code: { status_codes: [ERROR] } }
      - { name: slow,    type: latency,     latency: { threshold_ms: 1000 } }
      - { name: baseline, type: probabilistic, probabilistic: { sampling_percentage: 5 } }
```

**Q: Traces break across Kafka consumers and thread pools. Why, and how do you fix it?**
The trace context is held in thread-locals, which are **not** inherited by pool threads, and a message broker does not carry HTTP headers unless the instrumentation copies the context into **record headers**. Fixes: enable Kafka observation (above) so producer and consumer spans are linked via headers (`traceparent`), and wrap executors so context propagates to worker threads.
```java
@Bean Executor taskExecutor() {
    ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor(); ex.setCorePoolSize(8);
    ex.setTaskDecorator(new ContextPropagatingTaskDecorator());     // Micrometer context-propagation: copies traceId/MDC/security context
    ex.initialize(); return ex;
}
// manual: Tracer tracer; Span next = tracer.nextSpan().name("batch-item").start();
// try (Tracer.SpanInScope ws = tracer.withSpan(next)) { process(); } finally { next.end(); }
```
For batch consumers (`List<ConsumerRecord>`), create one span per record or a **span link** to each producer span, since one consumer span cannot have many parents.

---

# QD. VPC and DNS in AWS and Their Roles

## 1. Production Outage Scenario
**Aurora failover test, 03:00 (and again in a real failure the next month).** The writer instance fails over to a replica in another AZ. The database endpoint is healthy again in 30 s, but the application keeps failing for **11 minutes** with `ERROR: cannot execute INSERT in a read-only transaction`.

- **Metrics:** 5xx on all write endpoints, Hikari connections active but all pointing to the **old writer, now a reader**. DNS for the cluster endpoint already returns the new writer's IP.
- **Second incident in the same quarter:** a new ECS service in private subnets crash-looped because it could not reach Secrets Manager (`UnknownHostException` / timeouts): the subnet had no route to the internet or to a VPC endpoint, and the private hosted zone was not associated with the VPC.

## 2. Root Cause & Broken Code
- **Connections were pinned** to the old host: a failover changes the DNS record, but already-open TCP connections stay connected to the old instance. Pools with long `maxLifetime` and no validation kept them. Meanwhile the JVM cached the DNS answer for the endpoint (the default positive TTL is 30 s with no security manager, but some environments set it to "forever").
- **VPC networking gaps:** no NAT Gateway or VPC endpoint in the private subnets, and a private hosted zone not associated with the VPC.
```yaml
# BROKEN
spring.datasource:
  url: jdbc:postgresql://mydb.cluster-abc.ap-south-1.rds.amazonaws.com:5432/app
  hikari: { max-lifetime: 0, maximum-pool-size: 30 }              # connections live forever, no validation
```
```hcl
# BROKEN: private subnet route table has no 0.0.0.0/0 route and no endpoints
resource "aws_route_table" "private" { vpc_id = aws_vpc.main.id }
```

## 3. Staff-Level Fix
**Application (failover-aware):**
```yaml
spring.datasource:
  url: jdbc:aws-wrapper:postgresql://mydb.cluster-abc.ap-south-1.rds.amazonaws.com:5432/app?wrapperPlugins=failover2,efm2
  driver-class-name: software.amazon.jdbc.Driver                  # AWS Advanced JDBC Wrapper: detects failover, reconnects to the new writer
  hikari: { max-lifetime: 600000, maximum-pool-size: 20, connection-timeout: 2000, keepalive-time: 120000, validation-timeout: 1000 }
```
```bash
# JVM DNS cache: honor DNS changes quickly (JAVA_TOOL_OPTIONS or java.security networkaddress.cache.ttl)
-Dsun.net.inetaddr.ttl=10 -Dnetworkaddress.cache.negative.ttl=1
```
**VPC design (Terraform sketch): multi-AZ, public/private/data tiers, endpoints, and security groups that reference each other:**
```hcl
resource "aws_vpc" "main" { cidr_block = "10.20.0.0/16"  enable_dns_support = true  enable_dns_hostnames = true }
# public (ALB, NAT GW) / private-app (ECS/EKS) / private-data (RDS) subnets in 3 AZs
resource "aws_nat_gateway" "az" { for_each = aws_subnet.public  allocation_id = aws_eip.nat[each.key].id  subnet_id = each.value.id }   # one per AZ: no cross-AZ SPOF
resource "aws_route" "private_default" { route_table_id = aws_route_table.private_app["a"].id  destination_cidr_block = "0.0.0.0/0"  nat_gateway_id = aws_nat_gateway.az["a"].id }

# VPC endpoints: private access to AWS services with no internet/NAT path (and no NAT data-processing cost)
resource "aws_vpc_endpoint" "s3"       { vpc_id = aws_vpc.main.id  service_name = "com.amazonaws.ap-south-1.s3"       vpc_endpoint_type = "Gateway"   route_table_ids = values(aws_route_table.private_app)[*].id }
resource "aws_vpc_endpoint" "dynamodb" { vpc_id = aws_vpc.main.id  service_name = "com.amazonaws.ap-south-1.dynamodb" vpc_endpoint_type = "Gateway"   route_table_ids = values(aws_route_table.private_app)[*].id }
resource "aws_vpc_endpoint" "secrets"  { vpc_id = aws_vpc.main.id  service_name = "com.amazonaws.ap-south-1.secretsmanager" vpc_endpoint_type = "Interface"
                                         subnet_ids = values(aws_subnet.private_app)[*].id  security_group_ids = [aws_security_group.endpoints.id]  private_dns_enabled = true }

# Security groups: reference groups, not CIDRs
resource "aws_security_group_rule" "app_from_alb" { type = "ingress" from_port = 8080 to_port = 8080 protocol = "tcp" security_group_id = aws_security_group.app.id source_security_group_id = aws_security_group.alb.id }
resource "aws_security_group_rule" "db_from_app"  { type = "ingress" from_port = 5432 to_port = 5432 protocol = "tcp" security_group_id = aws_security_group.db.id  source_security_group_id = aws_security_group.app.id }

# Private DNS for internal services, associated with the VPC
resource "aws_route53_zone" "internal" { name = "svc.internal"  vpc { vpc_id = aws_vpc.main.id } }
resource "aws_route53_record" "orders" { zone_id = aws_route53_zone.internal.zone_id  name = "orders.svc.internal"  type = "A"
                                         alias { name = aws_lb.internal.dns_name  zone_id = aws_lb.internal.zone_id  evaluate_target_health = true } }
```
**DNS failover and traffic policy example (Route 53 health-checked failover):**
```hcl
resource "aws_route53_record" "api_primary" { zone_id = var.zone  name = "api.example.com"  type = "A"  set_identifier = "primary"
  failover_routing_policy { type = "PRIMARY" }  health_check_id = aws_route53_health_check.primary.id
  alias { name = aws_lb.primary.dns_name  zone_id = aws_lb.primary.zone_id  evaluate_target_health = true } }
resource "aws_route53_record" "api_secondary" { zone_id = var.zone  name = "api.example.com"  type = "A"  set_identifier = "secondary"
  failover_routing_policy { type = "SECONDARY" }
  alias { name = aws_lb.dr.dns_name  zone_id = aws_lb.dr.zone_id  evaluate_target_health = true } }
```

## 4. Concepts & Internals
**VPC (Virtual Private Cloud):** your logically isolated virtual network in AWS, defined by a **CIDR block** (for example `10.20.0.0/16`). Its building blocks:
| Component | Role |
|---|---|
| **Subnet** (per AZ) | A CIDR slice. *Public*: route to an Internet Gateway. *Private*: no direct inbound path from the internet |
| **Route table** | Where traffic for each destination CIDR goes (local, IGW, NAT, TGW, endpoint, peering) |
| **Internet Gateway (IGW)** | Two-way internet access for resources with public IPs |
| **NAT Gateway** | Outbound-only internet for private subnets (one per AZ for resilience; costs per hour and per GB) |
| **Security Group** | Stateful, instance/ENI-level firewall, *allow* rules only, can reference other security groups |
| **Network ACL** | Stateless, subnet-level, allow *and deny* rules, evaluated in order (a coarse extra layer) |
| **VPC Endpoints** | **Gateway** (S3, DynamoDB: a route table entry) and **Interface** (PrivateLink: an ENI with a private IP for AWS services and partners) |
| **Peering / Transit Gateway** | Connect VPCs (peering is non-transitive; TGW is a hub) |
| **VPN / Direct Connect** | Connect to on-premises networks |
| **Flow Logs** | Record accepted/rejected traffic metadata for troubleshooting and forensics |
**Typical 3-tier layout:** public subnets (ALB, NAT) → private app subnets (ECS/EKS/EC2) → private data subnets (RDS/ElastiCache), spread over ≥ 2–3 AZs; the data tier has *no* route to the internet.
**DNS in AWS:**
- **Route 53:** managed authoritative DNS. **Public hosted zones** (internet-facing names) and **private hosted zones** (names resolvable only inside associated VPCs). Records: A/AAAA, CNAME, **Alias** (AWS-specific, points at ALB/CloudFront/S3 at the zone apex, free queries), MX, TXT. **Routing policies:** simple, weighted (canary/blue-green), latency-based, failover (with health checks), geolocation/geoproximity, multi-value.
- **VPC DNS resolver (Amazon-provided, at the VPC base + 2, e.g. `10.20.0.2`):** resolves public names, private hosted zones and AWS service names (`*.rds.amazonaws.com`, interface endpoints with `private_dns_enabled`). Requires `enableDnsSupport` and `enableDnsHostnames`. **Route 53 Resolver endpoints** (inbound/outbound) forward queries to and from on-premises DNS in hybrid setups.
- **TTL** controls caching at resolvers and clients, so low TTLs speed up failover at the cost of more queries. **Client caching** (JVM, OS, libraries) can defeat it.
Role summary: the VPC gives **isolation, segmentation and controlled connectivity** (security + networking foundation), and DNS gives **stable names, service discovery, traffic steering and failover** over changing IP addresses.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** NAT Gateways cost per hour plus per GB processed (use Gateway endpoints for S3/DynamoDB to avoid it), Interface endpoints cost per hour per AZ, cross-AZ data transfer is charged, and more segmentation means more routing/security rules to maintain. Low DNS TTLs raise Route 53 query cost and load.

**Q: Design the network for a Spring Boot microservice platform: which tiers, which security-group chain, and what is exposed publicly?**
- **Public subnets** (3 AZs): only the **ALB** (and NAT Gateways). The ALB security group allows 443 from the internet (or only CloudFront's managed prefix list, with WAF attached).
- **Private app subnets:** ECS/EKS tasks. The app SG allows **8080 only from the ALB SG**, and egress to the data SG, the endpoints SG, and (through NAT) specific third-party hosts. East-west calls go to internal ALBs/service discovery, protected by mTLS (see QB in Batch 10).
- **Private data subnets:** RDS/ElastiCache SG allows 5432/6379 **only from the app SG**. No route to the internet.
- **Management access:** no SSH, SSM Session Manager via an interface endpoint; bastion-free.
- **Observability/ops:** VPC Flow Logs to S3/CloudWatch, GuardDuty, endpoint policies restricting which buckets/accounts can be reached, and separate VPCs/accounts for prod vs non-prod, connected with Transit Gateway if needed.
```
Internet → CloudFront/WAF → ALB (public) → app SG (private) → DB SG (private); AWS APIs via VPC endpoints; outbound third parties via NAT (fixed Elastic IPs)
```

**Q: Two instances cannot connect (timeout). How do you troubleshoot systematically in a VPC?**
Walk the path in order: (1) **DNS**: does the name resolve to the expected IP from the *source* (`dig`/`nslookup`; check private zone association and resolver settings)? (2) **Route table** of the source subnet has a route to the destination (local/peering/TGW/NAT/endpoint)? (3) **Security group (source egress)** and **destination SG ingress** allow the port/protocol (SGs are stateful, so return traffic is automatic)? (4) **Network ACLs** on both subnets, which are *stateless*, so the **ephemeral return ports (1024–65535)** must be allowed too. (5) The destination is **listening** on the port/interface (`ss -ltnp`) and the host firewall allows it. (6) **Peering/TGW routes** exist on *both* sides, with no overlapping CIDRs. Use tools: **VPC Reachability Analyzer** (a static path analysis, pinpoints the blocking component), **VPC Flow Logs** (`REJECT` records), `traceroute`/`nc -zv host port`, and ELB/ALB target health.
```bash
nc -zv orders.svc.internal 8080            # TCP reachability
dig +short orders.svc.internal             # DNS from this host
aws ec2 describe-network-interfaces --filters Name=addresses.private-ip-address,Values=10.20.3.14
# Flow Logs query (CloudWatch Logs Insights): find rejects to the DB
# fields @timestamp, srcAddr, dstAddr, dstPort, action | filter action="REJECT" and dstPort=5432 | sort @timestamp desc
```

---

# QE. What Strategies Would You Use to Test a Third-Party Service Located Outside Your VPC?

## 1. Production Outage Scenario
**Payments integration, two incidents.**
(1) **CI is red for 3 hours** every time the provider's sandbox has maintenance, blocking all releases. The sandbox also rate-limits the CI's 40 parallel builds (`429`), so tests are flaky and engineers re-run until they pass.
(2) **Release day:** the provider renamed a response field (`txn_status` → `transactionStatus`) with a minor API update. Tests that used a hand-written mock still passed, but production returned `null` statuses, and orders were marked as failed for 25 minutes. Also, after a NAT Gateway was replaced, the provider's allow-list no longer contained the **new egress IP**, so all calls were rejected (`403`) from production only.

## 2. Root Cause & Broken Code
All tests depended on the real remote service (fragile, slow, rate-limited) or on **mocks that never verified against the real contract**, and the network path (egress IP, DNS, TLS) was never tested.
```java
// BROKEN: a unit test mock that encodes OUR assumption, never checked against the provider
when(rest.postForObject(eq("/charge"), any(), eq(ChargeResponse.class))).thenReturn(new ChargeResponse("txn_status", "OK"));

// BROKEN: an integration test against the live sandbox on every build
@Test void charge() { assertEquals("SUCCEEDED", client.charge(card, 100).status()); }      // flaky, slow, depends on the vendor's uptime
```

## 3. Staff-Level Fix: a layered test strategy
| Layer | What it proves | Tooling |
|---|---|---|
| **1. Unit tests** | Our logic around the client (mapping, error handling) | Mockito on an interface (an `PaymentGateway` port) |
| **2. HTTP-level tests with a fake server** | Serialization, headers, timeouts, retries, error mapping against realistic responses | **WireMock**, MockServer, `MockRestServiceServer`, `@RestClientTest` |
| **3. Contract tests** | Our expectations match the provider's real behavior | **Pact** (consumer-driven), Spring Cloud Contract, OpenAPI-based validation of recorded examples |
| **4. Provider sandbox tests** | The real integration works end to end | A **scheduled** (nightly/pre-release) suite, not on every PR; isolated test accounts and data |
| **5. Resilience/fault-injection tests** | Timeouts, retries, circuit breaker, idempotency under failure | WireMock fault/delay, **Toxiproxy**, chaos tools |
| **6. Network-path tests** | DNS, egress IP/allow-list, TLS/mTLS, proxy | A synthetic check run **from inside the VPC** (a canary), `curl`/`openssl s_client` from a pod |
| **7. Production monitoring** | Real health, drift detection | Synthetic transactions, dashboards on 4xx/5xx/latency per vendor, alerts on schema-validation failures |
```java
// Layer 2: WireMock with realistic recorded payloads (and faults)
@WireMockTest(httpPort = 8089)
class ChargeClientTest {
    @Test void mapsSuccess() {
        stubFor(post("/v1/charges").withHeader("Idempotency-Key", matching(".+"))
            .willReturn(okJson("{\"id\":\"ch_1\",\"transactionStatus\":\"succeeded\",\"amount\":10000}")));
        assertThat(client.charge(req)).extracting(Charge::status).isEqualTo(Status.SUCCEEDED);
    }
    @Test void timesOutFast() {
        stubFor(post("/v1/charges").willReturn(ok().withFixedDelay(5_000)));                       // simulate a hang
        assertThatThrownBy(() -> client.charge(req)).isInstanceOf(UpstreamTimeoutException.class); // our timeout is 800 ms
    }
    @Test void retriesOn503ThenSucceeds() {
        stubFor(post("/v1/charges").inScenario("flaky").whenScenarioStateIs(STARTED).willReturn(serviceUnavailable()).willSetStateTo("recovered"));
        stubFor(post("/v1/charges").inScenario("flaky").whenScenarioStateIs("recovered").willReturn(okJson(SUCCESS)));
        assertThat(client.charge(req).status()).isEqualTo(Status.SUCCEEDED);
        verify(2, postRequestedFor(urlEqualTo("/v1/charges")).withHeader("Idempotency-Key", equalTo(sameKeyBothTimes)));   // same idempotency key on retry
    }
    @Test void malformedPayloadDoesNotNpe() {
        stubFor(post("/v1/charges").willReturn(okJson("{\"unexpected\":true}")));
        assertThatThrownBy(() -> client.charge(req)).isInstanceOf(UpstreamContractException.class);      // fail clearly, not with an NPE
    }
}
```
```java
// Layer 3: consumer-driven contract (Pact): our expectations become a contract file that is verified against the provider (or their sandbox) 
@Pact(consumer = "orders", provider = "payments-vendor")
V4Pact chargePact(PactDslWithProvider b) {
    return b.given("a valid card").uponReceiving("a charge").path("/v1/charges").method("POST")
        .willRespondWith().status(200).body(newJsonBody(o -> { o.stringType("id"); o.stringMatcher("transactionStatus", "succeeded|failed", "succeeded"); }).build()).toPact(V4Pact.class);
}
```
```java
// Tolerant reader: ignore unknown fields, validate the ones we need, fail with a clear error and a metric when something critical is missing
@JsonIgnoreProperties(ignoreUnknown = true)
record ChargeResponse(@JsonAlias({"transactionStatus", "txn_status"}) String status, String id) {
    ChargeResponse { if (status == null) throw new UpstreamContractException("status missing"); }
}
```
```yaml
# Layer 4: nightly job against the sandbox (not part of PR builds)
schedule: "0 2 * * *"
steps: [ run: ./gradlew sandboxIT -Dvendor.url=$SANDBOX_URL , notify-on-failure: "#payments-integration" ]
```
**Network and security path (outside the VPC):**
- **Egress through a NAT Gateway with a fixed Elastic IP**, registered in the vendor's allow-list (and the **IP is a managed, documented asset**: a replacement NAT must reuse the EIP). If the vendor supports it, prefer **AWS PrivateLink** or a Site-to-Site VPN, which keeps traffic off the public internet.
- **TLS verification stays on** (no trust-all), pin or constrain the CA where the vendor requires it; **mTLS** with client certificates stored in Secrets Manager and rotated (Batch 10 QB).
- A canary pod/Lambda in the same subnets runs `curl` and a lightweight vendor `ping` endpoint every minute, so a routing, DNS or allow-list problem is detected **before** user traffic.
- **Secrets** (API keys) for sandbox vs production kept separate, never in tests or logs, and non-production environments cannot reach production vendor credentials.
- **Test data:** use the vendor's test cards/accounts, unique idempotency keys per run, and clean up created objects.

## 4. Concepts & Internals
- **Test double types:** *stub* (canned answers), *mock* (verifies interactions), *fake* (a working lightweight implementation), *spy*. At the HTTP boundary a **service virtualization** tool (WireMock, MockServer, Hoverfly, Mountebank) emulates the third party, including **record/replay** (record real responses once, then replay them in CI).
- **Consumer-driven contracts (CDC):** the consumer states what it needs (the contract), and the provider verifies it. If the third party will not run your contract tests, run them **against their sandbox** on a schedule, or generate them from their OpenAPI spec and validate recorded samples with a schema validator, which detects drift early.
- **Test pyramid applied to integrations:** many fast unit/HTTP-stub tests, a few contract tests, very few end-to-end sandbox tests, plus production synthetic monitoring.
- **Hexagonal (ports and adapters):** the domain depends on a `PaymentGateway` *port*, and the vendor's SDK/HTTP is an *adapter*. Tests of the domain never touch the vendor, and the adapter is tested separately.
- **Why the network path matters:** an integration can fail for reasons unrelated to code: DNS, routes, SG/NACL egress rules, NAT IP changes, proxy/TLS interception, certificate expiry, clock skew (for signed requests).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** stubs can drift from reality, so you need contract tests, recorded-sample refresh and nightly sandbox runs, which add maintenance. Sandboxes often behave differently from production (limits, data, latency), and a few real production smoke checks are still needed. Fault-injection and canary infrastructure adds tooling and cost.

**Q: How do you test timeout, retry and idempotency behavior against a third party that you cannot make fail on demand?**
Use a **fake/proxy under your control**: WireMock for scripted failures (delays, `503`, connection reset via `Fault.CONNECTION_RESET_BY_PEER`, malformed responses, scenarios that change state across calls), and **Toxiproxy** between your client and either the stub or the real sandbox for network-level faults (latency, timeouts, bandwidth limits, resets). Assert: the call times out within the budget, the retry only happens for idempotent calls or with the **same idempotency key**, the circuit breaker opens and the fallback is used, and no duplicate side effects occur.
```java
ToxiproxyClient tp = new ToxiproxyClient("localhost", 8474);
Proxy vendor = tp.createProxy("vendor", "0.0.0.0:8666", "wiremock:8080");
vendor.toxics().latency("slow", ToxicDirection.DOWNSTREAM, 3_000);          // inject 3 s latency
assertThatThrownBy(() -> client.charge(req)).isInstanceOf(UpstreamTimeoutException.class);
vendor.toxics().get("slow").remove();
vendor.toxics().resetPeer("rst", ToxicDirection.DOWNSTREAM, 0);             // connection reset
```

**Q: The vendor changes its API without notice. How do you detect it before customers are affected?**
(1) **Scheduled contract/sandbox tests** that fail on schema drift, **before** your release or the next business day; (2) **runtime schema validation** with a metric (`vendor.contract.violation` counter) and an alert, while keeping a *tolerant reader* so unknown fields do not break you; (3) a **canary/synthetic transaction** in production every minute with a dedicated test account; (4) subscribe to the vendor's changelog/status page and webhooks (and put them in a team calendar); (5) pin the **API version** (header or URL) when the vendor supports versions; (6) feature-flag the integration code path and keep a fallback/queue (`park the order, retry later`) so a vendor problem does not become a customer-facing failure.
```java
@Aspect @Component
class ContractWatch {
    @AfterThrowing(pointcut = "execution(* com.acme.vendor..*Client.*(..))", throwing = "ex")
    void on(UpstreamContractException ex) { meters.counter("vendor.contract.violation", "vendor", "payments").increment(); log.error("contract drift {}", ex.getMessage()); }
}
```

---

**Batch 12 done (microservices.md: scheduling + caching, ELK, Sleuth/Zipkin and Micrometer Tracing, VPC + DNS, third-party testing).**
Say "continue" for Batch 13: token-based REST authentication and token exchange (mechanics and security considerations), the PUT endpoint with Model + Service + Controller, and the first items of `PastProject-ExtremelyImportant.md` (project architecture, challenges, drawing an architecture for 3 microservices + a UI).


---

# BATCH 13 (part 1) — microservices.md: Token-Based REST Authentication & Token Exchange, PUT Endpoint
Follow-up answers are included inside each question (section 5).
`microservices.md` is complete after this batch.

---

# QA. Token-Based REST Authentication: How Does Token Exchange Work, and What Are the Security Considerations?

## 1. Production Outage Scenario
**Security incident, Wednesday 14:00.** The security team finds an attacker has been reading customer data for 2 days using **valid access tokens that are not theirs**.

- **Detection:** anomaly alert on one user ID calling `GET /accounts/*` from 3 countries, and a `GET /export?access_token=eyJhbGci...` pattern in the **ALB access logs, the CDN logs, and the Splunk index**, all readable by 200 engineers.
- **Contributing factors:** the tokens are valid for **24 hours**, there is **no revocation** path, the SPA stores tokens in `localStorage` (and an XSS bug in a third-party widget exposed them), and the refresh token never expires.
- **Impact:** a reportable breach, forced password resets for 31,000 users, and an emergency re-architecture of authentication.

## 2. Root Cause & Broken Code
Credentials were moved around in **URLs and storage that are not secret**, and token lifetime and revocation were not designed.
```java
// BROKEN
@PostMapping("/login")
Map<String,String> login(@RequestBody Creds c) {
    User u = users.verify(c.username(), c.password());
    String jwt = Jwts.builder().setSubject(u.id()).setExpiration(plusHours(24))        // 24 h, no jti, no audience
        .signWith(SignatureAlgorithm.HS256, "secret123").compact();                      // weak, hard-coded shared secret
    return Map.of("access_token", jwt, "refresh_token", UUID.randomUUID().toString());   // refresh never expires, never rotated
}
// client: fetch("/export?access_token=" + localStorage.token)                            // token in the URL → in every proxy and log
```

## 3. Staff-Level Fix
**The flow (with an Authorization Server; do not build your own unless you must):**
```
1. Client → AS /authorize (Auth Code + PKCE) → user logs in (+MFA) → code
2. Client → AS /token (code + code_verifier) → { access_token (JWT, 5–10 min), refresh_token (rotating), id_token }
3. Client → API: Authorization: Bearer <access_token>
4. API (resource server) validates signature (JWKS), iss, aud, exp, scope → serves, or 401/403
5. On 401 (expired): Client → AS /token (grant_type=refresh_token) → NEW access + NEW refresh (old one invalidated)
6. Logout/compromise: Client/Admin → AS /revoke → refresh token family revoked; access tokens die in ≤ 10 min
```
**Issuing tokens correctly if you own the issuer (Spring Security's `JwtEncoder`, asymmetric keys, short TTL, `kid` for rotation):**
```java
@Bean JwtEncoder jwtEncoder(RSAKey rsa) { return new NimbusJwtEncoder(new ImmutableJWKSet<>(new JWKSet(rsa))); }

String issue(User u) {
    Instant now = Instant.now();
    JwtClaimsSet claims = JwtClaimsSet.builder()
        .issuer("https://auth.example.com").subject(u.id()).audience(List.of("accounts-api"))
        .issuedAt(now).expiresAt(now.plus(Duration.ofMinutes(10)))
        .id(UUID.randomUUID().toString())                                  // jti: for deny-listing and replay detection
        .claim("scope", "accounts.read").claim("tenant", u.tenantId()).build();
    JwsHeader header = JwsHeader.with(SignatureAlgorithm.RS256).keyId(rsa.getKeyID()).build();   // key rotation via JWKS
    return jwtEncoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
}
```
**Resource server (validate everything; pin the algorithm):**
```java
@Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(a -> a.requestMatchers(GET, "/accounts/**").hasAuthority("SCOPE_accounts.read").anyRequest().denyAll())
               .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))     // issuer-uri → JWKS; validates iss/exp/nbf (add aud: see spring Batch 6 QA)
               .sessionManagement(s -> s.sessionCreationPolicy(STATELESS)).build();
}
```
**Browser clients:** do not keep tokens in JavaScript-readable storage. Use the **BFF (backend-for-frontend) pattern**: the SPA talks to a same-site BFF that holds the tokens server-side and issues an `HttpOnly; Secure; SameSite=Lax` session cookie (plus CSRF protection), and the BFF attaches the access token when calling APIs.
```java
ResponseCookie c = ResponseCookie.from("SID", sessionId).httpOnly(true).secure(true).sameSite("Lax").path("/").maxAge(Duration.ofHours(8)).build();
```
**Token exchange (RFC 8693): exchanging one token for another, for a different audience or scope**, used by service A to call service B on behalf of the user:
```java
// orders-service → auth server: "I hold the user's token; give me a token for payments-api with only payments.charge"
MultiValueMap<String,String> f = new LinkedMultiValueMap<>();
f.add("grant_type", "urn:ietf:params:oauth:grant-type:token-exchange");
f.add("subject_token", userAccessToken);
f.add("subject_token_type", "urn:ietf:params:oauth:token-type:access_token");
f.add("audience", "payments-api");
f.add("scope", "payments.charge");
TokenResponse t = authClient.post().uri("/oauth2/token").headers(h -> h.setBasicAuth(clientId, clientSecret))
    .contentType(APPLICATION_FORM_URLENCODED).body(f).retrieve().body(TokenResponse.class);
// payments-api sees: sub = the user, aud = payments-api, act = { sub: "orders-service" }  (the actor claim records who is acting)
```
**Log hygiene and edge controls:** accept tokens **only in the `Authorization` header**, reject `?access_token=` (RFC 6750 discourages it), strip/mask `Authorization` and `Cookie` in access logs, ALB/WAF and tracing attributes, set `Cache-Control: no-store` on token responses, and add `Strict-Transport-Security`.
```java
@Bean FilterRegistrationBean<OncePerRequestFilter> rejectUrlTokens() {
    return reg(new OncePerRequestFilter() {
        protected void doFilterInternal(HttpServletRequest r, HttpServletResponse s, FilterChain c) throws IOException, ServletException {
            if (r.getParameter("access_token") != null) { s.sendError(400, "Use the Authorization header"); return; }
            c.doFilter(r, s);
        } });
}
```

## 4. Concepts & Internals: security considerations (the checklist)
| Area | Risk | Control |
|---|---|---|
| **Transport** | Sniffing, MITM | TLS 1.2+/1.3 everywhere, HSTS, no tokens in URLs |
| **Lifetime** | Stolen tokens usable for long | Access 5–15 min; refresh tokens rotated, sender-bound, with absolute max lifetime |
| **Storage (browser)** | XSS reads `localStorage` | BFF with HttpOnly cookies, CSP, no inline scripts |
| **Storage (mobile)** | Device compromise | Keychain / Android Keystore, biometric gating |
| **Validation** | Forged/misused tokens | Verify signature (pin `alg`, never `none`), `iss`, `aud`, `exp`, `nbf`, scope, `kid` against JWKS |
| **Signing keys** | Weak/shared secrets | Asymmetric keys (RS256/ES256) in KMS/HSM, `kid` rotation, HS256 only with a strong random secret |
| **Revocation** | Cannot kill a leaked JWT | Short TTL + refresh revocation, `jti` deny-list for emergencies, introspection for sensitive operations |
| **Replay / theft** | A copied bearer token works anywhere | **Sender-constrained tokens**: DPoP (RFC 9449) or mTLS-bound tokens (RFC 8705), `jti` tracking |
| **Scope & audience** | Token for service A accepted by B (confused deputy) | Narrow scopes, per-API `aud`, token exchange for downstream calls |
| **CSRF** | Cookie-based auth auto-sent | SameSite cookies + CSRF tokens (not needed for pure header bearer tokens) |
| **Brute force / credential stuffing** | Login abuse | Rate limiting, lockouts with delays, MFA, breached-password checks (see `spring` Batch 7 QE) |
| **Logging / observability** | Secrets in logs | Mask `Authorization`/`Cookie`, never log tokens or bodies with secrets |
| **Info leakage** | Sensitive data in JWT payload (it is only base64, not encrypted) | Minimal claims, no PII, or use JWE / opaque tokens |

**Bearer-token model:** whoever holds the token can use it (like cash). **JWT** structure: `header.payload.signature` (base64url). The signature protects integrity, not confidentiality.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** short-lived tokens mean more refresh traffic and an always-available Authorization Server (or JWKS cache). The BFF pattern adds a server-side component and session state. DPoP/mTLS binding adds client complexity. Token exchange adds a round trip per downstream hop (cache the exchanged token until near expiry).

**Q: JWT vs opaque tokens, and how do you revoke access immediately when you must?**
- **JWT (self-contained):** validated locally (fast, no AS call, scales), but cannot be revoked before expiry without extra machinery; claims can go stale; larger headers.
- **Opaque (reference) tokens:** random strings that the resource server **introspects** (RFC 7662) against the AS (instantly revocable, no claims leak, but a network call per validation, so cache for a few seconds and the AS becomes a hot dependency).
- **Hybrid for revocation:** keep JWT TTL ≤ 10 min, and for emergencies check a **deny-list of `jti` and "tokens issued before time T for user U"** (a `not_before` per user) in a fast shared cache (Redis), consulted by a validator.
```java
@Bean OAuth2TokenValidator<Jwt> revocation(StringRedisTemplate redis) {
    return jwt -> {
        boolean denied = Boolean.TRUE.equals(redis.hasKey("deny:" + jwt.getId()));
        String nb = redis.opsForValue().get("user-nbf:" + jwt.getSubject());                 // set on password change / "log out everywhere"
        boolean stale = nb != null && jwt.getIssuedAt().isBefore(Instant.ofEpochSecond(Long.parseLong(nb)));
        return (denied || stale) ? OAuth2TokenValidatorResult.failure(new OAuth2Error("token_revoked")) : OAuth2TokenValidatorResult.success();
    };
}
```
Deny-list entries only need to live for the token's remaining TTL, which keeps the set small. Use introspection (opaque tokens) for high-risk operations such as payments and admin actions.

**Q: Why exchange a token instead of forwarding the user's token to downstream services, and when would you use client credentials instead?**
Forwarding the same bearer token means **every downstream accepts a token meant for the first service** (wrong audience, broad scope: the confused-deputy risk), a leak at any hop compromises all, and downstream cannot tell which service acted. **Token exchange** issues a **new, narrowly scoped token for the specific audience**, keeps the user identity (`sub`) and records the acting service (`act` claim), is auditable, and its lifetime can be even shorter. Use **client credentials** (no user) for machine-initiated work with no user context: scheduled jobs, event consumers, batch. Rule: *user-initiated request chains → token exchange (or a propagated, correctly scoped token); background work → client credentials with minimal scopes.* Cache exchanged tokens per `(user, audience, scope)` until about 30 s before expiry, with single-flight refresh (see `Caching`).

---

# QB. PUT Mapping: Write a REST Endpoint (Model, Service, Controller) and a Scenario Where You Use It

## 1. Production Outage Scenario
**Customer-profile service, Monday 09:40.** After the mobile app release, support sees customers missing emails and addresses.

- **Metrics:** 18,400 customer rows have `email = NULL` and `address = NULL`; marketing campaign bounce rate jumps to 38%, and "forgot password" emails fail. The error rate is 0% (everything returned `200 OK`).
- **Cause:** the mobile app sends `PUT /customers/42` with only `{ "phone": "+91..." }`, and the server bound the missing fields as `null` and **overwrote** the stored values. In the same week, two staff members edited the same profile simultaneously and the later save silently erased the earlier one (**lost update**).

## 2. Root Cause & Broken Code
`PUT` means **replace the whole resource**. The API accepted partial bodies and mapped nulls straight onto the entity, and it had no concurrency control.
```java
// BROKEN
@PutMapping("/customers/{id}")
public Customer update(@PathVariable Long id, @RequestBody Customer body) {      // entity exposed as the API model
    Customer c = repo.findById(id).orElseThrow();
    BeanUtils.copyProperties(body, c, "id");                                        // copies NULLs over existing data
    return repo.save(c);                                                            // last write wins, no version check
}
```

## 3. Staff-Level Fix
**Scenario for PUT:** "Replace a customer's profile": the client sends the **complete** representation and the server stores it as is (idempotent: sending it twice leaves the same state). For partial changes, use `PATCH`.

**Model (entity + API DTOs, separate):**
```java
@Entity @Table(name = "customer")
public class Customer {
    @Id private Long id;                                       // client-addressable resource id
    @Column(nullable = false, length = 100) private String name;
    @Column(nullable = false, unique = true, length = 160) private String email;
    @Column(nullable = false, length = 20) private String phone;
    @Embedded private Address address;
    @Version private long version;                             // optimistic locking → ETag
    @Column(nullable = false) private Instant updatedAt;
    protected Customer() {}
    // factory + replace(...) method below
    public boolean replaceWith(CustomerPutRequest r) {          // returns true only if something actually changed
        boolean changed = !(Objects.equals(name, r.name()) && Objects.equals(email, r.email())
                         && Objects.equals(phone, r.phone()) && Objects.equals(address, r.address().toEntity()));
        if (changed) { this.name = r.name(); this.email = r.email(); this.phone = r.phone(); this.address = r.address().toEntity(); this.updatedAt = Instant.now(); }
        return changed;
    }
}
@Embeddable public record Address(String line1, String city, String postalCode, String country) {}

// PUT = the full representation, so every field is REQUIRED
public record CustomerPutRequest(
    @NotBlank @Size(max = 100) String name,
    @NotBlank @Email @Size(max = 160) String email,
    @NotBlank @Pattern(regexp = "^\\+?[0-9]{8,15}$") String phone,
    @NotNull @Valid AddressDto address) {}
public record AddressDto(@NotBlank String line1, @NotBlank String city, @NotBlank String postalCode, @NotBlank @Size(min = 2, max = 2) String country) {
    Address toEntity() { return new Address(line1, city, postalCode, country); } }
public record CustomerResponse(Long id, String name, String email, String phone, AddressDto address, long version) {}
```
**Service:**
```java
@Service
public class CustomerService {
    private final CustomerRepository repo;
    public CustomerService(CustomerRepository repo) { this.repo = repo; }

    public record PutResult(CustomerResponse body, boolean created) {}

    @Transactional
    public PutResult replace(long id, CustomerPutRequest req, Long expectedVersion) {
        Optional<Customer> existing = repo.findById(id);
        if (existing.isEmpty()) {
            if (expectedVersion != null) throw new PreconditionFailedException("If-Match given but resource does not exist");   // 412
            return new PutResult(toResponse(repo.save(Customer.create(id, req))), true);                                         // PUT may create at a client-known id → 201
        }
        Customer c = existing.get();
        if (expectedVersion != null && c.getVersion() != expectedVersion) throw new PreconditionFailedException("stale version");  // 412
        if (c.replaceWith(req)) {
            try { repo.saveAndFlush(c); }                                                                                         // @Version check happens here
            catch (OptimisticLockingFailureException e) { throw new PreconditionFailedException("concurrent update"); }
            catch (DataIntegrityViolationException e) { throw new ConflictException("email already in use"); }                     // 409
        }
        return new PutResult(toResponse(c), false);                    // identical body → no write, no version bump: truly idempotent
    }
    private CustomerResponse toResponse(Customer c) { ... }
}
```
**Controller:**
```java
@RestController
@RequestMapping(path = "/api/v1/customers", produces = MediaType.APPLICATION_JSON_VALUE)
@Validated
public class CustomerController {
    private final CustomerService service;
    public CustomerController(CustomerService service) { this.service = service; }

    @PutMapping(path = "/{id}", consumes = MediaType.APPLICATION_JSON_VALUE)
    @PreAuthorize("@customerAuth.canWrite(#id, authentication)")                      // ownership check: see spring Batch 5 QC (IDOR)
    public ResponseEntity<CustomerResponse> put(@PathVariable @Positive long id,
                                                @RequestHeader(value = HttpHeaders.IF_MATCH, required = false) String ifMatch,
                                                @Valid @RequestBody CustomerPutRequest body) {
        var r = service.replace(id, body, parseEtag(ifMatch));
        var res = r.created() ? ResponseEntity.created(URI.create("/api/v1/customers/" + id)) : ResponseEntity.ok();
        return res.eTag("\"" + r.body().version() + "\"").body(r.body());              // 201 on create, 200 on replace (204 is also valid)
    }
    private static Long parseEtag(String h) { return h == null ? null : Long.valueOf(h.replace("\"", "").replace("W/", "")); }
}

@RestControllerAdvice
class ApiErrors extends ResponseEntityExceptionHandler {
    @ExceptionHandler(PreconditionFailedException.class) ProblemDetail pre(Exception e) { return ProblemDetail.forStatusAndDetail(HttpStatus.PRECONDITION_FAILED, e.getMessage()); }   // 412
    @ExceptionHandler(ConflictException.class)           ProblemDetail conflict(Exception e) { return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage()); }              // 409
    @Override protected ResponseEntity<Object> handleHttpMessageNotReadable(HttpMessageNotReadableException e, HttpHeaders h, HttpStatusCode s, WebRequest r) {
        return ResponseEntity.badRequest().body(ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Malformed JSON"));
    }
}
```
**Tests (prove the semantics):**
```java
@Test void putReplacesWholeResource() throws Exception {
    mvc.perform(put("/api/v1/customers/42").contentType(JSON).content(FULL_BODY)).andExpect(status().isOk()).andExpect(header().exists("ETag"));
}
@Test void partialBodyIsRejectedNotNulled() throws Exception {
    mvc.perform(put("/api/v1/customers/42").contentType(JSON).content("{\"phone\":\"+911234567890\"}")).andExpect(status().isBadRequest());   // 400: required fields missing
    assertThat(repo.findById(42L).get().getEmail()).isNotNull();                                                                              // nothing was overwritten
}
@Test void idempotent() throws Exception {
    long v1 = putAndGetVersion(FULL_BODY), v2 = putAndGetVersion(FULL_BODY);
    assertThat(v2).isEqualTo(v1);                                                                                                              // same state, same version
}
@Test void staleIfMatchRejected() throws Exception {
    mvc.perform(put("/api/v1/customers/42").header("If-Match", "\"1\"").contentType(JSON).content(FULL_BODY)).andExpect(status().isPreconditionFailed());
}
```
`curl` example: `curl -X PUT https://api.example.com/api/v1/customers/42 -H 'Content-Type: application/json' -H 'If-Match: "3"' -d '{"name":"A","email":"a@x.com","phone":"+919876543210","address":{...}}'`.

## 4. Concepts & Internals
- **PUT semantics (RFC 9110):** *replace the target resource's state with the enclosed representation*. It is **idempotent**: N identical requests have the same effect as one. It is **not safe** (it changes state). The client must send the **complete** representation; omitted fields mean "absent/default", not "keep". The URI identifies the resource (`/customers/42`), the client chooses it (unlike `POST /customers`, where the server assigns the id).
- **Status codes:** `200` (replaced, with body) or `204` (replaced, no body), **`201` + `Location`** if created, `400` malformed/invalid, `404` if creating via PUT is not allowed, `409` conflict (a business rule such as a duplicate email), `412` precondition failed (`If-Match` mismatch), `428` precondition required (when you *require* `If-Match`), `415` unsupported media type.
- **Optimistic concurrency with ETag/If-Match:** GET returns `ETag: "3"`; the client sends `If-Match: "3"` on PUT; the server compares it with the current version and applies the change only if equal (JPA `@Version` makes the SQL `UPDATE ... WHERE id=? AND version=?` atomic).
- **PUT vs PATCH vs POST:** `PUT` full replace (idempotent), `PATCH` partial change (idempotent only if defined so), `POST` create / non-idempotent actions (see `spring` Batch 6 QB).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** PUT forces clients to send (and first GET) the whole representation (more bandwidth, risk of overwriting fields they do not know about, such as newer server-side fields, which is why versioned DTOs and `If-Match` matter). Making PUT idempotent without version bumps requires comparing state (a read before write).

**Q: Two PUTs for the same customer arrive concurrently. What exactly happens, and what must the client do on `412`?**
Without `If-Match`: both transactions load version 3, each applies its replacement, and the one that flushes second hits the `@Version` check: `UPDATE ... WHERE version=3` updates 0 rows because the first already moved it to version 4, so Hibernate throws `OptimisticLockingFailureException`, which we map to `412`. The first write wins. With `If-Match: "3"` the server can also reject early without even attempting the write. **The client must not blindly retry** the same PUT: it should **re-GET** the resource (the new ETag and state), re-apply the user's intent on top of the latest state (or show the conflict to the user), and PUT again with the new `If-Match`. Retrying the *same* request after a network timeout (with the *same* `If-Match`) is safe: if the first attempt already succeeded, the retry fails with `412` and the client re-GETs and sees its change applied.
```java
// server-side automatic retry is only safe for a "merge-able" change, never for a blind overwrite
@Retryable(retryFor = OptimisticLockingFailureException.class, maxAttempts = 3)
@Transactional public void addLoyaltyPoints(long id, int pts) { repo.findById(id).orElseThrow().addPoints(pts); }
```

**Q: PUT can create a resource at a client-chosen id. What are the security and design risks, and when do you forbid it?**
Risks: (1) **overwriting someone else's resource** by guessing ids, so always enforce ownership/tenant checks (`@PreAuthorize`, see `spring` Batch 5 QC on IDOR) and scope ids per tenant; (2) **id squatting and enumeration** with sequential ids; (3) **race on create** (two clients PUT the same new id; the DB primary key resolves it, map the duplicate-key error to `409`/`412`); (4) clients that cannot be trusted to generate unique ids. Options: forbid create-by-PUT (respond `404` for unknown ids and require `POST` to create) when ids are server-generated, or allow it only with **client-generated UUIDs** (v4/v7) where uniqueness is practically guaranteed, which is also useful for **idempotent creation from unreliable networks** (a retried `PUT /orders/{uuid}` cannot create two orders).
```java
@PutMapping("/orders/{id}")                       // id is a client-generated UUID → a retry after a timeout is naturally idempotent
ResponseEntity<OrderResponse> put(@PathVariable UUID id, @Valid @RequestBody OrderPut body, @AuthenticationPrincipal Jwt jwt) {
    return orders.createOrReplace(id, jwt.getSubject(), body)      // checks that, if the row exists, it belongs to jwt.getSubject()
        .map(r -> r.created() ? ResponseEntity.created(URI.create("/orders/" + id)).body(r.body()) : ResponseEntity.ok(r.body())).orElseThrow();
}
```

---

**Batch 13 part 1 done. `microservices.md` is complete (Batches 10–13).** The project-interview items follow in `PastProject-ExtremelyImportant.md` below.
