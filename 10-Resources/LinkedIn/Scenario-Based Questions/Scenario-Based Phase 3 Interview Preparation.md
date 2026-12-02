## **1. Your API suddenly takes 5 seconds instead of 200ms. How would you find the bottleneck?**

**Interview answer:**

I would investigate the request flow step by step instead of assuming that the database is slow.

**Step 1: Confirm the problem**

- Check when the latency started.
    
- Compare current latency with the normal baseline.
    
- Check p50, p95, and p99 response times.
    
- Determine whether all endpoints or only one endpoint are affected.
    

**Step 2: Trace the request**

Break down the total response time into components:

**Example: 5-second API request**

Database query

**50 ms**

External API

**3,000 ms**

Application processing and other waits

**1,950 ms**

Illustrative breakdown, not actual measurements.

**Step 3: Check possible bottlenecks**

|Area|What I would investigate|
|---|---|
|Database|Slow queries, missing indexes, N+1 queries, locks|
|External APIs|Network latency, downstream response time|
|JVM|Garbage collection, CPU, memory|
|Threads|Thread pool exhaustion, blocked threads|
|Connection pool|HikariCP active, idle and pending connections|
|Application|Expensive loops, serialization, inefficient processing|

**Step 4: Use monitoring and debugging tools**

- Spring Boot Actuator and Micrometer.
    
- Distributed tracing using OpenTelemetry.
    
- Application logs.
    
- Database slow query logs and `EXPLAIN ANALYZE`.
    
- Java Flight Recorder (JFR) and thread dumps.
    

**Step 5: Fix the actual bottleneck**

For example, optimize the SQL query if the database is slow, configure timeouts if an external service is hanging, or address thread contention if threads are blocked.

**Interview one-line answer:** I would use metrics and distributed tracing to break down the API response time, identify the slow component, fix the root cause, and validate the improvement with load testing.

## **2. Your DB connection pool is exhausted. What would you check first?**

Spring Boot commonly uses HikariCP as its JDBC connection pool.

First, I would check whether connections are being held for too long or whether the application genuinely needs more database capacity.

**What I would check:**

1. Active connections: Are all connections currently in use?
    
2. Idle connections: Are there any connections available?
    
3. Pending threads: Are requests waiting for connections?
    
4. Slow queries: Are database operations taking too long?
    
5. Connection leaks: Is application code failing to close connections?
    
6. Long transactions: Are transactions staying open unnecessarily?
    
7. Database capacity: Is the database itself reaching its connection limit?
    

**Useful metrics:**

|Metric|Meaning|
|---|---|
|Active|Connections currently in use|
|Idle|Available connections|
|Pending|Threads waiting for a connection|
|Max|Maximum configured connections|

**Example configuration:**

```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.leak-detection-threshold=20000
```

The leak detection threshold is a diagnostic aid, not a mechanism that automatically closes leaked connections.

**Important:** I would not immediately increase the pool size. Increasing it without checking database capacity can make the database slower.

**Interview one-line answer:** I would inspect HikariCP metrics, slow queries, long-running transactions, connection leaks, and database connection limits before changing pool configuration.

## **3. Two users update the same record at the same time. How do you handle it?**

This problem is called a **concurrent update**. One user's update may overwrite another user's changes. This is known as a lost update.

There are two common approaches.

### **Approach 1: Optimistic locking**

Use JPA's `@Version` annotation.

```
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    private double salary;

    @Version
    private Integer version;
}
```

**How it works:**

1. Both users read the same employee record with version 1.
    
2. User A updates the record. The database updates the version to 2.
    
3. User B tries to update using the old version 1.
    
4. The update affects no matching version, so JPA throws an optimistic locking exception.
    
5. User B can refresh the data and retry or show a conflict message.
    

### **Approach 2: Pessimistic locking**

Use a database lock to prevent other transactions from modifying the record while the current transaction holds the lock.

```
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT e FROM Employee e WHERE e.id = :id")
Optional<Employee> findByIdForUpdate(Long id);
```

**Difference:**

|Optimistic locking|Pessimistic locking|
|---|---|
|Doesn't lock the record when reading|Acquires a database lock|
|Detects conflicting updates|Prevents conflicting updates while locked|
|Good when conflicts are uncommon|Useful when conflicts are frequent|
|Uses `@Version`|Uses `@Lock`|

