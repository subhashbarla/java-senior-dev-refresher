zookeeper in Kafka and partition and offset related questons

2. Kafka Working flow Consumer and Producer
3. Kafka Streaming flow

6. Main features of Kafka

7. Consumer Group

8. Difference between Kafka and ActiveMQ.
5. To process a 500KB file which queue should be choose(Kafka or ActiveMQ).

6. If you have a producer in kafka. suppose you are producing A B C D. A & C belong to same category. B & D belong to same category.
   How will you ensure while reading same A will always read before C and B always before D.

How to integrate Kafka with your project ?

Kafka -> why kafka?, What makes kafka fast?, Working of Consumer group coordinator and how
rebalance will happen?, Configuration used in the current project and daily load

Kafka use case in current project, configuration, daily load, asked few questions on failure point and
error handlin


Answers:
Q1. ZooKeeper, Partitions and Offsets

1. Production Outage Scenario

Friday 02:10 UTC. payments-reconciler was down for a 3-day long weekend. The team had scaled it to zero to save cost. On Monday it restarts.

- Alert: nightly reconciliation shows ₹4.2 Cr of settlements missing.
- Metrics: records-lag-max is 0 and the group is Stable, so every dashboard is green.
- Real state: the consumer silently jumped to the log end and skipped about 72h of events.

2. Root Cause & Broken Code

Two settings combined:
- The committed offsets for the group lived in __consumer_offsets with a retention of offsets.retention.minutes (default 7 days). Since Kafka 2.0 that clock starts when the  
  group becomes empty.
- When the committed offset is missing or out of range, auto.offset.reset decides what happens. The default is latest, so the consumer skipped everything.

# BROKEN
spring:                                                                                                                                                                       
kafka:                                                                                                                                                                      
consumer:                                                                                                                                                                 
group-id: payments-reconciler                                                                                                                                           
# auto.offset.reset defaults to "latest" → silent data loss                                                                                                             
enable-auto-commit: true      # commits BEFORE business logic completes                                                                                                 
auto-commit-interval: 5000                                                                                                                                              
@KafkaListener(topics = "settlements")                                                                                                                                        
void on(String json) {                                                                                                                                                        
// async hand-off; auto-commit already advanced the offset                                                                                                                
executor.submit(() -> repo.save(parse(json)));   // crash here = lost record                                                                                              
}                                                                                                                                                                             
There is a second bug. Auto-commit advances the offset on a timer, not when processing finishes. A crash after the commit but before save loses the record (at-most-once).

3. Staff-Level Fix
   spring:                                                                                                                                                                       
   kafka:                                                                                                                                                                      
   consumer:                                                                                                                                                                 
   group-id: payments-reconciler                                                                                                                                           
   auto-offset-reset: none        # FAIL LOUDLY instead of guessing                                                                                                        
   enable-auto-commit: false                                                                                                                                               
   isolation-level: read_committed                                                                                                                                         
   listener:                                                                                                                                                                 
   ack-mode: record               # commit after listener returns successfully                                                                                             
   @Configuration                                                                                                                                                                
   class KafkaCfg {                                                                                                                                                              
   @Bean                                                                                                                                                                       
   DefaultErrorHandler errorHandler(KafkaTemplate<Object,Object> tpl) {                                                                                                        
   var recoverer = new DeadLetterPublishingRecoverer(tpl);                                                                                                                   
   var h = new DefaultErrorHandler(recoverer, new ExponentialBackOffWithMaxRetries(5));                                                                                      
   h.addNotRetryableExceptions(DeserializationException.class);                                                                                                              
   return h;                                                                                                                                                                 
   }                                                                                                                                                                           
   }

@KafkaListener(topics = "settlements")                                                                                                                                        
@Transactional                           // DB tx; offset is committed after                                                                                                  
public void on(ConsumerRecord<String,Settlement> r) {                                                                                                                         
// Idempotent upsert keyed on (topic, partition, offset) or business id                                                                                                   
repo.upsert(r.value().id(), r.value());                                                                                                                                   
}                                                                                                                                                                             
Operational guards:
- Broker setting offsets.retention.minutes=43200 (30 days), and alert on group age.
- If you really need a reset, do it explicitly: kafka-consumer-groups.sh --reset-offsets --to-datetime ... --execute.
- With auto.offset.reset=none, a missing offset throws NoOffsetForPartitionException. The pod crash-loops, which is better than silently skipping data.

4. Concepts & Internals

Partition: an append-only log split into segment files, with each record at a monotonically increasing offset. Order is guaranteed only within a partition.
Offset: the consumer's position. Commits are written as records to the compacted internal topic __consumer_offsets, keyed by (group, topic, partition).

ZooKeeper vs KRaft:
- In ZK mode (Kafka < 3.x), ZK stored broker registration, topic metadata and controller election. One broker was the controller and watched ZK ephemeral nodes. A broker GC  
  pause longer than zookeeper.session.timeout.ms lost its session, which triggered re-election and a partition-leader reshuffle. This is the classic "controller flap".
