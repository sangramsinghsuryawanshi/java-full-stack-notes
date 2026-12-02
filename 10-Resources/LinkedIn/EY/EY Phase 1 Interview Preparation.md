## **1. What is the difference between HashMap and ConcurrentHashMap?**

Both are implementations of the `Map` interface, but they differ in thread safety and concurrency behavior.

|Feature|HashMap|ConcurrentHashMap|
|---|---|---|
|Thread-safe|No|Yes, for individual operations|
|Multiple threads|Requires external synchronization for shared mutation|Supports concurrent access|
|Null key|Allows one null key|Does not allow null keys|
|Null values|Allows multiple null values|Does not allow null values|
|Performance|Good for single-threaded use|Designed for concurrent access|
|Iteration|Fail-fast on a best-effort basis|Weakly consistent iterator|
|Locking|No built-in synchronization|Fine-grained coordination; not one global lock for every operation|

### **HashMap example**

```
Map<Integer, String> map = new HashMap<>();

map.put(1, "Amit");
map.put(2, "Rahul");

System.out.println(map.get(1));
```

This is suitable when the map is not being concurrently modified by multiple threads.

### **ConcurrentHashMap example**

```
Map<Integer, String> map = new ConcurrentHashMap<>();

map.put(1, "Amit");
map.put(2, "Rahul");

System.out.println(map.get(1));
```

It is designed for situations where multiple threads access and modify the same map.

### **How does ConcurrentHashMap work internally?**

In modern Java (Java 8 and later):

1. It uses an array of buckets.
    
2. Multiple threads can access different buckets concurrently.
    
3. It uses CAS (Compare-And-Swap) in some operations.
    
4. It uses synchronization at the bucket/bin level when needed for updates.
    
5. It uses volatile-related memory visibility mechanisms.
    
6. It can convert heavily collided bins into tree structures under suitable conditions.
    

Unlike older Java 7 implementations, Java 8 ConcurrentHashMap does not use fixed segments as its primary locking structure.

### **Real-world Spring Boot example**

Imagine multiple requests updating a shared in-memory counter:

```
private final Map<String, Integer> counters =
        new ConcurrentHashMap<>();

public void increment(String key) {
    counters.merge(key, 1, Integer::sum);
}
```

`merge()` performs the update atomically for that key.

**Important:** This doesn't make every multi-step workflow atomic. For example, separate `get()` and `put()` calls can still race. Use atomic methods such as `compute()`, `merge()` or `putIfAbsent()` when appropriate.

**Interview-ready answer:**

HashMap is not thread-safe, whereas ConcurrentHashMap is designed for concurrent access. ConcurrentHashMap allows multiple threads to read and update the map safely using CAS and fine-grained synchronization rather than locking the entire map for every operation. It also doesn't allow null keys or null values.

## **2. Explain Java Memory Management and different JVM memory areas.**

Java memory management is handled mainly by the JVM.

When a Java application runs, the JVM allocates memory for objects, method execution, class metadata and thread execution.

**JVM memory architecture**

**Shared across threads**

**Heap**

Objects and arrays; managed by Garbage Collection.

**Method Area / Metaspace**

Class metadata, method information and runtime constant pool.

**Per-thread memory**

**Java Stack**

Stack frames, local variables, method calls and intermediate results.

**PC Register**

Address of the current JVM instruction for each thread.

**Native Method Stack**

Supports execution of native methods.

### **A. Heap memory**

- Stores objects and arrays.
    
- Shared among application threads.
    
- Managed by Garbage Collection.
    
- Usually the largest JVM memory area.
    

Example:

```
Employee employee = new Employee(1, "Amit");
```

The `Employee` object is allocated on the heap. The local reference variable's storage depends on where it is declared.

The heap is commonly discussed in terms of:

|Area|Purpose|
|---|---|
|Young Generation|Holds newly allocated objects|
|Eden|Initial allocation area in generational collectors|
|Survivor spaces|Hold objects that survive young collections|
|Old Generation|Holds longer-lived objects|

These are traditional generational heap concepts; the exact layout depends on the selected garbage collector.

### **B. Stack memory**

- Each Java thread has its own JVM stack.
    
- Stores method stack frames.
    
- Each frame contains local variables, operand stack and method-related information.
    
- Frames are created when methods are called and removed when they return.
    

Example:

```
public void calculate() {
    int a = 10;
    int b = 20;

    int result = a + b;
}
```

The local primitive variables are stored in the method's stack frame in the JVM's abstract execution model.

### **C. Method Area / Metaspace**

The JVM specification defines the Method Area as a logical runtime memory area.

In HotSpot JVM:

- Class metadata is stored in Metaspace.
    
- Metaspace uses native memory rather than the Java heap.
    
- It stores class metadata, method information and related runtime structures.
    
- It can grow as classes are loaded.
    

**Important:** Metaspace replaced PermGen in Java 8.

### **D. PC Register**

Each JVM thread has its own PC (Program Counter) register.

It keeps track of the current JVM instruction being executed by that thread. We'll cover this in Question 3.

### **E. Native Method Stack**

Supports execution of native methods, typically written in languages such as C or C++ through JNI.

### **Important JVM memory errors**

|Error|Meaning|
|---|---|
|`OutOfMemoryError: Java heap space`|Heap allocation cannot be satisfied|
|`OutOfMemoryError: Metaspace`|Metaspace limit or available native memory exhausted|
|`StackOverflowError`|Thread stack depth exceeds its limit|
|`OutOfMemoryError: unable to create native thread`|JVM or OS cannot create another native thread|

**Interview-ready answer:**

Java memory is managed by the JVM. The main runtime memory areas include Heap, JVM Stack, Method Area, PC Register and Native Method Stack. Heap stores objects and is managed by Garbage Collection, while each thread has its own stack and PC Register. In HotSpot, class metadata is stored in native-memory-based Metaspace.

## **3. What is the PC Register in Java?**

PC stands for **Program Counter Register**.

It is a small memory area maintained separately for each JVM thread. It keeps track of the current JVM instruction being executed by that thread.

### **Why do we need it?**

Java applications can execute multiple threads simultaneously. Each thread needs to know where it should continue execution after being paused or switched out by the thread scheduler.

The PC Register helps the JVM track the execution position of each thread.

### **Example**

```
public class PCDemo {

    public static void main(String[] args) {
        System.out.println("Step 1");

        int a = 10;
        int b = 20;

        int result = a + b;

        System.out.println(result);
    }
}
```

As the thread executes the method, its PC Register tracks the current JVM instruction.

### **Important points**

1. Each JVM thread has its own PC Register.
    
2. It tracks the current instruction for that thread.
    
3. It is part of the JVM runtime data areas.
    
4. When a thread executes a native method, the PC Register's value is undefined according to the JVM specification.
    

**Interview-ready answer:**

The PC Register is a per-thread JVM memory area that stores the address of the current JVM instruction being executed. It helps the JVM track thread execution, especially when multiple threads are running. For native methods, its value is undefined.

## **4. Explain String Pool vs Heap memory.**

First, understand that the String Pool is not a separate memory area from the heap in modern Java.

The String Pool, also called the String Intern Pool, is a special pool of canonical String references maintained by the JVM. In modern Java, interned strings are stored in the heap.

|String Pool|General Heap|
|---|---|
|Maintains canonical String instances|Stores Java objects and arrays|
|Reuses interned strings|Allows separate object instances|
|Used by string literals and `intern()`|Used by normal object allocation|
|Part of heap in modern Java|Main object storage area|

### **Example**

```
public class StringDemo {

    public static void main(String[] args) {

        String s1 = "hello";
        String s2 = "hello";

        String s3 = new String("hello");

        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s1.equals(s3));
    }
}
```

**Output:**

```
true
false
true
```

Explanation:

- `s1` references the pooled String `"hello"`.
    
- `s2` references the same pooled String.
    
- `s3` references a separate String object created using `new`.
    
- The contents of all three strings are equal.
    

**Illustrative memory representation**

**String Pool (inside Heap)**

`"hello"` — one canonical String object

Referenced by s1 and s2

**General Heap**

`"hello"` — separate String object

Referenced by s3

### **Why is String Pool useful?**

It saves memory by reusing identical interned String objects instead of creating unnecessary duplicate objects.

**Interview-ready answer:**

The String Pool is a special mechanism for reusing canonical String instances. In modern Java, it is maintained within the heap. String literals are interned, whereas objects created explicitly with `new String()` are separate objects.

## **5. What happens when we use** `new String("hello")` **if** `"hello"` **already exists in the String Pool?**

Consider:

```
String s1 = "hello";
String s2 = new String("hello");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

**Output:**

```
false
true
```

### **Step-by-step explanation**

1. `String s1 = "hello";` references the canonical `"hello"` String in the pool.
    
2. `new String("hello")` explicitly creates a separate String object.
    
3. `s2` references this new object.
    
4. Both objects contain the same characters, but their references are different.
    

### **What happens if we call** `intern()`**?**

```
String s1 = "hello";

String s2 = new String("hello");

String s3 = s2.intern();

System.out.println(s1 == s2);
System.out.println(s1 == s3);
```

**Output:**

```
false
true
```

`intern()` returns the canonical pooled reference for that string content. If an equivalent string is already in the pool, it returns that existing reference.

**Interview-ready answer:**

When we use `new String("hello")`, Java creates a separate String object even if the same literal already exists in the String Pool. The reference is different, but the content is the same. Calling `intern()` returns the canonical pooled reference.

## **6. What is the difference between** `==` **and** `.equals()` **for String?**

This is a very frequently asked Core Java interview question.

|`==`|`.equals()`|
|---|---|
|Compares references|Compares content for String|
|Checks whether references point to the same object|Checks whether String contents are equal|
|Operator|Method|
|Can return false for equal String contents|Returns true for equal String contents|

### **Example 1: String literals**

```
String s1 = "Java";
String s2 = "Java";

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output:

```
true
true
```

Both references point to the same pooled String.

### **Example 2: Using new**

```
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output:

```
false
true
```

Both objects are separate, but their contents are identical.

### **Example 3: Comparing literal and new String**

```
String s1 = "Java";
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

Output:

```
false
true
```

**Interview-ready answer:**

The `==` operator compares object references, whereas `.equals()` compares the actual content of String objects. Since String overrides the equals method, two different String objects containing the same characters return true with `.equals()`.

## **7. What is the difference between ExecutorService and CompletableFuture?**

Both are used for asynchronous and concurrent programming, but they solve different problems.

- `ExecutorService` manages and executes tasks using threads.
    
