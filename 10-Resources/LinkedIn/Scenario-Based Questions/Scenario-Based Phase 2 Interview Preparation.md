# **1. Why can a Java application become slow even when CPU usage is low?**

Low CPU usage does not necessarily mean the application is healthy.

The application may be waiting for another resource instead of executing instructions.

### **Common reasons**

|Reason|Explanation|
|---|---|
|Database connection pool exhausted|Threads wait for available DB connections|
|Slow database queries|Application spends time waiting for SQL execution|
|External API latency|Third-party services respond slowly|
|Thread pool exhaustion|Requests wait in a task queue|
|Network latency|Communication between services is slow|
|Lock contention|Threads wait to acquire locks|
|I/O blocking|Threads wait for file, database or network operations|

### **How would you investigate?**

1. Check API response times and request rates.
    
2. Check thread pool utilization.
    
3. Check database connection pool metrics.
    
4. Check slow SQL queries.
    
5. Check external API response times.
    
6. Capture thread dumps.
    
7. Check application logs and distributed traces.
    

Useful command:

```
jcmd <pid> Thread.print
```

This helps identify threads in `BLOCKED`, `WAITING` and `TIMED_WAITING` states.

**Interview answer:**

"A Java application can become slow even with low CPU usage when threads are waiting for database connections, external APIs, network responses or locks. I would check thread dumps, connection pool metrics, API latency and database query performance to identify where the requests are getting blocked."

# **2. How would you find a memory leak in a production Java application?**

A memory leak happens when objects are no longer needed but remain reachable, preventing garbage collection from reclaiming them.

### **Common causes**

- Static collections continuously growing.
    
- Unbounded caches.
    
- ThreadLocal values not removed.
    
- Listeners or callbacks not unregistered.
    
- Objects unintentionally retained by long-lived references.
    

### **Investigation process**

1. **Monitor memory**
    
    Check heap usage, garbage collection frequency and post-GC heap usage.
    
2. **Capture heap dump**
    
    Generate a heap dump when memory usage is high.
    
3. **Analyze heap dump**
    
    Use Eclipse MAT or VisualVM to inspect object counts, retained heap and dominator trees.
    
4. **Find the retaining reference**
    
    Identify which object is keeping unnecessary objects alive.
    
5. **Fix and verify**
    
    Correct the reference lifecycle and monitor memory after deployment.
    

Useful JVM options:

```
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof
```

Useful commands:

```
jcmd <pid> GC.heap_info
```

```
jstat -gcutil <pid> 1000
```

**Interview answer:**

"First, I would monitor heap usage and check whether memory continues increasing even after garbage collection. Then I would capture a heap dump and analyze it using Eclipse MAT. I would inspect dominator trees and retained heap to identify objects that are unnecessarily retained, such as unbounded collections, static references or ThreadLocal values."

# **3. What happens when multiple threads modify the same HashMap?**

`HashMap` is not thread-safe.

When multiple threads modify the same HashMap concurrently without synchronization, several problems can occur:

- Lost updates.
    
- Inconsistent or unexpected results.
    
- Race conditions.
    
- Incorrect observations of map state.
    
- Data corruption or structural inconsistencies.
    

Modern Java HashMap implementations have safeguards against some historical corruption scenarios, but that does not make concurrent modifications safe.

Example:

```
Map<String, Integer> map = new HashMap<>();

Runnable task = () -> {
    for (int i = 0; i < 1000; i++) {
        map.put("count", i);
    }
};

Thread t1 = new Thread(task);
Thread t2 = new Thread(task);

t1.start();
t2.start();
```

The problem is that both threads access and modify shared state without coordination.

**Solutions:**

```
Map<String, Integer> map =
        new ConcurrentHashMap<>();
```

Or synchronize access:

```
Map<String, Integer> map =
        Collections.synchronizedMap(new HashMap<>());
```

**Interview answer:**

