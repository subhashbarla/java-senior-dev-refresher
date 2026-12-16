CAP Theorem
Details in depth, the architecture of the project, Kubernetes, Deployment architecture, the monitoring, logging and tracing.
Synchronous and Asynchronous communication between microservices, how to choose.

we have nosql database, and one service is experiencing slowness in reads, what actions will you take, like on application side as well as on the database side.



---

# BATCH 9 (part 2) — NoSql.md: CAP theorem, slow reads, sync vs async communication
Covers: (A) CAP theorem in depth, (B) A NoSQL-backed service is slow on reads: what do you do on the application side and the database side, (C) Synchronous vs asynchronous communication between microservices and how to choose.
Still to come from NoSql.md: "architecture of the project, Kubernetes, deployment architecture, monitoring, logging and tracing" (answered in a later batch together with `PastProject-ExtremelyImportant.md`).
Follow-up answers are included inside each question (section 5).

---

# QA. CAP Theorem (in depth)

## 1. Production Outage Scenario
**Global storefront, active-active DynamoDB global tables (us-east-1 + eu-west-1), Black Friday.** A cross-region network problem delays replication for 14 minutes.

- **Metrics:** `ReplicationLatency` on the global table goes from 1s to 840s. Both regions stay up and accept writes. Then 6,300 units of "limited-edition" stock are sold twice: each region sold the last 20 units from its own copy.
- **After the heal:** last-writer-wins replication overwrote one region's decrements. Reconciliation shows negative physical stock and 3,100 cancelled orders.

## 2. Root Cause & Broken Code
The inventory counter was stored in an **AP** (available, eventually consistent) configuration, but the business rule ("never sell more than we have") needs a **CP** (consistent) guarantee. During the partition each side stayed available and **diverged**, and conflicts were resolved by **last-writer-wins** (LWW), which silently drops updates.
```java
// BROKEN: read-modify-write on an eventually consistent, multi-region item
Item item = dynamo.getItem(GetItemRequest.builder().tableName("inventory")
        .key(Map.of("sku", s(sku))).build()).item();                 // eventually consistent read (default!)
int available = Integer.parseInt(item.get("available").n());
if (available >= qty) {
    dynamo.putItem(PutItemRequest.builder().tableName("inventory")
        .item(Map.of("sku", s(sku), "available", n(available - qty))).build());   // overwrite: no condition
}
```

## 3. Staff-Level Fix
Choose consistency for the invariant, and be explicit about the trade-off per data type.
```java
// 1) Atomic, conditional decrement in ONE writer region (the SKU's "home region"), no read-modify-write
try {
    dynamo.updateItem(UpdateItemRequest.builder().tableName("inventory")
        .key(Map.of("sku", s(sku)))
        .updateExpression("SET available = available - :q, version = version + :one")
        .conditionExpression("available >= :q")                        // never goes negative
        .expressionAttributeValues(Map.of(":q", n(qty), ":one", n(1)))
        .build());
} catch (ConditionalCheckFailedException e) { throw new OutOfStockException(sku); }

// 2) Reads that must be current use strongly consistent reads (same region as the writer)
dynamo.getItem(GetItemRequest.builder().tableName("inventory").key(...).consistentRead(true).build());
```
Architecture:
- **Route all writes for a SKU to its home region** (single writer per key via the API gateway/Route 53 + a `home_region` attribute). Other regions serve reads of *non-critical* views (catalog browse) from the local replica.
- If the home region is unreachable, **fail the purchase (CP)**, but keep browsing available (AP) for the rest of the data.
- For data where merge semantics exist (likes, view counts, carts), keep AP and use **CRDTs** or merge logic instead of LWW.
- Cassandra/Scylla equivalent: tune per query.
```java
// R + W > N gives read-your-writes within a data center
Statement w = SimpleStatement.builder("UPDATE stock SET qty = ? WHERE sku = ? IF qty >= ?")   // LWT (Paxos) for the invariant
        .setConsistencyLevel(ConsistencyLevel.LOCAL_SERIAL).build();
// ordinary reads/writes: ConsistencyLevel.LOCAL_QUORUM (N=3, W=2, R=2 → 2+2 > 3)
```