**Interview one-line answer:** I would use optimistic locking with `@Version` for normal concurrent updates and pessimistic locking when conflicts are frequent and strict serialization is required.

## **4. A payment request reaches your API twice. How do you prevent duplicate payments?**

This is a **duplicate payment problem**. It can happen when a user double-clicks the Pay button, a client retries after a timeout, or a network failure causes the client to resend a request.

The standard solution is **idempotency**.

### **What is idempotency?**

An operation is idempotent when repeating the same request produces the same intended result as executing it once.

For example:

- First request: Payment of ₹1,000 is processed.
    
- Second request with the same idempotency key: The existing payment result is returned.
    
- No second payment is created.
    

### **Implementation approach**

**Step 1: Client sends an idempotency key**

```
POST /api/payments
Idempotency-Key: payment-abc-123
```

**Step 2: Store the key in the database**

Example table:

|idempotency_key|status|payment_id|
|---|---|---|
|payment-abc-123|SUCCESS|PAY-101|

Add a unique constraint to `idempotency_key`.

**Step 3: Check before processing**

```
@Transactional
public Payment processPayment(
        String idempotencyKey,
        PaymentRequest request) {

    Optional<Payment> existing =
            paymentRepository.findByIdempotencyKey(idempotencyKey);

    if (existing.isPresent()) {
        return existing.get();
    }

    Payment payment = new Payment();
    payment.setIdempotencyKey(idempotencyKey);
    payment.setAmount(request.getAmount());
    payment.setStatus("PENDING");

    return paymentRepository.save(payment);
}
```

This is an illustrative starting point, not a complete production payment implementation. A real implementation must handle concurrent requests safely: the database unique constraint is essential, and a duplicate-key conflict should return or retrieve the existing operation's result.

**Additional protections:**

- Use the payment provider's idempotency support when available.
    
- Maintain payment states such as `PENDING`, `SUCCESS`, and `FAILED`.
    
- Do not blindly retry a payment when its outcome is unknown.
    
- Reconcile uncertain transactions with the payment provider.
    

**Interview one-line answer:** I would implement idempotency using a client-generated unique key, a database unique constraint, and payment status tracking so that repeated requests do not create another payment.

## **5. A downstream service takes 10 seconds to respond. What would you do?**

Suppose the Order Service calls the Payment Service, and the Payment Service takes 10 seconds to respond.

If the Order Service waits indefinitely, its request threads may become blocked. As traffic increases, the application may become unavailable.

I would use the following mechanisms.

### **1. Timeout**

Set a reasonable connection and response timeout.

For example, if the business operation allows a maximum of 3 seconds, don't let the request wait indefinitely.

### **2. Circuit breaker**

Use Resilience4j.

A circuit breaker has three main states:

**CLOSED**

Normal

Requests are allowed. Failures are monitored.

**OPEN**

Fail fast

Requests are temporarily rejected instead of repeatedly calling the unhealthy service.

**HALF****_****OPEN**

Testing recovery

A limited number of test requests are allowed. Success can close the circuit; continued failures reopen it.

### **3. Retry**

Retry only when appropriate:

- Use a small retry limit.
    
- Use exponential backoff.
    
- Add random jitter.
    
- Retry only transient failures.
    
- Ensure the operation is idempotent.
    

### **4. Bulkhead**

Isolate resources used by different downstream services so one slow service does not consume all application threads or connections.

### **5. Asynchronous communication**

If the business process does not require an immediate response, publish an event to Kafka and process it asynchronously.

**Interview one-line answer:** I would configure timeouts, use a circuit breaker, apply bounded retries with backoff, isolate resources using bulkheads, and consider asynchronous processing when an immediate response is not necessary.

## **6. Your retry mechanism starts increasing traffic instead of reducing failures. Why?**

This can happen because of a **retry storm**.

Imagine:

- 1,000 requests arrive.
    
- A downstream service fails.
    
- Every request retries three times.
    
- The downstream service now receives up to 4,000 attempts instead of 1,000.
    

The retries increase pressure on an already unhealthy service.

### **Why does it happen?**

1. Too many retry attempts.
    
2. No delay between retries.
    
3. All clients retry at exactly the same time.
    
4. Retrying permanent errors such as HTTP 400.
    
5. Multiple application layers each retrying independently.
    
6. No circuit breaker or concurrency limit.
    