"HashMap is not designed for concurrent modification. Multiple threads updating the same instance can cause race conditions and lost updates. For concurrent access, I would prefer ConcurrentHashMap or use proper synchronization depending on the requirements."

# **4. When would you choose ConcurrentHashMap over HashMap?**

Choose `ConcurrentHashMap` when multiple threads need to access and modify a shared map concurrently.

|Feature|HashMap|ConcurrentHashMap|
|---|---|---|
|Thread-safe|No|Yes, for its supported operations|
|Concurrent reads|Not guaranteed safe with concurrent writes|Supported|
|Concurrent updates|Not safe|Supported|
|Null keys|One allowed|Not allowed|
|Null values|Allowed|Not allowed|
|Performance|Good for non-concurrent use|Designed for concurrent access|

Example:

```
ConcurrentHashMap<String, Integer> counts =
        new ConcurrentHashMap<>();

counts.merge("Java", 1, Integer::sum);
counts.merge("Java", 1, Integer::sum);

System.out.println(counts.get("Java"));
```

Output:

```
2
```

### **Real-world use cases**

- Shared in-memory counters.
    
- Concurrent request metadata.
    
- Thread-safe application caches.
    
- Shared configuration or lookup maps.
    

**Important:** `ConcurrentHashMap` makes individual operations thread-safe. It does not automatically make multiple separate operations atomic.

For example:

```
if (!map.containsKey("A")) {
    map.put("A", 100);
}
```

This is not an atomic check-then-act operation.

Use:

```
map.putIfAbsent("A", 100);
```

**Interview answer:**

"I use ConcurrentHashMap when multiple threads need to read and update a shared map. It supports concurrent operations without synchronizing the entire map for every access. For atomic operations such as inserting a value only when a key is absent, I use methods like putIfAbsent or computeIfAbsent."

# **5. How would you identify a deadlock in production?**

A deadlock occurs when two or more threads wait indefinitely for locks held by each other.

Example:

[An example of Deadlock detection using JDK standar... - SAP Community](https://images.openai.com/static-rsc-4/-s6wU1SZoEJWTM0fPffH3orugGiqNQLr5oAgBeVBntzC8WOxDmxlleoiEym00VcJFOLlbOX-bp2oJ65sJMVWP5oKTnrd0fl-f0WqOF5X-RvvX93M9R8eEXWhgqJRk3l1E5TuD_c04TNJ7AeUzn132Yn06WabtQY9NnMsCw6Yh2A?purpose=inline)

[community.sap.com](https://community.sap.com/t5/technology-blog-posts-by-sap/an-example-of-deadlock-detection-using-jdk-standard-tool-jstack/ba-p/13234460?utm_source=chatgpt.com)

- Thread 1 holds Lock A and waits for Lock B.
    
- Thread 2 holds Lock B and waits for Lock A.
    
- Neither can proceed.
    

### **How to identify it**

Capture a thread dump:

```
jcmd <pid> Thread.print
```

Or:

```
jstack <pid>
```

Look for:

```
Found one Java-level deadlock
```

The thread dump can identify:

- Threads involved.
    
- Locks they own.
    
- Locks they are waiting for.
    
- The circular dependency.
    

### **How to prevent it**

1. Maintain a consistent lock acquisition order.
    
2. Avoid unnecessary nested locks.
    
3. Keep synchronized blocks small.
    
4. Avoid external API or database calls while holding locks.
    
5. Consider `ReentrantLock.tryLock()` with a timeout.
    

**Interview answer:**

"I would capture a thread dump using jcmd or jstack and inspect whether threads are waiting for locks held by each other. Once I identify the circular lock dependency, I would fix the lock acquisition order or redesign the critical section to prevent the deadlock."

# **6. Why can CompletableFuture still block your application?**

`CompletableFuture` supports asynchronous and non-blocking programming, but using it does not guarantee that the entire operation is non-blocking.

### **Common reasons**

**1. Using** `get()` **or** `join()`

Both methods wait for the result.

```
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Hello");

String result = future.join(); // Blocks current thread
```

**2. Using blocking operations inside asynchronous tasks**

```
CompletableFuture.supplyAsync(() -> {
    return restTemplate.getForObject(
        "https://example.com/api",
        String.class
    );
});
```

Although the task runs asynchronously, `RestTemplate` performs a blocking HTTP call. The worker thread remains occupied while waiting.

**3. Using the common ForkJoinPool for blocking work**

By default, many `CompletableFuture` async operations use the common ForkJoinPool. Blocking operations can occupy its worker threads and affect other tasks.

### **Better approach**

Use a dedicated executor for blocking tasks:

```
ExecutorService executor =
        Executors.newFixedThreadPool(10);

CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return callExternalService();
        }, executor);
```

For non-blocking HTTP communication, consider `WebClient`.

**Interview answer:**

"CompletableFuture can still block if we call get() or join(), or if we execute blocking database or HTTP operations inside its tasks. I would avoid blocking the request thread, use an appropriate executor for blocking operations and consider non-blocking clients such as WebClient when suitable."

# **7. What happens when your thread pool is completely exhausted?**

Thread pool exhaustion occurs when all worker threads are busy and no additional thread is available to execute incoming tasks.

The behavior depends on the executor configuration.

For example, consider:

```
ExecutorService executor =
        Executors.newFixedThreadPool(5);
```

It has five worker threads and uses an unbounded work queue.

When all five threads are busy:

- New tasks are generally placed in the queue.
    
- Queue length can continue growing.
    
- Task execution gets delayed.
    
- Memory usage can increase.
    
- Request latency can become extremely high.
    

With a bounded queue, once the queue is full, the executor's rejection policy is triggered.

### **How to handle it**

1. Identify why existing tasks are taking too long.
    
2. Check thread dumps for blocking operations.
    
3. Check database and HTTP connection pools.
    
4. Configure bounded queues.
    
5. Set appropriate timeouts.
    
6. Apply backpressure or reject excess work.
    
7. Tune thread count based on workload and resource capacity.
    

Example:

```
ThreadPoolExecutor executor =
        new ThreadPoolExecutor(
            5,
            10,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(100),
            new ThreadPoolExecutor.AbortPolicy()
        );
```

Here:

- Core threads: 5.
    
- Maximum threads: 10.
    
- Queue capacity: 100.
    
- Rejection policy: reject new tasks when capacity is exhausted.
    

**Interview answer:**

"When a thread pool is exhausted, incoming tasks either wait in the queue or are rejected if the queue is full. This can cause increased latency, memory pressure and request failures. I would inspect thread dumps, identify blocking operations, configure bounded queues and timeouts, and apply backpressure instead of blindly increasing the thread count."

# **8. How would you handle 10,000 concurrent requests in a Java backend?**

First, understand that 10,000 concurrent requests do not necessarily mean creating 10,000 Java threads.

The goal is to handle the workload efficiently using available resources.

### **Typical architecture**

[#java #springboot #systemdesign #redis #docker #backenddevelopment #softwareengineering #cloudcomputing | Linga Sreeja](https://images.openai.com/static-rsc-4/HVp6n9P9DQskYjR8RpO1rzi-vlFJKFBdxOlZN4y-w__drcLzUn6EUF-1LNUYmrmivs2TA8iHqNUrZFBic9jkQWlV1BEe2OE8yzTAqaQN577SaCTiyagaOnFYoK-p2S1KoIEowE6UV_R3a-s-g1pmk4W4VbrgGnqkVEpgmEFT7wA?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/linga-sreeja_java-springboot-systemdesign-activity-7446909857447919616-7yAd?utm_source=chatgpt.com)

### **Important techniques**

|Technique|Purpose|
|---|---|
|Load balancer|Distributes incoming requests|
|Horizontal scaling|Runs multiple application instances|
|Connection pooling|Reuses database connections|
|Caching|Reduces repeated database access|
|Asynchronous processing|Moves suitable long-running tasks out of request processing|
|Rate limiting|Controls excessive incoming requests|
|Database indexing|Improves query performance|
|Pagination|Avoids loading huge datasets|
|Timeouts|Prevents indefinite waiting|
|Monitoring|Identifies bottlenecks|

### **Example**

Suppose a user places an order.

The API should:

1. Validate the request.
    
2. Perform required business operations.
    
3. Persist the order reliably.
    
4. Return an appropriate response.
    
5. Process non-critical work, such as notifications, asynchronously.
    

Use Kafka or another durable messaging system for appropriate background workflows where delivery guarantees and persistence are required.

### **Important interview point**

A database connection pool of 100 does not mean that 10,000 requests can all execute database queries simultaneously. Requests may wait for available connections.

You must load-test the complete system and measure:

- Throughput (requests per second).
    
- p95 and p99 latency.
    
- Error rate.
    
- CPU and memory.
    
- Thread pool utilization.
    
- Database pool utilization.
    

**Interview answer:**

"I would first identify the workload and performance requirements. Then I would use load balancing and horizontal scaling, optimize database queries, use connection pooling and caching, and move suitable background tasks to asynchronous processing. I would also configure rate limits and timeouts, then validate the architecture through load testing and monitoring."

# **9. Why can OutOfMemoryError happen even when Garbage Collection is enabled?**

Garbage Collection does not guarantee that the JVM will always have enough memory.

GC can reclaim only objects that are no longer reachable.

If the application continues retaining objects, GC cannot free that memory.

### **Common reasons**

1. Memory leak: unnecessary references remain reachable.
    
2. Large object creation: application creates huge arrays or collections.
    
3. Unbounded cache: cache grows continuously.
    
4. Insufficient heap: workload exceeds allocated heap capacity.
    
5. Metaspace exhaustion: excessive class metadata.
    
6. Direct memory exhaustion: native buffers consume too much memory.
    
7. Too many threads: native thread stacks consume memory.
    

Example:

```
public class Cache {

    private static final List<byte[]> CACHE =
            new ArrayList<>();

    public static void addData() {
        CACHE.add(new byte[10 * 1024 * 1024]);
    }
}
```

The static collection retains every array. GC cannot collect them while they remain referenced.

### **How to fix it**

- Find and remove unnecessary references.
    
- Add cache eviction policies.
    
- Process large files in batches.
    
- Monitor heap and native memory.
    
- Configure JVM memory based on workload.
    
- Investigate thread count and direct buffers.
    

**Interview answer:**

"Garbage Collection only reclaims unreachable objects. If the application continuously retains objects through static collections, unbounded caches or ThreadLocal references, those objects cannot be collected. OutOfMemoryError can also occur because of insufficient heap, Metaspace, direct memory or native-thread resources."

# **10. How would you investigate unusually long GC pauses?**

Long GC pauses can make an application unresponsive because application threads may be stopped during certain GC operations.

### **Investigation steps**

**Step 1: Enable GC logging**

For Java 17/21:

```
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

**Step 2: Analyze the logs**

Look for:

- Pause duration.
    
- Frequency of GC events.
    
- Full GC occurrences.
    
- Heap occupancy before and after GC.
    
- Allocation rate.
    
- Young and old generation behavior.
    

**Step 3: Capture JVM information**

```
jcmd <pid> GC.heap_info
```

```
jcmd <pid> JFR.start duration=60s filename=recording.jfr
```

Analyze the JFR recording using Java Mission Control.

**Step 4: Identify the cause**

|Problem|Possible solution|
|---|---|
|High object allocation|Reduce unnecessary object creation|
|Large retained heap|Investigate memory retention|
|Frequent Full GC|Analyze old-generation pressure|
|Large heap and pause duration|Evaluate collector and heap configuration|
|Large batch processing|Process data in smaller batches|

**Interview answer:**

"I would first analyze GC logs to understand pause duration, frequency and heap occupancy. Then I would use JFR and Java Mission Control to inspect allocation patterns and GC behavior. Based on the findings, I would reduce unnecessary allocations, investigate retained objects or evaluate GC configuration. I would not change GC settings blindly."

# **11. What happens if equals() and hashCode() are implemented incorrectly?**

The `equals()` and `hashCode()` methods are important when objects are used as keys in HashMap or elements in HashSet.

### **Contract**

If two objects are equal according to `equals()`, they must have the same hash code.

However, two objects having the same hash code does not mean they must be equal.

### **Example of incorrect implementation**

```
class Employee {

    private int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee)) {
            return false;
        }

        Employee other = (Employee) obj;
        return this.id == other.id;
    }

    // Incorrect: hashCode not overridden
}
```

Now:

```
Set<Employee> employees = new HashSet<>();