- KRaft (production-ready since 3.3, and the only mode in Kafka 4.0) replaces ZK with a Raft quorum of controllers storing metadata in the internal __cluster_metadata log.   
  Failover takes milliseconds instead of seconds, and the partition ceiling is far higher.

Concrete example: topic settlements has 3 partitions. The group committed P0:1000, P1:850, P2:920. On restart it resumes at exactly those offsets, unless they have expired,  
which is the incident above.

5. Trade-offs & Follow-ups

- Cost: none makes the app crash-loop on first deploy of a new group, so you need a bootstrap runbook. Per-record ack costs throughput compared with batch ack. 30-day offset
  retention increases __consumer_offsets size slightly.
- Q: With ack-mode=record and a DB transaction, can you still get duplicates? Explain exactly where and how you would get effectively-once.
- Q: Your cluster migrates from ZK to KRaft with 40k partitions. What breaks or changes in the controller failover path, and how do you do the migration with zero downtime?

  ---                                                                                                                                                                           

Q2. Producer/Consumer Flow, Consumer Group Coordinator & Rebalance  
1. Production Outage Scenario

Black Friday, 11:03. The order-enricher group (24 pods, 48 partitions) enters a rebalance storm.

- Metrics: lag climbs from 0 to 9M in 6 minutes. rebalance-rate-per-hour is above 200. Broker logs show Member ... has left group ... through explicit LeaveGroup and consumer
  poll timeout has expired.
- Symptom: throughput is near zero, and downstream duplicate-order alerts fire.

2. Root Cause & Broken Code

A downstream pricing API degraded, so each poll() batch took more than max.poll.interval.ms (5 min) to process:
1. The consumer stops calling poll(), so the coordinator evicts it.
2. A rebalance starts and all 24 members stop (eager protocol, "stop the world").
3. Partitions are reassigned, uncommitted batches are reprocessed (duplicates), and the batch is slow again, so the loop repeats.

// BROKEN                                                                                                                                                                     
props.put(MAX_POLL_RECORDS_CONFIG, 2000);          // large batches                                                                                                           
// default max.poll.interval.ms = 300000                                                                                                                                      
// default partition.assignment.strategy = Range (eager)                                                                                                                      
@KafkaListener(topics="orders")                                                                                                                                               
void on(List<Order> batch) {                                                                                                                                                  
for (Order o : batch) pricingClient.enrich(o);  // blocking HTTP, no timeout                                                                                              
} 

3. Staff-Level Fix

spring.kafka.consumer:                                                                                                                                                        
max-poll-records: 100                                                                                                                                                       
properties:                                                                                                                                                                 
max.poll.interval.ms: 120000                                                                                                                                              
session.timeout.ms: 45000                                                                                                                                                 
heartbeat.interval.ms: 15000         # ≈ session/3                                                                                                                        
partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor                                                                                
group.instance.id: ${HOSTNAME}       # static membership (StatefulSet pod name)                                                                                           
@Bean RestClient pricing(RestClient.Builder b) {                                                                                                                              
return b.requestFactory(timeouts(Duration.ofMillis(300), Duration.ofSeconds(1))).build();                                                                                   
}

@CircuitBreaker(name="pricing", fallbackMethod="degraded")                                                                                                                    
@Retry(name="pricing")                                                                                                                                                        
Order enrich(Order o) { return pricing.get()...; }

Order degraded(Order o, Throwable t) { return o.withPrice(PriceSource.CACHED); }                                                                                              
Apply backpressure instead of blocking forever:                                                                                                                               
// ContainerProperties: pause consumption when the circuit is open                                                                                                            
container.pause();  // resume() on half-open                                                                                                                                  
Key points: bound every I/O call with a timeout (the sum of timeouts per batch must stay below max.poll.interval.ms), keep consumers idempotent, and use cooperative rebalance
with static membership so a rolling deploy does not trigger a group-wide stop.

4. Concepts & Internals
   Flow:
- Producer: send() → serializer → partitioner → RecordAccumulator batches per partition → sender thread → leader broker → append to log → replicate to ISR → ack per acks.
- Consumer: poll() fetches from the partition leader (page cache plus sendfile zero-copy) → process → commit offset.

Group coordinator: one broker, chosen as the leader of __consumer_offsets partition hash(group.id) % 50. The coordinator runs the group state machine:
1. JoinGroup: each member sends its subscription. The first member becomes the group leader.
2. SyncGroup: the leader computes the assignment client-side and the coordinator distributes it.
3. Heartbeats run on a background thread, and poll() liveness is separate (max.poll.interval.ms).

Eager vs cooperative: eager revokes all partitions and then reassigns. Cooperative (incremental) revokes only the partitions that move, in two rounds. Example: when pod 25   
joins, only about 2 partitions move and the other 46 keep consuming. KIP-848 (the new consumer protocol, GA in Kafka 4.0) moves assignment to the broker and removes the      
global sync barrier.