### **How would you fix it?**

**Exponential backoff**

Increase the waiting time between retries.

Example:

|Attempt|Waiting time|
|---|---|
|First retry|1 second|
|Second retry|2 seconds|
|Third retry|4 seconds|

**Jitter**

Add a random delay to avoid all clients retrying simultaneously.

**Retry only transient failures**

|Error|Retry?|
|---|---|
|HTTP 400 Bad Request|Usually no|
|HTTP 401 Unauthorized|Usually no; correct credentials first|
|HTTP 429 Too Many Requests|Possibly, respecting `Retry-After`|
|HTTP 500|Depends on operation and failure|
|HTTP 503 Service Unavailable|Often, with bounded backoff|
|Network timeout|Possibly, if the operation is safe to retry|

**Additional controls:**

- Set a maximum retry count.
    
- Set an overall request deadline.
    
- Use circuit breakers.
    
- Avoid retries at multiple layers without coordination.
    
- Make state-changing operations idempotent.
    

**Interview one-line answer:** The retry mechanism is creating a retry storm. I would introduce exponential backoff with jitter, bounded retries, timeouts, circuit breakers, and retry only transient failures.

## **7. Kafka consumer lag keeps increasing. How would you troubleshoot it?**

### **What is Kafka consumer lag?**

Consumer lag is the difference between the latest available offset in a partition and the offset the consumer has processed or committed.

For example:

|Partition|Latest offset|Consumer offset|Lag|
|---|---|---|---|
|0|10,000|8,000|2,000|
|1|12,000|11,000|1,000|
|2|9,000|5,000|4,000|

Total illustrative lag = 7,000 messages.

### **How would I troubleshoot it?**

**Step 1: Check consumer lag**

Use Kafka consumer group tooling:

```
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group order-group
```

**Step 2: Check consumer health**

- Is the consumer running?
    
- Is it repeatedly restarting?
    
- Are there frequent rebalances?
    
- Are there errors in the logs?
    

**Step 3: Check processing speed**

Possible causes:

|Cause|Explanation|
|---|---|
|Slow database|Consumer waits for database operations|
|External API|Each message waits for another service|
|Heavy processing|Expensive computation|
|Low parallelism|Not enough consumer instances|
|Frequent rebalances|Consumers repeatedly lose partition assignments|
|Failed messages|Repeated processing or blocking retries|

**Step 4: Improve throughput**

- Increase consumer instances up to the number of partitions.
    
- Increase topic partitions when justified.
    
- Process messages in batches where appropriate.
    
- Optimize database queries.
    
- Avoid unnecessary synchronous external calls.
    
- Use bounded concurrency if processing messages concurrently.
    

**Important Kafka concept:**

Within a consumer group, one partition is assigned to only one consumer at a time. Adding more consumers than available partitions does not increase active consumption parallelism for that group.

Also, if message order matters for a particular account or order, partition using that entity's ID as the key.

**Interview one-line answer:** I would check consumer lag, consumer health, rebalances, processing latency, database performance, and partition distribution. Then I would optimize processing or increase parallelism where the partition count allows it.

## **8. Your application throws OutOfMemoryError only in production. What would you investigate?**

`OutOfMemoryError` means the JVM or its native environment could not allocate required memory.

I would first identify which memory area is exhausted rather than assuming the Java heap is the problem.

### **Common causes**

|Memory area|Possible cause|
|---|---|
|Heap|Memory leak, large collections, unbounded cache|
|Metaspace|Excessive class loading or class-loader leak|
|Direct memory|Large direct buffers|
|Native memory|Native allocations or excessive thread creation|
|Thread stacks|Too many threads|

### **Investigation steps**

**Step 1: Identify the exact error**

Examples:

```
java.lang.OutOfMemoryError: Java heap space
```

```
java.lang.OutOfMemoryError: Metaspace
```

```
java.lang.OutOfMemoryError: unable to create native thread
```

Each points towards a different investigation.

**Step 2: Enable heap dump generation**

```
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/app/heapdump.hprof
```

**Step 3: Analyze the heap dump**

Tools:

- Eclipse MAT.
    
- VisualVM.
    
- Java Flight Recorder.
    
- `jcmd`.
    

Look for:

- Large retained objects.
    
- Collections growing continuously.
    
- Static references keeping objects alive.
    
- Unbounded caches.
    
