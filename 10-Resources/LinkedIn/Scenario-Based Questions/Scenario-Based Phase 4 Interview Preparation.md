## **1. Fail-fast vs fail-safe iterators**

### **What is an iterator?**

An Iterator is used to traverse elements of a Collection one by one.

```
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

### **Fail-fast iterator**

A fail-fast iterator detects structural modifications to a collection while iterating, except modifications made through the iterator's own supported methods.

It generally throws `ConcurrentModificationException`.

**Example:**

```
List<String> names = new ArrayList<>();

names.add("Amit");
names.add("Rahul");
names.add("Priya");

Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();

    if (name.equals("Rahul")) {
        names.remove(name); // Problem
    }
}
```

This can throw:

```
java.util.ConcurrentModificationException
```

**Why?**

ArrayList maintains an internal modification counter called `modCount`.

- Iterator records the expected modification count when created.
    
- Structural modification changes `modCount`.
    
- During iterator operations, it checks whether the expected and actual counts match.
    
- If they don't match, it may throw `ConcurrentModificationException`.
    

The check is best-effort, not a thread-safety guarantee.

**Correct approach:**

Use `iterator.remove()`.

```
Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    String name = iterator.next();

    if (name.equals("Rahul")) {
        iterator.remove();
    }
}
```

### **Fail-safe iterator**

"Fail-safe" is a commonly used informal term, not an official Java Iterator interface category.

It generally refers to iterators that can tolerate concurrent modifications without throwing `ConcurrentModificationException`.

Example: `CopyOnWriteArrayList`.

```
List<String> names =
        new CopyOnWriteArrayList<>();

names.add("Amit");
names.add("Rahul");
names.add("Priya");

for (String name : names) {
    if (name.equals("Rahul")) {
        names.remove(name);
    }
}
```

This does not throw `ConcurrentModificationException`.

Why? `CopyOnWriteArrayList` iterators traverse a snapshot of the array that existed when the iterator was created. Changes made afterward are not visible to that iterator.

### **Comparison**

|Feature|Fail-fast|Snapshot / weakly consistent|
|---|---|---|
|Modification behavior|Detects unexpected structural changes|Tolerates concurrent changes|
|Exception|May throw `ConcurrentModificationException`|Generally doesn't|
|Example|ArrayList, HashMap|CopyOnWriteArrayList, ConcurrentHashMap|
|Latest changes visible?|Depends on modification and iterator|Depends on iterator type|
|Thread-safe?|Not necessarily|Depends on collection|

**Important interview point:** ConcurrentHashMap iterators are weakly consistent, not snapshot-based. They can reflect some changes made during iteration without guaranteeing that every concurrent change is visible.

**Interview-ready answer:** Fail-fast iterators detect unexpected structural modifications and may throw `ConcurrentModificationException`. Snapshot iterators such as CopyOnWriteArrayList iterate over a copy, while ConcurrentHashMap provides weakly consistent iterators.

## **2. How does ConcurrentHashMap work internally?**

### **What is ConcurrentHashMap?**

`ConcurrentHashMap` is a thread-safe implementation of the Map interface designed for concurrent access by multiple threads.

It allows multiple threads to read and update the map safely without requiring one global lock for every operation.

**Example:**

```
Map<String, Integer> map =
        new ConcurrentHashMap<>();

map.put("Java", 10);
map.put("Spring", 20);

System.out.println(map.get("Java"));
```

### **How does it work internally in Java 8 and later?**

ConcurrentHashMap uses a combination of:

1. Hashing.
    
2. CAS (Compare-And-Swap).
    
3. Synchronization on individual bins when necessary.
    
4. Volatile reads and memory visibility mechanisms.
    
5. Tree bins for heavily collided buckets.
    

[Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium](https://images.openai.com/static-rsc-4/VjKCrgAMoE8IJss1zhC6mf_xcul1cFu6AVueVmzsBYvVtdlbWBu8GdvfeB6apPOUjmitcoTohg6DMqYcGjfNog6YD9wrrYE5KXFQInfIodr3-dfhnhNthm_6YQaYrzNCrK10VknZf8R0b-sdQTesICmV-feBNRyFcxL-NGHshfQ?purpose=inline)

[medium.com](https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com)

### **Step 1: Hashing**

When we insert an element:

```
map.put("Java", 10);
```

ConcurrentHashMap calculates a hash and uses it to determine the bucket index.

```
Key: Java
   |
   v
Hash calculation
   |
   v
Bucket index
   |
   v
Insert or update node
```

### **Step 2: Empty bucket**

If the bucket is empty, ConcurrentHashMap can use CAS to insert a new node.

CAS means Compare-And-Swap.

It atomically checks whether a memory location has an expected value and changes it only if that condition is true.

### **Step 3: Collision**

If multiple keys map to the same bucket, they collide.

ConcurrentHashMap may use synchronization on that particular bucket (bin) to safely update its contents.

This allows operations on different bins to proceed concurrently.

### **Step 4: Treeification**

When a bucket becomes heavily populated, its linked list can be converted into a balanced tree, subject to capacity and implementation thresholds.

This helps improve lookup performance under heavy collisions.

### **Important differences: HashMap vs ConcurrentHashMap**

|Feature|HashMap|ConcurrentHashMap|
|---|---|---|
|Thread-safe|No|Yes, for individual operations|
|Null key|One allowed|Not allowed|
|Null values|Allowed|Not allowed|
|Concurrent reads/writes|Not safe without external coordination|Supported|
|Locking|No internal concurrency control|CAS and bin-level synchronization|
|Iterator|Fail-fast, best-effort|Weakly consistent|

### **Important practical example**

This is not an atomic compound operation:

```
if (!map.containsKey("Java")) {
    map.put("Java", 10);
}
```

Two threads could both observe that the key is absent.

Use an atomic map operation instead:

```
map.putIfAbsent("Java", 10);
```

Or:

```
map.computeIfAbsent("Java", key -> 10);
```

**Interview-ready answer:** ConcurrentHashMap in Java 8+ uses CAS for certain updates, synchronized operations on individual bins for collisions, and volatile memory operations for visibility. It avoids locking the entire map for every operation, allowing better concurrency than a globally synchronized HashMap.

## **3. What happens when a thread pool's queue is full?**

This question tests your understanding of `ThreadPoolExecutor`.

### **First, understand how a thread pool works**

A thread pool manages a fixed or configurable number of worker threads to execute submitted tasks.

Example:

```
ExecutorService executor =
        Executors.newFixedThreadPool(2);

executor.submit(() -> {
    System.out.println("Task 1");
});

executor.submit(() -> {
    System.out.println("Task 2");
});
```

A `ThreadPoolExecutor` typically follows this task-submission sequence:

**New task submitted**

**Are core threads available?**

Yes

Create worker thread (if below core size)

No

Try putting task in queue

**Is queue full?**

No

Task waits in queue

Yes

Try creating a worker up to maximum pool size

**Maximum pool size reached?**

**Apply Rejection Policy**

### **What happens when the queue is full?**

If the queue is full and the maximum number of threads has already been reached, the executor rejects the newly submitted task.

This is handled by a `RejectedExecutionHandler`.

### **Four built-in rejection policies**

|Policy|Behaviour|
|---|---|
|AbortPolicy|Throws `RejectedExecutionException`|
|CallerRunsPolicy|Submitting thread executes the task|
|DiscardPolicy|Silently discards the new task|
|DiscardOldestPolicy|Removes the oldest queued task and retries submission|

**1. AbortPolicy**

```
new ThreadPoolExecutor.AbortPolicy();
```

Throws an exception when a task cannot be accepted.

**2. CallerRunsPolicy**

```
new ThreadPoolExecutor.CallerRunsPolicy();
```

The thread submitting the task executes it, providing a form of backpressure.

Be careful: this can make an HTTP request thread execute a lengthy background task.

**3. DiscardPolicy**

```
new ThreadPoolExecutor.DiscardPolicy();
```

Silently discards the task. This can cause lost work.

**4. DiscardOldestPolicy**

```
new ThreadPoolExecutor.DiscardOldestPolicy();
```

Discards the oldest queued task and attempts to submit the new one.

This is inappropriate when every task must be processed.

### **Spring Boot example**

```
@Bean
public ThreadPoolTaskExecutor taskExecutor() {

    ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

    executor.setCorePoolSize(5);
    executor.setMaxPoolSize(10);
    executor.setQueueCapacity(100);
    executor.setThreadNamePrefix("app-");

    executor.setRejectedExecutionHandler(
        new ThreadPoolExecutor.AbortPolicy()
    );

    executor.initialize();

    return executor;
}
```

### **Real-world scenario**

Suppose your application receives 1,000 background tasks per second, but the workers can process only 500 per second.

The queue keeps growing until it becomes full.

At that point, the executor rejects tasks according to its configured policy.

I would investigate:

- Task arrival rate versus processing rate.
    
- Task execution time.
    
- Queue size and queue wait time.
    
- Active thread count.
    
- Rejected task count.
    
- Whether tasks are blocked on database or external API calls.
    

**Interview-ready answer:** When the queue is full and the executor has reached its maximum pool size, new tasks are rejected using the configured rejection policy. I would monitor queue growth, processing time and rejected tasks, then address the bottleneck or introduce appropriate backpressure.

## **4. What breaks if you use a mutable object as a HashMap key?**

This is a very important Java Collections question.

### **First, understand how HashMap stores keys**

HashMap uses:

- `hashCode()` to determine the bucket.
    
- `equals()` to identify matching keys within the bucket.
    

Suppose we create an Employee class:

```
class Employee {

    private int id;

    public Employee(int id) {
        this.id = id;
    }

    public void setId(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) return true;

        if (!(obj instanceof Employee)) return false;

        Employee other = (Employee) obj;

        return this.id == other.id;
    }
}
```

### **Problem example**

```
public class Main {

    public static void main(String[] args) {

        Employee emp = new Employee(101);

        Map<Employee, String> map =
                new HashMap<>();

        map.put(emp, "Amit");

        System.out.println(map.get(emp));

        emp.setId(102);

        System.out.println(map.get(emp));
    }
}
```

**Expected output:**

```
Amit
null
```

### **Why does this happen?**

1. Employee with ID 101 is inserted into the HashMap.
    
2. HashMap calculates the hash code using ID 101 and stores the entry in its corresponding bucket.
    
3. The Employee ID is changed to 102.
    
4. The hash code changes because it depends on the ID.
    
5. When `get()` is called, HashMap searches using the new hash and may look in a different bucket.
    
6. The original entry is still stored in its old bucket, so lookup fails.
    

The entry has not necessarily been removed. It may simply be inaccessible through the changed key.

### **How to prevent this?**

**Option 1: Use immutable keys**

```
final class EmployeeKey {

    private final int id;

    public EmployeeKey(int id) {
        this.id = id;
    }

    // equals() and hashCode()
}
```

**Option 2:** Use fields that do not change while the object is being used as a map key.

**Option 3:** If the key must change, remove the entry before changing the key and then insert it again.

```
map.remove(emp);

emp.setId(102);

map.put(emp, "Amit");
```

### **Important rule**

If two objects are equal according to `equals()`, they must return the same `hashCode()`.

But two objects having the same hash code do not necessarily need to be equal.

**Interview-ready answer:** If a mutable key changes a field used by `hashCode()` or `equals()` after insertion, HashMap may not find the entry because it searches using the new hash while the entry remains in its original bucket. I prefer immutable objects as HashMap keys.

## **5. Explain SOLID with a real example.**

SOLID represents five object-oriented design principles that help create maintainable, extensible and testable applications.

|Letter|Principle|
|---|---|
|S|Single Responsibility Principle|
|O|Open/Closed Principle|
|L|Liskov Substitution Principle|
|I|Interface Segregation Principle|
|D|Dependency Inversion Principle|

Let's understand them through an e-commerce order-processing example.

### **S – Single Responsibility Principle**

**Definition:** A class should have one primary responsibility and one reason to change.

Bad design:

```
class OrderService {

    public void createOrder() {
        // Create order
    }

    public void sendEmail() {
        // Send email
    }

    public void generateInvoice() {
        // Generate invoice
    }
}
```

This class handles multiple responsibilities.

Better design:

```
class OrderService {
    public void createOrder() {
        // Create order
    }
}

class EmailService {
    public void sendEmail() {
        // Send email
    }
}

class InvoiceService {
    public void generateInvoice() {
        // Generate invoice
    }
}
```

Now each class has a clear responsibility.

### **O – Open/Closed Principle**

**Definition:** Software entities should be open for extension but closed for modification.

Suppose we support different payment methods.

Bad design:

```
class PaymentService {

    public void pay(String type) {

        if (type.equals("UPI")) {
            // UPI payment
        } else if (type.equals("CARD")) {
            // Card payment
        }
    }
}
```

Every new payment method requires changing this class.

Better design:

```
interface Payment {

    void pay(double amount);
}
```

```
class UpiPayment implements Payment {