Why Kafka is fast (relevant here): sequential disk I/O, OS page cache, zero-copy sendfile, batching and compression, and partition parallelism.

5. Trade-offs & Follow-ups

- Cost: smaller batches mean more fetch round-trips. A short max.poll.interval risks false evictions for legitimately slow work. Static membership delays failure detection up
  to session.timeout (a pod is considered alive that long after dying), which means a longer outage for its partitions. The circuit-breaker fallback serves stale prices,     
  which is a business decision.
- Q: You must run 10-minute processing per record (ML inference). Do you raise max.poll.interval.ms to 15 min? What else do you do, and what breaks with pause()/resume() and
  a worker pool? How do you commit offsets safely out-of-order?
- Q: Consumers are 3 and partitions are 48. How do you decide the partition count in advance, and what is the cost of over-partitioning (broker file handles, controller      
  failover time, end-to-end latency)?  
  ---                                                                                                                                                                           

  Q3. Ordering: A before C, B before D

   1. Production Outage Scenario

  Ledger service, 15:40. Account acct-77 shows a negative balance. A withdrawal event was applied before the deposit that funded it.

   - Metrics: InsufficientFunds exceptions spike 40x, and customer-support tickets arrive about 10 minutes later.
   - Detail: the events were produced in the right order, but a producer retry reordered them.

   2. Root Cause & Broken Code

  Ordering is only guaranteed within a single partition. This code breaks it in two ways:
   1. It sets no key, so the sticky/round-robin partitioner puts A and C on different partitions with no relative order.
   2. With max.in.flight.requests.per.connection=5 and no idempotence, if batch 1 fails and batch 2 succeeds, the retry of batch 1 lands after batch 2, which reorders the       
      events.

  // BROKEN                                                                                                                                                                     
  props.put(RETRIES_CONFIG, 10);                                                                                                                                                
  props.put(MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5);   // pre-3.0 default config risk                                                                                         
  // enable.idempotence=false in older clients                                                                                                                                  
  kafka.send(new ProducerRecord<>("ledger", event));      // key = null

3. Staff-Level Fix
   Use the category as the key (A and C share categoryX, B and D share categoryY):                                                                                               
   props.put(ENABLE_IDEMPOTENCE_CONFIG, true);   // default true since Kafka 3.0                                                                                                 
   props.put(ACKS_CONFIG, "all");                                                                                                                                                
   props.put(MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5); // safe ≤5 WITH idempotence                                                                                              
   props.put(DELIVERY_TIMEOUT_MS_CONFIG, 120_000);                                                                                                                               
   props.put(MIN_INSYNC_REPLICAS...)  // topic level: min.insync.replicas=2, RF=3

kafka.send("ledger", event.accountId(), event);  // key = ordering domain                                                                                                     
Consumer side:
- One partition is processed by exactly one consumer thread. Do not fan out one partition's records to a worker pool, or you lose order.
- If you need concurrency, use more partitions, or hash on the key into per-key single-threaded executors.                                                                    
  @KafkaListener(topics="ledger", concurrency="6")   // 1 thread per partition-assignment                                                                                       
  void on(ConsumerRecord<String, Ledger> r) { apply(r.value()); }                                                                                                               
  Also add a version or sequence number on the event and reject stale writes (UPDATE ... WHERE version = ?) as defense in depth.

4. Concepts & Internals

Partitioner: murmur2(keyBytes) % numPartitions. A and C hash to the same partition, so they share one log, and B and D hash to another. There is no ordering between the two  
groups, which is fine and gives parallelism.

Idempotent producer: the broker assigns a PID, and each batch carries (PID, partition, sequence). The broker rejects duplicates and out-of-order sequences                    
(OutOfOrderSequenceException), so retries preserve order for up to 5 in-flight requests.

Danger: if you increase the partition count, hash % N changes and the same key may land in a new partition. Old and new records for the key are then unordered across         
partitions. Fix: over-provision partitions up front, or migrate to a new topic and drain the old one.

5. Trade-offs & Follow-ups