- Objects retained by application threads.
    

**Step 4: Compare production and development**

Production may have:

- More traffic.
    
- Larger datasets.
    
- More concurrent requests.
    
- Different JVM memory limits.
    
- Different cache configuration.
    
- Longer-running background jobs.
    

**Step 5: Fix the root cause**

Examples:

- Add cache eviction and size limits.
    
- Process large datasets in batches.
    
- Close resources correctly.
    
- Reduce unnecessary object creation.
    
- Fix memory leaks.
    
- Tune JVM memory only after understanding the problem.
    

**Interview one-line answer:** I would inspect the exact OutOfMemoryError type, capture a heap dump, analyze retained objects, compare production traffic and configuration, and fix the underlying memory issue instead of blindly increasing heap size.

## **9. The DB query takes 50ms, but the API takes 3 seconds. Where could the remaining time go?**

The database is not necessarily the bottleneck. API response time includes many other operations.

### **Possible time breakdown**

|Operation|Time|
|---|---|
|Database query|50 ms|
|External API call|1,500 ms|
|Application processing|400 ms|
|Waiting for connection/thread|700 ms|
|JSON serialization and network|350 ms|
|**Total**|**3,000 ms**|

These numbers are illustrative.

### **What would I investigate?**

1. **External API calls:** Are we waiting for another microservice?
    
2. **Connection pool:** Is the request waiting for a DB connection?
    
3. **Thread pool:** Are application threads blocked?
    
4. **Application logic:** Are there expensive loops or unnecessary transformations?
    
5. **JPA/Hibernate:** Are there N+1 queries or additional lazy-loading queries?
    
6. **Serialization:** Is a large response being converted into JSON?
    
7. **Network:** Is there latency between services or between the application and client?
    

### **How would I identify it?**

Use distributed tracing to measure individual operations.

For example:

```
Incoming HTTP Request
       |
       v
Controller          10 ms
       |
       v
Service             20 ms
       |
       +---- Database Query       50 ms
       |
       +---- External API       2500 ms
       |
       v
Response            420 ms
```

Here, the external API is the major bottleneck.

**Interview one-line answer:** I would break down the complete API execution time using distributed tracing and metrics. A fast database query does not guarantee a fast API because external calls, thread waiting, application processing, and serialization also contribute to latency.

## **10. One microservice goes down during an order transaction. How should your system behave?**

This is a distributed transaction and failure-handling problem.

Consider this order workflow:

**Order Service**

Create order

**Inventory Service**

Reserve product

**Payment Service**

Process payment

**Order completed**

Illustrative order workflow.

Suppose Inventory Service successfully reserves the product, but Payment Service goes down.

We should not mark the order as completed.

### **Solution: Saga pattern**

Saga manages a distributed business transaction through multiple local transactions and compensating actions.

Example:

|Step|Action|Result|
|---|---|---|
|1|Create order|PENDING|
|2|Reserve inventory|SUCCESS|
|3|Process payment|FAILED|
|4|Release inventory|Compensation|
|5|Update order|FAILED|

### **Two approaches**

**1. Choreography**

Services communicate through events.

Example:

```
OrderCreated
     |
     v
InventoryReserved
     |
     v
PaymentFailed
     |
     v
InventoryReleaseRequested
     |
     v
OrderCancelled
```

**2. Orchestration**

A central Saga orchestrator controls the workflow and decides which service should execute next.

### **Additional safeguards**

- Use timeouts.
    
- Retry transient failures safely.
    
- Store transaction/workflow state.
    
- Make event handlers idempotent.
    
- Use a transactional outbox where necessary.
    
- Run reconciliation for transactions that remain in uncertain states.
    

**Interview one-line answer:** I would use the Saga pattern to coordinate local transactions across services, execute compensating actions when a step fails, and maintain a clear order state instead of pretending that all services share one database transaction.

## **11. A scheduled job executes twice after deployment. How would you prevent duplicate execution?**

This commonly happens when an application runs multiple instances.

For example:

- Instance A starts.
    
- Instance B starts.
    
- Both instances have the same `@Scheduled` method.
    
- Both execute the same job.
    

### **Why does it happen?**

Spring's `@Scheduled` runs within each application instance. It does not automatically provide distributed locking.

### **Solution 1: Distributed locking using ShedLock**

ShedLock allows only one application instance to acquire the lock for a scheduled task at a time.