- `CompletableFuture` represents an asynchronous computation whose result can be completed, retrieved and composed with other computations.
    

### **Comparison**

|Feature|ExecutorService|CompletableFuture|
|---|---|---|
|Main purpose|Execute and manage tasks|Manage asynchronous results|
|Introduced|Java 5|Java 8|
|Task submission|`submit()`, `execute()`|`supplyAsync()`, `runAsync()`|
|Result handling|`Future.get()`|`get()`, `join()`|
|Chaining|Not built in|`thenApply()`, `thenCompose()`|
|Combining tasks|Requires manual coordination|`thenCombine()`, `allOf()`|
|Exception handling|Usually try-catch around `get()`|`exceptionally()`, `handle()`|
|Thread management|Manages executor and thread pool|Uses an executor to run asynchronous stages|

### **A. ExecutorService example**

```
import java.util.concurrent.*;

public class ExecutorExample {

    public static void main(String[] args) throws Exception {

        ExecutorService executor =
                Executors.newFixedThreadPool(2);

        try {
            Future<Integer> future = executor.submit(() -> {
                System.out.println(
                        "Task: " + Thread.currentThread().getName()
                );

                return 100;
            });

            Integer result = future.get();

            System.out.println("Result: " + result);

        } finally {
            executor.shutdown();
        }
    }
}
```

**How it works:**

1. Creates a thread pool with two worker threads.
    
2. Submits a task using `submit()`.
    
3. Returns a `Future`.
    
4. `future.get()` waits until the task completes.
    
5. `shutdown()` stops accepting new tasks and allows submitted tasks to finish.
    

### **B. CompletableFuture example**

```
import java.util.concurrent.*;

public class CompletableFutureExample {

    public static void main(String[] args) {

        CompletableFuture<Integer> future =
                CompletableFuture.supplyAsync(() -> 100);

        CompletableFuture<Integer> result =
                future.thenApply(value -> value * 2);

        System.out.println(result.join());
    }
}
```

**Output:**

```
200
```

**How it works:**

1. `supplyAsync()` starts an asynchronous computation.
    
2. It returns a CompletableFuture.
    
3. `thenApply()` transforms the result when it becomes available.
    
4. `join()` waits for the final result.
    

### **C. Combining multiple asynchronous tasks**

This is one of the biggest advantages of CompletableFuture.

Imagine a Spring Boot application that needs customer information and order information from two different services.

```
CompletableFuture<String> customerFuture =
        CompletableFuture.supplyAsync(
                () -> "Customer: Amit"
        );

CompletableFuture<String> orderFuture =
        CompletableFuture.supplyAsync(
                () -> "Order: 101"
        );

CompletableFuture<String> finalResult =
        customerFuture.thenCombine(
                orderFuture,
                (customer, order) -> customer + " | " + order
        );

System.out.println(finalResult.join());
```

**Output:**

```
Customer: Amit | Order: 101
```

Both independent tasks can execute asynchronously, and `thenCombine()` combines their results.

### **Important CompletableFuture methods**

|Method|Purpose|
|---|---|
|`supplyAsync()`|Runs asynchronous task and returns a value|
|`runAsync()`|Runs asynchronous task without returning a value|
|`thenApply()`|Transforms the result|
|`thenAccept()`|Consumes the result|
|`thenRun()`|Executes an action without receiving the result|
|`thenCompose()`|Chains another asynchronous operation|
|`thenCombine()`|Combines two independent futures|
|`allOf()`|Waits for multiple futures to complete|
|`exceptionally()`|Handles an exception and provides a fallback|
|`handle()`|Handles success or failure and transforms the outcome|

### **When should we use each?**

**Use ExecutorService when:**

- You need explicit control over thread pools.
    
- You need to configure worker threads and queue capacity.
    
- You want to submit independent background tasks.
    
- You need explicit task lifecycle management.
    

**Use CompletableFuture when:**

- You need to chain asynchronous operations.
    
- You need to combine multiple API results.
    
- You need asynchronous exception handling.
    
- You want to avoid manually coordinating multiple Future objects.
    

**Interview-ready answer:**

ExecutorService is used to manage thread execution and submit tasks, whereas CompletableFuture is used to manage asynchronous computations and their results. ExecutorService provides Future objects, while CompletableFuture provides powerful chaining, combining and exception-handling methods. We can also use ExecutorService together with CompletableFuture by passing a custom executor.

## **8. Does CompletableFuture create its own thread pool? Which pool does it use by default?**

Important interview question

**Answer: No. CompletableFuture does not create its own dedicated thread pool by default.**

When we use asynchronous methods without specifying an executor, CompletableFuture generally uses the **ForkJoinPool.commonPool()**.

### **Example 1: Default thread pool**

```
CompletableFuture<Void> future =
        CompletableFuture.runAsync(() -> {

            System.out.println(
                    Thread.currentThread().getName()
            );

        });

future.join();
```

Typical output:

```
ForkJoinPool.commonPool-worker-1
```

The exact worker number may vary.

### **Example 2: Using a custom ExecutorService**

We can provide our own thread pool.

```
ExecutorService executor =
        Executors.newFixedThreadPool(3);

try {
    CompletableFuture<Integer> future =
            CompletableFuture.supplyAsync(() -> {

                System.out.println(
                        Thread.currentThread().getName()
                );

                return 100;

            }, executor);

    System.out.println(future.join());

} finally {
    executor.shutdown();
}
```

Here, CompletableFuture uses the executor we supplied instead of its default executor.

### **Example 3: thenApply() vs thenApplyAsync()**

This distinction is important.

```
CompletableFuture<Integer> future =
        CompletableFuture.supplyAsync(() -> 10);

future.thenApply(value -> value * 2);
```

`thenApply()` is not guaranteed to run on a separate thread. It may execute in the thread that completes the previous stage or another thread that completes the dependent stage.

Now consider:

```
future.thenApplyAsync(value -> value * 2);
```

`thenApplyAsync()` schedules the operation asynchronously using the default asynchronous execution facility, generally the common ForkJoin pool.

You can also specify a custom executor:

```
future.thenApplyAsync(
        value -> value * 2,
        executor
);
```

### **Comparison**

|Method|Execution behavior|
|---|---|
|`thenApply()`|May execute in the completing thread|
|`thenApplyAsync()`|Schedules asynchronous execution|
|`thenApplyAsync(fn, executor)`|Uses the supplied executor|
|`supplyAsync()`|Runs a supplier asynchronously|
|`runAsync()`|Runs a Runnable asynchronously|

### **Important Java 8 interview detail**

If the common ForkJoin pool does not support parallelism of at least two, CompletableFuture's default asynchronous execution facility may create a new thread for each task.

So, the most accurate interview answer is that the common ForkJoin pool is the default in normal configurations, not that every CompletableFuture always uses it.

### **Spring Boot backend example**

Suppose an API needs to retrieve customer details and order details independently.

```
@Service
public class DashboardService {

    private final Executor dashboardExecutor;

    public DashboardService(
            @Qualifier("dashboardExecutor")
            Executor dashboardExecutor) {
        this.dashboardExecutor = dashboardExecutor;
    }

    public CompletableFuture<String> getCustomer() {
        return CompletableFuture.supplyAsync(
                () -> "Customer details",
                dashboardExecutor
        );
    }

    public CompletableFuture<String> getOrders() {
        return CompletableFuture.supplyAsync(
                () -> "Order details",
                dashboardExecutor
        );
    }
}
```

You can configure the executor using Spring:

```
@Configuration
public class AsyncConfig {

    @Bean("dashboardExecutor")
    public Executor dashboardExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("dashboard-");

        executor.initialize();

        return executor;
    }
}
```

This gives the application explicit control over thread resources instead of relying on the shared common pool.

**Production note:** Configure timeouts, queue limits, rejection handling and exception handling according to workload. A custom pool alone does not guarantee that an asynchronous operation is safe or reliable.

**Interview-ready answer:**

CompletableFuture does not create its own thread pool by default. Its asynchronous methods generally use `ForkJoinPool.commonPool()`. However, we can provide a custom ExecutorService or Spring-managed executor to control thread-pool size and execution. Non-async methods such as `thenApply()` may execute in the thread that completes the previous stage.

# **Part 1: Fund transfer system design**

## **9. Design a fund transfer system capable of handling millions of transactions**

### **A. Requirements**

**Functional requirements**

1. Transfer money from Account A to Account B.
    
2. Check account balance.
    
3. Debit the source account.
    
4. Credit the destination account.
    
5. Maintain transaction history.
    
6. Support transaction status tracking.
    
7. Prevent duplicate transfers.
    
8. Handle failures and retries.
    

**Non-functional requirements**

- High availability.
    
- Data consistency.
    
- Scalability.
    
- Security.
    
- Auditability.
    
- Fault tolerance.
    
- Low response time.
    
- Reliable message processing.
    

### **B. High-level architecture**

**Client / Mobile Banking Application**

**API Gateway**

Authentication · Rate limiting · Routing

**Fund Transfer Service**

Validation · Idempotency · Transfer orchestration

**Account Service**

Balance and account status

**Transaction Service**

Transfer records and history

**Relational Database**

Accounts · Ledger · Transfers

**Kafka**

Transfer events · Notifications

**Notification Service**

SMS · Email · Push notifications

This is a logical architecture. In a real implementation, the account and ledger ownership boundaries must be carefully defined; multiple services should not directly modify the same database tables.

### **C. Transfer flow**

Suppose Account A transfers ₹5,000 to Account B.

1. Client sends a transfer request.
    
2. API Gateway authenticates and routes it.
    
3. Fund Transfer Service validates the request.
    
4. Idempotency key is checked.
    
5. Source and destination accounts are validated.
    
6. The ledger records the debit and credit consistently.
    
7. Transfer status is updated.
    
8. An event is published to Kafka.
    
9. Notification Service sends confirmation.
    

### **D. Database design**

Possible core tables:

**accounts**

|Column|Description|
|---|---|
|account_id|Unique account ID|
|customer_id|Account owner|
|balance|Available balance, if maintained|
|status|ACTIVE / BLOCKED|

**transfers**

|Column|Description|
|---|---|
|transfer_id|Unique transfer ID|
|idempotency_key|Duplicate request prevention|
|source_account|Account A|
|destination_account|Account B|
|amount|Transfer amount|
|status|PENDING / COMPLETED / FAILED|

**ledger****_****entries**

|Column|Description|
|---|---|
|entry_id|Unique entry ID|
|transfer_id|Related transfer|
|account_id|Affected account|
|entry_type|DEBIT / CREDIT|
|amount|Amount|
|created_at|Entry timestamp|