employees.add(new Employee(101));

System.out.println(
    employees.contains(new Employee(101))
);
```

This can return `false` because equal objects may produce different identity-based hash codes.

### **Correct implementation**

```
import java.util.Objects;

class Employee {

    private final int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee other)) {
            return false;
        }

        return id == other.id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

**Interview answer:**

"If equals and hashCode are implemented inconsistently, HashMap and HashSet may not find logically equal objects correctly. For example, contains() or get() can fail even when an equivalent object exists. Therefore, whenever we override equals(), we should also override hashCode() according to the Java contract."

# **12. Why can an ArrayList become a performance problem with a large dataset?**

`ArrayList` uses a dynamically resizable array internally.

It is efficient for indexed access but can become expensive for certain operations.

|Operation|Typical complexity|
|---|---|
|Get by index|O(1)|
|Add at end|Amortized O(1)|
|Insert at beginning|O(n)|
|Remove from middle|O(n)|
|Search by value|O(n)|

### **Example**

```
List<Integer> numbers = new ArrayList<>();

numbers.add(100);
numbers.add(200);
numbers.add(300);
```

If you insert at index 0:

```
numbers.add(0, 50);
```

Existing elements must shift to make room.

### **Problems with large datasets**

- High memory consumption.
    
- Expensive resizing and copying.
    
