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


---

# FOLLOW-UP ANSWERS: Kafka.md Q1–Q9 (Batches 1 and 2)

## Q1 follow-ups

**Q1a. `ack-mode=record` plus a DB transaction: can you still get duplicates? How do you get effectively-once?**
Yes. The DB commit and the Kafka offset commit are two separate systems. If the pod dies after the DB commit but before the offset commit, the record is redelivered and processed again. The reverse order loses data, so at-least-once plus idempotency is the standard answer.

Two ways to get effectively-once:
1. **Idempotent write** keyed on a business id, or on `(topic, partition, offset)`.
2. **Store the offset in the same DB transaction** and seek to it on assignment. This is exactly-once for the DB sink.
```java
@Transactional
public void handle(ConsumerRecord<String, Settlement> r) {
    int inserted = jdbc.update("""
        INSERT INTO settlement(id, amount) VALUES (?, ?)
        ON CONFLICT (id) DO NOTHING""", r.value().id(), r.value().amount());
    if (inserted == 0) return;                       // duplicate delivery: no side effects
    jdbc.update("""
        INSERT INTO consumer_offsets(topic, part, next_offset) VALUES (?,?,?)
        ON CONFLICT (topic, part) DO UPDATE SET next_offset = EXCLUDED.next_offset""",
        r.topic(), r.partition(), r.offset() + 1);
}

// On (re)assignment, seek to the DB-stored offset instead of Kafka's committed one
@Component
class DbOffsetSeeker extends AbstractConsumerSeekAware {
    @Override
    public void onPartitionsAssigned(Map<TopicPartition, Long> assignments, ConsumerSeekCallback cb) {
        assignments.keySet().forEach(tp ->
            offsetRepo.find(tp.topic(), tp.partition())
                      .ifPresent(o -> cb.seek(tp.topic(), tp.partition(), o)));
    }
}
```
Only the idempotent write is needed for most cases. The offset-in-DB variant is for sinks where duplicates cannot be detected cheaply.

**Q1b. ZK→KRaft migration with 40k partitions: what changes in controller failover, and how do you migrate with zero downtime?**
- **ZK mode:** the new controller must read all metadata (40k partitions) from ZK and push `LeaderAndIsr`/`UpdateMetadata` to every broker. This takes tens of seconds to minutes, during which no leader changes happen, so a failure at that moment is a long outage.
- **KRaft:** the standby controllers already hold the metadata log in memory. The new active controller is elected by Raft in well under a second, and brokers fetch metadata deltas instead of full state.

Migration (KIP-866, supported from 3.6, so upgrade to a 3.9.x bridge release first, because Kafka 4.0 has no ZK):
```properties
# 1) Deploy 3 KRaft controllers in migration mode
process.roles=controller
node.id=3000
controller.quorum.voters=3000@c1:9093,3001@c2:9093,3002@c3:9093
zookeeper.metadata.migration.enable=true
zookeeper.connect=zk1:2181,zk2:2181,zk3:2181

# 2) Rolling-restart each broker (still ZK-based) with
zookeeper.metadata.migration.enable=true
controller.quorum.voters=3000@c1:9093,...
controller.listener.names=CONTROLLER

# 3) Controllers copy metadata from ZK. Verify with:  kafka-metadata-quorum.sh describe --status
# 4) Rolling-restart brokers as KRaft brokers: process.roles=broker, remove zookeeper.connect
# 5) Remove the migration flag from controllers, then decommission ZK
```
Rollback is possible until step 4, so keep the first migration in a staging cluster. Watch `ActiveControllerCount=1`, `UnderReplicatedPartitions=0` between each roll.

## Q2 follow-ups