A double-entry ledger should record equal and opposite entries for a successful transfer. The ledger is the financial source of truth; a balance column can be maintained as a controlled projection.

### **E. How would you scale it?**

- Run multiple stateless Spring Boot service instances.
    
- Use a load balancer.
    
- Partition Kafka topics.
    
- Use database indexing and suitable partitioning strategies.
    
- Use connection pooling.
    
- Use asynchronous processing for notifications and non-critical work.
    
- Monitor latency, throughput, errors and Kafka consumer lag.
    
- Apply backpressure and rate limiting.
    

**Interview-ready answer:**

I would design the fund transfer system using Spring Boot microservices, a relational database for financial records, Kafka for asynchronous event processing and an API Gateway for routing and security. The most important requirement is financial consistency. I would use atomic database transactions within the ledger boundary, idempotency keys to prevent duplicate requests, and reliable event publishing using the transactional outbox pattern. For scalability, I would use stateless service instances, database optimization and Kafka partitions.

## **10. What happens if Account A is debited but Account B's credit fails?**

This is one of the most important financial system design questions.

Suppose:

- Account A has ₹20,000.
    
- Account B has ₹10,000.
    
- Transfer amount is ₹5,000.
    
- Account A is debited successfully.
    
- Account B's credit operation fails.
    

The system must not leave the money in an inconsistent state.

### **Approach 1: Single database transaction**

If both accounts and their ledger entries belong to the same database transaction boundary, use a database transaction.

```
@Transactional
public void transfer(Long sourceId,
                     Long destinationId,
                     BigDecimal amount) {

    Account source = accountRepository.findByIdForUpdate(sourceId)
            .orElseThrow();

    Account destination =
            accountRepository.findByIdForUpdate(destinationId)
                    .orElseThrow();

    if (source.getBalance().compareTo(amount) < 0) {
        throw new InsufficientFundsException();
    }

    source.debit(amount);
    destination.credit(amount);

    accountRepository.save(source);
    accountRepository.save(destination);
}
```

If the credit operation throws a runtime exception, the transaction rolls back both updates.

The repository query could use pessimistic locking:

```
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT a FROM Account a WHERE a.id = :id")
Optional<Account> findByIdForUpdate(@Param("id") Long id);
```

For transfers involving two accounts, acquire locks in a consistent order, such as ascending account ID, to reduce deadlock risk.

### **Approach 2: Different microservices and databases**

If Account A and Account B are owned by different services and separate databases, a normal `@Transactional` annotation cannot provide one atomic transaction across both databases.

Use a distributed transaction strategy such as Saga.

Possible flow:

1. Debit Account A.
    
2. Publish a debit-success event.
    
3. Credit Account B.
    
4. If credit succeeds, complete the transfer.
    
5. If credit fails permanently, initiate a compensating credit to Account A.
    

**Important:** Do not simply retry the debit or credit without idempotency. That can create duplicate financial operations.

**Interview-ready answer:**

If both accounts are in the same database transaction boundary, I would use a single ACID transaction so both updates commit or roll back together. If they belong to separate microservices and databases, I would use the Saga pattern with compensating transactions. I would also make each operation idempotent to ensure retries cannot duplicate debits or credits.

## **11. How would you prevent duplicate transactions if the user clicks multiple times?**

This problem is called **duplicate request processing**.

For example, a user clicks Transfer twice because the application is slow. Without protection, the backend might process the same ₹5,000 transfer twice.

### **Solution: Idempotency key**

An idempotency key is a unique identifier generated for one logical transfer request.

Example request:

```
POST /api/v1/transfers
Idempotency-Key: 7f8a9b2c-1234-4567
Content-Type: application/json
```

```
{
  "sourceAccount": 101,
  "destinationAccount": 202,
  "amount": 5000
}
```

### **Backend flow**

1. Client generates an idempotency key for the transfer.
    
2. Backend checks whether the key already exists.
    
3. If it exists and the request is completed, return the previously stored result.
    
4. If it is being processed, return its current status.
    
5. If it is new, create a transfer record and process it.
    
6. Store the final result against the same key.
    

### **Database protection**

Create a unique constraint:

```
ALTER TABLE transfers
ADD CONSTRAINT uk_idempotency_key
UNIQUE (idempotency_key);
```

This prevents two concurrent requests with the same key from creating two transfer records.

Also store a request fingerprint or relevant request fields. If the same key is reused with a different amount or destination account, reject it rather than returning an unrelated previous result.

### **Java example**

```
public TransferResponse transfer(
        TransferRequest request,
        String idempotencyKey) {

    return transferRepository.findByIdempotencyKey(idempotencyKey)
            .map(Transfer::toResponse)
            .orElseGet(() -> processNewTransfer(
                    request, idempotencyKey));
}
```

This is only an illustrative outline. In production, the check and creation must be protected by a database transaction and unique constraint to handle simultaneous requests safely.

**Interview-ready answer:**

I would implement idempotency using a unique idempotency key generated by the client for each logical transfer. The backend stores this key with the transaction and enforces a database unique constraint. If the same request is received again, the backend returns the existing transaction result instead of processing another debit or credit.

## **12. How would you ensure transactions for an account are processed in order?**

Suppose Account A has these transactions:

1. Deposit ₹5,000.
    
2. Withdraw ₹2,000.
    
3. Transfer ₹1,000.
    

If the withdrawal is processed before the deposit, the result might be incorrect.

### **Solution 1: Database locking**

Use row-level locking when processing account updates.

```
SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;
```

This locks the account row until the transaction completes.

Another option is optimistic locking with JPA:

```
@Version
private Long version;
```

If two transactions update the same account concurrently, the version check detects a conflicting update. The application can retry safely where appropriate.

### **Solution 2: Kafka partitioning**

Use the account ID as the Kafka message key.

```
kafkaTemplate.send(
        "account-transactions",
        accountId.toString(),
        transactionEvent
);
```

All messages with the same key are routed to the same partition under a stable partitioning configuration.

Kafka preserves order within a partition.

### **Important distinction**

Kafka ordering does not automatically guarantee that:

- Consumers finish processing in order if they use multiple concurrent workers.
    
- Database transactions commit in the same order.
    
- Events from different topics are globally ordered.
    

For strict per-account processing, process records sequentially within each partition, or implement account-level serialization and version checks at the database boundary.

**Interview-ready answer:**

I would use account ID as the Kafka message key so all transactions for an account go to the same partition. Kafka preserves ordering within a partition. On the consumer side, I would process records sequentially for that account and use database locking or optimistic versioning to protect account updates.

## **13. How would Kafka partitions help with ordering?**

A Kafka topic is divided into multiple partitions.

Each partition is an ordered sequence of records. Kafka guarantees ordering within one partition, not across the entire topic.

**Example: account-based partitioning**

**Kafka topic: account-transactions**

**Partition 0**

Account A – Deposit

Account A – Withdraw

Account A – Transfer

**Partition 1**

Account B – Deposit

Account B – Transfer

Illustrative assignment: different account keys may map to different partitions.

### **How does it work?**

1. Producer sends an event with account ID as the key.
    
2. Kafka's partitioner determines the destination partition.
    
3. All records for the same key go to the same partition under the same partitioning configuration.
    
4. Consumer reads records in partition order.
    
5. Transactions for different partitions can be processed concurrently.
    

### **Java example**

```
kafkaTemplate.send(
        "account-transactions",
        accountId.toString(),
        transactionEvent
);
```

### **Why is this useful?**

- Maintains per-account event ordering.
    
- Supports parallel processing across different accounts.
    
- Improves scalability.
    
- Reduces the need for global ordering.
    

**Important interview point:** Increasing the number of partitions can change key-to-partition mapping for future messages. If strict long-term per-account ordering is required, plan partition expansion carefully.

**Interview-ready answer:**

Kafka partitions provide ordering at the partition level. By using account ID as the message key, all events for the same account are routed to the same partition. This allows us to process one account's events in order while processing different accounts in parallel.

## **14. Which design would you use to avoid duplicate transactions and ensure correct processing?**

I would combine several techniques rather than depend on a single solution.

### **Recommended design**

|Requirement|Design|
|---|---|
|Duplicate API requests|Idempotency key|
|Duplicate database records|Unique constraints|
|Atomic financial updates|Database transaction|
|Reliable event publishing|Transactional Outbox|
|Duplicate Kafka delivery|Idempotent consumer|
|Account-level ordering|Account ID as Kafka key|
|Concurrent balance updates|Pessimistic or optimistic locking|
|Audit trail|Immutable double-entry ledger|

### **Transactional Outbox pattern**

A common problem:

1. The database transaction commits.
    
2. The application tries to publish an event to Kafka.
    
3. Kafka is unavailable.
    
4. The database has been updated, but the event is missing.
    

The Outbox pattern solves this by saving the business change and event record in the same database transaction.

**Transactional Outbox flow**

**Fund Transfer Service**

**One database transaction**

Update ledger / transfer

Insert outbox event

**Outbox Publisher**

Reads unpublished events and publishes to Kafka

**Kafka → Consumers**

The outbox publisher may publish the same event more than once if it crashes after publishing but before marking the event as published. Therefore, consumers must also be idempotent.

### **Consumer-side duplicate protection**

A consumer can maintain a table of processed event IDs with a unique constraint.

```
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP
);
```

The consumer inserts the event ID and performs its business update in the same database transaction. If the event ID already exists, it skips the duplicate.

**Interview-ready answer:**

I would use idempotency keys at the API level, unique database constraints, ACID transactions for ledger updates, the transactional outbox pattern for reliable Kafka publishing, and idempotent consumers. For ordering, I would partition messages using account ID. Together, these mechanisms provide reliable processing without relying on exactly-once delivery across the entire distributed system.

## **15. Explain how the Saga pattern can be used for fund transfer.**

The Saga pattern is used to manage a business transaction that spans multiple microservices and databases.

Instead of using one distributed database transaction, Saga divides the business process into smaller local transactions.

Each local transaction commits independently.

If a later step fails, the system executes a compensating transaction to reverse the business effect of earlier successful steps.

### **Example: Account A transfers ₹5,000 to Account B**

**Forward transactions:**

1. Debit ₹5,000 from Account A.
    
2. Credit ₹5,000 to Account B.
    
3. Mark transfer as completed.
    

**If Account B credit fails:**

4. Initiate a compensation to refund ₹5,000 to Account A.
    
5. Mark transfer as reversed or failed after the refund succeeds.
    