- Cost: hot keys (one very active account) create hot partitions and uneven consumer load. acks=all adds latency (one extra ISR round trip). Per-key order caps per-key       
  throughput at one thread. 
   - Q: One key (a viral merchant) is responsible for 40% of the traffic. How do you keep ordering for it and still scale? (Hint: sub-keying, salting and the loss of strict     
     order.)
   - Q: A producer crashes mid-transaction across two topics. How does transactional.id + read_committed guarantee you never see A without C, and what are the zombie-fencing    
     mechanics (epoch)?

  ---                                                                                                                                                                           

  Q4. 500KB file: Kafka or ActiveMQ?

   1. Production Outage Scenario

  Insurance claims platform. The team publishes scanned-document payloads (about 500KB to 4MB, base64 PDFs) directly to Kafka.

   - Alerts: RecordTooLargeException, then after they raised limits, broker request latency p99 rose from 8ms to 900ms and UnderReplicatedPartitions > 0.
   - Impact: consumers' fetch timeouts, GC pauses of 3s on brokers, and a ZK/controller flap.

   2. Root Cause & Broken Code

  Kafka is tuned for many small messages (about 1KB), not blobs:
   - The default message.max.bytes is about 1MB. Raising it also requires raising replica.fetch.max.bytes and the consumer's max.partition.fetch.bytes. Missing any one stalls   
     replication or consumption.
   - Large batches fill the page cache, hurt compression efficiency and head-of-line block other messages in the partition.

  // BROKEN                                                                                                                                                                     
  props.put("max.request.size", 50_000_000);                                                                                                                                    
  byte[] pdf = Files.readAllBytes(path);                                                                                                                                        
  producer.send(new ProducerRecord<>("claims", id, Base64.encode(pdf)));  // +33% size                                                                                          
  // broker: message.max.bytes=50000000, but replica.fetch.max.bytes left default → ISR shrinks
   3. Staff-Level Fix: Claim-Check Pattern

  Store the file in S3 and send only a pointer.                                                                                                                                 
  String key = "claims/%s/%s.pdf".formatted(claimId, sha256);                                                                                                                   
  s3.putObject(b -> b.bucket("claims-bucket").key(key).serverSideEncryption("aws:kms"),                                                                                         
  RequestBody.fromFile(path));

  var evt = new ClaimDocUploaded(claimId, "s3://claims-bucket/"+key, sha256, size, contentType);                                                                                
  producer.send(new ProducerRecord<>("claims.docs", claimId, evt)); // ~300 bytes                                                                                               
  Consumer:                                                                                                                                                                     
  @KafkaListener(topics="claims.docs")                                                                                                                                          
  void on(ClaimDocUploaded e) {                                                                                                                                                 
  if (processed.exists(e.sha256())) return;       // idempotency                                                                                                            
  try (var in = s3.getObject(...)) { ocr.process(in); }                                                                                                                     
  }                                                                                                                                                                             
  Add an S3 lifecycle policy, a presigned URL for direct client upload, and the Outbox pattern so the DB write and event publish are atomic.

  Answer to the interview question: neither is ideal for the raw file, so use object storage plus a queue. If forced to choose, ActiveMQ (Artemis) handles large messages       
  natively by streaming them to disk, but Kafka with the claim-check pattern is the better choice at scale.

   4. Concepts & Internals

   - Claim check: the message carries a reference, and the payload is stored elsewhere. Kafka's job is ordered, durable notification.
   - Outbox pattern: in one DB transaction, insert the business row and an outbox row. A relay (Debezium CDC, or a poller) publishes outbox rows to Kafka, so there is no        
     dual-write inconsistency. Example: INSERT claim; INSERT outbox(event) → Debezium reads the WAL → topic claims.docs.

  Kafka vs ActiveMQ:  
  ┌────────────────┬──────────────────────────────┬───────────────────────────────────────┐                                                                                     
  │                │            Kafka             │               ActiveMQ                │                                                                                     
  ├────────────────┼──────────────────────────────┼───────────────────────────────────────┤                                                                                     
  │ Model          │ Distributed commit log, pull │ Broker with queues/topics, push       │                                                                                     
  ├────────────────┼──────────────────────────────┼───────────────────────────────────────┤                                                                                     
  │ Retention      │ Time/size based, replayable  │ Deleted after ack                     │                                                                                     
  ├────────────────┼──────────────────────────────┼───────────────────────────────────────┤                                                                                     
  │ Throughput     │ Millions msg/s               │ Tens of thousands                     │                                                                                     
  ├────────────────┼──────────────────────────────┼───────────────────────────────────────┤                                                                                     
  │ Ordering       │ Per partition                │ Per queue (with exclusive consumer)   │                                                                                     
  ├────────────────┼──────────────────────────────┼───────────────────────────────────────┤                                                                                     
  │ Routing        │ Simple (topics)              │ Rich (selectors, JMS, virtual topics) │                                                                                     
  ├────────────────┼──────────────────────────────┼───────────────────────────────────────┤                                                                                     
  │ Large messages │ Poor                         │ Better (streaming/blob)               │                                                                                     
  └────────────────┴──────────────────────────────┴───────────────────────────────────────┘

   5. Trade-offs & Follow-ups

   - Cost: two systems to keep consistent (S3 + Kafka). If the S3 write succeeds and the publish fails, you get orphaned objects, so you need a reconciler or lifecycle cleanup.
     Consumers pay an extra network hop. The S3 object needs its own access control and encryption.
   - Q: The consumer receives the pointer, but the object was deleted by the lifecycle rule because the consumer was lagging 8 days. How do you design retention across Kafka and
     S3 to avoid this?
   - Q: Explain exactly-once between "read from Kafka → write to S3/DB → commit offset". Where does Kafka transactions' EOS stop helping, and what do you need on top?

  ---                                               

---

# BATCH 2 — Kafka.md Q5–Q9

# Q5. Kafka Streaming Flow (Kafka Streams)