**Q2a. 10-minute processing per record: raise `max.poll.interval.ms` to 15 minutes?**
No. A long interval delays dead-consumer detection and still fails when work occasionally takes 16 minutes. Keep `poll()` running and move the slow work off the poll thread:
1. `pause()` the partitions while work is in flight, but keep calling `poll()` (it returns nothing, and heartbeats and liveness stay healthy).
2. Process on a worker pool.
3. Commit from the poll thread only (the consumer is not thread-safe), and only up to the contiguous completed offset.
```java
void run() {
    consumer.subscribe(List.of("ml-jobs"));
    while (running) {
        var records = consumer.poll(Duration.ofMillis(200));
        for (var r : records) {
            tracker.started(r);                                    // see Q7a OffsetTracker
            pool.submit(() -> { try { infer(r); } finally { tracker.done(r); } });
        }
        if (pool.getQueue().size() > HIGH) consumer.pause(consumer.assignment());
        else if (pool.getQueue().size() < LOW) consumer.resume(consumer.paused());
        commit(tracker.safeOffsets());                             // contiguous watermark only
    }
}
```
On rebalance (`onPartitionsRevoked`), wait for in-flight work or discard it, then commit the safe offsets. For truly long jobs (minutes), Kafka is the wrong executor: publish a job record, store state in a DB, and run it with SQS (visibility timeout plus heartbeat extension), AWS Batch, or Step Functions.

**Q2b. 3 consumers, 48 partitions: how do you pick the partition count, and what does over-partitioning cost?**
Size from the target throughput, then add growth headroom:
```
partitions = max( T / p_producer , T / p_consumer ) × growth
  T          = target MB/s (or msg/s)
  p_producer = measured per-partition producer throughput (e.g. 10 MB/s)
  p_consumer = measured per-partition consumer throughput (e.g. 100 msg/s at 10 ms/record)
Example: peak 6,000 msg/s / 100 = 60 → ×1.5 growth → 96 → round to 96 (or 64–128)
```
Over-partitioning costs:
- **File handles/memory:** each partition replica has several segment files (`.log`, `.index`, `.timeindex`), so there are tens of thousands of open files per broker.
- **Controller failover and leader election time:** proportional to partition count (ZK mode especially).
- **Replication:** more fetch requests per follower, so higher latency and CPU.
- **End-to-end latency:** a record must wait for batches per partition, and the producer holds a buffer per partition.
- **Rebalance time and consumer memory.**
- **Cannot be reduced later.** Increasing it breaks key-to-partition mapping (Q3).

Rule of thumb: stay under a few thousand partitions per broker, or use KRaft for 100k+ per cluster.

## Q3 follow-ups

**Q3a. One hot key causes 40% of traffic: how do you keep ordering and still scale?**
Per-entity strict ordering means one partition and one thread, so a single hot entity is capped. Options, from least to most invasive:
1. **Dedicated lane:** route known hot keys to their own partitions via a custom partitioner, so they stop starving other keys.
2. **Salting with sequence-based resequencing:** spread the hot key over N sub-keys and keep order with a per-key sequence number. The consumer applies in order or rejects stale versions.
3. **Relax the ordering requirement:** if the operations are commutative (counters, sets), ordering is not needed at all.
```java
public class HotKeyPartitioner implements Partitioner {
    private static final Set<String> HOT = Set.of("merchant-viral-42");
    @Override public int partition(String topic, Object key, byte[] kb, Object v, byte[] vb, Cluster c) {
        int n = c.partitionCountForTopic(topic);
        String k = (String) key;
        if (HOT.contains(k)) {                    // spread the hot key over the last 8 partitions
            int lane = Math.floorMod(Utils.murmur2(vb), 8);   // hash of the VALUE, not the key
            return n - 8 + lane;
        }
        return Utils.toPositive(Utils.murmur2(kb)) % (n - 8);  // everything else on the rest
    }
    @Override public void configure(Map<String, ?> m) {}
    @Override public void close() {}
}
```
```sql
-- consumer side: reject out-of-order / stale writes for the hot key
UPDATE merchant_stats SET total = ?, version = ?
WHERE merchant_id = ? AND version < ?;      -- 0 rows updated = stale, drop or re-queue
```
You give up strict arrival ordering for that key and keep correctness through versioning.

**Q3b. How do transactions plus `read_committed` guarantee A without C is never seen, and how does fencing work?**
```java
props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "ledger-writer-1");   // stable per logical producer
var producer = new KafkaProducer<String, String>(props);
producer.initTransactions();                   // registers with the transaction coordinator, bumps the epoch
try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("ledger", "catX", "A"));
    producer.send(new ProducerRecord<>("ledger", "catX", "C"));
    producer.commitTransaction();              // coordinator writes COMMIT markers to every partition involved
} catch (ProducerFencedException | OutOfOrderSequenceException e) {
    producer.close();                          // a newer instance owns this transactional.id; do not retry
} catch (KafkaException e) {
    producer.abortTransaction();
}
// consumer: isolation.level=read_committed
```
- The coordinator (a broker owning a partition of `__transaction_state`) tracks the partitions involved. On commit it first logs `PREPARE_COMMIT`, then writes control markers (COMMIT/ABORT) into each partition.
- A `read_committed` consumer reads only up to the **Last Stable Offset (LSO)**, the offset before the first still-open transaction, and skips records of aborted transactions. So A and C appear together or not at all.
- **Fencing:** every `initTransactions()` bumps the producer epoch for that `transactional.id`. A zombie producer (paused by GC or partitioned) with an old epoch gets `ProducerFencedException` on its next call, so it cannot commit stale work.