    public void pay(double amount) {
        System.out.println("UPI payment");
    }
}
```

```
class CardPayment implements Payment {

    public void pay(double amount) {
        System.out.println("Card payment");
    }
}
```

Now we can introduce another implementation without changing the existing payment implementations.

### **L – Liskov Substitution Principle**

**Definition:** An object of a child class should be usable wherever its parent type is expected without breaking the expected behaviour.

Bad example:

```
class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}

class Penguin extends Bird {

    @Override
    public void fly() {
        throw new UnsupportedOperationException();
    }
}
```

A Penguin cannot satisfy the behaviour expected from a Bird that can fly.

Better design:

```
interface Bird {
    void eat();
}

interface FlyingBird extends Bird {
    void fly();
}

class Sparrow implements FlyingBird {

    public void eat() {}

    public void fly() {}
}

class Penguin implements Bird {

    public void eat() {}
}
```

Now we don't force every bird to implement flying behaviour.

### **I – Interface Segregation Principle**

**Definition:** Clients should not be forced to depend on methods they don't use.

Bad design:

```
interface Worker {

    void work();

    void eat();

    void sleep();
}
```

A robot worker doesn't need to eat or sleep.

Better design:

```
interface Workable {
    void work();
}

interface Eatable {
    void eat();
}

interface Sleepable {
    void sleep();
}
```

Different classes implement only the interfaces they need.

### **D – Dependency Inversion Principle**

**Definition:** High-level modules should depend on abstractions, not directly on low-level implementation details.

Bad design:

```
class OrderService {

    private UpiPayment payment =
            new UpiPayment();
}
```

The OrderService is tightly coupled to UpiPayment.

Better design:

```
class OrderService {

    private final Payment payment;

    public OrderService(Payment payment) {
        this.payment = payment;
    }

    public void placeOrder(double amount) {
        payment.pay(amount);
    }
}
```

Now Spring can inject the required implementation through dependency injection.

### **SOLID summary**

|Principle|Simple meaning|Example|
|---|---|---|
|SRP|One responsibility|Separate Order, Email and Invoice services|
|OCP|Extend without modifying existing code|Add new payment implementations|
|LSP|Child must honour parent contract|Penguin should not be forced to fly|
|ISP|Small, focused interfaces|Separate Workable and Eatable|
|DIP|Depend on abstractions|Inject Payment interface|

**Interview-ready answer:** SOLID principles help us reduce tight coupling and improve maintainability. In a Spring Boot application, I can apply them by separating responsibilities into services, using interfaces for extensibility, designing appropriate contracts, and injecting dependencies through abstractions.

## **6. Optional:** `orElse()` **vs** `orElseGet()`

Both methods provide a fallback value when an Optional is empty.

The important difference is **eager evaluation versus lazy evaluation**.

### `orElse()`

The fallback expression is evaluated before the `orElse()` method is called, even when the Optional contains a value.

```
String name = Optional.of("Amit")
        .orElse(getDefaultName());
```

Here, `getDefaultName()` is still executed.

### `orElseGet()`

The fallback supplier is executed only when the Optional is empty.

```
String name = Optional.of("Amit")
        .orElseGet(() -> getDefaultName());
```

Here, `getDefaultName()` is not executed.

### **Practical example**

```
public class OptionalExample {

    public static String getDefaultName() {

        System.out.println("Default method executed");

        return "Guest";
    }

    public static void main(String[] args) {

        String name1 = Optional.of("Amit")
                .orElse(getDefaultName());

        String name2 = Optional.of("Rahul")
                .orElseGet(() -> getDefaultName());
    }
}
```

**Output:**

```
Default method executed
```

Only the `orElse()` fallback executes.

### **Comparison**

|Feature|orElse()|orElseGet()|
|---|---|---|
|Argument|Direct value|Supplier|
|Evaluation|Eager|Lazy|
|Fallback execution|Even when value exists|Only when empty|
|Expensive fallback|May waste work|Avoids unnecessary work|

### **Spring Boot example**

Suppose retrieving a default configuration is expensive.

```
String config = optionalConfig
        .orElseGet(() -> loadDefaultConfiguration());
```

This loads the default configuration only when the Optional is empty.

**Interview-ready answer:** `orElse()` evaluates its fallback argument eagerly, whereas `orElseGet()` evaluates the Supplier lazily only when the Optional is empty. I prefer `orElseGet()` when fallback creation is expensive or has side effects.

## **7. Your service throws OutOfMemoryError in production. What do you check first?**

This is a JVM troubleshooting question.

**First, I would identify the exact type of OutOfMemoryError.** Different messages indicate different memory problems.

### **Step 1: Check the error message**

|Error|Possible cause|
|---|---|
|`Java heap space`|Heap memory exhausted|
|`GC overhead limit exceeded`|JVM spends excessive time collecting garbage but recovers little memory|
|`Metaspace`|Class metadata memory exhausted|
|`Direct buffer memory`|Direct memory exhausted|
|`unable to create native thread`|Insufficient native resources or too many threads|

### **Step 2: Capture a heap dump**

Configure JVM options:

```
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof
```

A heap dump helps identify which objects are consuming memory.

### **Step 3: Analyze using tools**

|Tool|Purpose|
|---|---|
|Eclipse MAT|Find memory leaks and retained objects|
|VisualVM|Monitor heap and threads|
|Java Flight Recorder|Analyze runtime behaviour|
|jcmd|JVM diagnostics|
|GC logs|Analyze garbage collection behaviour|

Example:

```
jcmd <pid> GC.heap_info
```

```
jcmd <pid> Thread.print
```

### **Step 4: Investigate common production problems**

**1. Memory leak**

Objects are no longer needed but remain reachable.

**2. Unbounded collections**

```
static List<Employee> employees =
        new ArrayList<>();
```

If this list continuously grows, it can consume increasing heap memory.

**3. Unbounded cache**

Cache entries are stored without expiration or maximum-size limits.

**4. Large database results**

Loading millions of records into memory instead of processing them in batches.

**5. Excessive threads**

Creating too many platform threads can exhaust native memory.

### **Step 5: Fix the root cause**

- Introduce bounded caches.
    
- Process large datasets in batches.
    
- Release resources correctly.
    
- Fix references that prevent garbage collection.
    
- Reduce unnecessary object creation.
    
- Tune heap size only after understanding the memory problem.
    

### **Useful Java command**

```
jcmd <pid> GC.heap_info
```

For GC logging on Java 17/21:

```
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

**Interview-ready answer:**

I would first identify the exact OutOfMemoryError type, capture heap dumps and GC logs, and analyze memory consumption using Eclipse MAT or JFR. I would investigate memory leaks, unbounded collections, caches, large datasets and thread creation before changing JVM memory settings.

## **8. Virtual threads: When do they help, and when don't they?**

This is an important Java 21 interview topic.

### **What are virtual threads?**

Virtual threads are lightweight threads introduced as a final feature in Java 21.

They are managed by the JVM rather than being directly mapped one-to-one to operating-system threads.

Traditional platform threads are relatively expensive because they are backed by OS threads.

Virtual threads allow applications to handle large numbers of concurrent tasks more efficiently, especially when those tasks spend substantial time waiting.

### **Platform threads vs virtual threads**

|Feature|Platform threads|Virtual threads|
|---|---|---|
|Managed by|OS/JVM|JVM|
|OS thread mapping|Generally one-to-one|Many virtual threads can use fewer carrier threads|
|Memory cost|Relatively higher|Relatively lower|
|Creation|More expensive|Lightweight|
|Best use|General-purpose work, CPU tasks|Large numbers of blocking I/O tasks|
|Java availability|Long-standing|Final in Java 21|

### **Example using platform threads**

```
ExecutorService executor =
        Executors.newFixedThreadPool(10);

for (int i = 0; i < 1000; i++) {

    executor.submit(() -> {
        callExternalApi();
    });
}

executor.shutdown();
```

Only a limited number of tasks execute concurrently because the pool has 10 workers.

### **Example using virtual threads**

Java 21:

```
try (ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {

        executor.submit(() -> {
            callExternalApi();
        });
    }
}
```

Each submitted task gets its own virtual thread.

When a virtual thread performs supported blocking operations, the JVM can suspend it and use its carrier thread for other work.

### **When do virtual threads help?**

**1. External API calls**

Suppose an application calls multiple external services, and each call takes 2 seconds.

Virtual threads can help manage many concurrent requests without requiring an equally large number of platform threads.

**2. Database operations**

Applications performing many blocking database operations can benefit, provided database connection limits and other resource limits are respected.

**3. High-concurrency REST APIs**

Virtual threads can simplify handling many concurrent, mostly blocking requests.

**4. Microservices**

Useful when service requests spend considerable time waiting for other services, databases or network operations.

### **When don't virtual threads help?**

**1. CPU-intensive tasks**

For example:

```
while (true) {
    calculateComplexOperation();
}
```

Virtual threads do not make CPU computation inherently faster.

For CPU-intensive tasks, use an appropriately sized platform-thread pool based on available CPU resources.

**2. Database connection limitations**

Suppose you create 10,000 virtual threads, but your database connection pool has only 20 connections.

Only a limited number of database operations can run simultaneously. Other tasks may wait for connections.

Virtual threads don't increase database capacity.

**3. External service limitations**

If an external API supports only 100 concurrent requests, creating 10,000 virtual threads does not remove that restriction.

**4. Resource-heavy operations**

Virtual threads do not eliminate memory requirements for task data, network buffers, database connections or other resources.

### **Important Java 21 concept: Virtual thread pinning**

In Java 21, a virtual thread can become pinned to its carrier thread in certain situations, notably while executing a blocking operation inside a `synchronized` block or method.

For example:

```
synchronized void process() {

    callBlockingApi();
}
```

If `callBlockingApi()` blocks while the virtual thread holds the monitor, the carrier thread can remain occupied.

Avoid long-running blocking operations while holding intrinsic locks when using virtual threads.

The pinning behaviour and JVM implementation have evolved in later Java releases, so don't assume every Java version behaves identically.

### **Spring Boot example**

In Spring Boot versions that support virtual-thread configuration, you can enable them using:

```
spring.threads.virtual.enabled=true
```

This is version-dependent; check the Spring Boot version and its documentation before using it.

### **Comparison: When should I choose what?**

|Scenario|Recommended approach|
|---|---|
|CPU-intensive processing|Platform-thread pool|
|Many blocking HTTP calls|Virtual threads can help|
|Many blocking JDBC calls|Virtual threads can help, with connection limits|
|High-volume background processing|Depends on workload and resource limits|
|Parallel CPU calculations|Bounded platform-thread pool|
|Lightweight concurrent request handling|Consider virtual threads|

**Interview-ready answer:**

Virtual threads, finalized in Java 21, are lightweight JVM-managed threads. They are particularly useful for applications handling many concurrent blocking I/O operations, such as HTTP and database calls. They don't improve CPU-intensive processing speed or remove resource limitations like database connection pools. I would choose them based on workload characteristics and benchmark the application.

## **1. How does JWT authentication work?**

### **What is JWT?**

JWT stands for **JSON Web Token**.

It is a compact, digitally signed token commonly used to authenticate users in stateless REST APIs.

After successful login, the server generates a JWT and sends it to the client. The client sends that token with subsequent requests.

### **JWT structure**

A JWT contains three parts:

```
Header.Payload.Signature
```

Example structure:

**HEADER**

## **.**

**PAYLOAD**

## **.**

**SIGNATURE**

Conceptual representation of a JWT.

**1. Header**

Contains the token type and signing algorithm.

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**2. Payload**

Contains claims such as user ID, role, and expiration time.

```
{
  "sub": "user101",
  "role": "USER",
  "exp": 1790000000
}
```

**3. Signature**

Used to verify that the token has not been modified and was signed using the expected key.

Important: JWT payloads are normally Base64URL-encoded, not encrypted. Do not store passwords, secrets, or sensitive personal information in ordinary JWT claims.

### **How does JWT authentication work?**

**1. Client sends login credentials**

Username and password

**2. Spring Security authenticates user**

UserDetailsService + PasswordEncoder

**3. JWT is generated**

Signed token with claims and expiration

**4. Client stores token securely**

**5. Client sends token with API requests**

Authorization: Bearer token

**6. JWT filter validates token**

Signature, expiration and claims

**7. SecurityContext is populated**

Authenticated request continues to controller

### **How is JWT implemented in Spring Boot?**

Important components:

|Component|Responsibility|
|---|---|
|`UserDetailsService`|Loads user details|
|`PasswordEncoder`|Verifies encoded passwords|
|`AuthenticationManager`|Performs authentication|
|`JwtService`|Generates and validates tokens|
|JWT filter|Extracts and validates the bearer token|
|`SecurityContextHolder`|Stores current authentication|
|`SecurityFilterChain`|Configures application security|

### **Example JWT request**