- Slow searching with linear scans.
    
- Expensive insertion/removal near the beginning or middle.
    
- Loading millions of database records into memory.
    

### **Solutions**

- Use pagination for database queries.
    
- Process records in batches.
    
- Use a HashSet for frequent membership checks.
    
- Use ArrayDeque for queue-like operations.
    
- Choose the appropriate data structure based on the operation.
    

**Interview answer:**

"ArrayList is good for indexed access, but insertion or deletion in the middle requires shifting elements. Searching is also O(n). With very large datasets, memory consumption and resizing can become concerns. I would use pagination, batch processing or a more appropriate collection depending on the use case."

# **13. When would you use volatile instead of synchronized?**

Use `volatile` when multiple threads share a variable and you need visibility of updates, but do not need compound atomic operations or mutual exclusion.

Example:

```
class Service {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {
        while (running) {
            // Work
        }
    }
}
```

Use `synchronized` when multiple operations must execute as one protected critical section.

```
class Counter {

    private int count;

    public synchronized void increment() {
        count++;
    }
}
```

### **Comparison**

|Scenario|Appropriate choice|
|---|---|
|Shared shutdown flag|`volatile`|
|Simple visibility requirement|`volatile`|
|Incrementing a shared counter|`synchronized` or AtomicInteger|
|Updating multiple related fields consistently|`synchronized` or a suitable lock|
|Protecting a critical section|`synchronized`|

**Interview answer:**

"I use volatile for simple shared state, such as a shutdown flag, where visibility is required but compound operations are not involved. I use synchronized when multiple operations must be protected together and mutual exclusion is required."

# **14. How would you make a Java API thread-safe?**

First, identify whether the API uses shared mutable state.

A Spring singleton bean is shared by multiple request-handling threads. Therefore, mutable instance fields in singleton services need special attention.