## Q4 follow-ups

**Q4a. The S3 object expired while the consumer lagged 8 days: how do you align retention?**
Rules:
- S3 retention > Kafka retention + maximum tolerated lag + replay window. If Kafka keeps 7 days and replay can go back 7 days, S3 should keep 30+ days.
- Do not delete on a timer alone: tag the object once processed, and let lifecycle delete tagged objects after a grace period.
- Alert on consumer lag at 50% of Kafka retention.
- Handle `NoSuchKey` explicitly: send to the DLT and page, never crash-loop.
```json
{ "Rules": [
  { "ID": "expire-processed", "Status": "Enabled",
    "Filter": { "Tag": { "Key": "processed", "Value": "true" } },
    "Expiration": { "Days": 14 } },
  { "ID": "hard-cap", "Status": "Enabled", "Filter": { "Prefix": "claims/" },
    "Expiration": { "Days": 60 } } ] }
```
```java
@KafkaListener(topics = "claims.docs")
void on(ClaimDocUploaded e) {
    try (var in = s3.getObject(GetObjectRequest.builder().bucket(b).key(e.key()).build())) {
        ocr.process(in);
        s3.putObjectTagging(t -> t.bucket(b).key(e.key())
              .tagging(Tagging.builder().tagSet(Tag.builder().key("processed").value("true").build()).build()));
    } catch (NoSuchKeyException ex) {
        throw new NonRetryableException("payload expired: " + e.key(), ex);   // → DLT + alert
    }
}
```

**Q4b. Exactly-once for "Kafka → S3/DB → commit offset": where does EOS stop?**
Kafka EOS (idempotent producer, transactions, `read_committed`) only covers **Kafka-to-Kafka** flows. The consumed offset and the produced records are committed in one Kafka transaction (`sendOffsetsToTransaction`). A DB or S3 write is outside that transaction, so a crash between the external write and the offset commit makes a replay.

What you add on top: an **idempotent sink**.
```java
// S3: a deterministic key means a retry overwrites the same object (PUT is idempotent)
String key = "out/%s/%d-%d.json".formatted(r.topic(), r.partition(), r.offset());
s3.putObject(b -> b.bucket(bucket).key(key), RequestBody.fromString(json));

// DB: natural key or offset-based dedup, as in Q1a
INSERT INTO result(id, payload) VALUES (?, ?) ON CONFLICT (id) DO NOTHING;
```
Non-idempotent sinks (an email, a payment API call) need an idempotency key or an inbox/outbox table (see Q9b).

## Q5 follow-ups