```
GET /api/employees
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### **What is a JWT filter?**

A JWT filter typically extends `OncePerRequestFilter`.

```
@Component
public class JwtAuthenticationFilter
        extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain)
            throws ServletException, IOException {

        String header =
                request.getHeader("Authorization");

        if (header != null && header.startsWith("Bearer ")) {

            String token = header.substring(7);

            // Validate token
            // Extract username and claims
            // Set Authentication in SecurityContext
        }

        filterChain.doFilter(request, response);
    }
}
```

This is a simplified structure. Production code must correctly validate the signature, expiration, issuer/audience where applicable, and handle invalid or expired tokens.

**Important:** JWT-based authentication is often stateless, but logout and immediate token revocation require additional mechanisms such as short-lived access tokens, refresh-token rotation, or a revocation strategy.

**Interview-ready answer:**

JWT is a digitally signed token used for authentication. After successful login, Spring Security generates a token containing claims and an expiration time. The client sends it in the Authorization Bearer header for subsequent requests. A JWT filter validates the token and sets the authenticated user in the SecurityContext, allowing Spring Security to authorize the request.

## **2. What's the difference between OAuth2 and JWT?**

This is a common interview trap.

**OAuth2 is an authorization framework, whereas JWT is a token format.**

They are not competing technologies.

### **OAuth2**

OAuth2 defines how an application obtains permission to access protected resources.

Example:

You log in to an application using an identity provider and grant it permission to access certain resources.

### **JWT**

JWT defines a format for representing claims in a digitally signed token.

OAuth2 access tokens can be JWTs, but they can also be opaque tokens.

### **Comparison**

|Feature|OAuth2|JWT|
|---|---|---|
|Type|Authorization framework|Token format|
|Purpose|Delegated authorization|Represents claims|
|Defines token format?|No|Yes|
|Can be used independently?|Yes, with different token formats|Yes, outside OAuth2|
|Example|Authorization Code flow|Signed access token|

### **Example in Spring Boot**

Suppose you have:

- Authorization Server: Issues access tokens.
    
- Resource Server: Validates access tokens.
    
- Client Application: Requests protected resources.
    

Flow:

```
Client Application
       |
       v
Authorization Server
       |
       v
Access Token
       |
       v
Spring Boot Resource Server
       |
       v
Protected REST API
```

### **OAuth2 vs OpenID Connect**

One more useful distinction:

- OAuth2 is primarily for authorization.
    
- OpenID Connect (OIDC) adds an authentication layer on top of OAuth2.
    
- An ID token in OIDC is commonly a JWT.
    

**Interview-ready answer:**

OAuth2 is an authorization framework that defines how clients obtain access to protected resources. JWT is a token format that carries claims and can be digitally signed. OAuth2 can use JWT access tokens, but it can also use opaque tokens.

## **3. RestTemplate vs WebClient vs RestClient**

All three are Spring HTTP clients used to communicate with external APIs and other microservices.

The important difference is their programming model.

### **1. RestTemplate**

`RestTemplate` is a synchronous, blocking HTTP client.

Example:

```
RestTemplate restTemplate =
        new RestTemplate();

Employee employee =
        restTemplate.getForObject(
            "http://localhost:8081/api/employees/101",
            Employee.class
        );
```

The current thread waits until the HTTP response arrives.

### **2. WebClient**

`WebClient` is a modern HTTP client that supports non-blocking and reactive communication.

Example:

```
WebClient webClient =
        WebClient.create("http://localhost:8081");

Mono<Employee> employee =
        webClient.get()
                .uri("/api/employees/101")
                .retrieve()
                .bodyToMono(Employee.class);
```

Here, `Mono` represents an asynchronous result containing zero or one item.

You can also block explicitly:

```
Employee result = employee.block();
```

But doing so removes the non-blocking benefit for that call.

### **3. RestClient**

`RestClient` was introduced in Spring Framework 6.1.

It provides a modern, fluent API for synchronous, blocking HTTP communication.

Example:

```
RestClient restClient =
        RestClient.builder()
                .baseUrl("http://localhost:8081")
                .build();

Employee employee =
        restClient.get()
                .uri("/api/employees/101")
                .retrieve()
                .body(Employee.class);
```

### **Comparison**

|Feature|RestTemplate|WebClient|RestClient|
|---|---|---|---|
|Programming model|Synchronous|Reactive|Synchronous|
|Blocking|Yes|Supports non-blocking|Yes|
|API style|Traditional|Fluent/reactive|Fluent|
|Best suited for|Existing synchronous applications|Reactive and non-blocking applications|New synchronous applications|
|Introduced|Spring 3|Spring 5|Spring 6.1|

**Which one should you use?**

- Existing applications using RestTemplate can continue using it, but it is in maintenance mode.
    
- For new synchronous applications, consider RestClient.
    
- For reactive, non-blocking applications, consider WebClient.
    

**Real-world Spring Boot scenario:**

Suppose your Order Service needs employee information from another service.

If your application uses a normal synchronous Spring MVC architecture, RestClient is a suitable option.

If your application uses reactive programming with WebFlux, WebClient is generally the appropriate choice.

**Interview-ready answer:**

RestTemplate is a traditional synchronous HTTP client. WebClient supports reactive, non-blocking communication. RestClient is the newer fluent synchronous HTTP client introduced in Spring Framework 6.1. I would choose based on whether the application requires synchronous or reactive communication.

## **4. How do microservices talk to each other?**

Microservices communicate mainly through two approaches:

1. Synchronous communication.
    
2. Asynchronous communication.
    

### **1. Synchronous communication**

One service directly calls another service and waits for its response.

Common technologies:

- REST APIs using HTTP.
    
- OpenFeign.
    
- RestClient.
    
- WebClient.
    
- gRPC.
    

**Example:**

Order Service calls Payment Service.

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

Spring Boot example using RestClient:

```
@Service
public class PaymentClient {

    private final RestClient restClient;

    public PaymentClient(RestClient.Builder builder) {
        this.restClient = builder
                .baseUrl("http://localhost:8082")
                .build();
    }

    public String processPayment() {

        return restClient.post()
                .uri("/api/payments")
                .retrieve()
                .body(String.class);
    }
}
```

**Advantages:**

- Simple request-response model.
    
- Immediate response.
    
- Easy to understand and debug.
    

**Disadvantages:**

- Services become more dependent on each other.
    
- Downstream failures affect upstream services.
    
- Timeouts and circuit breakers are important.
    

### **2. Asynchronous communication**

Services communicate through messages or events without requiring the sender to wait for the receiver's processing to finish.

Common technologies:

- Apache Kafka.
    
- RabbitMQ.
    
- Other message brokers.
    

**Example:**

```
Order Service
      |
      | Publish OrderCreated
      v
     Kafka
      |
      +------------+
      |            |
      v            v