### **Unsafe example**

```
@Service
public class OrderService {

    private int requestCount = 0;

    public int processOrder() {
        return ++requestCount;
    }
}
```

Multiple requests can update `requestCount` concurrently, resulting in a race condition.

### **Safer version**

```
@Service
public class OrderService {

    private final AtomicInteger requestCount =
            new AtomicInteger(0);

    public int processOrder() {
        return requestCount.incrementAndGet();
    }
}
```

### **Other approaches**

1. Prefer stateless service classes.
    
2. Keep request-specific data in local variables.
    
3. Use immutable objects.
    
4. Use atomic variables for simple shared counters.
    
5. Use concurrent collections for shared maps.
    
6. Use synchronization or locks for compound state changes.
    
7. Use database transactions and appropriate locking for shared persistent data.
    
8. Avoid unsafe static mutable variables.
    

**Important Spring interview point:**

Spring singleton scope means one bean instance per Spring application context, not one instance per HTTP request. Multiple requests may execute methods on that same instance concurrently.

**Interview answer:**

"I would first avoid unnecessary shared mutable state and design services to be stateless. For shared counters, I can use AtomicInteger; for shared maps, ConcurrentHashMap; and for complex critical sections, synchronization or locks. For database updates, I would use transactions and appropriate optimistic or pessimistic locking."

# **15. What happens when an exception occurs inside an ExecutorService task?**

The behavior depends on how the task was submitted.

### **Case 1: submit() with Callable or Runnable**

When you use `submit()`, the task's exception is captured by the returned `Future`.

```
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<?> future = executor.submit(() -> {
    throw new RuntimeException("Task failed");
});
```

The exception is not normally thrown directly on the submitting thread.

You can observe it using:

```
try {
    future.get();
} catch (ExecutionException e) {
    System.out.println(e.getCause());
}
```

### **Case 2: execute()**

When you use `execute()`, an uncaught exception from a task can reach the worker thread's uncaught exception handling mechanism. The worker may terminate and the executor may replace it.

```
executor.execute(() -> {
    throw new RuntimeException("Failure");
});
```

### **Case 3: CompletableFuture**

Exceptions can be handled through:

```
CompletableFuture.supplyAsync(() -> {
    throw new RuntimeException("Failure");
}).exceptionally(ex -> {
    System.out.println(ex.getMessage());
    return "Fallback";
});
```

**Interview answer:**

"When a task submitted using submit() fails, its exception is captured in the Future and can be retrieved through get(), which throws ExecutionException. With execute(), an uncaught task exception can reach the worker thread's uncaught exception handler. Therefore, I explicitly handle task failures and monitor background task execution."

# **16. How would you prevent race conditions in a payment workflow?**

A race condition occurs when concurrent operations access or modify shared state and the final result depends on execution timing.

Payment workflows need additional protection because duplicate payment processing can result in financial inconsistencies.

### **Example problem**

Two requests arrive simultaneously for the same payment:

1. Request A checks that payment is pending.
    
2. Request B checks that payment is pending.
    
3. Both process the payment.
    
4. The customer may be charged twice.
    

### **Recommended solution**

**Payment protection flow**

1. **Idempotency key**
    
    Generate or accept a unique key for each payment request.
    
2. **Database unique constraint**
    
    Prevent duplicate payment records for the same business operation.
    
3. **Transaction and locking**
    
    Protect state transitions using database transactions and suitable locking.
    
4. **Payment provider idempotency**
    
    Send the same idempotency key to the payment provider if supported.
    
5. **Reconciliation**
    
    Verify uncertain payment outcomes with the provider rather than blindly charging again.
    

Example database constraint:

```
ALTER TABLE payments
ADD CONSTRAINT uk_payment_idempotency
UNIQUE (idempotency_key);
```

Example state transition:

```
UPDATE payments
SET status = 'PROCESSING'
WHERE id = ?
  AND status = 'PENDING';
```