**Q5a. A late event arrives after the grace period: what happens, and how do you pick the grace?**
The record is **dropped** for that window (the window's state has been closed). It shows up in `dropped-records-rate` / `dropped-records-total` (task-level metrics) and a WARN log "Skipping record for expired window".

Choose the grace from data: measure `event_time` vs `stream_time` lateness and use roughly the p99.9, balancing completeness against result delay. With `suppress`, the final result is emitted only after the grace, so a longer grace directly adds latency.
```java
builder.stream("txn-events", Consumed.with(Serdes.String(), txnSerde)
         .withTimestampExtractor(new EventTimeExtractor()))
  .groupByKey()
  .windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofHours(1), Duration.ofMinutes(10)))
  .count()
  .suppress(Suppressed.untilWindowCloses(Suppressed.BufferConfig.maxBytes(64_000_000).shutDownWhenFull()))
  .toStream((w, c) -> w.key() + "@" + w.window().start())
  .to("card-velocity-final");
```
For rare very-late data, publish dropped records to a side topic (via a `Processor` that detects lateness) and correct results in a batch job.

**Q5b. Joining `txn-events` (12 partitions) with `card-profile` (6): why does it fail, and what are the options?**
A stream-table join needs **co-partitioning**: same key, same partition count, same partitioner, so that matching keys are in the same task. Streams throws `TopologyException: ... Topics not co-partitioned` at startup.

| Option | How | Cost |
|---|---|---|
| Repartition | Re-key the smaller side to 12 partitions via an internal topic | Extra topic and a network hop. Preferred |
| `GlobalKTable` | Whole table replicated to every instance. No co-partitioning needed. Lookup on any key | Memory/disk per instance for the entire table, not time-synchronized (eventually consistent), no stream-time semantics |
| Foreign-key join (KTable-KTable) | Join on a non-key field | Heavier (subscription topics), but correct for CDC-style tables |
```java
KTable<String, Profile> profiles = builder.table("card-profile",                 // 6 partitions
        Consumed.with(Serdes.String(), profileSerde));
KStream<String, Txn> txns = builder.stream("txn-events");                          // 12 partitions

// Option 1: repartition the table side to match
KTable<String, Profile> p12 = builder.stream("card-profile")
        .repartition(Repartitioned.<String, Profile>numberOfPartitions(12).withName("profile-12"))
        .toTable();
txns.join(p12, Enriched::of);

// Option 2: GlobalKTable (small reference data only)
GlobalKTable<String, Profile> gp = builder.globalTable("card-profile");
txns.join(gp, (k, v) -> k, Enriched::of);
```

## Q6 follow-ups

**Q6a. What happens between the high watermark (HW) and the log end offset (LEO) when a leader fails, and what did leader epoch (KIP-101) fix?**
- Records above the HW are **not yet replicated to all ISR members** and are **not visible to consumers**. If the leader dies, a new ISR member becomes leader, and records beyond *its* LEO that only the old leader had are lost (acknowledged only if `acks=1`; with `acks=all` plus `min.insync.replicas` they were never acknowledged).
- **The bug before KIP-101:** a follower truncated to its **own high watermark** on restart. The HW was propagated lazily, so a follower's HW could lag behind the leader's. Scenario with RF=2 and both brokers restarting: B (follower) has records m1, m2 but HW=1, so it truncates m2; then A crashes and B becomes leader. m2 is lost, although `acks=all` had acknowledged it. A variation produced **diverging logs** with the same offset holding different records.
- **The fix:** each record batch carries a **leader epoch**, and each broker keeps an epoch→start-offset map. A restarting follower asks the leader `OffsetsForLeaderEpoch` for the end offset of its last epoch and truncates exactly to it, never based on the HW.
```
Epoch 5 (leader A): m1 m2 m3          Follower B has m1 m2 (HW=1)
A crashes, B becomes leader, epoch 6. m3 was never fully replicated and is gone.
A returns: asks B "end offset of epoch 5?" → 2.  A truncates m3 (offset 2), then follows B. Logs converge.
```
Inspect with: `kafka-dump-log.sh --files 00000000000000000000.log --print-data-log` and `leader-epoch-checkpoint` files.

**Q6b. Cutting cost by going to RF=2 across 2 AZs: what do you say?**
Say no, with numbers: RF=2 means `min.insync.replicas=2` blocks writes whenever one broker is down (no availability), or `=1` risks loss (no durability). Two AZs also cannot form a majority for KRaft controllers. Offer these instead:
1. **Fetch-from-closest-replica (KIP-392)**: cross-AZ network is often the largest bill line, and this removes most consumer cross-AZ traffic.
2. **Tiered storage (KIP-405, GA in 3.9)**: keep hot data on local disks, move older segments to S3.
3. **Compression** (zstd) and a shorter, justified retention.
4. **Right-size** brokers with Cruise Control and drop unused topics.
```properties
# broker
replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector
broker.rack=us-east-1a
remote.log.storage.system.enable=true          # tiered storage
# topic
remote.storage.enable=true
local.retention.ms=86400000                    # 1 day on disk
retention.ms=2592000000                        # 30 days total (rest in S3)
compression.type=producer
# consumer
client.rack=us-east-1a
```

## Q7 follow-ups

**Q7a. Several in-flight messages per partition and safe offset commits?**
Track completions per partition and commit only the highest offset such that **all lower offsets are complete** (the contiguous watermark).
```java
final class OffsetTracker {
    private final Map<TopicPartition, TreeSet<Long>> inflight = new ConcurrentHashMap<>();
    private final Map<TopicPartition, TreeSet<Long>> done     = new ConcurrentHashMap<>();
    private final Map<TopicPartition, Long> committed = new ConcurrentHashMap<>();

    synchronized void started(ConsumerRecord<?, ?> r) {
        inflight.computeIfAbsent(tp(r), k -> new TreeSet<>()).add(r.offset());
    }
    synchronized void done(ConsumerRecord<?, ?> r) {
        var tp = tp(r);
        inflight.get(tp).remove(r.offset());
        done.computeIfAbsent(tp, k -> new TreeSet<>()).add(r.offset());
    }
    /** Highest offset+1 that is safe to commit per partition */
    synchronized Map<TopicPartition, OffsetAndMetadata> safeOffsets() {
        Map<TopicPartition, OffsetAndMetadata> out = new HashMap<>();
        for (var e : done.entrySet()) {
            var tp = e.getKey();
            long limit = inflight.getOrDefault(tp, new TreeSet<>()).stream().findFirst().orElse(Long.MAX_VALUE);
            Long best = null;
            for (long o : e.getValue()) if (o < limit) best = o + 1; else break;
            if (best != null && best > committed.getOrDefault(tp, -1L)) {
                out.put(tp, new OffsetAndMetadata(best));
                committed.put(tp, best);
                e.getValue().headSet(best).clear();
            }
        }
        return out;
    }
    private static TopicPartition tp(ConsumerRecord<?, ?> r) { return new TopicPartition(r.topic(), r.partition()); }
}
```
Anything completed after a slower earlier offset is simply reprocessed after a crash, so the handlers must be idempotent. Libraries such as Confluent's Parallel Consumer implement this for you.

**Q7b. Poison pill: retry topics plus a DLT, and what happens to ordering?**
```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(delay = 1000, multiplier = 3.0, maxDelay = 30000),
    autoCreateTopics = "false",
    include = { TransientException.class },
    exclude = { ValidationException.class },                 // go straight to DLT
    dltStrategy = DltStrategy.FAIL_ON_ERROR,
    topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_WITH_INDEX_VALUE)
@KafkaListener(topics = "notifications", groupId = "notif-svc-v1")
void on(Notif n) { send(n); }

@DltHandler
void dlt(Notif n, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String why) {
    deadLetterRepo.save(n, why);                             // alert and allow manual replay
}
```
Flow: `notifications` → `notifications-retry-0` (1s) → `-retry-1` (3s) → `-retry-2` (9s) → `-dlt`. Each retry topic's consumer **pauses the partition until the message is due**, so no thread sleeps and the main topic keeps flowing.

**Ordering:** non-blocking retries **break per-key ordering**, because later messages for the same key overtake the retried one. If ordering matters, use blocking retries (`DefaultErrorHandler` + backoff, which blocks the partition), or retry to a store keyed by entity and keep processing a "parked" flag so later events for that key are also parked.

## Q8 follow-ups

**Q8a. "Retry in 30 minutes" without blocking the partition or sleeping a thread?**
Kafka has no delayed delivery. Options:
1. **Delay topics** with a due-time header: the consumer checks the timestamp, `pause()`s the partition until due, and re-publishes when ready (this is what `@RetryableTopic` does with a long backoff).
2. **Scheduler table:** persist `(id, run_at, payload)` and have a poller or EventBridge Scheduler / Quartz trigger it.
3. **SQS `DelaySeconds`** (max 15 minutes), or Step Functions `Wait` / EventBridge Scheduler one-time schedule for longer delays.
```java
@RetryableTopic(attempts = "2", backoff = @Backoff(delay = 30 * 60 * 1000), dltStrategy = DltStrategy.FAIL_ON_ERROR)
@KafkaListener(topics = "orders")
void on(Order o) { route(o); }
```
```sql
-- scheduler table option (safe across replicas)
SELECT id, payload FROM delayed_task
WHERE run_at <= now() AND status = 'PENDING'
ORDER BY run_at LIMIT 100
FOR UPDATE SKIP LOCKED;
```
Choose by volume: a few thousand delayed items means a table; millions means delay topics with bucketed delays (1m, 5m, 30m topics).

**Q8b. Kafka vs SQS FIFO vs Kinesis**
| | Kafka (MSK/self-managed) | SQS FIFO | Kinesis Data Streams |
|---|---|---|---|
| Ordering scope | Per partition (key) | Per `MessageGroupId` | Per shard (partition key) |
| Throughput | Very high, scales with partitions and brokers | Limited: 300 msg/s per API action unbatched, 3,000 with batching (higher in high-throughput mode) | Per shard: 1 MB/s or 1,000 rec/s in, 2 MB/s out. On-demand mode scales automatically |
| Retention | Configurable, up to unlimited (tiered storage) | Up to 14 days, deleted after consume | 24 h default, up to 365 days |
| Replay | Yes, any offset | No (after delete) | Yes (iterator position) |
| Consumers | Groups, many independent | One consumer per message (competing) | Multiple (enhanced fan-out: 2 MB/s per consumer per shard) |
| Dedup | Idempotent producer | 5-min dedup window (`MessageDeduplicationId`) | None built in |
| Pricing | Broker hours + storage + data transfer | Per request | Per shard-hour + PUT payload (or on-demand per GB) |
| Ops | Highest | Zero | Low |

Pick SQS FIFO for per-entity ordering at modest throughput and zero ops. Pick Kinesis for AWS-native streaming with Lambda. Pick Kafka for the highest throughput, replay, and a broad ecosystem (Connect, Streams).

## Q9 follow-ups

**Q9a. Outbox table at 800M rows and the DB at 90% CPU: recover and prevent?**
Recovery:
1. **Stop scans of the whole table:** a partial index serves only unpublished rows.
2. **Drain in batches with `SKIP LOCKED`** and several relay workers.
3. **Never `DELETE` row by row** from a huge table: use **time partitions** and drop old ones.
4. **Backpressure:** pause producers or lower write rate if lag is dangerous, and shed non-critical events.
```sql
CREATE TABLE outbox (
  id uuid, aggregate_id text, type text, payload jsonb,
  created_at timestamptz NOT NULL DEFAULT now(), published_at timestamptz
) PARTITION BY RANGE (created_at);
CREATE TABLE outbox_2026_12_16 PARTITION OF outbox FOR VALUES FROM ('2026-12-16') TO ('2026-12-17');
CREATE INDEX ON outbox (created_at) WHERE published_at IS NULL;      -- tiny: only the backlog

-- relay batch
WITH b AS (
  SELECT id FROM outbox WHERE published_at IS NULL
  ORDER BY created_at LIMIT 1000 FOR UPDATE SKIP LOCKED)
UPDATE outbox o SET published_at = now() FROM b WHERE o.id = b.id RETURNING o.*;

-- retention: drop a whole partition (instant, no bloat)
DROP TABLE outbox_2026_12_09;
```
With Debezium, rows can be deleted immediately in the same transaction (the WAL has the insert), so the table stays tiny. Prevention: alert on **age of the oldest unpublished row**, on relay lag, and on table size.

**Q9b. "Exactly once": where can a duplicate side effect still occur, and how do you make an external call safe?**
A duplicate occurs when the consumer performs the side effect (an email, a payment call) and crashes before the offset commit. After the restart, the message is processed again and the effect repeats. Kafka cannot undo an effect in another system.

Solutions:
1. **Idempotency key** sent to the external API (`Idempotency-Key: <eventId>`), if the provider supports it.
2. **Local request log** with a unique constraint and a state machine, claimed before the call.
3. **Saga with compensation** (refund, cancel) when the effect cannot be made idempotent.
```java
@Transactional
void handle(PaymentRequested e) {
    int claimed = jdbc.update("""
        INSERT INTO payment_attempt(event_id, status) VALUES (?, 'PENDING')
        ON CONFLICT (event_id) DO NOTHING""", e.eventId());
    if (claimed == 0) {                                    // duplicate or retry
        var st = jdbc.queryForObject("SELECT status FROM payment_attempt WHERE event_id=?", String.class, e.eventId());
        if ("DONE".equals(st)) return;                     // already completed
        // PENDING = a previous attempt may have called the API: re-call with the SAME idempotency key
    }
    var res = gateway.charge(e.amount(), /*idempotencyKey*/ e.eventId().toString());
    jdbc.update("UPDATE payment_attempt SET status='DONE', provider_ref=? WHERE event_id=?", res.ref(), e.eventId());
}
```
The key idea: the idempotency key is the **event id**, never a fresh UUID generated on retry.