### **Saga transaction flow**

**Start transfer**

**T1: Debit Account A**

Success

**T2: Credit Account B**

Failure

**C1: Compensate – Refund Account A**

**Transfer marked REVERSED**

### **Important Saga concepts**

- **Local transaction:** A database transaction within one service.
    
- **Compensating transaction:** A business operation that reverses a previous successful operation.
    
- **Orchestration:** A central coordinator decides the next step.
    
- **Choreography:** Services react to events and trigger the next step.
    

**Important:** Compensation is not the same as a database rollback. The original debit may already be committed. A refund is a new financial transaction, recorded in the ledger.

**Interview-ready answer:**

Saga manages distributed transactions through a sequence of local transactions. In fund transfer, the source account is debited first and the destination account is credited next. If the credit fails permanently, a compensating transaction refunds the source account. Each step must be idempotent, retryable and auditable.

## **16. Explain the architecture and flow of a Saga-based fund transfer system.**

There are two common Saga implementation approaches:

1. Choreography-based Saga.
    
2. Orchestration-based Saga.
    

### **A. Orchestration-based Saga**

A central Saga Orchestrator manages the transfer workflow.

**Architecture:**

**API Gateway**

**Saga Orchestrator**

Maintains workflow state and coordinates steps

**Account A Service**

Debit account

**Account B Service**

Credit account

**Account A DB**

**Account B DB**

**Kafka**

Events and commands between services

### **B. Complete transfer flow**

Suppose Account A transfers ₹5,000 to Account B.

|Step|Service|Operation|Status|
|---|---|---|---|
|1|API Gateway|Receives request|Started|
|2|Saga Orchestrator|Creates Saga|Pending|
|3|Account A|Debit ₹5,000|Success|
|4|Orchestrator|Receives debit result|Continue|
|5|Account B|Credit ₹5,000|Success|
|6|Orchestrator|Updates transfer|Completed|

If Account B credit fails:

|Step|Operation|Status|
|---|---|---|
|1|Account A debit|Already successful|
|2|Account B credit|Failed|
|3|Orchestrator requests refund|Started|
|4|Account A compensation|Successful|
|5|Saga|Reversed|

### **C. Choreography-based Saga**

In choreography, there is no central orchestrator controlling every step.

Services communicate through events.

Example:

```
TransferRequested
       |
       v
Account A Service
       |
       v
AccountDebited
       |
       v
Account B Service
       |
       v
AccountCredited
       |
       v
TransferCompleted
```

If Account B fails:

```
AccountCreditFailed
       |
       v
Account A Service
       |
       v
RefundAccountA
       |
       v
TransferReversed
```

### **Orchestration vs Choreography**

|Orchestration|Choreography|
|---|---|
|Central coordinator|No central coordinator|
|Easier to understand complex workflows|Services react to events|
|Workflow logic in orchestrator|Workflow logic distributed across services|
|Centralized workflow visibility|Can be harder to trace|
|Coordinator can become a dependency|Event dependencies can become complex|

**My recommendation for a complex fund transfer workflow:** Orchestration is often easier to manage because transaction status, retries and compensations are centrally coordinated. It still requires durable workflow state and reliable event handling.

**Interview-ready answer:**

I would use an orchestration-based Saga for a complex fund transfer system. The orchestrator starts the transfer, requests debit from Account A, then credit to Account B, and marks the transaction completed. If the credit fails permanently, it triggers a compensating refund. Every step would have a unique operation ID, persistent status, retry handling and idempotency.

## **17. Which database would you choose and why?**

For a financial fund transfer system, I would choose a relational database such as **PostgreSQL** or **MySQL** as the primary financial data store.

### **Why PostgreSQL?**

1. ACID transactions.
    
2. Strong consistency.
    
3. Foreign key constraints.
    
4. Unique constraints.
    
5. Row-level locking.
    
6. Transaction isolation levels.
    
7. Indexing and query optimization.
    
8. Reliable transactional data management.
    

### **Example**

Consider a transfer of ₹5,000.

```
BEGIN;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101
  AND balance >= 5000;

-- Application must verify exactly one row was updated.

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 202;

-- Insert the corresponding ledger entries
-- and transfer record in this transaction.

COMMIT;
```

If any operation fails, the application rolls back the transaction.

In production, also verify that both accounts are valid and active, use appropriate locking or concurrency control, and record balanced ledger entries.

### **PostgreSQL vs MySQL**

|Feature|PostgreSQL|MySQL|
|---|---|---|
|ACID transactions|Yes|Yes, with InnoDB|
|Row-level locking|Yes|Yes, with InnoDB|
|JSON support|Strong JSONB support|JSON support|
|Complex queries|Strong capabilities|Strong capabilities|
|Indexing|Many index types|Multiple index types|
|Financial transactions|Suitable|Suitable|

### **What about NoSQL?**

I would not choose a NoSQL database as the sole authoritative ledger store simply because the system needs high throughput.

NoSQL may be useful for:

- Caching.
    
- Read models.
    
- Analytics.
    
- High-volume event storage.
    
- Non-critical data.
    

**Interview-ready answer:**

I would choose PostgreSQL or MySQL for the primary financial ledger because both provide ACID transactions, constraints, locking and consistency. I would use Kafka for event streaming and potentially Redis for caching, but the relational database would remain the authoritative financial record.

## **18. How do microservices communicate with each other?**

Microservices commonly communicate through two approaches.

### **A. Synchronous communication**

The caller sends a request and waits for a response.

Examples:

- REST API.
    
- gRPC.
    
- HTTP-based service clients.
    

**Example:**

```
Order Service
      |
      | HTTP Request
      v
Payment Service
      |
      | HTTP Response
      v
Order Service
```

Spring Boot example:

```
ResponseEntity<PaymentResponse> response =
        restTemplate.postForEntity(
                paymentServiceUrl,
                request,
                PaymentResponse.class
        );
```

`RestTemplate` is a legacy synchronous client; for newer Spring applications, WebClient or supported declarative HTTP clients are common alternatives.

### **B. Asynchronous communication**

The producer publishes a message or event without waiting for the consumer to complete processing.

Examples:

- Apache Kafka.
    
- RabbitMQ.
    
- Cloud messaging services.
    

**Example:**

```
Order Service
      |
      | Publish OrderCreated
      v
     Kafka
      |
      v
Notification Service
```

### **Comparison**

|Synchronous|Asynchronous|
|---|---|
|Request-response|Event/message-based|
|Caller waits|Producer need not wait for processing|
|More direct response|Eventual processing|
|Tighter runtime dependency|Looser runtime coupling|
|Timeout handling important|Retry and duplicate handling important|

**Interview-ready answer:**

Microservices communicate synchronously using REST or gRPC, and asynchronously using Kafka or RabbitMQ. I use synchronous communication when an immediate response is required and asynchronous messaging when services need to process events independently.

## **19. When would you use REST vs Kafka?**

This is a frequently asked microservices interview question.

### **Use REST when:**

1. Immediate response is required.
    
2. One service needs data from another service.
    
3. The operation is request-response based.
    
4. The user is waiting for the result.
    

Example: Fetch customer profile.

```
Customer API → Customer Service → Response
```

### **Use Kafka when:**

1. Services need asynchronous communication.
    
2. Events should be distributed to multiple consumers.
    
3. High-volume event processing is required.
    
4. Consumers may process messages independently.
    
5. Events need to be retained and replayed.
    

Example: When a transfer is completed, publish an event.

```
Transfer Service
       |
       v
  Kafka Topic
   /    |     \
  v     v      v
Email  Audit  Analytics
```

### **REST vs Kafka comparison**

|REST|Kafka|
|---|---|
|Request-response|Event streaming|
|Usually immediate response|Asynchronous processing|
|Caller depends on service availability|Producer and consumer are more decoupled|
|No built-in message retention|Messages retained according to topic configuration|
|HTTP|Distributed event streaming platform|
|Good for queries and commands|Good for event distribution|

### **Practical example**

Suppose a user transfers ₹5,000.

- REST: Client requests transfer and receives its current status.
    
- Kafka: Transfer service publishes `TransferCompleted`.
    
- Notification service consumes the event and sends an SMS.
    
- Audit service consumes the event and records an audit entry.
    

**Important:** Don't use Kafka just because an application has microservices. For simple request-response operations, REST may be easier and more appropriate.

**Interview-ready answer:**

I use REST when an immediate response is required, such as fetching account details or validating a request. I use Kafka when services need asynchronous communication, event distribution or independent processing, such as notifications, audit events and transaction updates.

## **20. How would you handle cascading failures in microservices?**

A cascading failure happens when one failing service causes other dependent services to fail.

### **Example**

```
Order Service
      |
      v
Payment Service  <--- Slow or unavailable
      |
      v
Bank Service
```

If the Bank Service becomes slow:

- Payment Service requests remain pending.
    
- Payment Service thread pools get exhausted.
    
- Order Service requests start timing out.
    
- Other services may also become overloaded.
    

### **Solutions**

**1. Timeout**

Don't let a service wait indefinitely for another service.

Example: Configure a suitable connection timeout and response timeout.

**2. Circuit Breaker**

Stops repeatedly calling an unhealthy service.

Circuit breaker states:

**CLOSED**

Requests are allowed

Failure threshold reached

**OPEN**

Requests are rejected temporarily

After configured wait duration

**HALF-OPEN**

Allows limited test requests

Success can close the circuit; repeated failure opens it again.

**3. Retry with exponential backoff**

Retry transient failures with increasing delays and jitter.

For example:

```
Attempt 1 → Wait 1 second
Attempt 2 → Wait 2 seconds
Attempt 3 → Wait 4 seconds
```

Avoid retrying permanent failures or retrying without limits. Never blindly retry a financial operation without idempotency protection.

**4. Bulkhead pattern**

Separates resources so that failure in one dependency doesn't exhaust all application threads.

For example, use separate thread pools for payment calls and notification calls.

**5. Rate limiting**

Limits incoming requests to protect downstream services.

**6. Fallback**

Return a safe alternative where possible. For a payment or transfer, never return a false success simply because the downstream service is unavailable. Return a pending or unknown status and reconcile.

### **Spring Boot example using Resilience4j**

Illustrative configuration:

```
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public PaymentResponse makePayment(PaymentRequest request) {
    return paymentClient.processPayment(request);
}

public PaymentResponse paymentFallback(
        PaymentRequest request,
        Throwable exception) {

    return PaymentResponse.pending();
}
```

A real implementation must distinguish a genuinely failed payment from an uncertain outcome, such as a timeout after the bank has already processed the request.