Illustrative example:

```
@Scheduled(cron = "0 0/5 * * * *")
@SchedulerLock(
    name = "processPendingOrders",
    lockAtMostFor = "10m",
    lockAtLeastFor = "1m"
)
public void processPendingOrders() {

    // Process pending orders
}
```

ShedLock needs its dependencies and a shared lock provider, such as a database or Redis.

**Important:** Configure lock durations carefully. `lockAtMostFor` is a safety limit, not a guarantee that a job cannot overlap if it runs longer than that duration.

### **Solution 2: Database-based locking**

Create a job-lock table:

|job_name|locked_by|lock_until|
|---|---|---|
|process-orders|instance-A|10:30|

Only the instance that successfully acquires the lock executes the job.

### **Solution 3: Idempotent job processing**

Even with distributed locking, make job operations idempotent.

For example, update only records that have not already been processed:

```
UPDATE orders
SET status = 'PROCESSED'
WHERE id = ?
  AND status = 'PENDING';
```

Check the affected row count before performing dependent actions.

**Interview one-line answer:** I would use a distributed lock such as ShedLock to prevent multiple application instances from executing the same scheduled job, and make the job idempotent to protect against duplicate processing.

## **12. You need to introduce a new field in an API without breaking existing clients. How?**

This is called **backward-compatible API evolution**.

Suppose the existing response is:

```
{
  "id": 101,
  "name": "Amit"
}
```

Now we need to introduce an `email` field.

A backward-compatible response would be:

```
{
  "id": 101,
  "name": "Amit",
  "email": "amit@example.com"
}
```

Existing clients can continue reading `id` and `name` without needing to use `email`.

### **Important rules**

1. Add optional fields rather than making existing fields mandatory.
    
2. Don't rename or remove existing fields unexpectedly.
    
3. Don't change existing field types.
    
4. Give new fields sensible default or null-handling behavior.
    
5. Avoid changing existing business meaning.
    
6. Document the change in the API specification.
    
7. Test old clients against the new response.
    

### **What if the API request also changes?**

Suppose the existing request is:

```
{
  "name": "Amit"
}
```

We introduce an optional field:

```
{
  "name": "Amit",
  "email": "amit@example.com"
}
```

The backend should continue accepting requests without the new field if existing clients are expected to work.

### **When should we version the API?**

If the change is breaking, introduce a new version:

```
/api/v1/employees
/api/v2/employees
```

**Interview one-line answer:** I would introduce the field as optional, preserve existing field names and types, test backward compatibility, and create a new API version only when a breaking change is required.

## **13. Your application handles 1,000 requests/sec today. Tomorrow it needs to handle 10,000. What changes would you consider?**

This is a scalability and performance engineering question.

I would not immediately add more servers. First, I would identify the bottleneck and measure the application's capacity.

### **Step 1: Perform load testing**

Use tools such as:

- Apache JMeter.
    
- Gatling.
    
- k6.
    

Measure:

|Metric|Why it matters|
|---|---|
|Requests/sec|Throughput|
|p95/p99 latency|User experience under load|
|CPU usage|Processing capacity|
|Memory usage|Memory pressure|
|GC pauses|JVM performance|
|DB connections|Database capacity|
|Error rate|Reliability|
|Kafka lag|Asynchronous processing backlog|

### **Step 2: Horizontal scaling**

Run multiple application instances behind a load balancer.

**Load Balancer**

**Instance 1**

**Instance 2**

**Instance 3**

**Database / Cache / Message Broker**

### **Step 3: Optimize the database**

- Add indexes based on query analysis.
    
- Optimize slow queries.
    
- Use pagination.
    
- Avoid N+1 queries.
    
- Use connection pooling.
    
- Consider read replicas for suitable read-heavy workloads.
    
- Batch database operations where appropriate.
    

### **Step 4: Introduce caching**

Use Redis or an in-memory cache for frequently accessed data.

Examples:

- Product details.
    
- Reference data.
    
- Frequently accessed configuration.
    

Caching must have appropriate expiration and invalidation strategies.

### **Step 5: Asynchronous processing**

Move suitable background tasks to Kafka or another message broker.

For example:

- Email notifications.
    
- Report generation.
    
- Audit events.
    
- Background data processing.
    

### **Step 6: JVM and application optimization**

- Profile CPU and memory.
    