Check the number of affected rows. Only the request that successfully changes the state should continue.

**Interview answer:**

"I would prevent duplicate payment processing using idempotency keys, database unique constraints and controlled payment state transitions. I would use transactions and appropriate locking to protect concurrent updates. I would also use the payment provider's idempotency support and reconciliation for uncertain outcomes. I would never rely only on Java synchronized because multiple application instances may process the same payment."

# **17. Why can creating too many threads actually make an application slower?**

Creating more threads does not always improve application performance.

Each thread consumes resources, and excessive threads can introduce additional overhead.

### **Main reasons**

1. **Context switching:** CPU spends time switching between threads.
    
2. **Memory consumption:** Each platform thread has its own stack.
    
3. **CPU contention:** Too many runnable threads compete for limited CPU cores.
    
4. **Lock contention:** More threads may compete for shared locks.
    
5. **Database connection exhaustion:** Threads may wait for limited DB connections.
    
6. **Scheduling overhead:** Operating system spends more resources managing threads.
    

### **Example**

```
ExecutorService executor =
        Executors.newFixedThreadPool(1000);
```

Using 1,000 threads does not automatically make an application faster.

A better approach is to configure thread pools based on workload and available resources.

### **CPU-bound vs I/O-bound tasks**

|Workload|Consideration|
|---|---|
|CPU-bound|Usually keep concurrency close to available CPU capacity|
|I/O-bound|More concurrent tasks may be useful because tasks spend time waiting|
|Mixed workload|Separate executors may help isolate different workloads|

**Interview answer:**

"Too many threads can cause excessive context switching, memory consumption, lock contention and resource exhaustion. I would identify whether the workload is CPU-bound or I/O-bound, configure appropriate thread pools and use load testing to determine the optimal concurrency level."

# **18. How would you investigate an API that is fast normally but extremely slow during peak traffic?**

This is a common production performance scenario.

The API might respond in 100 milliseconds normally but take 5–10 seconds during peak traffic.

### **Investigation process**

**Step 1: Compare response-time percentiles**

Check:

- p50: Median response time.
    
- p95: 95% of requests complete within this time.
    
- p99: 99% of requests complete within this time.
    

For example:

|Metric|Normal traffic|Peak traffic|
|---|---|---|
|p50|100 ms|200 ms|
|p95|200 ms|4 sec|
|p99|300 ms|9 sec|

This suggests that a subset of requests becomes extremely slow under load.

**Step 2: Check application thread pools**

Are all request-processing threads busy?

Check thread dumps for:

- BLOCKED threads.
    
- WAITING threads.
    
- Long-running operations.
    
- Excessive queued tasks.
    

**Step 3: Check database performance**

Look for:

- Connection pool exhaustion.
    
- Slow SQL queries.
    
- Missing indexes.
    
- Lock waits.
    
- N+1 queries.
    
- Excessive database connections.
    

**Step 4: Check external dependencies**

An external service might be responding slowly during peak traffic.

Configure:

- Connection timeouts.
    
- Response timeouts.
    
- Bounded retries.
    
- Circuit breakers where appropriate.
    

**Step 5: Check JVM metrics**

- Heap utilization.
    
- GC pause time.
    
- CPU utilization.
    
- Thread count.
    
- Allocation rate.
    

**Step 6: Perform load testing**

Use tools such as JMeter or Gatling to reproduce peak traffic.