**Interview-ready answer:**

I would prevent cascading failures using timeouts, circuit breakers, bounded retries with exponential backoff, bulkheads and rate limiting. I would also monitor service health and dependency latency. For financial operations, I would use idempotency and reconciliation to handle uncertain outcomes safely.

## **21. How would you process 1 lakh messages per second in Kafka?**

Advanced system design

1 lakh messages per second means **100,000 messages per second**.

This is a high-throughput distributed messaging requirement. We need to design the entire producer, broker, network, consumer and downstream database pipeline.

### **A. High-level architecture**

**Multiple Producers**

Java / Spring Boot services

**Kafka Cluster**

Multiple brokers · Partitioned topics · Replication

**Partition 0**

**Partition 1**

**Partition 2**

**Consumer Group**

Multiple consumer instances

**Downstream Processing**

Database · Cache · Other services

### **B. Producer optimization**

Use:

1. Asynchronous message sending.
    
2. Batching.
    
3. Compression.
    
4. Appropriate producer buffer sizes.
    
5. Suitable acknowledgements and retries.
    
6. Efficient serialization.
    

Example configuration:

```
bootstrap.servers=broker1:9092,broker2:9092,broker3:9092

batch.size=65536
linger.ms=5
compression.type=lz4

acks=all
enable.idempotence=true
```

These are illustrative starting values, not universal production settings. Benchmark with your actual message sizes, latency targets and cluster hardware.

### **C. Partitioning strategy**

Partitions allow Kafka to distribute work across brokers and consumers.

For example:

|Partition|Consumer|Work|
|---|---|---|
|P0|Consumer 1|Messages|
|P1|Consumer 2|Messages|
|P2|Consumer 3|Messages|
|P3|Consumer 4|Messages|

More partitions can increase parallelism, but they also increase broker metadata, file handles, replication and operational overhead.

The correct partition count must be determined by benchmarking.

### **D. Consumer optimization**

- Increase consumer instances up to the number of assigned partitions.
    
- Process messages efficiently.
    
- Tune fetch and polling settings.
    
- Use batching where possible.
    
- Avoid slow synchronous downstream calls.
    
- Monitor consumer lag.
    
- Commit offsets only after successful processing according to the chosen delivery strategy.
    

For financial processing, consumer concurrency must also respect account-level ordering and database consistency.

### **E. Database optimization**

Kafka might handle the incoming event rate, but the database may become the bottleneck.

Consider:

- Batch inserts and updates.
    
- Suitable indexes.
    
- Connection-pool tuning.
    
- Database partitioning where justified.
    
- Avoiding unnecessary queries.
    
- Separating high-volume analytics from transactional writes.
    
- Backpressure when downstream capacity is exceeded.
    

### **F. Reliability**

|Challenge|Solution|
|---|---|
|Producer failure|Retry and idempotent producer|
|Broker failure|Replication and leader election|
|Consumer failure|Rebalancing and offset management|
|Duplicate events|Idempotent consumer|
|Slow consumer|Monitor lag and scale processing|
|Database bottleneck|Batching and backpressure|
|Poison message|Bounded retry and DLQ|

### **G. How do you calculate throughput?**

Suppose:

- 10 partitions.
    
- Each partition can sustain 10,000 messages per second under a particular benchmark.
    
- The consumers and brokers can sustain that rate.
    

Then theoretical aggregate throughput:

\[ 10 \times 10,000 = 100,000 \]

Illustrative arithmetic only. Actual throughput depends on message size, replication, broker resources, network, producer configuration, consumer processing and downstream systems.

### **H. How would you verify the design?**

I would run a load test and measure:

- Producer throughput.
    
- Consumer throughput.
    
- End-to-end processing latency.
    
- p95 and p99 latency.
    
- Consumer lag.
    
- Broker CPU and disk utilization.
    
- Network bandwidth.
    
- Replication lag.
    
- Database throughput and connection usage.
    
- Error and retry rates.
    

**Interview-ready answer:**

To process 100,000 messages per second, I would use a multi-broker Kafka cluster with appropriately partitioned topics, multiple producers and horizontally scaled consumer groups. I would optimize producer batching, compression and asynchronous sending, then tune consumer parallelism and batch processing. I would also benchmark the database and downstream services because Kafka throughput alone is not enough. Finally, I would monitor consumer lag, latency, broker health and failures while ensuring idempotent processing and required ordering guarantees.


# **Part 1: Spring Framework**

## **22. Explain the flow of Spring MVC from request to response.**

Spring MVC follows the **Model-View-Controller (MVC)** design pattern. It handles incoming HTTP requests and returns appropriate HTTP responses.

The most important component in Spring MVC is the `DispatcherServlet`, also known as the Front Controller.

### **Spring MVC architecture**

**1. Client**

Browser / Postman / Frontend

**2. DispatcherServlet**

Front Controller

**3. HandlerMapping**

Finds the matching controller method

**4. HandlerAdapter**

Invokes the selected handler

**5. Controller**

Receives request and calls Service

**6. Service → Repository → Database**

**7. Response processing**

HttpMessageConverter / ViewResolver

**8. HTTP Response to Client**

### **Step-by-step explanation**

**Step 1: Client sends an HTTP request**

Example:

```
GET /api/employees/101
```

The request can come from a browser, frontend application or Postman.

**Step 2: DispatcherServlet receives the request**

The DispatcherServlet acts as the Front Controller.

It receives incoming requests and coordinates the request-processing flow.

**Step 3: HandlerMapping identifies the controller**

HandlerMapping determines which controller method should handle the incoming request.

For example:

```
@GetMapping("/api/employees/{id}")
public EmployeeDto getEmployee(@PathVariable Long id) {
    return employeeService.getEmployee(id);
}
```

**Step 4: HandlerAdapter invokes the controller**

The HandlerAdapter invokes the selected controller method using the appropriate handler mechanism.

**Step 5: Controller calls Service**

The controller receives the request and delegates business logic to the service layer.

```
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    private final EmployeeService employeeService;

    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }

    @GetMapping("/{id}")
    public EmployeeDto getEmployee(@PathVariable Long id) {
        return employeeService.getEmployee(id);
    }
}
```

**Step 6: Service calls Repository**

The service handles business logic and calls the repository to retrieve data.

```
@Service
public class EmployeeService {

    private final EmployeeRepository employeeRepository;

    public EmployeeService(EmployeeRepository employeeRepository) {
        this.employeeRepository = employeeRepository;
    }

    public EmployeeDto getEmployee(Long id) {
        Employee employee = employeeRepository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("Employee not found"));

        return new EmployeeDto(
                employee.getId(),
                employee.getName()
        );
    }
}
```

**Step 7: Response processing**

The response is converted into the appropriate format.

For REST APIs:

- `HttpMessageConverter` converts Java objects into JSON or other HTTP response formats.
    
- Jackson is commonly used for JSON serialization.
    

For traditional MVC applications:

- `ViewResolver` resolves the view name to a view such as a Thymeleaf template.

**Step 8: Response returns to the client**

Example:

```
{
  "id": 101,
  "name": "Amit"
}
```

The client receives the HTTP response, commonly with status `200 OK`.

### **Important interview follow-up**

**Q: What is the difference between DispatcherServlet and HandlerMapping?**

- DispatcherServlet: Front Controller that coordinates request processing.
    
- HandlerMapping: Identifies the controller or handler method for a request.
    

**Interview-ready answer:**

Spring MVC follows the Front Controller pattern. When a client sends an HTTP request, DispatcherServlet receives it and uses HandlerMapping to identify the appropriate controller. HandlerAdapter invokes that controller method. The controller calls the service layer, which interacts with the repository and database. Finally, the response is processed using HttpMessageConverter for REST APIs or ViewResolver for traditional MVC applications and returned to the client.

## **23. What is the N+1 problem in Hibernate/JPA and how would you solve it?**

The N+1 problem occurs when Hibernate executes one query to retrieve a collection of parent records and then executes additional queries to retrieve related records for each parent.

This can significantly affect application performance.

### **Example scenario**

Suppose we have two entities:

- Department
    
- Employee
    

One department can have multiple employees.

**Database relationship**

**Department**

id, department_name

One-to-Many relationship

**Employee**

id, name, department_id

### **Example entity mapping**

```
@Entity
public class Department {

    @Id
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department",
               fetch = FetchType.LAZY)
    private List<Employee> employees;
}
```

```
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    private Department department;
}
```

### **How does the N+1 problem happen?**

Suppose we retrieve 100 departments.

```
List<Department> departments =
        departmentRepository.findAll();
```

Hibernate may execute:

**Query 1: Retrieve all departments**

```
SELECT * FROM department;
```

Then, when the application accesses employees for each department:

```
for (Department department : departments) {
    System.out.println(department.getEmployees().size());
}
```

Hibernate may execute one additional query for every department:

```
SELECT * FROM employee WHERE department_id = 1;

SELECT * FROM employee WHERE department_id = 2;

SELECT * FROM employee WHERE department_id = 3;
```

For 100 departments:

- 1 query to retrieve departments.
    
- 100 queries to retrieve employees.
    

101 queries

This is the N+1 problem.

### **How can we solve it?**

There are several approaches.

**Solution 1: JOIN FETCH**

Retrieve departments and employees together using JPQL.

```
@Query("""
    SELECT DISTINCT d
    FROM Department d
    LEFT JOIN FETCH d.employees
    """)
List<Department> findAllWithEmployees();
```

This fetches the departments and their employees through a join.

**Solution 2: EntityGraph**

Use `@EntityGraph` to specify the associations that should be fetched.

```
@EntityGraph(attributePaths = {"employees"})
@Query("SELECT d FROM Department d")
List<Department> findAllWithEmployees();
```

**Solution 3: Batch fetching**

Configure Hibernate to fetch related entities in batches instead of executing one query per parent.

```
spring.jpa.properties.hibernate.default_batch_fetch_size=50
```

You can also configure `@BatchSize` on an entity or collection.

**Solution 4: DTO projection**

If the API only needs selected fields, retrieve exactly those fields instead of loading complete entities and their relationships.

```
@Query("""
    SELECT new com.example.dto.EmployeeDto(
        e.id, e.name, d.name
    )
    FROM Employee e
    JOIN e.department d
    """)
List<EmployeeDto> findEmployeeDetails();
```

### **Comparison**

|Solution|When to use|
|---|---|
|JOIN FETCH|Need parent and related entities together|
|EntityGraph|Need flexible fetch configuration|
|Batch fetching|Need to reduce repeated association queries|
|DTO projection|Need only selected response fields|