## 1. Production Outage Scenario
**Fraud-scoring topology, 04:20.** A K8s node drain reschedules 3 of 12 `fraud-streams` pods.

- **Metrics:** consumer lag on `txn-events` goes from 0 to 6M and stays there for 38 minutes. The pods are `Running` but `stream-thread-state=PARTITIONS_ASSIGNED`/`RESTORING`. `restore-consumer-records-lag` is huge.
- **Impact:** fraud decisions are delayed 38 minutes. A separate bug also double-counts "txns per card per hour" after the restart.

## 2. Root Cause & Broken Code
- State (the per-card aggregates) lives in a local RocksDB store. The pod used an `emptyDir` volume, so a reschedule meant an empty disk. The state had to be rebuilt by replaying the whole changelog topic (about 400GB) before processing could resume.
- The app used `at_least_once`. A crash between "state update + output write" and "offset commit" replays records, which inflates the counts.

```java
// BROKEN
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "fraud-streams");
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.AT_LEAST_ONCE); // default
// no num.standby.replicas, state.dir=/tmp/kafka-streams (emptyDir)
builder.stream("txn-events")
       .groupByKey()
       .windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofHours(1)))
       .count()                     // double-counts on replay
       .toStream().to("card-velocity");
```

## 3. Staff-Level Fix
```java
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
props.put(StreamsConfig.NUM_STANDBY_REPLICAS_CONFIG, 1);            // warm copy on another pod
props.put(StreamsConfig.STATE_DIR_CONFIG, "/data/streams");          // PVC
props.put(StreamsConfig.NUM_STREAM_THREADS_CONFIG, 4);
props.put(StreamsConfig.consumerPrefix(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG), "...");
props.put("acceptable.recovery.lag", 10_000L);                       // standby is "caught up" within this
props.put("max.warmup.replicas", 2);
props.put(StreamsConfig.COMMIT_INTERVAL_MS_CONFIG, 100);            // with EOS default is 100ms
```
```java
var b = new StreamsBuilder();
b.stream("txn-events", Consumed.with(Serdes.String(), txnSerde))
 .groupByKey()
 .windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofHours(1), Duration.ofMinutes(5)))
 .count(Materialized.<String,Long,WindowStore<Bytes,byte[]>>as("card-velocity-store")
        .withRetention(Duration.ofHours(3)))
 .toStream((w,v) -> w.key())
 .to("card-velocity", Produced.with(Serdes.String(), Serdes.Long()));
```
K8s side: run it as a **StatefulSet** with a PVC per pod, `terminationGracePeriodSeconds` long enough for a clean `streams.close()`, and a PodDisruptionBudget (`maxUnavailable: 1`). Alert on `state=REBALANCING` duration.

## 4. Concepts & Internals
**Flow:** source topic → **Topology** of processor nodes → **Tasks** (one per input partition, the unit of parallelism) → **State stores** (RocksDB + a compacted **changelog topic** in Kafka) → sink topic.

- **KStream vs KTable:** a KStream is an unbounded sequence of events. A KTable is the latest value per key (a changelog turned into a table).
- **Stateful ops** (count, join, aggregate) need co-partitioned inputs, meaning the same key and the same partition count.
- **EOS v2:** reads + state changelog writes + output writes + offset commit happen in a single Kafka transaction (using `__transaction_state`).
- **Standby replica:** a passive task that continuously tails the changelog, so failover is seconds instead of a full replay.

Example: card `c1` event arrives → task for partition 3 → RocksDB `count[c1][10:00]=7→8` → changelog write and output write in the same transaction → committed atomically.

## 5. Trade-offs & Follow-ups
- **Cost:** EOS adds latency (commit interval, transaction markers) and about 10–20% throughput cost. Standbys cost 2x state storage and network. PVCs bring ops complexity (zonal affinity). A repartition topic is created for every key change, which adds more topics and more storage.
- **Q:** Late event arrives after the grace period ended. What happens, how would you observe dropped records (`dropped-records-rate`), and how would you decide the grace period?
- **Q:** You must join `txn-events` (12 partitions) with `card-profile` (6 partitions). Why does this fail, and would you use a GlobalKTable, repartition, or a foreign-key join? Compare the memory and consistency trade-offs.

---

# Q6. Main Features of Kafka (Durability & Availability)

## 1. Production Outage Scenario
**Broker failure, 13:12.** `broker-2` loses its disk. The topic `ledger` has RF=2.

- **Metrics:** `UnderReplicatedPartitions=40`, then `OfflinePartitionsCount=15`. The on-call team set `unclean.leader.election.enable=true` to "get the cluster back".
- **Impact:** the cluster is back in 4 minutes, but the next day reconciliation finds 11,000 acknowledged payments missing, and some consumers report offsets that do not exist (`OffsetOutOfRange`).

## 2. Root Cause & Broken Code
- With RF=2, `min.insync.replicas=1`, and `acks=1`, the leader acknowledged writes before the follower had them.
- When the leader died, the stale follower (out of ISR) was elected via unclean election. It had a **shorter log**, so the acknowledged records were gone, and its offsets diverged from consumers' committed positions.