## 4. Concepts & Internals
**CAP:** in a distributed data store you can have at most two of: **Consistency** (every read sees the latest write, linearizability), **Availability** (every non-failing node answers every request), **Partition tolerance** (the system continues despite dropped or delayed messages between nodes). Because partitions **will** happen in a real network, the real choice is: **when a partition occurs, choose C or A**. With no partition you can have both.
- **CP:** refuses requests (or returns errors) on the minority side to stay consistent. Examples: etcd/ZooKeeper (Raft/ZAB quorum), HBase, MongoDB with majority writes/reads, Google Spanner, Cassandra with `QUORUM` + LWT (tunable), DynamoDB strongly consistent reads (single region).
- **AP:** stays available, accepts divergence, reconciles later. Examples: Cassandra/Riak with low consistency levels, DynamoDB default eventually consistent reads and global tables, DNS, CouchDB.
- **Quorum math:** N replicas, write acknowledged by W, read from R. If **R + W > N**, read and write sets overlap, so a read sees the latest acknowledged write. Example N=3: W=2, R=2 → overlap guaranteed; W=1, R=1 → fast but may read stale data.
- **PACELC:** *if Partition, choose Availability or Consistency; Else (normal operation), choose Latency or Consistency.* It explains why even a healthy system trades latency for consistency (for example synchronous replication across regions costs round-trip time).
- **Consistency spectrum:** linearizable > sequential > causal > read-your-writes / monotonic reads > eventual. "C" in CAP is the strongest (linearizability) and differs from the "C" in ACID.

Example: 3 replicas {A, B | C}, partition isolates C. A CP system serves reads and writes only on the A, B side (majority) and C refuses; an AP system lets C accept writes, and later merges A/B's and C's divergent data.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** CP gives correct answers but loses availability for the minority side and adds latency (quorum round trips, cross-region sync). AP gives availability and low latency but requires conflict resolution, application-level compensations, and users may see stale data. Per-data-type decisions add design complexity.

**Q: How do DynamoDB strongly consistent reads and conditional writes work, and what do they cost?**
A strongly consistent read goes to the partition's **leader** replica and returns the latest committed write; it costs **2× the read capacity** of an eventually consistent read (1 RCU = one 4 KB strongly consistent read vs two eventually consistent reads), has slightly higher latency, may fail if the leader is unavailable, and is **not supported on GSIs or across regions in global tables**. Conditional writes (`ConditionExpression`) are evaluated atomically at the item's leader, which gives you compare-and-set semantics at no extra cost besides the failed write consuming WCUs.
```java
// optimistic concurrency with a version attribute
.conditionExpression("version = :expected")
.updateExpression("SET #d = :data, version = :next")
```
DynamoDB transactions (`TransactWriteItems`) give ACID across up to 100 items in one region (about 2× the capacity cost).

**Q: Two regions both accept writes to the same key. How do you resolve conflicts: LWW, vector clocks, or CRDTs? Show a CRDT.**
- **LWW:** pick the highest timestamp: simple, but silently loses concurrent updates and depends on clock sync. OK for idempotent overwrites (profile photo).
- **Vector clocks / version vectors:** detect concurrent writes (neither happened-before the other) and expose **siblings** for the application to merge (Riak, Dynamo paper).
- **CRDTs (conflict-free replicated data types):** data structures whose merge function is commutative, associative and idempotent, so replicas converge without coordination: G-Counter, PN-Counter, OR-Set, LWW-Register.
```java
// PN-Counter: per-replica increment/decrement maps, merge = element-wise max
final class PNCounter {
    private final Map<String, Long> inc = new HashMap<>(), dec = new HashMap<>();
    void add(String replica, long n)    { inc.merge(replica, n, Long::sum); }
    void remove(String replica, long n) { dec.merge(replica, n, Long::sum); }
    long value() { return inc.values().stream().mapToLong(Long::longValue).sum()
                        - dec.values().stream().mapToLong(Long::longValue).sum(); }
    PNCounter merge(PNCounter o) {                                         // commutative, associative, idempotent
        PNCounter r = new PNCounter();
        Stream.concat(inc.keySet().stream(), o.inc.keySet().stream()).forEach(k -> r.inc.put(k, Math.max(inc.getOrDefault(k, 0L), o.inc.getOrDefault(k, 0L))));
        Stream.concat(dec.keySet().stream(), o.dec.keySet().stream()).forEach(k -> r.dec.put(k, Math.max(dec.getOrDefault(k, 0L), o.dec.getOrDefault(k, 0L))));
        return r;
    }
}
```
A PN-Counter converges, but it **cannot enforce a lower bound** ("never below zero"), so for stock you still need either a reservation protocol or a single writer. CRDTs are right for likes, counters, and collaborative sets, not for scarce inventory.