### **Important interview follow-ups**

**Q: Is changing LAZY to EAGER a solution?**

No. Changing everything to EAGER can load unnecessary data and create additional performance problems.

**Q: Does JOIN FETCH always solve the problem?**

It can solve N+1 for the fetched association, but joining multiple collection relationships can cause duplicate rows and Cartesian-product-like result expansion. Pagination with collection fetch joins also needs special care.

**Q: How do you identify N+1?**

- Enable Hibernate SQL logging in development.
    
- Use database query monitoring.
    
- Use APM and tracing tools.
    
- Count SQL statements during integration tests.
    
- Inspect query execution time.
    

**Interview-ready answer:**

The N+1 problem occurs when Hibernate executes one query to fetch parent records and then additional queries for each parent's associated records. For example, retrieving 100 departments and accessing their employees may execute 101 queries. I can solve this using JOIN FETCH, EntityGraph, batch fetching or DTO projections, depending on the use case.

# **Part 2: Security**

## **24. What is the difference and relationship between OAuth 2.0, JWT and OpenID Connect?**

This is an important security interview question because these three technologies are related but serve different purposes.

First, understand their individual roles:

|Technology|Purpose|
|---|---|
|OAuth 2.0|Authorization framework|
|JWT|Token format|
|OpenID Connect (OIDC)|Authentication layer built on OAuth 2.0|

### **A. OAuth 2.0**

OAuth 2.0 is an authorization framework.

It allows an application to access protected resources on behalf of a user without sharing the user's password with that application.

**Example:**

You use a third-party application and allow it to access selected information from your Google account.

The application receives an access token with permitted scopes rather than your Google password.

Common OAuth 2.0 roles:

1. Resource Owner – User.
    
2. Client – Application requesting access.
    
3. Authorization Server – Issues tokens.
    
4. Resource Server – Hosts protected APIs.
    

### **B. JWT (JSON Web Token)**

JWT is a compact token format used to transmit claims between parties.

A JWT can be used as an access token, but OAuth 2.0 does not require access tokens to be JWTs. They may also be opaque tokens.

Example:

```
xxxxx.yyyyy.zzzzz
```

JWT contains three parts:

- Header
    
- Payload
    
- Signature
    

We'll examine the structure in Question 25.

### **C. OpenID Connect (OIDC)**

OpenID Connect is an identity layer built on top of OAuth 2.0.

It provides authentication information about the user.

For example:

- Who is the user?
    
- What is their identity?
    
- What is their email address?
    
- Has their identity been authenticated by the identity provider?
    

OIDC commonly uses an ID token, which is a JWT.

### **How are they related?**

**OAuth 2.0**

Authorization framework

**Access Token**

May be JWT or opaque

**OpenID Connect**

Authentication layer

**ID Token**

JWT containing identity claims

### **Practical example**

Suppose a user logs into your application using Google.

1. Your application redirects the user to Google's authorization server.
    
2. The user authenticates.
    
3. Google returns tokens according to the OIDC flow.
    
4. The application validates the ID token to establish the user's identity.
    
5. An access token can authorize access to protected resources within the granted scopes.
    

### **Important differences**

|OAuth 2.0|JWT|OIDC|
|---|---|---|
|Authorization framework|Token format|Authentication protocol|
|Controls delegated access|Carries claims|Establishes user identity|
|Defines authorization flows|Defines token structure|Defines ID token and identity claims|
|Does not require JWT|Can be used independently|Uses OAuth 2.0 mechanisms|

**Interview-ready answer:**

OAuth 2.0 is an authorization framework that allows applications to access protected resources. JWT is a token format that can carry claims and is commonly used for access tokens. OpenID Connect is an authentication layer built on OAuth 2.0 that provides information about the authenticated user. In short, OAuth handles authorization, OIDC handles authentication, and JWT is one possible token format.

## **25. Explain JWT structure and JWT authentication/validation flow.**

JWT stands for **JSON Web Token**.

It is a compact, URL-safe format used to transmit claims between parties.

JWT is commonly used in Spring Boot applications for stateless API authentication.

### **A. JWT structure**

A JWT consists of three parts separated by dots.

## **JWT structure**

**1. Header**

Algorithm and token type

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**2. Payload**

Claims / user information

```
{
  "sub": "101",
  "role": "USER",
  "exp": 1790000000
}
```

**3. Signature**

Verifies integrity and authenticity

```
HMACSHA256(
  base64Url(header) + "." +
  base64Url(payload),
  secret
)
```

The complete token looks like:

```
header.payload.signature
```

### **B. Explanation of three parts**

**1. Header**

Contains information about the token type and signing algorithm.

Example:

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**2. Payload**

Contains claims about the user or token.

Common claims:

|Claim|Meaning|
|---|---|
|`sub`|Subject / user identity|
|`iss`|Token issuer|
|`aud`|Intended audience|
|`exp`|Expiration time|
|`iat`|Issued-at time|
|`nbf`|Not valid before|
|`jti`|Unique token identifier|

**Important:** JWT payload is normally Base64URL-encoded, not encrypted. Do not store passwords, secrets or sensitive personal information in it.

**3. Signature**

The signature protects token integrity.

For example, with HMAC-SHA256:

```
HMACSHA256(
    base64Url(header) + "." +
    base64Url(payload),
    secretKey
)
```

If someone modifies the payload, the signature validation fails.

### **C. JWT authentication flow in Spring Boot**

**1. User sends login credentials**

**2. Spring Security authenticates user**

AuthenticationManager / AuthenticationProvider

**3. JWT is generated and returned**

**4. Client sends JWT in future requests**

Authorization: Bearer token

**5. JWT validation**

Signature, expiration, issuer, audience and other required claims

**6. SecurityContext is populated**

**7. Authorization check and API execution**

### **Step-by-step authentication flow**

**Step 1: User login**

```
POST /api/auth/login
```

```
{
  "username": "amit",
  "password": "password123"
}
```

**Step 2: Spring Security authenticates the user**

The authentication process typically uses:

- AuthenticationManager.
    
- AuthenticationProvider.
    
- UserDetailsService.
    
- PasswordEncoder.
    

The password is checked against the stored password hash.

**Step 3: JWT generation**

After successful authentication, the server creates a signed token and returns it to the client.

**Step 4: Client sends the token**

For subsequent API requests:

```
GET /api/employees
Authorization: Bearer eyJhbGciOi...
```

**Step 5: JWT validation**

A Spring Security resource server or JWT authentication filter validates the token.

It should verify:

- Signature.
    
- Expiration.
    
- Issuer.
    
- Audience, when required.
    
- Not-before claim, when present.
    
- Required claims and permitted algorithms.
    

**Step 6: Authentication context**

After successful validation, Spring Security establishes the authenticated principal and authorities in the SecurityContext.

**Step 7: Authorization**

Spring Security checks whether the user has permission to access the requested endpoint.

For example:

```
@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/admin/users")
public List<UserDto> getUsers() {
    return userService.getAllUsers();
}
```

Only a user with the appropriate authority can access the endpoint.

### **Important interview follow-ups**

**Q: Is JWT encrypted?**

Not by default. A signed JWT protects integrity, but its payload can normally be decoded. JWE is a separate encrypted JWT format.

**Q: What happens if the JWT expires?**

The API should reject it, usually with an HTTP `401 Unauthorized`. The client may need to authenticate again or use a valid refresh-token flow.

**Q: Where should JWT signing keys be stored?**

Use secure configuration or a secrets-management solution, not hardcoded source code or a public repository.

**Q: Is JWT completely stateless?**

JWT validation can be stateless, but applications may still maintain server-side information for refresh tokens, revocation, logout, sessions or account status.

**Interview-ready answer:**

JWT consists of three parts: Header, Payload and Signature. After successful login, the server generates a signed JWT and sends it to the client. The client sends it in the Authorization Bearer header for subsequent requests. Spring Security validates the signature and required claims, establishes the authenticated user in the SecurityContext, and checks authorization before allowing access to the API.

# **Part 3: AWS**

## **26. What is the difference between EC2, ECS and Lambda?**

These are three AWS compute services, but they provide different deployment and execution models.