```properties
# BROKEN (broker/topic)
default.replication.factor=2
min.insync.replicas=1
unclean.leader.election.enable=true
# BROKEN (producer)
acks=1
```

## 3. Staff-Level Fix
```properties
# topic
replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
# broker
broker.rack=<az>                 # rack-aware replica placement across 3 AZs
replica.lag.time.max.ms=30000
auto.create.topics.enable=false
# producer
acks=all
enable.idempotence=true
delivery.timeout.ms=120000
```
Rolling restarts: `controlled.shutdown.enable=true`, one broker at a time, wait for `UnderReplicatedPartitions=0` before the next. Add Cruise Control (or MSK auto-rebalance) for partition balancing, and MirrorMaker 2 or Cluster Linking for DR.

With RF=3, `min.insync=2`, `acks=all`, you tolerate one broker loss with no data loss and no producer unavailability. If two brokers are lost, the producer gets `NotEnoughReplicasException`. That is the CP choice (consistency over availability).

## 4. Concepts & Internals (the "main features")
1. **Distributed commit log:** partitioned and replicated, with sequential I/O.
2. **High throughput:** batching, compression (lz4/zstd), page cache, zero-copy `sendfile`.
3. **Durability:** replication with the **ISR** (in-sync replica set). The **high watermark** is the highest offset replicated to all ISR members. Consumers only see data up to the HW.
4. **Replayability:** retention is by time/size, and consumers control their own offsets. Log compaction keeps the latest value per key.
5. **Scalability:** partitions spread across brokers, and consumer groups scale reads.
6. **Delivery semantics:** at-most-once, at-least-once, and exactly-once (idempotent producer + transactions).
7. **Ecosystem:** Connect, Streams, Schema Registry.

Concrete ISR example: RF=3, ISR={1,2,3}. Follower 3 lags more than `replica.lag.time.max.ms` and is dropped, so ISR={1,2}. With `min.insync=2` writes still succeed. If follower 2 also drops, ISR={1}, and with `acks=all` writes fail instead of risking loss.

## 5. Trade-offs & Follow-ups
- **Cost:** 3x storage and cross-AZ network cost (a large AWS bill line item). `acks=all` has higher p99 latency. Losing 2 of 3 replicas blocks writes: you chose consistency and lost availability.
- **Q:** Walk through exactly what happens to records between the high watermark and the log end offset when a leader fails. What is the leader-epoch mechanism (KIP-101) and what bug did it fix?
- **Q:** Your CFO wants to cut cost by moving to RF=2 across 2 AZs. What do you tell them, and what could you offer instead (tiered storage, shorter retention, compression)?

---

# Q7. Consumer Group

## 1. Production Outage Scenario
**Consumer lag storm, 19:00.** `notifications` topic has 12 partitions and lag is growing at 50k/min. On-call scales the Deployment from 12 to 40 pods.

- **Metrics:** lag keeps growing, and 28 pods show CPU 0% and `assigned-partitions=0`.
- **Second symptom:** an unrelated team's job (copy-pasted `group.id: notifications`) joined the same group. Half the messages vanish from your service because the other app consumes them and discards them.

## 2. Root Cause & Broken Code
- Within a group, each partition is assigned to **at most one** consumer. Consumers beyond the number of partitions are idle.
- Two different applications sharing one `group.id` split the messages between them, because they are treated as one logical consumer.

```yaml
# BROKEN: both services
spring.kafka.consumer.group-id: notifications
# Deployment replicas: 40, topic partitions: 12
```

## 3. Staff-Level Fix
```yaml
# service A
spring.kafka.consumer.group-id: ${spring.application.name}-notif-v1   # unique per logical consumer
```
- Scale throughput by (a) increasing partitions (planned, key-order aware), and (b) making each consumer faster: batch processing, async I/O with bounded concurrency per partition, and tuned fetch settings.
```java
@KafkaListener(topics="notifications", concurrency="3", batch="true")
void on(List<ConsumerRecord<String,Notif>> batch) {
    // process in one DB round trip; use idempotent upsert
}
```
```yaml
spring.kafka.consumer:
  fetch-min-size: 65536
  fetch-max-wait: 100ms
  max-poll-records: 500
```
- Autoscale with **KEDA** on lag, but set `maxReplicaCount = partition count`:
```yaml
triggers:
- type: kafka
  metadata: { topic: notifications, consumerGroup: notif-svc-v1, lagThreshold: "5000" }
maxReplicaCount: 12
```
- Governance: ACLs on group IDs (`--resource-pattern-type prefixed --group 'notif-'`) so teams cannot join each other's groups.