- Review thread pool sizes.
    
- Avoid blocking operations where possible.
    
- Optimize object creation and garbage collection only when profiling shows a need.
    

### **Step 7: Validate the new capacity**

Perform load and stress tests, including failure scenarios. Check that the database, message broker, and downstream services can also handle the increased traffic.

**Interview one-line answer:** I would benchmark the system, identify bottlenecks, optimize database and application performance, introduce caching and asynchronous processing where appropriate, and horizontally scale the application while validating the entire system's capacity.

## **14. Your logs don't let you trace a request across multiple microservices. How would you improve this?**

This is an **observability and distributed tracing** problem.

In a microservices architecture, one request may travel through multiple services.

For example:

```
Client
  |
  v
API Gateway
  |
  v
Order Service
  |
  v
Payment Service
  |
  v
Notification Service
```

If the request fails in Notification Service, it may be difficult to identify which request caused the failure.

### **Solution 1: Correlation ID**

Generate a unique ID for every incoming request.

Example:

```
X-Correlation-ID: abc-123-xyz
```

Pass the same ID to downstream services.

Every service should include it in its logs.

Example:

```
[abc-123-xyz] Order created
[abc-123-xyz] Payment processing started
[abc-123-xyz] Payment successful
[abc-123-xyz] Notification failed
```

Now we can search logs using the same correlation ID.

### **Solution 2: Distributed tracing**

Use OpenTelemetry with a tracing backend such as Jaeger, Zipkin, or Grafana Tempo.

A distributed trace contains multiple spans.

- Trace: Complete request journey.
    
- Span: Individual operation within that journey.
    
- Trace ID: Identifies the complete trace.
    
- Span ID: Identifies an individual operation.
    

### **Solution 3: Centralized logging**

Use tools such as:

- ELK Stack (Elasticsearch, Logstash, Kibana).
    
- Grafana Loki.
    
- Splunk.
    

This allows logs from multiple application instances and services to be searched centrally.

### **Spring Boot example**

Use Micrometer Tracing with an appropriate tracing bridge and exporter.

Add useful structured fields to logs:

```
timestamp
traceId
spanId
serviceName
requestPath
statusCode
responseTime
```

For Kafka communication, propagate trace context through message headers so that asynchronous processing can also be traced.

**Interview one-line answer:** I would implement distributed tracing using OpenTelemetry, propagate trace context across service boundaries, and use centralized structured logging to track a request across all microservices.

## **15. Your service is receiving duplicate requests during a network timeout. How would you make the operation safe?**

This is another idempotency problem, but the important detail is that a network timeout does not necessarily mean the operation failed.

Consider this situation:

1. Client sends a payment request.
    
2. Server successfully processes the payment.
    
3. Response gets lost because of a network issue.
    
4. Client assumes the payment failed.
    
5. Client sends the same request again.
    

Without protection, the customer could be charged twice.

### **Solution: Idempotent API**

Use a unique idempotency key for each business operation.

```
POST /api/orders
Idempotency-Key: order-12345
```

### **Request-processing flow**

**Client sends request**

**Check idempotency key**

**New key**

Process operation and store result

**Existing key**

Return existing result or current status

### **Important implementation details**

1. Generate a unique key for each logical operation.
    
2. Store the key in the database.
    
3. Add a unique database constraint.
    
4. Store the operation's status and result.
    
5. Return the existing result for duplicate requests.
    
6. Handle concurrent requests safely.
    
7. Don't treat a timeout as proof that the operation failed.
    
8. Reconcile operations with uncertain outcomes.
    

### **What if the request is still processing?**

Suppose the first request has status `PROCESSING`, and the second request arrives with the same key.

Don't start another operation.

Instead, return the existing operation status, or provide a way for the client to check the result.

**Interview one-line answer:** I would make the API idempotent using a unique request key, a database constraint, and operation status tracking. This ensures that network retries or duplicate requests don't execute the same business operation twice.

# **Important comparison: Questions 4, 11 and 15**

These three questions look similar, but interviewers are testing different situations.

|Question|Main concept|Recommended solution|
|---|---|---|
|Duplicate payment request|Payment correctness|Idempotency key + payment provider protection|
|Scheduled job executes twice|Multiple application instances|Distributed lock + idempotent processing|
|Duplicate request after timeout|Network reliability|Idempotent API + stored operation result|