[Java Monitoring Tools | Datadog](https://images.openai.com/static-rsc-4/WecRhEcxmSoyWxqMo1jiQEAt1dF8Iu6aEK4s9HbXI3MFq9l0pO_pPhTxy4JCHjmamBx9vbN_DUzp8v-8BeehSBKtUvrITmDTXVVa4OPwCKjnrg8r_Bx7WrnYUWNRAcW3QIKMB3wLEvxjxkDcx0c1MZfYhzSAlbFfISOg1H3Y8Yc?purpose=inline)

[datadoghq.com](https://www.datadoghq.com/apm/java-monitoring-tools/?utm_source=chatgpt.com)

**Interview answer:**

"I would compare response-time percentiles under normal and peak traffic. Then I would inspect thread pool utilization, database connection pool metrics, slow SQL queries, external API latency and GC behavior. I would use distributed tracing to identify which component contributes most to the delay and reproduce the issue through load testing."

# **19. Your application suddenly starts consuming 90% memory. What would you check first?**

First, I would determine whether the 90% memory usage refers to JVM heap or total process/container memory.

This distinction is important.

### **Investigation checklist**

|What to check|Why|
|---|---|
|Heap usage|Determines whether Java objects consume memory|
|Post-GC heap usage|Helps identify retained objects|
|GC frequency|Identifies excessive allocation or memory pressure|
|Thread count|Too many threads consume native memory|
|Direct buffers|Can consume off-heap memory|
|Metaspace|Stores class metadata|
|Recent deployments|New code may introduce memory problems|
|Traffic and batch jobs|Sudden workload increases can raise memory usage|

### **First commands**

Check heap information:

```
jcmd <pid> GC.heap_info
```

Check GC behavior:

```
jstat -gcutil <pid> 1000
```

Capture a heap dump when appropriate:

```
jcmd <pid> GC.heap_dump /logs/heapdump.hprof
```

Analyze it with Eclipse MAT.

### **Example scenario**

Suppose your application memory is increasing because an in-memory collection stores every request:

```
private static final List<String> requests =
        new ArrayList<>();

public void process(String request) {
    requests.add(request);
}
```

If this collection never removes old entries, memory usage can grow continuously.

### **Important distinction**

High memory usage alone does not prove a memory leak. The application may be using memory efficiently for caching or may have a legitimately large workload.

**Interview answer:**

"First, I would identify whether the memory usage is JVM heap or total process memory. I would check heap utilization, post-GC memory, GC logs, thread count and direct memory. If heap usage keeps increasing after garbage collection, I would capture a heap dump and analyze retained objects using Eclipse MAT. I would also check recent deployments, traffic changes and batch jobs."

# **20. You have 10 minutes to debug a production Java performance issue. What's your first move?**

This question tests your troubleshooting approach, not just your Java knowledge.

The most important thing is to avoid random changes.

### **My 10-minute investigation plan**

# **10 minutes**

1. **Minute 0–2: Understand the impact**
    
    - Is the whole application slow?
        
    - Is only one API affected?
        
    - When did the problem start?
        
    - Did a deployment or traffic spike occur?
        
    - Check monitoring dashboards and error rates.
        
    
2. **Minute 2–4: Check resource utilization**
    
    - CPU and memory.
        
    - JVM heap and GC.
        
    - Thread count.
        
    - Database connection pool.
        
    - Request queue length.
        
    
3. **Minute 4–6: Capture diagnostic information**
    
    - Application logs.
        
    - Thread dump.
        
    - GC logs.
        
    - Slow query information.
        
    - Distributed traces.
        
    
4. **Minute 6–8: Identify the bottleneck**
    
    Determine whether the problem is caused by database access, external API latency, thread contention, GC or resource exhaustion.
    
5. **Minute 8–10: Mitigate and communicate**
    
    If possible, apply a safe mitigation such as rolling back a problematic deployment, reducing excessive traffic or disabling a non-critical expensive operation. Continue root-cause analysis.
    

### **Useful commands**

```
jcmd <pid> Thread.print
```

```
jcmd <pid> GC.heap_info
```

```
jstat -gcutil <pid> 1000
```

For Linux:

```
top -H -p <pid>
```

**Interview answer:**

"My first move would be to understand the impact and identify whether the issue affects the entire application or a specific API. I would check CPU, memory, GC, thread pools and database connection pools. Then I would capture thread dumps and inspect logs or traces to locate the bottleneck. If necessary, I would apply a safe mitigation such as rolling back a recent deployment before continuing the root-cause investigation."