Inventory       Notification
Service         Service
```

Spring Boot example:

**Producer:**

```
kafkaTemplate.send(
        "order-events",
        "OrderCreated"
);
```

**Consumer:**

```
@KafkaListener(
    topics = "order-events",
    groupId = "inventory-group"
)
public void consume(String message) {

    System.out.println(message);
}
```

**Advantages:**

- Loose coupling.
    
- Better workload decoupling.
    
- Consumers can process events independently.
    
- Useful for background processing.
    

**Disadvantages:**

- Eventual consistency.
    
- Duplicate message handling.
    
- Retry and dead-letter queue management.
    
- More complicated debugging.
    

### **REST vs Kafka**

|REST|Kafka|
|---|---|
|Request-response|Event/message-based|
|Usually synchronous|Asynchronous processing|
|Caller waits for response|Producer need not wait for consumer processing|
|Direct service dependency|Broker provides decoupling|
|Good for immediate queries and commands|Good for events and asynchronous workflows|

### **When would you use which?**

|Requirement|Suitable approach|
|---|---|
|Fetch customer details immediately|REST|
|Check product availability and return result|REST, if immediate response is required|
|Send email after order creation|Kafka|
|Process audit events|Kafka|
|Background report generation|Kafka|
|Notify multiple services about an order event|Kafka|

**Important:** Kafka is not automatically better than REST. Use it when asynchronous processing and decoupling provide a real benefit.

**Interview-ready answer:**

Microservices communicate using synchronous protocols such as REST and gRPC, or asynchronous messaging systems such as Kafka and RabbitMQ. I would use REST when an immediate response is required and messaging when services need to process events independently.

## **5. Why do you need an API Gateway?**

### **What is an API Gateway?**

An API Gateway is an entry point through which external clients access multiple backend microservices.

Instead of allowing the client to call every microservice separately, the client communicates with the gateway.

### **Without an API Gateway**

**Client Application**

**User**

Service

**Order**

Service

**Payment**

Service

The client needs to know the URLs and details of multiple services.

### **With an API Gateway**

**Client Application**

**API Gateway**

Routing · Authentication · Rate limiting

**User**

Service

**Order**

Service

**Payment**

Service

### **Responsibilities of an API Gateway**

|Responsibility|Explanation|
|---|---|
|Routing|Routes requests to the correct service|
|Authentication|Validates or delegates token validation|
|Rate limiting|Controls excessive requests|
|Load balancing|Distributes requests across service instances|
|Logging|Captures request information|
|CORS|Handles cross-origin policies|
|SSL termination|Can handle HTTPS termination|
|Request transformation|Modifies headers or request/response formats when needed|

### **Spring Cloud Gateway example**

```
spring:
  cloud:
    gateway:
      routes:
        - id: employee-service
          uri: http://localhost:8081
          predicates:
            - Path=/api/employees/**
```

Now requests to:

```
http://localhost:8080/api/employees/101
```

are routed to the Employee Service at port 8081.

### **What happens if the gateway goes down?**

It can become a single point of failure.

In production, we should consider:

- Multiple gateway instances.
    
- Load balancing.
    
- Health checks.
    
- Appropriate timeout and resilience policies.
    
- Monitoring and alerting.
    

**Interview-ready answer:**

An API Gateway provides a single entry point for clients to access multiple microservices. It handles common concerns such as routing, authentication integration, rate limiting, logging and load balancing, reducing the need for clients to communicate directly with every backend service.

## **6. How do you handle exceptions globally in Spring Boot?**

Spring Boot provides `@ControllerAdvice` and `@RestControllerAdvice` to handle exceptions centrally instead of writing try-catch blocks in every controller.

### **What is the problem without global exception handling?**

Suppose we have multiple controllers:

```
@RestController
public class EmployeeController {

    @GetMapping("/employees/{id}")
    public Employee getEmployee(@PathVariable Long id) {

        try {
            // Business logic
        } catch (Exception e) {
            // Handle exception
        }

        return null;
    }
}
```

Repeating exception-handling code in every controller creates duplication and makes maintenance difficult.

### **Solution: @RestControllerAdvice**

It combines:

- `@ControllerAdvice`
    
- `@ResponseBody`
    

It allows exception handlers to return response objects directly as JSON.

### **Step 1: Create a custom exception**

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

### **Step 2: Create a global exception handler**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<String> handleEmployeeNotFound(
            EmployeeNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneralException(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Something went wrong");
    }
}
```

### **Step 3: Throw the exception from the service**

```
@Service
public class EmployeeService {

    public Employee getEmployee(Long id) {

        return employeeRepository.findById(id)
                .orElseThrow(() ->
                    new EmployeeNotFoundException(
                        "Employee not found: " + id
                    )
                );
    }
}
```

Now Spring automatically invokes the corresponding exception handler.

### **Example API response**

Request:

```
GET /api/employees/999
```

Response:

```
HTTP/1.1 404 Not Found
```

```
Employee not found: 999
```

### **Better production approach: Standard error response**

Instead of returning a plain String, create a structured response.

```
public record ApiError(
        LocalDateTime timestamp,
        int status,
        String error,
        String message,
        String path
) {}
```

Example:

```
{
  "timestamp": "2026-12-01T10:30:00",
  "status": 404,
  "error": "Not Found",
  "message": "Employee not found",
  "path": "/api/employees/999"
}
```

### **Important annotations**

|Annotation|Purpose|
|---|---|
|`@ControllerAdvice`|Centralized controller advice|
|`@RestControllerAdvice`|Centralized REST exception handling|
|`@ExceptionHandler`|Handles a specific exception|
|`@ResponseStatus`|Defines an HTTP response status|
|`@Valid`|Triggers bean validation|
|`MethodArgumentNotValidException`|Common exception for invalid request-body validation|

**Additional interview point:** Never expose stack traces, SQL errors, passwords, tokens, or internal implementation details in API error responses. Log technical details securely on the server.

**Interview-ready answer:**

I use `@RestControllerAdvice` with `@ExceptionHandler` to handle exceptions globally. I create custom exceptions for business errors and return standardized error responses with appropriate HTTP status codes. This avoids duplicate exception-handling logic across controllers.

## **7. How does @Transactional work internally?**

This is one of the most important Spring interview questions.

### **What is @Transactional?**

`@Transactional` manages database transactions automatically.

It ensures that a group of database operations can be committed together or rolled back when a qualifying failure occurs.

Example:

```
@Service
public class AccountService {

    @Transactional
    public void transferMoney() {

        debitAccount();

        creditAccount();
    }
}
```

Suppose:

- Account A is debited ₹1,000.
    
- Account B should be credited ₹1,000.
    
- Credit operation fails.
    

The transaction can roll back the debit as well, assuming both operations participate in the same transaction and transactional resource.

### **How does it work internally?**

Spring uses **AOP (Aspect-Oriented Programming) and proxies** to implement declarative transaction management.

**Client calls Service**

**Spring AOP Proxy**

Intercepts the transactional method call

**Transaction Interceptor**

Reads transaction attributes

**PlatformTransactionManager**

Starts or joins a transaction

**Target Service Method**

Executes database operations

Success

**COMMIT**

Failure

**ROLLBACK**

### **Step-by-step internal working**

**Step 1: Proxy intercepts the method call**

When another Spring bean calls a public transactional method through its Spring proxy, the proxy intercepts the call.

**Step 2: Transaction begins**

Spring's transaction interceptor delegates to the configured transaction manager.

For example:

```
PlatformTransactionManager
```

For a typical JDBC/JPA application, Spring commonly uses a `JpaTransactionManager` or `DataSourceTransactionManager`, depending on the setup.

**Step 3: Database operation executes**

The transaction manager coordinates the transaction and binds transaction-related resources, such as a JDBC connection, to the current execution thread.

**Step 4: Commit or rollback**

After successful method execution, Spring commits the transaction.

If a qualifying exception occurs, Spring rolls it back according to the configured rollback rules.

### **Important rollback rules**

By default, Spring rolls back for:

- `RuntimeException` and its subclasses.
    
- `Error` and its subclasses.
    

It does not automatically roll back for checked exceptions.

Example:

```
@Transactional
public void saveEmployee() throws IOException {

    employeeRepository.save(employee);

    throw new IOException("File error");
}
```

By default, this checked exception does not trigger rollback.

To request rollback for checked exceptions:

```
@Transactional(rollbackFor = Exception.class)
public void saveEmployee() throws Exception {

    employeeRepository.save(employee);

    throw new Exception("Something went wrong");
}
```

### **Important: @Transactional is not a distributed transaction solution**

Suppose Order Service and Payment Service have separate databases.

Adding `@Transactional` to the Order Service method does not automatically make both databases part of one atomic transaction.

For cross-service workflows, patterns such as Saga, transactional outbox and compensating actions may be needed.

**Interview-ready answer:**

Spring implements `@Transactional` using AOP proxies and a transaction interceptor. When a transactional method is called through its Spring proxy, the transaction manager starts or joins a transaction. The method executes, and Spring commits on success or rolls back according to the configured rollback rules.

## **8. Why doesn't @Transactional work when a method calls another method in the same class?**

This is called the **self-invocation problem**.

It happens because Spring's default proxy-based transaction management intercepts calls that pass through the Spring proxy.

### **Example**

```
@Service
public class EmployeeService {

    public void processEmployee() {

        saveEmployee();
    }

    @Transactional
    public void saveEmployee() {

        // Database operation
    }
}
```

At first glance, we may expect `saveEmployee()` to execute within a transaction.

But there is a problem.

### **Why does it happen?**

Consider this flow:

**External Client**

**Spring Proxy**

**processEmployee()**

**this.saveEmployee()**

Direct internal call

Does not pass through the proxy again

**saveEmployee()**

Transactional interceptor is bypassed for this call

The external call enters through the Spring proxy.

But the internal call:

```
this.saveEmployee();
```

goes directly to the target object.

Therefore, the transactional interceptor does not get another opportunity to apply the `@Transactional` settings on `saveEmployee()`.

**Important nuance:** If `processEmployee()` itself is already transactional, `saveEmployee()` still executes within the existing transaction. The problem is that the internal method's own transactional annotation and its distinct settings are not intercepted.

### **Solution 1: Move the transactional method to another Spring bean**

This is generally the cleanest solution.

**EmployeeService.java**

```
@Service
public class EmployeeService {

    private final EmployeeTransactionService transactionService;

    public EmployeeService(
            EmployeeTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public void processEmployee() {

        transactionService.saveEmployee();
    }
}
```

**EmployeeTransactionService.java**

```
@Service
public class EmployeeTransactionService {

    @Transactional
    public void saveEmployee() {

        // Database operation
    }
}
```

Now the call goes through another Spring bean's proxy.

### **Solution 2: Inject the proxy into the same class**

Spring supports retrieving the proxied bean, but self-injection introduces additional complexity and is usually less desirable than separating responsibilities.

### **Solution 3: AspectJ transaction weaving**

AspectJ can apply transaction behaviour through bytecode weaving rather than relying only on proxy-based method interception. This is an advanced alternative.

### **Additional interview points**

|Situation|Transaction behaviour|
|---|---|
|External call to public `@Transactional` method|Normally intercepted|
|Same-class internal call|Bypasses proxy interception|
|Private method annotated `@Transactional`|Not intercepted in default proxy mode|
|Method called on an object created using `new`|No Spring proxy|
|Method called through another Spring bean|Normally intercepted|

**Interview-ready answer:**

Spring's default transaction management uses proxy-based AOP. When a method calls another method in the same class, the call does not pass through the Spring proxy, so the transactional interceptor is bypassed. I would move the transactional method to another Spring-managed service and call it through dependency injection.

## **1. Why Kafka over RabbitMQ?**

Both Apache Kafka and RabbitMQ are messaging technologies, but they are designed around different messaging patterns.

[Kafka — Spring Boot Integration Complete Guide | by Satya Kaveti | Medium](https://images.openai.com/static-rsc-4/IXIjQq7r9yL0B2LR9-eLB8AQyAfGOdn1-wJH5eYjlCXgmL_IhCLM8SzPfIreruOBukNjM0m-iQwPZTmEjCPrvkgiaDqGIyKisoV5WiWXHoeqJDUdCY5Aql357u0iqwHx8Px2GM9_0VCEjkmiSULlSRC4Tn5YXDoFKEnz8IYxxdA?purpose=inline)

**Apache Kafka**

Distributed event streaming platform. Stores events durably and allows consumers to read them independently.

[Kafka vs. RabbitMQ: How to Choose the Right Message Queue for Your Microservices](https://images.openai.com/static-rsc-4/qj-H7NaSMpPMDp4M59crVXgLZfB8Zv1FkuIshCE-mQH0O3e3zIh2ToMjitdJqGgA8AQ2s-qqZaL_otn4Z9IFZY5M5TGkyxGCSzPqd7Q8Q_frR9d1jx_mhLfi5sRbB-rBfbDh-Gf9NoCk4yjAGIgCt5CwTFORRLpys2laEfg__wA?purpose=inline)

**RabbitMQ**

Traditional message broker. Routes messages through exchanges into queues for consumers.

### **Key differences**

|Feature|Kafka|RabbitMQ|
|---|---|---|
|Main purpose|Event streaming|Message queuing and routing|
|Message storage|Persistent, retained by configured policy|Queue-based storage and acknowledgement|
|Message consumption|Consumers pull records|Broker pushes deliveries (with consumer controls)|
|Replay|Consumers can re-read retained events|Not normally designed for replay after acknowledgement|
|Ordering|Within a partition|Within a queue, subject to delivery and consumer behaviour|
|Scaling|Partitions and consumer groups|Queues, consumers, clustering|
|Routing|Topics and partition keys|Exchanges, routing keys, bindings|
|Typical use|Event pipelines, analytics, event-driven systems|Task queues, routing, request processing|

### **Why choose Kafka?**

1. **High throughput:** Handles large volumes of events using partitioning and parallel processing.
    
2. **Message retention:** Events remain available for a configured retention period, even after a consumer reads them.
    
3. **Replay:** Consumers can reset offsets and process retained events again.
    
4. **Horizontal scalability:** Add brokers and partitions to scale workloads.
    
5. **Multiple consumer groups:** Different applications can independently consume the same topic.
    
6. **Event streaming:** Useful for continuously processing business events.
    

### **Practical example: E-commerce application**

When a customer places an order:

- Order Service publishes `OrderCreated`.
    
- Payment Service consumes it and processes payment.
    
- Notification Service consumes it and sends an email.
    
- Analytics Service consumes it and updates reporting data.
    

Each service can use its own consumer group and process the same event independently.

### **When should you choose RabbitMQ?**

RabbitMQ can be a better choice when you need:

- Complex message routing using exchanges and routing keys.
    
- Task distribution and work queues.
    
- Request/reply messaging.
    
- Flexible queue-level acknowledgement and routing patterns.
    

**Interview-ready answer:**

"Kafka is preferred when we need high-throughput event streaming, durable event retention, replay capability, horizontal scalability, and multiple independent consumers. RabbitMQ is often suitable for traditional message queuing and complex routing. The choice depends on the application's requirements rather than Kafka always being better."

## **2. How do partitions work in Kafka?**

A **partition** is a logical, ordered sequence of records inside a Kafka topic.

Kafka divides a topic into multiple partitions so that messages can be distributed across brokers and processed in parallel.

[All things Kafka - DEV Community](https://images.openai.com/static-rsc-4/DqEEx-xDjrg5xHA14DxSX52W9GJHkrUypD-yPUoFpY9KkD5eA8pCHjWW8I54BlPfiagvxaX8lEElYTxs50EEeem53qqfevYzhlpkp6boL7E9CPD5rkGHcNHDkgfd-AKMLzUnihPTo3CSJ-X1XPWUaQAlBORYa1hIhbB9zzW5SZY?purpose=inline)

[dev.to](https://dev.to/alamfatima1999/all-things-kafka-3cdb?utm_source=chatgpt.com)

### **Example**

Suppose we create a topic named `orders` with three partitions:

```
Topic: orders

Partition 0:  [O1] → [O4] → [O7] → [O10]
Partition 1:  [O2] → [O5] → [O8]
Partition 2:  [O3] → [O6] → [O9]
```

Each record receives an **offset** within its partition.

For example:

```
Partition 0:
Offset 0 → Order 101
Offset 1 → Order 104
Offset 2 → Order 107
```

An offset identifies a record's position within that partition. It is not a global topic-wide message number.

### **How does Kafka decide which partition receives a message?**

A producer can specify a partition directly, or use a key.

For example:

```
kafkaTemplate.send("orders", "customer-101", orderEvent);
```

Here:

- Topic: `orders`
    
- Key: `customer-101`
    
- Value: `orderEvent`
    

The producer's partitioner uses the key to select a partition. With Kafka's default keyed partitioning, the same key normally maps to the same partition while the partition count and partitioning configuration remain unchanged.

If no key is provided, the producer generally distributes records across partitions using its configured partitioning strategy.

### **How do consumers work with partitions?**

Suppose a topic has three partitions and a consumer group has three consumers:

**Topic: orders**

**P0**

Partition 0

Consumer 1

**P1**

Partition 1

Consumer 2

**P2**

Partition 2

Consumer 3

One consumer in a group can own multiple partitions, but a partition is assigned to at most one consumer in that group at a time.

Important rules:

- A partition can be consumed by multiple different consumer groups independently.
    
- Within one consumer group, a partition is assigned to only one consumer at a time.
    
- If there are more consumers than partitions, some consumers remain idle.
    
- Adding partitions can increase parallelism, but it can also change keyed partition mapping.
    

**Interview-ready answer:**

"A Kafka topic is divided into partitions. Each partition is an ordered log, and every record gets an offset within that partition. Partitions allow Kafka to distribute data across brokers and enable parallel consumption. Consumers in the same group divide the partitions among themselves, while different consumer groups can independently read the same topic."

## **3. A consumer crashes in the middle of a batch. What happens?**

This is a very important Kafka interview question because it tests your understanding of **offsets, commits, retries, and duplicate processing**.

First, understand the offset.

A consumer tracks how far it has processed records in each partition. It periodically commits its progress to Kafka.

### **Example**

Suppose a consumer reads five records:

```
Offset 0 → Order A
Offset 1 → Order B
Offset 2 → Order C
Offset 3 → Order D
Offset 4 → Order E
```

Assume:

- Order A is processed.
    
- Order B is processed.
    
- Order C is processed.
    
- The consumer crashes before processing Order D.
    
- The last committed offset indicates that processing should resume at offset 2.
    

When the consumer restarts or the partition is assigned to another consumer, it resumes from the committed position.

**Crash and recovery example**

Records processed

A, B, C

Crash occurs

Before D

Last committed position

**Offset 2**

After restart: C, D and E may be processed again.

This happens if the commit had not advanced past offset 2. A committed offset is the next position to read, not necessarily the last record processed.

### **What happens depends on offset commits**

|Situation|Result|
|---|---|
|Offset committed after processing|Resume from the next uncommitted position|
|Crash before commit|Some already-processed records may be processed again|
|Offset committed before processing finishes|Some records may be skipped after a crash|
|Processing and offset commit coordinated transactionally|Can provide stronger processing guarantees, within the supported transaction boundary|

### **At-least-once vs at-most-once**

**At-least-once delivery**

Process the message first, then commit the offset.

```
Read → Process → Commit offset
```

If the consumer crashes after processing but before committing, Kafka can deliver the record again.

This can cause duplicates, so the consumer should be idempotent.

**At-most-once delivery**

Commit the offset before processing.

```
Read → Commit offset → Process
```

If the consumer crashes after committing but before processing, the record may be lost from the application's processing perspective.

**Exactly-once processing**

Kafka supports transactional processing for certain Kafka-to-Kafka workflows, such as atomically writing output records and committing consumed offsets. This does not automatically make an external database update or payment API call exactly-once.

### **Spring Kafka example**

```
@KafkaListener(
    topics = "orders",
    groupId = "order-group"
)
public void consume(OrderEvent event) {

    System.out.println("Processing: " + event.getOrderId());

    // Business processing
}
```

Spring Kafka's acknowledgement and commit behaviour depends on the configured `AckMode`, listener type, and consumer settings. Understand these configurations rather than assuming every listener commits only after the entire batch.

**Interview-ready answer:**

"If a Kafka consumer crashes before committing its offsets, the records after the last committed position can be consumed again when the consumer restarts or another consumer takes over. This can cause duplicate processing. If offsets are committed before business processing completes, records can be skipped. Therefore, I would choose the appropriate commit strategy and make the consumer idempotent."

## **4. How do you keep messages in order?**

Kafka guarantees message ordering **within a single partition**, not across all partitions of a topic.

### **Example**

Suppose customer 101 performs three operations:

```
OrderCreated
PaymentCompleted
OrderShipped
```

If these messages go into different partitions, different consumers could process them in an unexpected order.

To maintain ordering for this customer, publish all three messages using the same key:

```
kafkaTemplate.send(
    "orders",
    "customer-101",
    orderCreatedEvent
);

kafkaTemplate.send(
    "orders",
    "customer-101",
    paymentCompletedEvent
);

kafkaTemplate.send(
    "orders",
    "customer-101",
    orderShippedEvent
);
```

Because the same key maps to the same partition, Kafka preserves their append order in that partition.

### **Important points**

1. Use a meaningful key, such as `orderId` or `customerId`.
    
2. Ensure related events use the same key.
    
3. Avoid parallel processing that reorders events after they have been read.
    
4. If using retries, consider how failed records affect the processing order.
    
5. Be careful when increasing the number of partitions: keyed records may map differently after the change.
    

### **Practical example**

For an order-processing system:

```
Key: order-1001

Partition 0:
OrderCreated
PaymentCompleted
OrderShipped
```

All events for `order-1001` are processed in partition order by the consumer assigned to that partition.

**Interview-ready answer:**

"Kafka guarantees ordering within a partition. To maintain ordering for a particular entity, I use its ID as the message key, such as orderId or customerId. This sends related events to the same partition. I also avoid concurrent processing or retry strategies that could reorder business operations after consumption."

## **5. How do you make a consumer idempotent?**

**Idempotency means processing the same message multiple times produces the same final business result as processing it once.**

This is important because Kafka consumers can receive duplicate messages, especially with at-least-once processing.

### **Practical example: Payment processing**

Suppose Kafka delivers this event:

```
{
  "eventId": "EVT-1001",
  "orderId": "ORD-101",
  "amount": 5000,
  "eventType": "PAYMENT_COMPLETED"
}
```

The consumer processes the payment successfully, but crashes before committing the Kafka offset.

After restarting, Kafka delivers the same event again.

Without idempotency:

```
First delivery  → Deduct ₹5,000
Second delivery → Deduct ₹5,000 again
```

This creates a duplicate payment or incorrect balance.

### **Solution: Use a unique event ID**

Store processed event IDs in a database.

Example table:

```
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP
);
```

Then process the event inside a database transaction.

```
@Transactional
public void processPayment(PaymentEvent event) {

    if (processedEventRepository
            .existsById(event.getEventId())) {
        return;
    }

    paymentService.process(event);

    processedEventRepository.save(
        new ProcessedEvent(event.getEventId())
    );
}
```

This is an illustrative example. A production implementation must also handle concurrent duplicate deliveries safely.

### **Important production consideration**

Checking `existsById()` alone is not sufficient because two consumers or concurrent executions could both check before either inserts the event.

A stronger implementation uses:

- A unique constraint on `event_id`.
    
- An atomic insert or database-specific conflict-handling operation.
    
- A database transaction that includes both the business update and the processed-event record.
    

For example:

```
BEGIN TRANSACTION

1. Insert event ID into processed_events.
2. If duplicate key → skip business processing.
3. Update payment/order/business data.
4. Commit transaction.

COMMIT
```

If the transaction fails, both the event record and business update roll back.

### **Other idempotency techniques**

|Technique|Example|
|---|---|
|Unique event ID|Prevent processing the same event twice|
|Unique business key|Prevent duplicate order creation|
|Database constraints|Enforce uniqueness at database level|
|Idempotency key|Prevent duplicate payment requests|
|Upsert|Insert or update without creating duplicate records|
|Inbox pattern|Store received events before processing them|

**Interview-ready answer:**

"Kafka can deliver duplicate messages, particularly with at-least-once processing. To make a consumer idempotent, I use a unique event ID and maintain a processed-events table. I enforce uniqueness at the database level and perform the business update and event-record insertion in the same transaction. This prevents duplicate business operations even when a message is delivered again."

## **6. What is a Dead Letter Queue (DLQ), and when do you use one?**

A **Dead Letter Queue (DLQ)** is a separate destination where messages are sent when they cannot be successfully processed after the configured retry attempts or when they encounter a non-retryable error.

In Kafka, a DLQ is commonly implemented as a separate Kafka topic, often named something like:

```
orders
orders.DLT
```

DLT means Dead Letter Topic.

### **Example**

Suppose your application consumes order events:

```
Kafka Topic: orders

Message 1 → Successfully processed
Message 2 → Successfully processed
Message 3 → Processing failed
```

Message 3 might fail because:

- Required data is missing.
    
- The event contains invalid information.
    
- A referenced business entity does not exist.
    
- A non-retryable business validation error occurs.
    

After the configured retry policy is exhausted, the message can be sent to the dead letter topic.

[Dead Letter Queues for Error Handling | Conduktor](https://images.openai.com/static-rsc-4/zAp_9TcgMx-eRdHGJzCLjcDdzhgtY4wunliHkKhIjU9DlbWiQgYxW-fqUOi_GhBg9QF6b3tLiWmBBIBvtwFGpS6Vkge5R0G62gDRKr7PFzGee1uZrQ0Jll9TOGBOkYM_OawQw9seVojS5NzK1stH2c92mlJMQzRkUKSOqj73RZM?purpose=inline)

[conduktor.io](https://www.conduktor.io/glossary/dead-letter-queues-for-error-handling?utm_source=chatgpt.com)

### **Typical processing flow**

```
Kafka Topic: orders
        |
        v
    Consumer
        |
        v
  Process Message
        |
    +---+---+
    |       |
 Success   Failure
    |       |
 Commit   Retry
            |
       Retry exhausted
            |
            v
       orders.DLT
            |
            v
      Investigate
            |
       Fix the issue
            |
            v
      Replay message
```

### **Spring Kafka example**

Spring Kafka provides `DefaultErrorHandler` and `DeadLetterPublishingRecoverer` for handling failures and publishing exhausted records to a dead letter topic.

Illustrative configuration:

```
@Bean
public DefaultErrorHandler errorHandler(
        KafkaTemplate<Object, Object> kafkaTemplate) {

    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(
            kafkaTemplate,
            (record, exception) ->
                new TopicPartition(
                    record.topic() + ".DLT",
                    record.partition()
                )
        );

    FixedBackOff backOff =
        new FixedBackOff(1000L, 3L);

    return new DefaultErrorHandler(
        recoverer,
        backOff
    );
}
```

This configures three retry attempts with a one-second interval before recovery sends the failed record to the DLT. Production configuration should also account for the DLT's partition count, publishing failures, serialization, and exception classification.

### **When should you use a DLQ?**

|Scenario|Recommended handling|
|---|---|
|Temporary network failure|Retry|
|Temporary database outage|Retry with backoff|
|Invalid message format|Usually DLQ|
|Missing required field|Usually DLQ|
|Business validation failure|DLQ or separate business rejection flow|
|Repeated processing failure|DLQ after retry exhaustion|

### **Important production considerations**

- Don't retry permanent errors indefinitely.
    
- Preserve the original event, headers, exception details and source information.
    
- Monitor the DLQ and alert when messages accumulate.
    
- Investigate and correct the underlying issue before replaying messages.
    
- Make replay processing idempotent.
    
- Avoid exposing sensitive data in error logs.
    

**Interview-ready answer:**

"A Dead Letter Queue is used to store messages that cannot be processed successfully after the configured retries. In Kafka, we commonly create a separate dead letter topic. For example, if an order event contains invalid data or repeatedly fails processing, we can send it to the DLT, investigate the issue, fix it, and replay it later. This prevents poison messages from continuously blocking normal processing."

# **Part 1: Database and JPA**

## **1. First-level vs second-level cache in Hibernate**

Hibernate provides two main levels of caching to reduce unnecessary database queries.

### **First-level cache (L1)**

First-level cache is associated with the Hibernate `Session` or JPA `EntityManager`.

- Enabled by default.
    
- Cannot be disabled in normal Hibernate usage.
    
- Shared only within the same persistence context.
    
- Stores managed entity instances.
    
- Cleared when the persistence context is cleared or closed.
    

**Example:**

```
@Transactional
public void getEmployee() {

    Employee e1 = entityManager.find(
        Employee.class, 101L
    );

    Employee e2 = entityManager.find(
        Employee.class, 101L
    );
}
```

What happens?

```
First find()
    |
    v
Database query
    |
    v
Store entity in L1 cache
    |
Second find()
    |
    v
Return entity from L1 cache
```

Both calls within the same persistence context normally return the same managed entity instance. The second call doesn't need another SELECT.

### **Second-level cache (L2)**

Second-level cache is associated with the Hibernate `SessionFactory` (and shared across its sessions).

- Optional; not enabled automatically in a typical Hibernate setup.
    
- Can be shared by multiple sessions.
    
- Requires a configured cache provider.
    
- Useful for frequently read, relatively stable data.
    

Common providers include Ehcache and Infinispan.

[🤯 @Cacheable vs First Level Cache vs Second Level Cache — Explained](https://images.openai.com/static-rsc-4/XiYejZR6kmcScf2Ez2BeoSUOEmCfZvAQCz7koGNjiGP_mHgzW2i3iZc0a0caBjiJjxP_ieJkVWZ_eGq805QYP8paoYE324xmi2JqkUKV9y754Xl02GLBW91DN6LerJ-OQEyZpGVwutJrHl5g6qGAM1gJ6NsN6B9DvKmDYPHQTXk?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/cacheable-vs-first-level-cache-second-explained-saumya-garg-07rmf?utm_source=chatgpt.com)

### **Comparison**

|Feature|First-level cache|Second-level cache|
|---|---|---|
|Scope|Session / EntityManager|SessionFactory|
|Default|Enabled|Optional|
|Shared across sessions|No|Yes|
|Configuration|Automatic|Requires configuration|
|Lifetime|Persistence context|Cache configuration/eviction|
|Main purpose|Avoid repeat reads in one session|Reuse cached data across sessions|

### **When would you use L2 cache?**

Suppose an application frequently reads country, state, or category information that rarely changes.

Instead of repeatedly querying the database from different sessions, L2 caching can reduce database reads.

**Interview-ready answer:**

"First-level cache is enabled by default and belongs to the Hibernate persistence context, so repeated entity reads within the same session can be served from memory. Second-level cache is optional and belongs to the SessionFactory, allowing multiple sessions to share cached entities. I would consider second-level caching for frequently read, relatively stable data."

## **2. What is the N+1 problem?**

The N+1 problem occurs when Hibernate executes:

- One query to fetch a list of parent entities.
    
- Additional queries to fetch related entities for each parent.
    

This can create many unnecessary database queries.

### **Example**

Suppose we have two entities:

```
@Entity
public class Department {

    @Id
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department")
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

Now fetch all departments:

```
List<Department> departments =
    entityManager.createQuery(
        "SELECT d FROM Department d",
        Department.class
    ).getResultList();
```

Then access employees:

```
for (Department department : departments) {
    System.out.println(department.getEmployees().size());
}
```

### **What happens internally?**

Suppose there are 100 departments.

```
-- Query 1: Fetch departments
SELECT * FROM department;

-- Query 2: Employees for department 1
SELECT * FROM employee WHERE department_id = 1;

-- Query 3: Employees for department 2
SELECT * FROM employee WHERE department_id = 2;

-- Continues...
```

Total:

\[ 1 + N = 1 + 100 = 101 \text{ queries} \]

This is the N+1 problem.

### **How do you fix it?**

**Solution 1: JOIN FETCH**

```
@Query("""
    SELECT DISTINCT d
    FROM Department d
    LEFT JOIN FETCH d.employees
    """)
List<Department> findAllWithEmployees();
```

Hibernate fetches departments and employees together.

**Solution 2: EntityGraph**

```
@EntityGraph(attributePaths = "employees")
@Query("SELECT d FROM Department d")
List<Department> findAllDepartments();
```

**Solution 3: DTO projection**

If you only need selected fields, fetch those fields instead of loading complete entities.

```
@Query("""
    SELECT new com.example.dto.EmployeeDTO(
        e.id, e.name, d.name
    )
    FROM Employee e
    JOIN e.department d
    """)
List<EmployeeDTO> findEmployeeDetails();
```

### **Important warning**

Don't blindly use `JOIN FETCH` for every relationship.

- Fetching multiple collections can cause large result sets.
    
- Fetch joining multiple bag collections can cause Hibernate's `MultipleBagFetchException`.
    
- Collection fetch joins combined with pagination can cause inefficient in-memory pagination or warnings.
    
- Use pagination, DTO projections, batch fetching, or separate queries where appropriate.
    

**Interview-ready answer:**

"The N+1 problem happens when Hibernate executes one query for parent records and then one additional query for each parent's related data. For example, fetching 100 departments and accessing employees can produce 101 queries. I can solve it using JOIN FETCH, EntityGraph, DTO projections, or batch fetching, depending on the use case."

## **3. How do you find and fix a slow query?**

This question tests your database troubleshooting approach.

Don't immediately add an index. First identify where the time is being spent.

### **Step 1: Identify the slow query**

Use:

- Application Performance Monitoring (APM).
    
- Application logs.
    
- Hibernate SQL logging in a controlled environment.
    
- Database slow-query logs.
    
- Database monitoring dashboards.
    

For example:

```
# Development/debugging only
spring.jpa.show-sql=true
logging.level.org.hibernate.SQL=DEBUG
```

For production, prefer structured logging, query statistics, and APM rather than enabling verbose SQL output indiscriminately.

### **Step 2: Check the execution plan**

For MySQL:

```
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 101;
```

Where supported, use:

```
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 101;
```

Look for:

- Full table scans.
    
- Missing or ineffective indexes.
    
- Incorrect join order.
    
- Large numbers of examined rows.
    
- Expensive sorting or temporary tables.
    
- Estimated versus actual row counts.
    

### **Step 3: Check indexes**

Suppose this query is slow:

```
SELECT *
FROM orders
WHERE customer_id = 101;
```

An index may help:

```
CREATE INDEX idx_orders_customer
ON orders(customer_id);
```

But an index is not free: it consumes storage and adds overhead to INSERT, UPDATE, and DELETE operations.

### **Step 4: Optimize the query**

Avoid fetching unnecessary columns:

```
-- Less efficient when only two fields are needed
SELECT *
FROM orders;

-- Fetch only required fields
SELECT id, total_amount
FROM orders;
```

Other improvements:

- Optimize joins.
    
- Avoid unnecessary subqueries.
    
- Use pagination.
    
- Avoid functions on indexed columns where they prevent index use.
    
- Review composite index column order.
    
- Reduce unnecessary database round trips.
    

### **Step 5: Check application-side causes**

Sometimes the SQL query itself is fast, but the API is slow.

Check:

- HikariCP connection-pool waiting.
    
- Hibernate N+1 queries.
    
- Lazy loading.
    
- External API calls.
    
- Serialization.
    
- Thread contention.
    
- Network latency.
    

### **Example investigation**

**Illustrative API latency**

# **3,000 ms**

Total API response time

|Operation|Time|
|---|---|
|SQL query|50 ms|
|External API|1,800 ms|
|Connection/thread waiting|700 ms|
|Serialization/network/other|450 ms|

Illustrative breakdown, not actual measured data.

Here, optimizing the SQL query alone won't solve the problem.

**Interview-ready answer:**

"First, I identify the slow query using APM, application metrics, or database slow-query logs. Then I inspect its execution plan using EXPLAIN or EXPLAIN ANALYZE. I check indexes, joins, scanned rows, and query structure. I also investigate application-side issues such as N+1 queries, connection-pool exhaustion, and external API latency. Finally, I measure performance again to confirm the improvement."

## **4. How do you handle two users updating the same row?**

This is a **concurrency problem**. When two users update the same database record at nearly the same time, one update can overwrite the other.

This is called a **lost update problem**.

### **Example**

Suppose a bank account has ₹10,000.

Two users read the same balance:

```
Initial balance = ₹10,000

User A reads ₹10,000
User B reads ₹10,000

User A withdraws ₹2,000
User B withdraws ₹3,000

User A writes ₹8,000
User B writes ₹7,000
```

Final balance becomes ₹7,000 instead of ₹5,000.

### **Solution 1: Optimistic locking**

Optimistic locking assumes conflicts are relatively uncommon. It uses a version column to detect whether another transaction has modified the row.

```
@Entity
public class Account {

    @Id
    private Long id;

    private BigDecimal balance;

    @Version
    private Long version;
}
```

Hibernate uses the version in its update condition, conceptually:

```
UPDATE account
SET balance = 8000, version = 2
WHERE id = 101 AND version = 1;
```

If another transaction has already changed the version, the update affects zero rows and Hibernate reports an optimistic locking failure.

You can handle it:

```
try {
    accountService.withdraw(accountId, amount);
} catch (OptimisticLockingFailureException ex) {
    // Return a conflict response or retry safely
}
```

In practice, exception types depend on whether you use Spring Data JPA, Hibernate, and where the exception is translated.

### **Solution 2: Pessimistic locking**

Pessimistic locking locks the database row so another transaction cannot acquire the conflicting lock until the current transaction completes.

Spring Data JPA example:

```
public interface AccountRepository
        extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findByIdForUpdate(Long id);
}
```

Usage:

```
@Transactional
public void withdraw(Long id, BigDecimal amount) {

    Account account = repository
        .findByIdForUpdate(id)
        .orElseThrow();

    if (account.getBalance().compareTo(amount) < 0) {
        throw new IllegalArgumentException(
            "Insufficient balance"
        );
    }

    account.setBalance(
        account.getBalance().subtract(amount)
    );
}
```

The database generally generates a locking query equivalent to `SELECT ... FOR UPDATE`, depending on the database.

### **Optimistic vs pessimistic locking**

|Feature|Optimistic|Pessimistic|
|---|---|---|
|Mechanism|Version check|Database lock|
|Blocking|Usually no row lock during normal read|Conflicting transactions may wait|
|Conflict handling|Detect and retry/reject|Wait for lock or timeout|
|Best for|Low-to-moderate contention|High contention on specific rows|
|Risk|Retry/conflict failures|Deadlocks and lock waits|

**Interview-ready answer:**

"If two users update the same row, I need to prevent lost updates. For low-contention scenarios, I prefer optimistic locking using JPA's `@Version` field. If there is high contention, such as updating a shared account balance, I may use pessimistic locking with `PESSIMISTIC_WRITE`. The choice depends on contention, transaction duration, and business requirements."

# **Part 2: System Design**

## **1. Design a payment system**

A payment system must handle correctness, security, reliability, duplicate requests, and transaction consistency.

The most important requirement is:

**A payment must not be charged twice, even if a request is repeated or a service crashes.**

### **High-level architecture**

[Composite vs Covering Index: The Complete Story](https://images.openai.com/static-rsc-4/fVXwMHHSyEVDw7UKJsND6TXHzTAbWgSbjWe0D4Qg5wPOwiCdG30tATeDeA170TXKmzXg-n_oUowQm180FP-vZx-ZEhcSgaGFdgg3bdPbfctWylVLO1xu-1Kqt15N0Mpq1zjcia8A6sCGptEsVCy6PNz6iKpJv9HgC88ywxL8I1I?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/composite-vs-covering-index-complete-story-suraj-hodawadekar-b35nf?utm_source=chatgpt.com)

A practical architecture:

```
             Client
                |
                v
           API Gateway
                |
                v
          Payment Service
                |
       +--------+---------+
       |                  |
       v                  v
  Payment DB        Payment Provider
       |
       v
 Transactional Outbox
       |
       v
      Kafka
       |
   +---+----------------+
   |                    |
   v                    v
Order Service     Notification Service
```

### **Main components**

|Component|Responsibility|
|---|---|
|API Gateway|Authentication, routing, rate limiting|
|Payment Service|Payment business logic|
|Payment Database|Store payment status and transaction details|
|Payment Provider|Process card/UPI/bank payment|
|Kafka|Publish payment events|
|Order Service|Update order status|
|Notification Service|Send confirmation or failure notification|

### **Payment flow**

Suppose a customer makes a payment of ₹5,000.

**Step 1: Client sends a payment request**

```
POST /api/v1/payments
Idempotency-Key: payment-request-123
```

```
{
  "orderId": "ORD-101",
  "amount": 5000,
  "currency": "INR"
}
```

**Step 2: Validate the request**

- Authenticate the user.
    
- Verify order ownership.
    
- Validate amount and currency against trusted server-side order data.
    
- Check whether the idempotency key has already been used.
    

**Step 3: Create payment record**

```
payment_id: PAY-101
order_id: ORD-101
amount: 5000
status: PENDING
```

Use a database uniqueness constraint for the idempotency key, scoped appropriately to the customer or merchant.

**Step 4: Call payment provider**

The payment service sends a request to the external payment provider.

Pass a stable provider-side idempotency key where supported.

**Step 5: Update payment status**

Possible statuses:

```
PENDING
    |
    +----> SUCCESS
    |
    +----> FAILED
    |
    +----> UNKNOWN / REQUIRES_RECONCILIATION
```

The `UNKNOWN` case matters. For example, the provider may process the payment, but the application times out before receiving its response. A timeout does not prove the payment failed.

**Step 6: Publish payment event**

After the payment state is reliably stored, publish an event such as:

```
{
  "eventId": "EVT-101",
  "paymentId": "PAY-101",
  "orderId": "ORD-101",
  "status": "SUCCESS"
}
```

Use the transactional outbox pattern to avoid losing the event between the database commit and Kafka publication.

**Step 7: Update order and notify customer**

- Order Service consumes `PaymentCompleted`.
    
- Order status changes to `CONFIRMED`.
    
- Notification Service sends confirmation.
    

### **Important payment-system requirements**

1. Idempotency to prevent duplicate charges.
    
2. ACID transactions for local payment database changes.
    
3. Provider-side idempotency where supported.
    
4. Authentication and authorization.
    
5. Encryption of sensitive information.
    
6. Audit logs and reconciliation.
    
7. Retry policies with limits and backoff.
    
8. Monitoring, alerting, and tracing.
    
9. Refund and reversal support.
    
10. Never treat an unknown provider outcome as a definite failure.
    

**Interview-ready answer:**

"I would design a payment service behind an API gateway, with a relational database for payment records and an external payment provider for processing. I would use idempotency keys to prevent duplicate payments, maintain payment states such as PENDING, SUCCESS, FAILED and UNKNOWN, and use the transactional outbox to publish reliable payment events to Kafka. Downstream services would consume events idempotently. I would also implement reconciliation for uncertain provider outcomes."

## **2. How would you handle 1 million transactions an hour?**

First, calculate the approximate throughput.

\[ \frac{1,000,000}{3600} \approx 277.78 \]

Average throughput

# **278 TPS**

Transactions per second, averaged over one hour.

This average is not necessarily the peak. Real applications can have sudden traffic spikes.

For example, if peak traffic is five times the average:

\[ 278 \times 5 = 1,390 \text{ TPS} \]

So we should design and test against expected peak traffic, not just the average.

### **Architecture**

```
             Clients
                |
                v
           Load Balancer
                |
                v
           API Gateway
                |
                v
        Multiple App Instances
                |
        +-------+-------+
        |               |
        v               v
   Payment Service   Other Services
        |
        v
   Relational Database
        |
        v
  Transactional Outbox
        |
        v
       Kafka
        |
    +---+----------+
    |              |
    v              v
Consumers      Analytics
```

### **How to handle the load**

**1. Horizontal scaling**

Run multiple application instances behind a load balancer.

```
Instance 1
Instance 2
Instance 3
Instance 4
```

Scale based on CPU, memory, request rate, latency, and queue depth.

**2. Database optimization**

- Create appropriate indexes.
    
- Use connection pooling.
    
- Optimize SQL and transaction duration.
    
- Avoid unnecessary joins and N+1 queries.
    
- Use pagination for large reads.
    
- Consider partitioning large tables based on actual access patterns.
    
- Monitor database write throughput and lock contention.
    

**3. Use Kafka for asynchronous work**

Don't make the payment API wait for unrelated tasks such as:

- Sending emails.
    
- Analytics.
    
- Audit event processing.
    
- Non-critical notifications.
    

Publish events and process those workloads asynchronously.

Important: the core payment result must still be handled reliably. Asynchronous messaging does not mean ignoring payment consistency.

**4. Use caching carefully**

Redis or another cache can help with frequently read reference data, but don't use a potentially stale cache as the authoritative source for payment balances or payment status.

**5. Control database connections**

More application instances can mean more database connections.

For example:

```
10 instances × 50 connections
= 500 possible database connections
```

The database must be able to handle that connection load. Tune pool sizes based on actual database capacity and workload.

**6. Load testing**

Use tools such as JMeter, Gatling, or k6 to simulate:

- Average load.
    
- Peak load.
    
- Sudden traffic spikes.
    
- Long-duration traffic.
    
- Database slowdown.
    
- Downstream service failure.
    

Measure p95/p99 latency, error rate, throughput, CPU, memory, DB connections, and Kafka consumer lag.

### **Interview-ready answer**

"One million transactions per hour is approximately 278 transactions per second on average. I would first determine peak traffic and transaction complexity. Then I would scale application instances horizontally, optimize database queries and indexes, tune connection pools, and use Kafka for asynchronous downstream workloads. I would also load-test the system and monitor latency, throughput, errors, database performance, and consumer lag. The final capacity must be proven through benchmarks rather than assumed."

## **3. Saga vs 2PC**

Both patterns deal with consistency across multiple services or databases, but they work differently.

### **2PC – Two-Phase Commit**

Two-phase commit is a distributed transaction protocol that coordinates multiple participants through a coordinator.

It has two phases.

**Phase 1: Prepare**

The coordinator asks all participating databases whether they can commit.

```
Coordinator
   |
   +----> Database A: PREPARE
   |
   +----> Database B: PREPARE
   |
   +----> Database C: PREPARE
```

Each participant prepares its transaction and holds the necessary resources or locks.

**Phase 2: Commit or rollback**

If all participants vote to commit, the coordinator instructs all to commit. If any participant cannot prepare, the coordinator instructs them to roll back.

```
All participants prepared?
          |
      +---+---+
      |       |
     Yes      No
      |       |
    COMMIT  ROLLBACK
```

The protocol can block while waiting for the coordinator or other participants, particularly during failures.

### **Saga pattern**

Saga breaks a distributed business transaction into multiple local transactions.

Each service commits its own database transaction. If a later step fails, the system executes compensating actions for previously completed steps.

Example: Order placement.

```
1. Create Order
       |
       v
2. Reserve Inventory
       |
       v
3. Process Payment
       |
       v
4. Confirm Order
```

Suppose payment fails after inventory is reserved.

The system performs compensation:

```
Payment Failed
       |
       v
Release Inventory
       |
       v
Mark Order as Failed
```

Compensation is a new business action, not a magical rollback of an already committed database transaction.

### **Comparison**

|Feature|2PC|Saga|
|---|---|---|
|Transaction type|Distributed atomic commit protocol|Sequence of local transactions|
|Coordination|Coordinator|Orchestrator or choreography|
|Locks/resources|May hold locks during prepare|Local transactions release locks after commit|
|Consistency|Atomic commit when protocol completes|Eventual consistency|
|Failure handling|Commit/rollback protocol|Compensating transactions|
|Availability|Can block during failures|Designed for distributed progress, with retries and recovery|
|Common use|Supported distributed transaction environments|Microservice business workflows|

### **Saga implementation styles**

**Orchestration:** A central orchestrator tells each service what action to perform.

**Choreography:** Services react to events and publish the next event.

**Interview-ready answer:**

"2PC coordinates multiple participants to commit or roll back a distributed transaction using prepare and commit phases. Saga uses a sequence of local transactions, with compensating transactions if a later step fails. In microservice architectures, Saga is commonly preferred because services own their databases and we generally want to avoid holding distributed locks across long-running business workflows."

## **4. What is the Transactional Outbox, and why do you need it?**

The transactional outbox solves the **dual-write problem**.

The dual-write problem occurs when an application needs to:

1. Update its database.
    
2. Publish an event to Kafka.
    

These are two independent operations. They can fail separately.

### **Problem without an outbox**

Suppose an order is created.

```
1. Save order in database → SUCCESS
2. Publish OrderCreated to Kafka → FAILURE
```

Now the order exists, but downstream services never receive the event.

The opposite failure is also possible: the event gets published, but the database transaction rolls back.

### **Solution: Transactional Outbox**

Store the business data and event record in the same database transaction.

[Outbox Pattern for Reliable Event Publishing | Conduktor](https://images.openai.com/static-rsc-4/W5LVi_TQcPZQZ4LBWH_Pkz8ECnpW8pAsw3nbZjWkvK9bHc0D-XmfooOZovJzq4Z3uUOEpeWQlrT2vVdeBOCkRWTUAkKFu38pBHvCDAnfWfP8aI4NN8XSHYvfLh1dJ61nhL_S-DEEKr9kCNdKknmDbZ2xF1IeBcIMWrB2tMOuqC8?purpose=inline)

[conduktor.io](https://www.conduktor.io/glossary/outbox-pattern-for-reliable-event-publishing?utm_source=chatgpt.com)

### **How it works**

```
Order Service
      |
      v
Database Transaction
      |
      +----> Insert Order
      |
      +----> Insert Outbox Event
      |
      v
     COMMIT
      |
      v
Outbox Publisher / CDC
      |
      v
     Kafka
      |
      v
Downstream Consumers
```

Example table:

```
CREATE TABLE outbox_event (
    id VARCHAR(100) PRIMARY KEY,
    aggregate_id VARCHAR(100),
    event_type VARCHAR(100),
    payload JSON,
    created_at TIMESTAMP,
    published BOOLEAN DEFAULT FALSE
);
```

Spring Boot example:

```
@Transactional
public void createOrder(Order order) {

    orderRepository.save(order);

    OutboxEvent event = new OutboxEvent(
        UUID.randomUUID().toString(),
        order.getId().toString(),
        "OrderCreated",
        serialize(order)
    );

    outboxRepository.save(event);
}
```

Both inserts participate in the same local database transaction.

A separate publisher reads unpublished events and sends them to Kafka. It can use polling or change data capture (CDC), such as Debezium.

### **Important: Outbox does not automatically guarantee exactly-once delivery**

Consider this scenario:

1. Publisher sends an event to Kafka successfully.
    
2. Publisher crashes before marking the outbox row as published.
    
3. Publisher restarts and sends the event again.
    

The event can be duplicated.

Therefore:

- Give each event a unique ID.
    
- Make consumers idempotent.
    
- Track publication state safely.
    
- Use retries and monitoring.
    
- Consider CDC for efficient change capture.
    

**Interview-ready answer:**

"The transactional outbox solves the dual-write problem. Instead of independently updating the database and publishing to Kafka, I store the business record and an event record in the same database transaction. A separate publisher or CDC process sends the event to Kafka. This prevents the event from being lost when the business database transaction commits, although duplicate publication is still possible, so consumers must be idempotent."

## **5. Each service has its own database. How do you run a query that needs data from two of them?**

This is a common microservices architecture question.

Suppose:

- Order Service owns the Order Database.
    
- Customer Service owns the Customer Database.
    

You need to display:

```
Order ID | Customer Name | Order Amount
```

But the order and customer information are stored in different databases.

### **Important principle**

In microservices, each service should own its database. Other services should not directly access its tables.

Avoid tightly coupling services through cross-database SQL joins.

### **Solution 1: API composition**

A separate API or backend-for-frontend calls both services and combines their responses.

[Microservices Aggregator Pattern in Java: Building Efficient Composite Services in Java | Java Design Patterns](https://images.openai.com/static-rsc-4/vPjJuLz96cYnS8Q4BGjZpYXquQGAjRixjSMgllHki8jBXiyf1Y5l9dc_kQHu3aqY_ZjquGElSh-ThW2fYy-r2QV9b5Rod2qDeXNBqdL9HvZer3naj_PTrQ_MgAn5rzfiRJD4kgD5X9_PXwqLrAoE-4ONlnUuC-WUtsZekdG9pPc?purpose=inline)

[java-design-patterns.com](https://java-design-patterns.com/patterns/microservices-aggregrator/?utm_source=chatgpt.com)

```
          API / Aggregator
             /       \
            v         v
      Order Service  Customer Service
            |         |
            v         v
       Order DB    Customer DB
            \         /
             \       /
              Combine
                 |
                 v
             API Response
```

Example:

```
public OrderDetails getOrderDetails(Long orderId) {

    Order order = orderClient.getOrder(orderId);

    Customer customer =
        customerClient.getCustomer(order.getCustomerId());

    return new OrderDetails(
        order.getId(),
        customer.getName(),
        order.getAmount()
    );
}
```

Advantages:

- Simple to implement.
    
- Data remains owned by each service.
    
- Useful when only a small number of services are involved.
    

Disadvantages:

- Increased latency due to multiple network calls.
    
- One unavailable service can affect the combined response.
    
- Need timeouts, fallbacks, and possibly parallel requests.
    

### **Solution 2: API composition with parallel calls**

If calls are independent, they can be made concurrently using `CompletableFuture`, WebClient, or another asynchronous mechanism.

This reduces sequential waiting time, but requires careful error handling and timeouts.

### **Solution 3: CQRS and materialized view**

If the application frequently needs combined data, create a read model that stores the required information.

```
Order Service ----\
                   \
                    Kafka
                   /   \
Customer Service -/     |
                         v
                 Read Model Service
                         |
                         v
                   Read Database
                         |
                         v
                  Combined Query
```

Order and customer events update the read model asynchronously.

Advantages:

- Fast queries.
    
- Avoids multiple service calls for every read.
    
- Useful for reports and dashboards.
    

Disadvantages:

- Eventual consistency.
    
- Additional infrastructure.
    
- Need to handle duplicate events and out-of-order updates.
    

### **Solution 4: Data warehouse / analytics platform**

For complex analytical queries across many services, use a data warehouse or lakehouse populated through data pipelines.

Don't use this as a replacement for real-time transactional queries.

### **Which approach should you choose?**

|Requirement|Approach|
|---|---|
|Small number of services, occasional combined query|API composition|
|Frequently accessed combined read data|CQRS/materialized view|
|Large analytical queries|Data warehouse|
|Immediate consistency across service-owned databases|Requires explicit distributed workflow/design; don't assume a simple join solves it|

**Interview-ready answer:**

"When each microservice owns its database, I avoid directly joining their databases because that creates tight coupling. For occasional queries, I use API composition to call both services and combine their responses. For frequent, read-heavy queries, I would build a materialized read model using events and Kafka. This improves read performance but introduces eventual consistency."

## **6. How does distributed locking work?**

A distributed lock is a mechanism that allows only one process or service instance at a time to perform a protected operation across multiple machines.

A normal Java `synchronized` block works only within a single JVM. It cannot coordinate multiple application instances.

### **Example**

Suppose your application has three instances:

```
Instance 1
Instance 2
Instance 3
```

All three run the same scheduled job at 2 AM.

Without coordination, all three may execute the job and generate duplicate reports.

A distributed lock ensures only one instance obtains the lock.

### **How does it work?**

```
Instance 1 ----\
Instance 2 -----+----> Distributed Lock Store
Instance 3 ----/             |
                              v
                      Only one acquires
                              |
                              v
                        Execute Job
                              |
                              v
                         Release Lock
```

### **Common approaches**

**1. Redis distributed lock**

A simple Redis lock can use:

```
SET lock:daily-report unique-token NX PX 30000
```

Meaning:

- `NX`: only set the key if it doesn't already exist.
    
- `PX 30000`: set a 30-second expiration.
    
- `unique-token`: identifies the lock owner.
    

If Redis successfully creates the key, the instance owns the lock.

To release it safely, the owner must verify that the stored token matches its own token before deleting the key. This should be done atomically, for example with a Lua script.

Never blindly delete a lock key: it may have expired and been acquired by another process.

**2. Database-based locking**

A database can provide locking using row-level locks, unique constraints, or lease records.

**3. ZooKeeper-based coordination**

ZooKeeper supports distributed coordination primitives, including ephemeral sequential nodes that can be used to implement locks.

### **Important challenges**

- **Lock expiration:** What happens if the task takes longer than the lock TTL?
    
- **Crash recovery:** The lock should eventually become available if the owner crashes.
    
- **Network partitions:** A process might believe it still owns the lock after losing communication.
    
- **Stale lock owner:** An old process might continue operating after its lock has expired.
    
- **Fencing tokens:** Monotonically increasing tokens can help downstream resources reject operations from stale lock owners.
    

### **Distributed lock vs database transaction lock**

|Feature|Distributed lock|Database row lock|
|---|---|---|
|Scope|Multiple application instances|Database transactions|
|Typical tools|Redis, ZooKeeper|`SELECT FOR UPDATE`|
|Purpose|Coordinate distributed work|Protect database rows|
|Expiration|Often lease-based|Usually transaction-bound|
|Common use|Scheduled jobs, coordination|Concurrent database updates|

### **Spring Boot example: ShedLock**

For scheduled tasks, ShedLock is a practical library.

```
@Scheduled(cron = "0 0 2 * * *")
@SchedulerLock(
    name = "dailyReportJob",
    lockAtMostFor = "10m",
    lockAtLeastFor = "1m"
)
public void generateReport() {

    // Generate daily report
}
```

ShedLock uses a shared lock provider, such as a database or Redis, to coordinate instances.

It is important to configure lock durations correctly. ShedLock is a coordination mechanism, not a substitute for idempotency or protection against stale lock owners.

**Interview-ready answer:**

"A distributed lock coordinates access to a shared resource across multiple application instances. For example, if three Spring Boot instances run the same scheduled job, a shared Redis or database lock can allow only one instance to execute it at a time. I would also handle lock expiration, safe release, crashes, and stale owners. For scheduled Spring jobs, ShedLock is one practical option."

# **Part 3: Production and Deployment**

## **1. Blue-green vs canary deployment**

Both are deployment strategies used to release new application versions while reducing production risk.

### **Blue-green deployment**

Two environments are maintained:

- Blue: current production version.
    
- Green: new application version.
    

The new version is deployed to Green and tested. Once validated, traffic is switched from Blue to Green.

[5 Must-Know Deployment Strategies - by Saurabh Dashora](https://images.openai.com/static-rsc-4/li2dib3Nf-4pWrAYHf3qIhdZcEwHjPh9pYncGsv4XF-1xkSYOSt_26SNx353ZiobYS2NcxXtqieCaO7R6IdkYy1Bngrq36gjlYTxQ2KyY01ihnXm7_v3DRvVkhZOFyh-43T-DqL2RAt8HpTctOCSJaBr1uH-A2-Chx3TJ6dQz2k?purpose=inline)

[newsletter.systemdesigncodex.com](https://newsletter.systemdesigncodex.com/p/5-must-know-deployment-strategies?utm_source=chatgpt.com)

Example:

```
Before deployment:

Users ---> Blue (Version 1)

After deployment and testing:

Users ---> Green (Version 2)
```

If something goes wrong, traffic can be switched back to Blue, provided the database and other shared dependencies remain compatible.

**Advantages:**

- Fast traffic switching.
    
- Easy application rollback.
    
- New environment can be tested before release.
    

**Disadvantages:**

- Requires capacity for two environments.
    
- Database schema changes can complicate rollback.
    
- Background jobs and scheduled tasks need special handling to avoid duplicate execution.
    

### **Canary deployment**

Canary deployment gradually releases a new version to a small percentage of users.

Example:

```
100% traffic
     |
     v
Version 1

Canary release:

95% → Version 1
 5% → Version 2

After successful monitoring:

50% → Version 1
50% → Version 2

Final:

100% → Version 2
```

Monitor errors, latency, CPU, business metrics, and user impact at each stage.

[Release Strategies in Kubernetes: From Canary Deployments to Progressive Delivery | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/cJv-pV783BplnCagXuIGxMXBqXegytfCgb2d41e4L1IX2b9mRyj1mQ3xopxBN8MN81iTAJ39b2j7Osb6AhkIOuVlX5tNp4hJOVoSgoWRxWZeSjggWFFNZ4gCgGwEMAct72L7vXbZddVK5lE8azgCzPT-izJFcsihlrKBHd54J3A?purpose=inline)

[medium.com](https://medium.com/%40salwan.mohamed/release-strategies-in-kubernetes-from-canary-deployments-to-progressive-delivery-b8ea8fdf7906?utm_source=chatgpt.com)

### **Comparison**

|Feature|Blue-green|Canary|
|---|---|---|
|Release strategy|Switch traffic between environments|Gradually increase traffic|
|Initial new-version traffic|Usually all after switch|Small percentage|
|Rollback|Switch back to old environment|Reduce or stop new-version traffic|
|Resource cost|Often higher|Depends on rollout setup|
|Risk exposure|Can be high immediately after switch|Limited initially|
|Best for|Quick environment switching|Gradual risk-controlled rollout|

**Interview-ready answer:**

"Blue-green deployment maintains two environments and switches traffic from the old version to the new version after validation. Canary deployment gradually sends a small percentage of traffic to the new version and increases it after monitoring. Blue-green provides a fast switchback, while canary helps detect issues with limited user exposure."

## **2. What is a Circuit Breaker?**

A circuit breaker is a design pattern used to prevent repeated calls to an unhealthy downstream service.

Suppose Payment Service calls Notification Service.

Notification Service becomes unavailable or starts responding very slowly.

Without a circuit breaker:

- Payment Service continues calling it.
    
- Requests accumulate.
    
- Threads remain occupied waiting for responses.
    
- Resource consumption increases.
    
- Failure can spread to other services.
    

A circuit breaker temporarily stops calls to the failing service.

### **Three circuit breaker states**

CLOSED

**Normal operation**

Requests are allowed through. The circuit breaker monitors failures.

OPEN

**Service is unhealthy**

Calls are rejected immediately or handled through a fallback, without contacting the downstream service.

HALF_OPEN

**Recovery testing**

A limited number of test calls are allowed. Success can close the circuit; continued failures reopen it.

### **State transition**

```
       CLOSED
          |
   Failure threshold
       reached
          |
          v
        OPEN
          |
   Wait duration
      expires
          |
          v
      HALF_OPEN
        /    \
   Success   Failure
      |         |
      v         v
   CLOSED     OPEN
```

### **Spring Boot example using Resilience4j**

```
@CircuitBreaker(
    name = "notificationService",
    fallbackMethod = "notificationFallback"
)
public String sendNotification() {

    return restClient.get()
        .uri("http://notification-service/send")
        .retrieve()
        .body(String.class);
}

public String notificationFallback(
        Exception exception) {

    return "Notification temporarily unavailable";
}
```

Illustrative configuration:

```
resilience4j:
  circuitbreaker:
    instances:
      notificationService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

Here, the circuit breaker evaluates a sliding window of calls and opens when the configured failure threshold is reached.

Actual configuration also needs appropriate timeouts, exception classification, and monitoring. A circuit breaker does not replace retries or timeouts.

### **Circuit breaker vs retry**

|Circuit breaker|Retry|
|---|---|
|Stops calls to an unhealthy service|Attempts a failed operation again|
|Protects system resources|Helps recover from transient failures|
|Opens after a failure threshold|Runs according to retry policy|
|Avoids continuously hitting a failing service|Can increase load if misconfigured|

**Interview-ready answer:**

"A circuit breaker prevents cascading failures when a downstream service becomes unhealthy. It has three states: Closed, Open, and Half-Open. In Closed state, requests pass normally. In Open state, requests are rejected or handled through a fallback. In Half-Open state, limited test requests check whether the service has recovered. I would combine it with timeouts, bounded retries, and monitoring."

## **3. How do you rate limit an API?**

Rate limiting controls how many requests a client can make within a specified time period.

It protects APIs from:

- Excessive traffic.
    
- Accidental request loops.
    
- Abuse and brute-force attempts.
    
- Resource exhaustion.
    
- Unfair resource consumption.
    

### **Example**

Suppose an API allows:

```
100 requests per minute per user
```

If a user sends 101 requests within that period, the additional request may be rejected.

The API commonly returns:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

`429` means the client has exceeded the rate limit.

### **Common rate-limiting algorithms**

**1. Fixed window**

Allows a fixed number of requests per time window.

Example: 100 requests per minute.

Simple, but a client can send 100 requests at the end of one window and another 100 immediately after the next window starts.

**2. Sliding window**

Tracks requests over a moving time interval.

This reduces the boundary burst problem of fixed windows.

**3. Token bucket**

A bucket stores tokens. Each request consumes a token, and tokens are replenished at a configured rate.

Example:

```
Bucket capacity = 100 tokens
Refill rate = 10 tokens/second

Request arrives
      |
      v
Token available?
   /       \
 Yes        No
  |          |
Allow      Reject
request    request
```

Token bucket permits controlled bursts while enforcing an average rate.

**4. Leaky bucket**

Requests enter a queue and are processed at a controlled rate. Depending on the implementation, excess requests may be rejected when the queue is full.

### **Where should rate limiting happen?**

Commonly at the API Gateway.

```
Client
   |
   v
API Gateway
   |
Rate Limiter
   |
   +---- Within limit ---> Backend Service
   |
   +---- Exceeded -------> HTTP 429
```

For a distributed application with multiple gateway instances, use a shared rate-limit store or gateway-native distributed rate-limiting mechanism. Redis is a common choice.

### **Spring Cloud Gateway example**

A simplified configuration:

```
spring:
  cloud:
    gateway:
      routes:
        - id: payment-service
          uri: http://localhost:8081
          predicates:
            - Path=/api/payments/**
          filters:
            - name: RequestRateLimiter
              args:
                key-resolver: "#{@userKeyResolver}"
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

This is a conceptual configuration; it requires the relevant Spring Cloud Gateway Redis rate-limiter dependency and a configured `userKeyResolver` bean.

The key resolver might identify users by authenticated user ID, API key, or another suitable identity. Avoid relying only on IP addresses when many users share a NAT address.

### **Interview-ready answer**

"Rate limiting controls the number of API requests a client can make within a given time. I can use algorithms such as fixed window, sliding window, token bucket, or leaky bucket. In a Spring Boot microservice architecture, I would generally enforce it at the API Gateway, using a shared store such as Redis for distributed rate limiting. When the limit is exceeded, I return HTTP 429 with appropriate retry information."

## **4. How do you trace one request across six services?**

This is called **distributed tracing**.

In a microservices application, a single user request may travel through several services.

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
Inventory Service
  |
  v
Notification Service
  |
  v
Analytics Service
```

If the complete request takes five seconds, we need to identify which service is responsible for the delay.

Normal application logs from individual services may not be enough.

### **Solution: Distributed tracing**

Use a distributed tracing system such as:

- OpenTelemetry for instrumentation and context propagation.
    
- Jaeger for trace visualization.
    
- Zipkin for distributed tracing.
    
- APM platforms such as Datadog or New Relic.
    

### **Trace ID and Span ID**

**Trace ID:** Identifies the complete request across all services.

**Span ID:** Identifies one individual operation within that trace.

Example:

```
Trace ID: TRACE-1001

API Gateway
   Span: SPAN-01
       |
       v
Order Service
   Span: SPAN-02
       |
       v
Payment Service
   Span: SPAN-03
       |
       v
Inventory Service
   Span: SPAN-04
       |
       v
Notification Service
   Span: SPAN-05
       |
       v
Analytics Service
   Span: SPAN-06
```

All spans belong to the same trace, and child spans identify their parent relationships.

[System Design Series Part 10: Monitoring & Observability - Wasil Zafar](https://images.openai.com/static-rsc-4/Mermx16W1wLZuJRFgewqDV7oguFzQ3sihuxSbqFiFAjWm3CbN_V3PW2v8GAWMXN0_baBcG2-pau-v1AIA3Xnj1_7Hdbt8m2QahaMeM31S8yW3G19tWllUyjR6qCOLGFfKwj7Nc5V6sSVD_huXHzNX_gszHlyu9zsQx2YUM0aK_8?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/system-design/system-design-monitoring-observability.html?utm_source=chatgpt.com)

### **How does it work?**

**Step 1: Request enters API Gateway**

A trace is started or an existing trace context is continued.

**Step 2: Propagate trace context**

The gateway passes tracing headers to the next service, commonly using the W3C Trace Context format:

```
traceparent: 00-<trace-id>-<parent-span-id>-01
```

**Step 3: Each service creates spans**

Order Service creates its span, then passes context to Payment Service.

The same continues through the other services.

**Step 4: Export trace data**

OpenTelemetry instrumentation exports spans to a collector or tracing backend.

**Step 5: Analyze the trace**

The tracing UI shows how long each service took.

### **Example performance investigation**

**Illustrative distributed trace**

# **2,000 ms**

Total request duration

API Gateway

100 ms

Order Service

200 ms

Payment Service

1200 ms

Inventory Service

250 ms

Notification Service

150 ms

Analytics Service

100 ms

Illustrative timings. Real service spans can overlap, so their durations do not always add up to total request duration.

Here, Payment Service is the main area to investigate.

### **What about Kafka?**

For asynchronous messaging, tracing context should be propagated through Kafka message headers.

This allows the trace to continue from the producer to the consumer, even though processing happens asynchronously.

### **Logging vs metrics vs tracing**

|Observability tool|What it tells you|
|---|---|
|Logs|What happened?|
|Metrics|How often and how much?|
|Traces|Where did the request spend its time?|

**Interview-ready answer:**

"I would use distributed tracing with OpenTelemetry. The API Gateway creates or continues a trace and propagates trace context across all six services using standard headers. Each service creates spans for its operations and exports them to a tracing backend such as Jaeger. I can then inspect the complete trace, identify the slow service, and correlate it with logs and metrics. For Kafka, I would propagate the trace context through message headers."