## 4. Concepts & Internals
- **Consumer group = queue semantics inside a group, pub/sub semantics across groups.** Each group gets its own full copy of the stream and tracks its own offsets.
- Example: topic with 4 partitions. Group A has 2 consumers, so each reads 2 partitions. Group B has 1 consumer and reads all 4. Adding a third consumer to A gives a 2/1/1 split, and a fifth one would idle.
- **Lag** = log end offset − committed offset. It is the primary SLI. Burrow-style lag trend (growing vs steady) is better than an absolute value.
- **Assignors:** Range, RoundRobin, Sticky, CooperativeSticky. See Q2 for the rebalance flow.

## 5. Trade-offs & Follow-ups
- **Cost:** more partitions means more open files and replication traffic, longer controller failover, and more memory on consumers. Autoscaling on lag causes rebalances (use cooperative + static membership). Per-record batching trades latency for throughput.
- **Q:** Messages in one partition are independent (no ordering needed) and processing is slow I/O. How would you get more than one in-flight message per partition while committing offsets safely (tracking contiguous offset watermark)?
- **Q:** A "poison pill" message throws on every attempt, and the partition is stuck. Design retry topics + DLT with non-blocking retries (`@RetryableTopic`), and explain what happens to ordering.

---

# Q8. Kafka vs ActiveMQ (Migration Edition)

## 1. Production Outage Scenario
**Order-routing migration from ActiveMQ to Kafka, cutover night.**

- **Metrics:** after cutover, `duplicate-shipment` alerts fire. One 3MB "bulk order" blocks partition 5, and lag on it grows to 2M while other partitions are at 0. The ops team also finds no "message selector" equivalent.
- **Root symptom:** the team treated Kafka as a drop-in queue.

## 2. Root Cause & Broken Code
Semantic mismatches:
| Concern | ActiveMQ habit | Kafka reality |
|---|---|---|
| Ack | Per-message ack, broker redelivers only that one | Offsets are per partition (a position), not per message |
| Poison message | Moved to DLQ after N redeliveries automatically | Blocks the partition unless you handle it |
| Competing consumers | Any consumer gets the next message | Only consumers owning the partition |
| Routing | Selectors, virtual destinations | Topic only. Filter in the consumer or Streams |
| Delete after read | Yes | Retained and replayable |
| Priority / delay | Supported | Not supported natively |

```java
// BROKEN: JMS mindset
@KafkaListener(topics="orders")
void on(Order o) {
    if (o.isBad()) throw new RuntimeException();   // default handler retries forever (or skips, depending on version)
    ship(o);                                       // non-idempotent
}
```

## 3. Staff-Level Fix
```java
@Bean
DefaultErrorHandler eh(KafkaTemplate<Object,Object> t) {
    var h = new DefaultErrorHandler(new DeadLetterPublishingRecoverer(t),
              new FixedBackOff(500, 3));
    h.addNotRetryableExceptions(ValidationException.class);
    return h;
}

@KafkaListener(topics="orders")
@Transactional
void on(Order o) {
    if (!dedupe.markIfFirst(o.id())) return;       // unique constraint on order_id
    ship(o);
}
```
- Use the claim-check pattern for large payloads (see Q4).
- Keep ActiveMQ/SQS for task-queue semantics (per-message ack, delays, priority). Use Kafka for event streaming, replay, and high fan-out. In AWS, SQS (with DLQ + visibility timeout) is often the right queue next to Kafka/MSK.

**Decision rule:** pick Kafka if you need replay, many independent consumers, ordered streams, or > 50k msg/s. Pick a broker (ActiveMQ/RabbitMQ/SQS) if you need per-message routing, priority, TTL/delay, or request/reply.

## 4. Concepts & Internals
- **Kafka = log + pull**; consumers keep a cursor. **ActiveMQ = queue + push (with prefetch)**; the broker tracks each message's state (pending, dispatched, acked). That per-message state is what limits ActiveMQ throughput, and the absence of it is why Kafka is fast.
- Example: 3 messages m1, m2, m3. In ActiveMQ you can ack m3 and fail m2, and only m2 is redelivered. In Kafka, committing offset 3 means m1–m3 are all "done"; m2 is lost unless you handle it in code.

## 5. Trade-offs & Follow-ups
- **Cost:** you give up broker-side retry/priority/delay, and push that logic into app code (DLT topics, scheduler tables). Operating Kafka (or paying for MSK) costs more than a small ActiveMQ.
- **Q:** The business needs "retry this order in 30 minutes". How do you implement delayed retry on Kafka without blocking the partition and without sleeping a consumer thread?
- **Q:** Compare Kafka with SQS FIFO and Kinesis for this use case: ordering scope, throughput limits, retention, pricing model, and consumer scaling.

---

# Q9. How to Integrate Kafka in a Project: Config, Daily Load, Failure Points & Error Handling

## 1. Production Outage Scenario
**Order service (50M events/day).** After a release, the DB commit succeeds but the Kafka publish fails during a broker rolling upgrade.

- **Metrics:** `record-error-rate` rises, and the inventory service never learns about 18k orders. A different path: the publish succeeds but the DB transaction rolls back, producing 3k "ghost" events for orders that do not exist.
- **Impact:** inventory is oversold, and reconciliation takes 2 days.