---

# QB. A NoSQL-backed Service Is Slow on Reads: What Do You Do (App Side and DB Side)?

## 1. Production Outage Scenario
**`profile-service` (DynamoDB), 11:15.** Read p99 goes from 15ms to 2.4s, and 14% of requests fail.

- **Metrics:** `ThrottledRequests` and `ReadThrottleEvents` rising, `ConsumedReadCapacityUnits` is only 38% of provisioned, one partition key (`tenant#ACME`) accounts for 71% of the traffic in Contributor Insights. Service threads: 200/200 busy waiting on the SDK. AWS SDK retries add 3 attempts with backoff, multiplying load.
- **Also seen:** an admin feature uses `Scan` with a `FilterExpression` on a 400 GB table.

## 2. Root Cause & Broken Code
(1) A **hot partition** from a low-cardinality key (all of one tenant's items share a partition key, and one partition is limited to about 3,000 RCU / 1,000 WCU). (2) **`Scan` + filter** reads (and bills for) the entire table, then discards most items. (3) Large items fetched whole when only 3 attributes are needed. (4) Per-item `GetItem` calls in a loop (N+1 network round trips).
```java
// BROKEN
for (String id : userIds) {                                              // N sequential round trips
    Item i = table.getItem(Key.builder().partitionValue("tenant#ACME").sortValue(id).build());   // hot partition key
    results.add(i);
}
ScanEnhancedRequest scan = ScanEnhancedRequest.builder()
        .filterExpression(Expression.builder().expression("country = :c").putExpressionValue(":c", s("IN")).build()).build();
table.scan(scan);                                                        // reads everything, filters after
```
Client defaults: default retry mode, no timeouts: `ApacheHttpClient` with default pool of 50 connections shared by 200 threads.

## 3. Staff-Level Fix: a systematic runbook
**Step 0: Triage with data, not guesses.** Is it the client, the network, or the database? Compare **client-side latency** (SDK metrics, tracing span for the DB call) with **server-side latency** (`SuccessfulRequestLatency`). If the server is fast but the client is slow, the problem is in the app (thread pool, connection pool, GC, serialization). Then: throttling? hot key? large items? scans? Check `ThrottledRequests`, `ConsumedReadCapacityUnits`, `SystemErrors`, CloudWatch Contributor Insights (the most accessed/throttled keys), and slow-request logs.

**Application side:**
```java
// 1) Batch instead of N+1
BatchGetItemEnhancedRequest batch = BatchGetItemEnhancedRequest.builder()
    .readBatches(ReadBatch.builder(Profile.class).mappedTableResource(table)
        .addGetItem(k1).addGetItem(k2) /* up to 100 keys */ .build()).build();

// 2) Fetch only what you need
GetItemRequest.builder().projectionExpression("id, #n, email").expressionAttributeNames(Map.of("#n", "name"))...

// 3) Query on a key (or a GSI), never Scan on a hot path
QueryEnhancedRequest.builder()
    .queryConditional(QueryConditional.keyEqualTo(Key.builder().partitionValue("COUNTRY#IN").build()))
    .limit(50).build();                                                 // GSI on country; paginate with lastEvaluatedKey

// 4) Timeouts, bounded retries, bounded concurrency
DynamoDbClient client = DynamoDbClient.builder()
    .httpClientBuilder(ApacheHttpClient.builder().maxConnections(100).connectionTimeout(Duration.ofMillis(200)).socketTimeout(Duration.ofMillis(500)))
    .overrideConfiguration(c -> c.retryStrategy(AwsRetryStrategy.adaptiveRetryStrategy().toBuilder().maxAttempts(3).build())
                                 .apiCallAttemptTimeout(Duration.ofMillis(300)).apiCallTimeout(Duration.ofSeconds(1))).build();

// 5) Cache the hot reads: read-through cache with request coalescing (Caffeine L1 + Redis/DAX L2)
@Cacheable(cacheNames = "profile", key = "#id", sync = true)
Profile get(String id) { ... }

// 6) Protect the DB: circuit breaker + bulkhead around the DB calls, serve stale on failure
@CircuitBreaker(name = "ddb", fallbackMethod = "stale") @Bulkhead(name = "ddb")
Profile load(String id) { ... }
```
**Database side:**
- **Hot partition / key design:** make the partition key high-cardinality and evenly accessed. **Write/read sharding:** `tenant#ACME#<0..9>` (random or hash suffix) and scatter-gather on read when you must enumerate. Adaptive capacity helps with skew but cannot exceed the per-partition limits.
- **Access patterns drive the model:** add a **GSI/LSI** for the lookup you actually run, or denormalize (store the data already shaped for the query; single-table design).
- **Item size:** keep items small (4 KB read unit); move large blobs to S3 and keep a pointer, and split rarely-used big attributes into a separate item.
- **Capacity mode:** on-demand for spiky traffic (watch the previous-peak doubling limit), provisioned + auto scaling for steady load (scale-up lag causes throttling at sudden spikes: pre-warm).
- **DAX** (in-memory write-through cache for DynamoDB, microsecond reads) for read-heavy hot items (eventually consistent reads only).
- **Consistency mode:** use eventually consistent reads where acceptable (half the RCU).
- **TTL and table hygiene** to keep tables small.

Other engines, same method:
| Engine | Typical slow-read causes | Checks and fixes |
|---|---|---|
| MongoDB | `COLLSCAN`, missing/misordered compound index, large documents, working set > RAM, reading from a lagging secondary | `explain("executionStats")` (docsExamined ≫ nReturned), compound index (ESR rule: Equality, Sort, Range), projection, `$lookup` avoidance, read preference, sharding key |
| Cassandra | Wide partitions, **tombstones**, reading with `ALLOW FILTERING`, too-high consistency level, GC pauses, too many SSTables per read | `nodetool tablehistograms/tablestats`, model one table per query, TTL/tombstone discipline, `LOCAL_ONE/LOCAL_QUORUM`, leveled compaction |
| Redis | Big keys, `KEYS *`, slow commands, single-thread blocked | `SLOWLOG`, `--bigkeys`, `SCAN`, pipelining, cluster sharding |

## 4. Concepts & Internals
- **DynamoDB partitioning:** items are placed on partitions by `hash(partition key)`. Each partition stores up to ~10 GB and serves limited throughput, so table-level capacity is only reachable if the load is **spread evenly**. `Query` reads a contiguous range within one partition key (by sort key); `Scan` visits everything.
- **Read capacity:** 1 RCU = one strongly consistent read of up to 4 KB per second (eventually consistent = 0.5 RCU). A 40 KB item costs 10 RCU strongly consistent, so item size matters directly.
- **Retries amplify load:** each failed or throttled request retried 3 times creates 4× the traffic exactly when the DB is overloaded. Use **adaptive retry** with a client-side rate limiter, jittered backoff, and a **retry budget**.
- **Little's law at the client:** concurrency = throughput × latency; if latency jumps from 15ms to 2s at 1,000 rps, you need 2,000 concurrent in-flight calls, which exhausts the 200 threads and 50 connections, so the app itself becomes the bottleneck and the failure amplifies.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** a cache adds staleness and invalidation complexity, DAX adds a cluster to run and pay for, sharded keys make reads scatter-gather (more calls), GSIs cost extra write capacity and storage and are eventually consistent, and denormalization duplicates data that must be kept in sync.

**Q: Show how you'd shard a hot partition key without losing queryability.**
Append a shard suffix on write, and query all shards in parallel on read (scatter-gather), merging results.
```java
static final int SHARDS = 10;
String pk(String tenant, String itemId) { return tenant + "#" + Math.floorMod(itemId.hashCode(), SHARDS); }   // deterministic: GetItem still works

// write: item key = pk(tenant, id) (deterministic shard → point reads stay single-call)
// enumerate a tenant: query all shards in parallel
List<CompletableFuture<List<Item>>> calls = IntStream.range(0, SHARDS)
    .mapToObj(i -> CompletableFuture.supplyAsync(() -> queryShard(tenant + "#" + i), ioPool)).toList();
List<Item> all = calls.stream().flatMap(f -> f.join().stream()).toList();
```
Use a **deterministic hash** shard when you need point lookups (the same item always maps to the same shard) and a **random** suffix only for pure write-heavy keys that you read in aggregate. Choose the shard count from `peak_ops_per_key / per_partition_limit` with headroom, and measure the result with Contributor Insights.

**Q: DAX or ElastiCache (Redis) in front of DynamoDB?**
- **DAX:** API-compatible with DynamoDB (swap the client), write-through (consistent for your own writes), item cache + query cache, microsecond reads. Only eventually consistent reads are served from cache, there is no cross-item invalidation for queries (the query cache is TTL-based), and it is DynamoDB-only.
- **ElastiCache/Redis (or Caffeine):** you control the keys, TTL, data shape (cache aggregated/derived views, not only items), and invalidation logic, and it caches non-DynamoDB data too. More code to write and keep consistent (cache-aside races, see `spring` Q34).
Pick DAX for the quickest win on a read-heavy item workload; pick Redis/Caffeine for shaped data, complex invalidation, or multi-store services.

---

# QC. Synchronous vs Asynchronous Communication Between Microservices, and How to Choose

## 1. Production Outage Scenario
**Checkout, 13:05.** The email-provider API degrades (latency 30s). Checkout calls `notification-service` **synchronously** to send the order-confirmation email before returning to the user.

- **Metrics:** checkout p99 goes from 300ms to 31s, thread pool saturation, 62% 5xx. The upstream `cart` and `web` services then back up too.
- **Impact:** orders cannot be placed because an email service is slow, although emails are not needed for the order to be valid. Conversely, the same team tried to make the *price check* asynchronous, and the UI showed wrong totals.

## 2. Root Cause & Broken Code
The **temporal coupling** between services: the caller's availability and latency are bounded by the slowest dependency in the request path, including steps that are not part of the user-visible result.
```java
// BROKEN
@Transactional
public OrderResponse checkout(Cart c) {
    Order o = orders.save(Order.from(c));
    payments.charge(o);                          // needed for the answer: legitimately synchronous
    notificationClient.sendConfirmation(o);      // 30s email provider call in the request path
    analyticsClient.track(o);                    // another blocking call, irrelevant to the user
    return OrderResponse.of(o);
}
```

## 3. Staff-Level Fix
Keep **only what the caller needs for its response** synchronous. Make the rest asynchronous, reliably.
```java
@Transactional
public OrderResponse checkout(String idemKey, Cart c) {
    Order o = orders.save(Order.from(c));
    PaymentResult p = paymentClient.charge(o, idemKey);          // sync, with timeout + circuit breaker + idempotency key
    o.markPaid(p);
    outbox.add(new OrderPlaced(o.id(), o.customerId(), o.total()));   // same DB transaction → published by relay (Kafka/SQS/SNS)
    return OrderResponse.of(o);                                    // fast: no email, no analytics inside
}

// notification-service: idempotent, retriable, isolated from checkout
@SqsListener(value = "notify-order-placed", maxConcurrentMessages = "20", maxMessagesPerPoll = "10")
public void on(OrderPlaced e) {
    if (!dedupe.firstTime("email:" + e.orderId())) return;       // at-least-once delivery → dedupe
    email.send(e);                                                 // failures → SQS redrive → DLQ after N receives
}
```
```yaml
# SQS queue (Terraform/CloudFormation concept)
RedrivePolicy: { deadLetterTargetArn: <dlq>, maxReceiveCount: 5 }
VisibilityTimeout: 60        # > processing time
```
If the user needs to see the result of a long operation, **return 202 and give them a way to follow it**:
```java
@PostMapping("/reports")
ResponseEntity<Void> start(@RequestBody ReportRequest r) {
    String id = jobs.submit(r);                                           // enqueue
    return ResponseEntity.accepted().location(URI.create("/reports/" + id + "/status")).build();
}
@GetMapping("/reports/{id}/status")
JobStatus status(@PathVariable String id) { return jobs.status(id); }    // PENDING | RUNNING | DONE(+downloadUrl) | FAILED
```

## 4. Concepts & Internals: how to choose
| | **Synchronous** (REST, gRPC) | **Asynchronous** (Kafka, SQS/SNS, EventBridge, RabbitMQ) |
|---|---|---|
| Coupling | Temporal coupling: the callee must be up and fast | Decoupled in time; only the broker must be up |
| Latency to caller | Includes the callee's latency | The caller returns quickly |
| Result | Immediate, simple request-response | Eventual (callback, polling, events) |
| Failure handling | Timeout, retry, circuit breaker, fallback | Retries, DLQ, redrive, idempotent consumers |
| Consistency | Easier reasoning (but no distributed transaction) | Eventual consistency, sagas, ordering/duplicates to manage |
| Scaling | Load directly hits the callee (needs backpressure/rate limits) | The queue absorbs bursts; consumers scale on queue depth |
| Debugging | Simple call chain, easy tracing | Needs correlation IDs and distributed tracing |
| Best for | Queries needing an answer now (price, auth, availability), user-facing reads | Commands with side effects, notifications, integration, fan-out, long-running work, peaks |

**Decision rules:** (1) Does the caller need the callee's result to **produce its own response**? → sync. (2) Is it a side effect or a notification (**fire and forget**) or fan-out to many consumers? → async events. (3) Do you need to absorb spikes or isolate failures? → async. (4) Is a **strong, immediate invariant** needed (authorization, stock check)? → sync (with timeouts) for the check, async for the rest. (5) Multiple steps across services with business compensation? → saga (async orchestration/choreography).

**Messaging flavors:** *commands* (do this, one consumer, e.g. SQS queue), *events* (this happened, many consumers, e.g. Kafka topic/SNS fan-out), *request-reply over messaging* (correlation ID + reply queue/topic, when you need async transport but a response). On AWS: SQS (queue, per-message ack, DLQ), SNS (pub/sub fan-out), SNS→SQS (fan-out with durable queues), EventBridge (routing/rules, SaaS and cross-account events), Kinesis/MSK (ordered streams, replay), Lambda event source mappings (batch, `ReportBatchItemFailures`).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** asynchrony brings eventual consistency (users see "processing"), duplicates and reordering, operational complexity (brokers, DLQs, monitoring of lag/age), harder debugging, and the need for idempotency and the outbox pattern. Synchrony is simpler but couples availability: with *n* dependencies at 99.9% each in the request path, the overall availability is about 99.9%ⁿ (ten dependencies ≈ 99.0%).

**Q: A user submits an order asynchronously. How do you show the result: polling, SSE, WebSocket, or webhook, and what are the trade-offs?**
- **Polling** (`GET /orders/{id}`): simplest, stateless, works everywhere, wastes requests; use `Retry-After` and exponential backoff.
- **SSE (server-sent events):** one-way server push over HTTP, auto-reconnect, great for status updates; needs sticky connections or a pub/sub backplane across pods.
- **WebSocket:** bidirectional, good for chat/collaboration, heavier to operate (connection state, scaling).
- **Webhook:** server-to-server notification (partners); needs signature verification, retries, and idempotency on the receiver.
```java
@GetMapping(value = "/orders/{id}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
SseEmitter stream(@PathVariable String id) {
    SseEmitter em = new SseEmitter(60_000L);
    registry.register(id, em);                       // an event consumer (Kafka/Redis pub-sub) calls em.send(status) for this order
    em.onCompletion(() -> registry.remove(id, em)); em.onTimeout(() -> registry.remove(id, em));
    return em;
}
```
Always keep the **polling endpoint as the source of truth**, because pushes can be missed. Clients reconnect and fetch the current state.

**Q: Lambda consuming SQS: one bad message fails the whole batch and everything is retried. How do you fix it?**
Return a **partial batch response** so only failed messages are retried, and configure a DLQ with `maxReceiveCount`. Make the handler idempotent because successful messages can still be redelivered after a timeout.
```java
public SQSBatchResponse handleRequest(SQSEvent event, Context ctx) {
    List<SQSBatchResponse.BatchItemFailure> failures = new ArrayList<>();
    for (SQSEvent.SQSMessage m : event.getRecords()) {
        try { process(m); }
        catch (Exception e) { failures.add(new SQSBatchResponse.BatchItemFailure(m.getMessageId())); }
    }
    return new SQSBatchResponse(failures);          // requires FunctionResponseTypes = ReportBatchItemFailures on the event source mapping
}
```
Set the queue's visibility timeout to at least 6× the function timeout (AWS guidance), use FIFO queues with `MessageGroupId` when ordering per entity matters, and alert on `ApproximateAgeOfOldestMessage` and DLQ depth.

---