[Anup Maharjan — Software Engineer | AWS & Serverless](https://images.openai.com/static-rsc-4/Xb3kTXSOhC1rB21Vxy-x1dHxOx4oEzNvIkXd29kIsqFfDmpK-PmCqaECKpuppBlm5PGZyVnBYv5MMMXf6xKMEv1srttLTo7wRDNhMgLR_3TAcVD-Ukkafe8_1EZTeGuypA7dYJLbi5jc7FIJ0WEsN9dvLXOU_zEL6sOn_3f7wmU?purpose=inline)

**Amazon EC2**

Virtual machines in the cloud. You manage the operating system, runtime, application and server configuration.

[Cloud Icons | Amazon Elastic Container Service](https://images.openai.com/static-rsc-4/w1qdMQfvOlNZyVcZMy4NlCLj8-i3GcHhK9gtcukzN95vBe0ITrNeshxJW9VhWVjfMwan7KpEb08EsiF_v7NBtZ8YdzKmRkeK5YiOofdUAofo-dQmgXiGpaaumIcSM3-qrvxKoF-3kKF8j5WKwOapuuaaLYxRV0o69tBrWFJ6Q9M?purpose=inline)

**Amazon ECS**

Container orchestration service that manages and runs containerized applications.

[Purposing datasets - Rekognition](https://images.openai.com/static-rsc-4/TsdX-vr3l8nb5zDZLc9h-xsJwjpoR5YmsmNF_6CyazMIxkqa8AzkBmFexFw6jdwA-3aSBPBTBRzKfflTcY2M_GIjdwxQ6-919dCmccaUWoSl3J_o1WFEssn19yUeVyqzSRGE29aHntao_uKDg1LYTw_tQR6U5TgzGA6QWp0G4kQ?purpose=inline)

**AWS Lambda**

Serverless compute service that runs code in response to events without requiring you to manage servers.

### **Comparison**

|Feature|EC2|ECS|Lambda|
|---|---|---|---|
|Type|Virtual machine|Container orchestration|Serverless compute|
|Server management|You manage it|Depends on launch type|AWS manages infrastructure|
|Deployment|VM/application deployment|Container images|Function package/container image|
|Scaling|Auto Scaling|Service auto scaling|Automatic invocation scaling within quotas|
|Best suited for|Full server control|Containerized microservices|Event-driven tasks|
|Pricing|Instance usage|Underlying compute resources|Requests and execution duration|

### **A. EC2 example**

Suppose you have a Spring Boot application.

You can:

1. Launch an EC2 instance.
    
2. Install Java.
    
3. Install required dependencies.
    
4. Copy your Spring Boot JAR.
    
5. Configure environment variables.
    
6. Run the application.
    
7. Configure networking and monitoring.
    

```
java -jar employee-service.jar
```

### **B. ECS example**

Suppose you have multiple Spring Boot microservices packaged as Docker images.

You can:

1. Build Docker images.
    
2. Push images to Amazon ECR.
    
3. Create ECS task definitions.
    
4. Deploy ECS services.
    
5. Configure load balancing.
    
6. Configure scaling.
    

ECS supports:

- EC2 launch type.
    
- Fargate launch type.
    

Fargate lets you run containers without managing the underlying EC2 instances.

### **C. Lambda example**

Suppose you need to process an S3 file upload event.

1. User uploads a file to S3.
    
2. S3 triggers a Lambda function.
    
3. Lambda processes the file.
    
4. The result is saved in a database or another service.
    

### **Which one would you choose for Spring Boot microservices?**

|Scenario|Suitable service|
|---|---|
|Need full server control|EC2|
|Need containerized Spring Boot microservices|ECS|
|Need serverless event processing|Lambda|
|Need containers without managing servers|ECS with Fargate|

**Interview-ready answer:**

EC2 provides virtual machines where we manage the operating system and application runtime. ECS is a container orchestration service used to deploy and scale Docker containers. Lambda is a serverless compute service that executes code in response to events without requiring server management. For containerized Spring Boot microservices, I would consider ECS with Fargate when I want to avoid managing EC2 instances.

## **27. How do you monitor applications in AWS?**

AWS provides several monitoring and observability services.

The primary service is **Amazon CloudWatch**.

[Aws Cloudwatch PNG Logo — Download Free Transparent Logo](https://images.openai.com/static-rsc-4/XqfVDZBcUnbm8_lzhkb1beisiWeUjqAthnEuiTSpKszydZv7OCi7pIkjMDvaqXOETbK4pIX4cR3iiQlbQOQvbB-ZD7TqydthH7zNKAmCXvz_Rp38_rSb8RrwGHDn3JvkPfMvuV9UpsV4kE9N1nug93as64x-794A3VPZC9z7dDc?purpose=inline)

**Amazon CloudWatch**

Collects metrics, logs and events, provides dashboards and triggers alarms.

### **Important AWS monitoring services**

|Service|Purpose|
|---|---|
|CloudWatch Metrics|CPU, memory (when configured), network and custom metrics|
|CloudWatch Logs|Centralized application and service logs|
|CloudWatch Alarms|Alerts when defined thresholds are breached|
|AWS X-Ray|Distributed tracing|
|CloudTrail|Records AWS account API activity|
|AWS CloudWatch Dashboards|Visualizes application and infrastructure metrics|
|Amazon Managed Service for Prometheus|Monitoring with Prometheus metrics|
|Amazon Managed Grafana|Dashboards and observability visualization|

### **What should we monitor in a Spring Boot application?**

**1. Infrastructure metrics**

- CPU utilization.
    
- Memory utilization.
    
- Network traffic.
    
- Disk usage.
    
- Instance health.
    

**2. Application metrics**

- API response time.
    
- Request count.
    
- Error rate.
    
- JVM heap usage.
    
- Garbage collection.
    
- Thread pool usage.
    
- Database connection pool usage.
    

**3. Business metrics**

- Successful transactions.
    
- Failed transactions.
    
- Order processing time.
    
- Payment failures.
    
- Kafka consumer lag.
    

### **How can we monitor Spring Boot applications?**

Spring Boot provides Actuator endpoints.

Add the dependency:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Example configuration:

```
management.endpoints.web.exposure.include=health,info,metrics,prometheus
```

Useful endpoints:

```
/actuator/health
/actuator/metrics
/actuator/prometheus
```

Do not expose sensitive management endpoints publicly. Secure them and restrict access.

### **Example monitoring architecture**

**Spring Boot Microservices**

Actuator + Micrometer

**Metrics / Logs / Traces**

**CloudWatch**

Metrics & logs

**X-Ray**

Tracing

**Alarms**

Notifications

**Dashboard and alerts**

### **Real-world example**

Suppose a Spring Boot application suddenly starts responding slowly.

I would investigate:

1. CloudWatch CPU and memory metrics.
    
2. Application logs for exceptions.
    
3. API latency and error-rate metrics.
    
4. Database connection pool utilization.
    
5. JVM heap and garbage collection.
    
6. Distributed traces to identify slow downstream services.
    

If CPU utilization remains above a defined threshold, CloudWatch Alarms can notify the operations team through configured notification integrations.

**Interview-ready answer:**

I would use Amazon CloudWatch to monitor application and infrastructure metrics, centralized logs and alarms. For Spring Boot applications, I can use Spring Boot Actuator and Micrometer to expose health and application metrics. AWS X-Ray or OpenTelemetry-based tracing can help identify slow operations across microservices. CloudWatch dashboards and alarms help detect issues and notify the team.

## **28. Have you deployed microservices on AWS? Explain the deployment flow.**

This question is slightly different because the interviewer is asking about your actual hands-on experience.

Based on the experience you've previously shared, you have learned AWS concepts but have not established professional AWS deployment experience. So, **don't claim that you deployed production microservices on AWS if you haven't.**

You can give an honest answer while demonstrating that you understand the deployment process.

### **A. Typical Spring Boot microservices deployment architecture on AWS**

**Developer**

Pushes code to Git

**CI/CD Pipeline**

Jenkins / GitHub Actions

**Build and Test**

Maven + Unit / Integration Tests

**Docker Image**

Package Spring Boot microservice

**Amazon ECR**

Store container images

**Amazon ECS with Fargate**

Run and scale microservices

**Application Load Balancer**

Distributes incoming traffic

**Monitoring**

CloudWatch / X-Ray

### **B. Deployment steps**

**Step 1: Develop microservices**

For example:

- Customer Service.
    
- Order Service.
    
- Payment Service.
    

Each service has its own codebase or independently buildable module.

**Step 2: Build using Maven**

```
mvn clean package
```

This creates the executable Spring Boot JAR.

**Step 3: Create Docker image**

Example Dockerfile:

```
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Step 4: Push image to Amazon ECR**

Amazon ECR is a container image registry.

It stores the Docker images that ECS will deploy.

**Step 5: Deploy using Amazon ECS**

Create:

- ECS Cluster.
    
- Task Definition.
    
- ECS Service.
    
- Container configuration.
    
- CPU and memory limits.
    
- Environment variables and secrets.
    
- Health checks.
    

**Step 6: Configure networking and load balancing**

Use:

- VPC.
    
- Public and private subnets.
    
- Security Groups.
    
- Application Load Balancer.
    
- Target Groups.
    

Typically, public traffic reaches the load balancer, which routes requests to services running in private subnets.

**Step 7: Configure monitoring**

Use CloudWatch Logs, Metrics and Alarms.

**Step 8: Configure CI/CD**

Whenever code is merged into the deployment branch:

1. Pipeline checks out the code.
    
2. Maven builds the application.
    
3. Automated tests execute.
    
4. Docker image is created.
    
5. Image is pushed to ECR.
    
6. ECS service is updated to use the new task definition revision.
    
7. Deployment health is verified.
    
8. Rollback is initiated if the deployment is unhealthy, according to the deployment strategy.
    

### **C. How should you answer this question honestly?**

Recommended interview answer

I have not yet deployed microservices on AWS in a professional production environment, but I understand the deployment architecture and workflow.

For a Spring Boot microservices application, I would first build the services using Maven and package them into Docker images. I would push those images to Amazon ECR and deploy them using Amazon ECS with Fargate.

I would configure ECS task definitions, service scaling, networking, security groups and an Application Load Balancer. For monitoring, I would use Amazon CloudWatch for logs, metrics and alarms.

I would also configure a CI/CD pipeline using Jenkins or GitHub Actions to automate the build, testing, image creation and deployment process.

I am currently strengthening my practical knowledge of AWS deployment.

This answer is better than claiming production AWS experience you don't have. If you later complete a hands-on deployment project, you can update the answer with the actual services, configuration and challenges you handled.

# **Part 1: Database & Troubleshooting**

## **29. How would you identify and resolve a database bottleneck?**

A database bottleneck occurs when database operations become a major reason for an application's slow response time or reduced throughput.

For example, a Spring Boot API normally responds in 200 ms, but suddenly starts taking 5–10 seconds because database queries are slow.

### **Step 1: Identify the symptoms**

First, identify where the performance problem occurs.

Check:

- API response time.
    
- Database query execution time.
    
- CPU and memory utilization.
    
- Active database connections.
    
- Connection pool usage.
    
- Number of slow queries.
    
- Database locks and deadlocks.
    
- Number of concurrent requests.
    

### **Step 2: Check slow SQL queries**

Suppose this query is taking too long:

```
SELECT *
FROM employees
WHERE department_id = 10;
```

Use the database's query execution plan.

For PostgreSQL:

```
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 10;
```

For MySQL:

```
EXPLAIN
SELECT *
FROM employees
WHERE department_id = 10;
```

Check:

- Whether indexes are being used.
    
- Whether a full table scan is occurring.
    
- Number of rows examined.
    
- Join strategy.
    
- Sort operations.
    
- Actual execution time, where available.
    

### **Step 3: Check database indexes**

Suppose the application frequently searches employees by department ID.

```
CREATE INDEX idx_employee_department
ON employees(department_id);
```

An index can improve read performance for suitable queries.

However, indexes also consume storage and add overhead to inserts, updates and deletes. Don't create indexes without checking the query workload.

### **Step 4: Identify the N+1 problem**

Suppose Hibernate retrieves 100 departments and then executes an additional query for every department to retrieve employees.

Instead of 1 query, it may execute 101 queries.

Solutions include:

- JOIN FETCH.
    
- EntityGraph.
    
- Batch fetching.
    
- DTO projections.
    

### **Step 5: Check connection pool exhaustion**

Spring Boot commonly uses HikariCP as its JDBC connection pool.

For example:

```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
```

Monitor:

- Active connections.
    
- Idle connections.
    
- Pending connection requests.
    
- Connection acquisition time.
    
- Connection leaks.
    

Increasing the pool size blindly can overload the database. Consider total connections across all application instances.

### **Step 6: Optimize queries**

Instead of:

```
SELECT *
FROM employees;
```

Retrieve only the necessary columns:

```
SELECT id, name, salary
FROM employees;
```

Other optimizations:

- Use pagination.
    
- Avoid unnecessary joins.
    
- Avoid functions on indexed columns when they prevent index usage.
    
- Use batch operations for bulk processing.
    
- Avoid fetching large datasets unnecessarily.
    

### **Step 7: Check database locks**

A transaction may be waiting for another transaction to release a lock.

In PostgreSQL, inspect active queries:

```
SELECT
    pid,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity;
```

Investigate blocking sessions and long-running transactions.

### **Troubleshooting workflow**

**API response is slow**

**Measure database query time**

**Inspect execution plan and indexes**

**Check N+1, locks and connection pool**

**Optimize and retest under load**

### **Interview-ready answer**

I would first identify whether the bottleneck is actually coming from the database by checking API response times, query execution times and database metrics. Then I would inspect slow SQL queries using EXPLAIN or EXPLAIN ANALYZE, check index usage, joins and full table scans. I would also investigate Hibernate N+1 queries, connection pool exhaustion and database locks. Based on the findings, I would optimize queries, introduce suitable indexes, use pagination or DTO projections and retest the application under load.

## **30. How would you debug a 401 Unauthorized error?**

HTTP `401 Unauthorized` means the request does not have valid authentication credentials.

In a Spring Boot application using Spring Security and JWT, this can happen when:

- The Authorization header is missing.
    
- The JWT is invalid.
    
- The JWT has expired.
    
- The signature is incorrect.
    
- The token issuer or audience is incorrect.
    
- The authentication filter fails to authenticate the request.
    

### **Step 1: Check the request**

Verify whether the client sends the Authorization header.

Correct:

```
GET /api/employees
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

Incorrect examples:

```
Authorization: eyJhbGciOiJIUzI1NiJ9...
```

```
Authorization: Bearer
```

### **Step 2: Check JWT validity**

If JWT authentication is used, verify:

1. Token is present.
    
2. Token structure is valid.
    
3. Signature matches the expected key.
    
4. Expiration time has not passed.
    
5. Issuer and audience are correct, when required.
    
6. Required claims are present.
    

### **Step 3: Check Spring Security configuration**

Example:

```
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .build();
    }
}
```

This example demonstrates authorization rules; a JWT resource-server or authentication-filter configuration is also needed if the application uses JWT.

### **Step 4: Check the JWT authentication filter**

Verify:

- Does the filter execute?
    
- Is the Authorization header extracted correctly?
    
- Is the Bearer prefix removed correctly?
    
- Does token validation succeed?
    
- Is the SecurityContext populated?
    
- Is the filter registered in the correct position?
    

### **Step 5: Check exception handling and logs**

Spring Security may reject requests before they reach the controller.

Check:

- Authentication failures.
    
- Token validation exceptions.
    
- Security filter logs.
    
- Custom authentication entry points.
    

Never log complete JWTs, passwords or signing secrets.

### **Important: 401 vs 403**

|Status|Meaning|Example|
|---|---|---|
|401 Unauthorized|Authentication is missing or invalid|Expired JWT|
|403 Forbidden|User is authenticated but lacks permission|USER accessing ADMIN-only API|

**Interview-ready answer:**

I would first inspect the request's Authorization header and verify that the Bearer token is being sent correctly. If JWT authentication is used, I would check token expiration, signature, issuer and audience. Then I would inspect the Spring Security filter chain to confirm that the JWT filter executes correctly and that the SecurityContext is populated. Finally, I would check authentication logs and exception handling to identify why the request is rejected.

## **31. How would you debug a 404 Not Found error?**

HTTP `404 Not Found` means the server cannot find a resource matching the requested URL.

In Spring Boot, it can happen because of incorrect endpoints, missing controller mappings or resource configuration.

### **Step 1: Verify the URL**

Suppose your controller contains:

```
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    @GetMapping("/{id}")
    public String getEmployee(@PathVariable Long id) {
        return "Employee ID: " + id;
    }
}
```

Correct URL:

```
GET /api/employees/101
```

Incorrect URL:

```
GET /employees/101
```

The second URL doesn't match the controller mapping.

### **Step 2: Check HTTP method**

These mappings are different:

```
@GetMapping("/employees")
```

```
@PostMapping("/employees")
```

Sending a POST request to a GET-only endpoint normally results in `405 Method Not Allowed`, rather than 404, if the path is otherwise mapped.

### **Step 3: Check controller annotations**

Verify:

- `@RestController` or `@Controller` is present.
    
- `@RequestMapping` is correct.
    
- `@GetMapping`, `@PostMapping` etc. match the requested method.
    
- Controller package is included in component scanning.
    

### **Step 4: Check application context path**

Suppose:

```
server.servlet.context-path=/myapp
```

The actual endpoint becomes:

```
GET /myapp/api/employees/101
```

Without the context path, the request may not reach the expected endpoint.

### **Step 5: Check port and application**

Verify whether the application is running on the expected port.

```
server.port=8082
```

Windows command:

```
netstat -ano | findstr :8082
```

You can also inspect application startup logs for the configured Tomcat port.

### **Step 6: Check database-level resource lookup**

There is an important distinction:

**Case A: Endpoint itself doesn't exist**

```
GET /api/unknown
```

Spring MVC may return 404 because no matching handler exists.

**Case B: Endpoint exists, but employee doesn't exist**

```
GET /api/employees/999
```

The controller is found, but the requested employee is absent from the database.

You should return a meaningful 404 response.

Example:

```
@GetMapping("/{id}")
public EmployeeDto getEmployee(@PathVariable Long id) {

    return employeeRepository.findById(id)
        .map(employee -> new EmployeeDto(
            employee.getId(),
            employee.getName()
        ))
        .orElseThrow(() ->
            new ResponseStatusException(
                HttpStatus.NOT_FOUND,
                "Employee not found"
            )
        );
}
```

### **Troubleshooting checklist**

|Check|What to verify|
|---|---|
|URL|Correct endpoint path|
|HTTP method|GET, POST, PUT or DELETE|
|Controller|Correct annotations|
|Component scanning|Controller detected by Spring|
|Context path|Correct base path|
|Port|Correct running application|
|Database|Requested record exists|
|Gateway|Correct route to downstream service|

### **Interview-ready answer**

I would first verify the requested URL and HTTP method against the controller mappings. Then I would check whether the controller is registered through component scanning, whether the context path and server port are correct, and whether the request is reaching the expected service. If the endpoint exists but the requested database record is missing, I would return a proper 404 response using exception handling.

# **Part 2: Coding Question**

## **32. Calculate the final balance for each account**

**Problem statement**

Given a list of account transactions:

```
A:+100, B:+200, A:-50, C:+300
```

Calculate the final balance for each account.

### **Expected output**

```
A = 50
B = 200
C = 300
```

### **Approach 1: Using HashMap – Recommended**

We can use a HashMap because we need to store:

- Account ID as the key.
    
- Final balance as the value.
    

For every transaction:

1. Identify the account.
    
2. Extract the transaction amount.
    
3. Add the amount to the existing account balance.
    
4. If the account doesn't exist, start its balance at zero.
    

### **Java 8 compatible solution**

```
import java.util.*;

public class AccountBalance {

    public static void main(String[] args) {

        List<String> transactions = Arrays.asList(
                "A:+100",
                "B:+200",
                "A:-50",
                "C:+300"
        );

        Map<String, Integer> balances = new HashMap<>();

        for (String transaction : transactions) {

            String[] parts = transaction.split(":");

            String account = parts[0];

            int amount = Integer.parseInt(parts[1]);

            balances.merge(account, amount, Integer::sum);
        }

        balances.forEach((account, balance) ->
                System.out.println(account + " = " + balance)
        );
    }
}
```

**Output:**

```
A = 50
B = 200
C = 300
```

### **How does** `merge()` **work?**

This is an important interview concept.

```
balances.merge(account, amount, Integer::sum);
```

The `merge()` method works as follows:

- If the key doesn't exist, it inserts the supplied value.
    
- If the key exists, it combines the old and new values using the supplied function.
    

Example:

**Transaction processing**

|Transaction|Account|Balance after transaction|
|---|---|---|
|A:+100|A|100|
|B:+200|B|200|
|A:-50|A|50|
|C:+300|C|300|

**Final HashMap**

**A**

## **50**

**B**

## **200**

**C**

## **300**

### **Approach 2: Using Streams**

You can also solve this using Java Streams and `Collectors.toMap()`.

```
import java.util.*;
import java.util.stream.Collectors;

public class AccountBalanceStream {

    public static void main(String[] args) {

        List<String> transactions = Arrays.asList(
                "A:+100",
                "B:+200",
                "A:-50",
                "C:+300"
        );

        Map<String, Integer> balances = transactions.stream()
                .map(transaction -> transaction.split(":"))
                .collect(Collectors.toMap(
                        parts -> parts[0],
                        parts -> Integer.parseInt(parts[1]),
                        Integer::sum
                ));

        System.out.println(balances);
    }
}
```

**Output:**

```
{A=50, B=200, C=300}
```

The third argument `Integer::sum` handles duplicate account keys by adding their transaction amounts.

### **Approach 3: Using Java 8** `groupingBy()`

Another approach is to group transactions by account and sum the amounts.

```
Map<String, Integer> balances = transactions.stream()
        .map(t -> t.split(":"))
        .collect(Collectors.groupingBy(
                parts -> parts[0],
                Collectors.summingInt(
                        parts -> Integer.parseInt(parts[1])
                )
        ));
```

### **Complexity analysis**

Let `n` be the number of transactions and `k` the number of unique accounts.

|Approach|Time complexity|Extra space|
|---|---|---|
|HashMap + merge|O(n) expected|O(k)|
|Streams + toMap|O(n) expected|O(k)|
|groupingBy + summingInt|O(n) expected|O(k)|

The HashMap solution is generally the easiest to understand and debug.

### **Important real-world banking considerations**

This coding question simplifies actual fund processing. In a real banking system:

- Use `BigDecimal` or integer minor units (such as paise) instead of `double` for money.
    
- Validate account IDs and transaction amounts.
    
- Handle malformed input.
    
- Enforce transaction idempotency.
    
- Persist changes using database transactions.
    
- Protect against concurrent balance updates.
    
- Never allow a withdrawal to violate the required balance rules.
    
- Maintain an audit trail of transactions.
    

For example, use `BigDecimal` for monetary values:

```
BigDecimal amount = new BigDecimal("100.50");
```

Avoid:

```
double amount = 100.50;
```

because floating-point arithmetic can introduce precision errors.