## 2. Root Cause & Broken Code
This is a **dual-write problem**: DB and Kafka cannot share a transaction.
```java
// BROKEN
@Transactional
public void placeOrder(Order o) {
    orderRepo.save(o);
    kafka.send("orders", o.id(), toEvent(o));   // async, result ignored; sent before commit
}
```
Failure windows: the send happens before commit (ghost event if rollback), the send fails after commit (lost event), and the `send()` future is ignored.

## 3. Staff-Level Fix: Transactional Outbox + Idempotent Consumers
```java
@Transactional
public void placeOrder(Order o) {
    orderRepo.save(o);
    outboxRepo.save(new OutboxEvent(UUID.randomUUID(), "Order", o.id(), "OrderPlaced", json(o)));
}
```
```sql
CREATE TABLE outbox (
  id UUID PRIMARY KEY, aggregate_type TEXT, aggregate_id TEXT,
  type TEXT, payload JSONB, created_at TIMESTAMPTZ DEFAULT now(),
  published_at TIMESTAMPTZ NULL
);
CREATE INDEX ON outbox (created_at) WHERE published_at IS NULL;
```
Relay options:
- **Debezium CDC** reading the Postgres WAL with the Outbox Event Router SMT. It adds no polling load and preserves commit order.
- Or a polling publisher: `SELECT ... WHERE published_at IS NULL ORDER BY created_at LIMIT 500 FOR UPDATE SKIP LOCKED`, publish with `.get()`, then mark as published.

Consumer:
```java
@KafkaListener(topics = "orders.events", groupId = "inventory-v1")
@Transactional
void on(ConsumerRecord<String,OrderPlaced> r) {
    if (processedRepo.insertIfAbsent(r.value().eventId()) == 0) return; // PK on event_id
    inventory.reserve(r.value());
}
```
Producer/consumer configuration baseline:
```yaml
spring.kafka:
  producer:
    acks: all
    properties: { enable.idempotence: true, compression.type: lz4, linger.ms: 10, batch.size: 65536, delivery.timeout.ms: 120000 }
  consumer:
    enable-auto-commit: false
    auto-offset-reset: none
    isolation-level: read_committed
    max-poll-records: 200
  listener: { ack-mode: record }
```
Error handling tiers: (1) transient: bounded retries with backoff, (2) poison: `DeadLetterPublishingRecoverer` to `<topic>.DLT` with headers (exception, original offset), (3) schema: Schema Registry with BACKWARD compatibility and `ErrorHandlingDeserializer`, (4) operational: DLT alerting and a replay tool.

**Daily-load sizing (worked example):**
- 50M events/day ≈ 580/s average. Peak factor 10x ≈ 6k/s. Event size 1KB → about 6MB/s peak ingest.
- Consumer does about 10ms of work per record → 100 rec/s per thread → 6000/100 = 60 threads → **64 partitions** (power of two, headroom for 2x growth).
- Storage: 50GB/day × 7 days retention × RF3 = **about 1TB** (before compression; lz4 typically gives 2–3x).
- Brokers: 3 minimum (one per AZ). Network is the bottleneck: 6MB/s × RF3 is trivial, so broker count is driven by availability, not throughput.

## 4. Concepts & Internals
- **Outbox pattern:** atomic write to business table + event table in one local ACID transaction. A separate relay gives at-least-once delivery, so consumers must be idempotent. Together this is "effectively-once".
- **CDC (Debezium):** reads the DB's replication log (Postgres logical decoding, MySQL binlog) and emits one event per committed change. Ordering follows commit order per row key.
- **Failure points to name in the interview:** producer (broker unavailable, serialization, buffer full `buffer.memory`/`max.block.ms`), broker (ISR shrink, disk full, controller change), consumer (rebalance, poison pill, slow downstream, offset commit failure), schema (incompatible evolution), and infra (DNS, TLS cert expiry, SASL credential rotation).

## 5. Trade-offs & Follow-ups
- **Cost:** outbox adds a table, write amplification, and a few hundred ms of publish delay. Debezium adds Kafka Connect to operate. Idempotency tables need pruning (TTL job). Strict ordering across aggregates is not guaranteed, only per key.
- **Q:** The outbox table grows to 800M rows because the relay was down for a day, and now the poller `SELECT` is slow and the DB is at 90% CPU. How do you recover and prevent it (partitioning, batch deletes, back-pressure, alert on oldest unpublished age)?
- **Q:** You said "exactly once". Prove or disprove: where exactly can a duplicate side-effect (email, payment API call) still occur, and how do you make an external non-idempotent call safe (idempotency key, request log, saga with compensation)?

---

**Batch 2 done (Kafka Q5–Q9). `Kafka.md` is now fully covered.** Say "continue" and I'll start Batch 3 with `spring`: Spring Boot disadvantages, DI/constructor vs field injection with testing, Spring vs Boot, and autoconfiguration internals.
