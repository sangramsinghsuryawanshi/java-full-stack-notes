# **1. Maven and Build**

## **1. What is a Maven build?**

**Maven** is a build automation and dependency management tool used primarily for Java projects.

It helps us to:

- Compile Java source code.
    
- Download and manage external dependencies.
    
- Run unit and integration tests.
    
- Package applications into JAR or WAR files.
    
- Install artifacts into the local Maven repository.
    
- Deploy artifacts to a remote repository.
    

Maven uses a `pom.xml` (Project Object Model) file to configure the project.

Example:

```
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

**Interview answer:**

"Maven is a build automation and dependency management tool. We use it to manage project dependencies, compile source code, execute tests and package applications into JAR or WAR files. Maven uses the pom.xml file to manage project configuration and dependencies."

## **2. What does** `mvn clean install` **do?**

It executes two Maven lifecycle phases through their preceding phases.

|Command|Purpose|
|---|---|
|`mvn clean`|Deletes the previous build output, usually the `target` directory|
|`mvn compile`|Compiles application source code|
|`mvn test`|Executes unit tests|
|`mvn package`|Creates JAR/WAR|
|`mvn install`|Installs the packaged artifact into the local Maven repository|

When you execute:

```
mvn clean install
```

Maven generally performs:

1. Deletes the old `target` directory.
    
2. Validates the project.
    
3. Compiles source code.
    
4. Compiles test code.
    
5. Runs tests.
    
6. Packages the application.
    
7. Installs the artifact in the local Maven repository.
    

The local Maven repository is usually:

```
C:\Users\YourUsername\.m2\repository
```

**Important interview point:**

`mvn install` does not deploy the application to a production server. It installs the artifact into your local Maven repository.

## **3. How do you push code to production?**

A typical production deployment process looks like this:

1. **Code development**
    
    Developer writes code and commits changes to Git.
    
2. **Pull request and code review**
    
    Team reviews the changes and approves the pull request.
    
3. **Build**
    
    CI pipeline executes Maven build commands.
    
    `mvn clean verify`
    
4. **Automated testing and quality checks**
    
    Unit tests, integration tests, static analysis and code coverage checks.
    
5. **Artifact creation**
    
    Generate a JAR/WAR and publish it to an artifact repository.
    
6. **Deployment**
    
    Deploy to staging, validate, then deploy to production through an approved pipeline.
    
7. **Monitoring**
    
    Monitor logs, health checks, API performance and errors. Roll back if necessary.
    

**Interview answer:**

"Normally, code is pushed to Git and reviewed through a pull request. Once approved, the CI/CD pipeline builds the application using Maven, executes tests and performs quality checks. The generated artifact is deployed to staging for validation and then promoted to production through the deployment pipeline. After deployment, we monitor application health and logs."

Be truthful about your own experience: explain this as a standard deployment workflow rather than claiming that you personally deployed production applications if you haven't.

## **4. What is code coverage and line coverage?**

**Code coverage** measures how much of the application code is executed by automated tests.

Common coverage metrics:

|Type|Meaning|
|---|---|
|Line coverage|Percentage of executable lines executed|
|Statement coverage|Percentage of executable statements executed|
|Branch coverage|Percentage of decision outcomes tested|
|Method coverage|Percentage of methods executed|

Example:

```
public int calculate(int a, int b) {
    if (a > 0) {
        return a + b;
    }

    return a - b;
}
```

Suppose your test is:

```
@Test
void testCalculate() {
    assertEquals(15, calculate(10, 5));
}
```

The test executes the positive branch but does not execute the negative branch.

Therefore:

- Some lines are covered.
    
- The negative branch remains untested.
    
- Branch coverage is incomplete.
    

Tools commonly used:

- JaCoCo
    
- SonarQube
    
- IntelliJ coverage runner
    

## **5. How do you improve code coverage when a build fails?**

First, identify why the build failed. A build can fail because of compilation errors, failing tests, code quality violations or a coverage threshold.

If the failure is caused by insufficient coverage:

1. Open the coverage report.
    
2. Identify uncovered lines, methods and branches.
    
3. Understand the expected behavior.
    
4. Add meaningful unit tests for missing scenarios.
    
5. Test positive, negative and boundary cases.
    
6. Mock external dependencies where appropriate.
    
7. Run tests again.
    
8. Verify the updated coverage report.
    

Example:

```
public String getStatus(int marks) {
    if (marks >= 40) {
        return "PASS";
    }

    return "FAIL";
}
```

Tests:

```
@Test
void shouldReturnPass() {
    assertEquals("PASS", getStatus(60));
}

@Test
void shouldReturnFail() {
    assertEquals("FAIL", getStatus(30));
}
```

**Important:** Do not write meaningless tests simply to increase coverage. Tests should validate actual business behavior.

# **2. Testing – Mockito and PowerMock**

## **6. How do you verify a method is called twice in Mockito?**

Mockito provides the `verify()` method with `times()`.

Example:

```
import static org.mockito.Mockito.*;

class NotificationServiceTest {

    @Test
    void shouldSendNotificationTwice() {

        NotificationService notificationService =
                mock(NotificationService.class);

        notificationService.sendNotification();
        notificationService.sendNotification();

        verify(notificationService, times(2))
                .sendNotification();
    }
}
```

Other useful verification methods:

|Mockito method|Meaning|
|---|---|
|`times(2)`|Exactly twice|
|`times(1)`|Exactly once|
|`never()`|Never called|
|`atLeast(2)`|At least twice|
|`atMost(3)`|At most three times|
|`verifyNoInteractions()`|No interactions with mock|

**Interview answer:**

"We use Mockito's verify method with times(2) to check whether a particular method was invoked exactly twice."

## **7. In which situations do you use PowerMock?**

**PowerMock** is a testing framework that extends Mockito/EasyMock capabilities for difficult-to-test legacy code.

Historically, it was used to mock:

- Static methods.
    
- Private methods.
    
- Constructors.
    
- Final methods and classes.
    
- Static initializers.
    

Example of legacy static-method mocking:

```
PowerMockito.mockStatic(LegacyUtil.class);

when(LegacyUtil.getValue())
        .thenReturn("TEST");
```

### **Should we use PowerMock in modern projects?**

Usually, avoid introducing PowerMock into new projects.

Prefer:

- Mockito's static mocking support where appropriate.
    
- Constructor injection.
    
- Dependency injection.
    
- Interfaces and testable design.
    
- Refactoring tightly coupled legacy code.
    

For example, instead of directly calling:

```
PaymentUtil.processPayment();
```

Inject a dependency:

```
@Service
public class PaymentService {

    private final PaymentProcessor processor;

    public PaymentService(PaymentProcessor processor) {
        this.processor = processor;
    }
}
```

Now Mockito can easily mock `PaymentProcessor`.

**Interview answer:**

"PowerMock was commonly used to mock static methods, constructors and other difficult-to-mock dependencies in legacy applications. In modern projects, I prefer Mockito and dependency injection because they make code easier to test and maintain."

# **3. Core Java**

## **8. What is the difference between** `final` **keyword and final variable?**

The `final` keyword is a Java modifier. A final variable is one particular use of that modifier.

The `final` keyword can be applied to variables, methods and classes.

|Usage|Meaning|
|---|---|
|Final variable|Cannot be reassigned after initialization|
|Final method|Cannot be overridden|
|Final class|Cannot be extended|

Example:

```
final int age = 25;

// age = 30; // Compilation error
```

Final method:

```
class Parent {

    final void display() {
        System.out.println("Parent");
    }
}
```

Final class:

```
final class SecurityUtil {
}

// class MyUtil extends SecurityUtil { } // Error
```

**Important:** A final reference variable cannot point to a different object, but the object's internal state may still change.

```
final List<String> names = new ArrayList<>();

names.add("Java"); // Allowed

// names = new ArrayList<>(); // Not allowed
```

## **9. What is Garbage Collection in Java?**

Garbage Collection (GC) is the JVM process of automatically reclaiming heap memory occupied by objects that are no longer reachable.

Example:

```
public class Demo {

    public static void main(String[] args) {

        Student student = new Student();

        student = null;
    }
}
```

After assigning `null`, the previously referenced object may become eligible for garbage collection if no other reachable reference exists.

### **How does Garbage Collection work?**

[How Garbage Collection Works in Java | Uppalapati Naga Vimala posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/-3CxskRQ-gRMvCqkvaFHNccPpqewSYfeh89HAT0eeewdV5U60cCHSJ586__Jl5tKB4vhn0aQQH4S98EL-wBf8QzrbvDgZxiwetV5a5hhG_FtMTqX4Kktz48cHP5kZpvaT4oPaYJtCidcp6wwt_ndUxWkf2ds3NDNbeR-5GP__Ig?purpose=inline)

[linkedin.com](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7392491979718221825/?utm_source=chatgpt.com)

1. Objects are allocated in the heap.
    
2. JVM identifies objects reachable from GC roots.
    
3. Unreachable objects become eligible for collection.
    
4. Garbage collectors reclaim their memory.
    
5. Some collectors compact memory to reduce fragmentation.
    

Common GC algorithms/collectors:

- Serial GC
    
- Parallel GC
    
- G1 GC
    
- ZGC
    

**Interview answer:**

"Garbage Collection is an automatic memory management mechanism in Java. The JVM identifies unreachable objects in heap memory and reclaims their memory. It reduces the need for manual memory management, but excessive allocation or inefficient object retention can still cause performance issues."

## **10. How do you debug and fix OutOfMemoryError?**

`OutOfMemoryError` occurs when the JVM cannot allocate memory for an operation.

Common types:

|Error|Possible reason|
|---|---|
|`Java heap space`|Heap memory exhausted|
|`GC overhead limit exceeded`|JVM spends excessive time collecting very little memory|
|`Metaspace`|Class metadata memory exhausted|
|`Direct buffer memory`|Direct memory exhausted|
|`unable to create native thread`|OS or native-thread resource limit|

### **Debugging steps**

**Step 1: Check application logs**

Find the exact OutOfMemoryError type and the time it occurred.

**Step 2: Enable heap dump**

```
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof
```

**Step 3: Analyze heap dump**

Use:

- Eclipse Memory Analyzer (MAT)
    
- VisualVM
    
- Java Mission Control
    

Look for:

- Large object retention.
    
- Static collections holding objects.
    
- Unbounded caches.
    
- Memory leaks.
    
- Large collections.
    
- Objects retained by ThreadLocal.
    

**Step 4: Use JVM diagnostics**

```
jcmd <pid> GC.heap_info
```

```
jstat -gcutil <pid> 1000
```

**Step 5: Fix the actual cause**

Examples:

- Remove unused object references.
    
- Avoid unbounded collections.
    
- Configure cache eviction.
    
- Process large data in batches.
    
- Close resources properly.
    
- Fix ThreadLocal cleanup.
    
- Increase heap only if justified by capacity analysis.
    

## **11. What are atomic variables in Java?**

Atomic variables are classes from `java.util.concurrent.atomic` that support thread-safe operations on individual variables without requiring explicit synchronization for common operations.

Examples:

- `AtomicInteger`
    
- `AtomicLong`
    
- `AtomicBoolean`
    
- `AtomicReference`
    

Example:

```
import java.util.concurrent.atomic.AtomicInteger;

public class Counter {

    private AtomicInteger count = new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

Why use them?

Consider:

```
count++;
```

This operation involves reading, incrementing and writing. It is not atomic.

With:

```
count.incrementAndGet();
```

the increment is atomic.

**Interview answer:**

"Atomic variables provide thread-safe operations using atomic operations such as compare-and-set. They are useful for counters, flags and other simple shared state where we want to avoid explicit locking."

## **12. What is the** `volatile` **keyword?**

`volatile` is a Java keyword used for shared variables accessed by multiple threads.

It provides:

- Visibility of updates between threads.
    
- Ordering guarantees through the Java Memory Model.
    

Example:

```
class Worker {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Perform work
        }
    }
}
```

When one thread changes `running` to `false`, other threads reading it will observe the updated value according to volatile visibility rules.

**Important:** `volatile` does not make compound operations atomic.

```
volatile int count = 0;

count++; // Still NOT thread-safe
```

## **13. Difference between volatile and synchronized**

|Feature|volatile|synchronized|
|---|---|---|
|Purpose|Visibility and ordering|Mutual exclusion and visibility|
|Locking|No monitor lock|Acquires monitor lock|
|Atomicity|Only individual volatile reads/writes|Protects critical sections|
|Multiple operations|Cannot make compound operations atomic|Can protect compound operations|
|Performance|Usually lower coordination overhead|May introduce contention|
|Use case|Shared flags|Shared mutable state|

Example of `synchronized`:

```
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

**Interview answer:**

"Volatile ensures visibility of changes between threads but does not provide mutual exclusion. Synchronized provides mutual exclusion and visibility, allowing only one thread at a time to execute a protected critical section for a given monitor."

## **14. How do you avoid performance issues caused by synchronization?**

Synchronization can cause performance issues when many threads compete for the same lock.

Ways to reduce contention:

1. Keep synchronized blocks small.
    
2. Avoid database or network calls inside synchronized blocks.
    
3. Avoid unnecessary shared mutable state.
    
4. Use atomic classes for simple counters.
    
5. Use concurrent collections such as `ConcurrentHashMap`.
    
6. Use immutable objects wherever possible.
    
7. Use `ReentrantLock` when its additional capabilities are useful.
    
8. Profile lock contention before optimizing.
    

Example:

Instead of synchronizing the entire method:

```
public synchronized void process() {

    // Long operation

    updateCounter();
}
```

Synchronize only the required operation:

```
public void process() {

    // Other operations outside the lock

    synchronized (this) {
        updateCounter();
    }
}
```

This is useful only if the operations outside the synchronized block do not depend on the same protected state.

## **15. What is BlockingQueue and where do you use it in real applications?**

`BlockingQueue` is an interface in `java.util.concurrent` used for thread-safe communication between producer and consumer threads.

It supports blocking operations:

- `put()` waits if the queue is full.
    
- `take()` waits if the queue is empty.
    

Example:

```
BlockingQueue<String> queue =
        new ArrayBlockingQueue<>(10);
```

Producer:

```
queue.put("ORDER-101");
```

Consumer:

```
String order = queue.take();
```

[Concurrency-Safe Does Not Mean Logic-Safe | by Ankit Kumar Srivastava | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/5lFgwUqo5sVhPD56xiG7X6ddP7DtY5opwqxjpBH38WxFUl83dFZXBOTsIsC1b76V9ZQMuV6TJA-2DGVNnc2GedKib3AUSLePhJ7cyo4kpAF3W4Y-23pFi1r6STjixqg4VLgntyjvamQ9RpIDv-HWnHa6g0fYYhWmPqVdRLYof2c?purpose=inline)

[medium.com](https://medium.com/%40ankitviddya/concurrency-safe-does-not-mean-logic-safe-69022c6da92e?utm_source=chatgpt.com)

### **Real-world use cases**

- Background email processing.
    
- Order processing.
    
- Log processing.
    
- Asynchronous task execution.
    
- Work distribution between worker threads.
    

Example: An order API receives an order and adds a task to a queue. Background worker threads consume tasks and process notifications.

**Important distinction:** A Java `BlockingQueue` is generally an in-memory queue within an application process. It is not a replacement for distributed messaging systems such as Kafka or RabbitMQ.

## **16. What changes did you make when migrating from Java 7 to Java 8?**

Java 8 introduced important language and API improvements.

|Java 7|Java 8|
|---|---|
|Anonymous classes commonly used for behavior|Lambda expressions|
|No Stream API|Stream API|
|No standard functional interfaces package|`java.util.function`|
|No default interface methods|Default and static interface methods|
|Older date/time APIs|`java.time` API|
|No Optional class|`Optional`|
|No standard CompletableFuture|`CompletableFuture`|

### **Examples**

**Lambda expression**

Java 7:

```
Runnable task = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running");
    }
};
```

Java 8:

```
Runnable task = () ->
        System.out.println("Running");
```

**Streams**

```
List<Integer> numbers =
        Arrays.asList(10, 20, 30, 40);

numbers.stream()
        .filter(n -> n > 20)
        .forEach(System.out::println);
```

**Date and Time**

```
LocalDate today = LocalDate.now();
```

**Optional**

```
Optional<String> name =
        Optional.ofNullable(getName());

name.ifPresent(System.out::println);
```

**Interview answer tailored to your experience:**

"Java 8 introduced features such as lambda expressions, Stream API, functional interfaces, Optional, the new Date and Time API and CompletableFuture. These features help write cleaner and more maintainable code. In my Java backend work, Java 8 features are useful for collection processing, functional programming and simplifying code."

Avoid saying you personally migrated a Java 7 production application to Java 8 unless you actually performed that migration.

## **17. What are different ways to ensure thread safety?**

Thread safety means that multiple threads can access shared data without causing inconsistent or incorrect results.

Common approaches:

|Approach|Example|
|---|---|
|Synchronization|`synchronized`|
|Atomic variables|`AtomicInteger`|
|Volatile variables|`volatile boolean`|
|Concurrent collections|`ConcurrentHashMap`|
|Immutability|`final` fields, immutable objects|
|Explicit locks|`ReentrantLock`|
|Thread confinement|Each thread owns its data|
|ThreadLocal|Per-thread values|

Example:

```
private final AtomicInteger counter =
        new AtomicInteger(0);

public void increment() {
    counter.incrementAndGet();
}
```

**Interview answer:**

"We can achieve thread safety through synchronization, atomic variables, concurrent collections, immutability, locks and thread confinement. The appropriate approach depends on the shared data and concurrency requirements."

## **18. What is ThreadLocal and where is it used?**

`ThreadLocal` provides a separate copy of a variable for each thread.

Example:

```
public class UserContext {

    private static final ThreadLocal<String> user =
            new ThreadLocal<>();

    public static void setUser(String username) {
        user.set(username);
    }

    public static String getUser() {
        return user.get();
    }

    public static void clear() {
        user.remove();
    }
}
```

If Thread 1 stores `"A"` and Thread 2 stores `"B"`, each thread accesses its own value.

### **Real-world use cases**

- Request-specific context.
    
- User or tenant context.
    
- Logging correlation information.
    
- Legacy code that relies on thread-bound state.
    

### **Important: ThreadLocal memory leak**

In thread pools, worker threads are reused. A ThreadLocal value can remain associated with a worker thread after a task completes.

Always clean it up:

```
try {
    UserContext.setUser("user123");

    // Process request

} finally {
    UserContext.clear();
}
```

# **4. Java Collections**

## **19. Difference between HashMap and Hashtable**

|Feature|HashMap|Hashtable|
|---|---|---|
|Thread safety|Not thread-safe|Synchronized methods|
|Null key|One allowed|Not allowed|
|Null values|Allowed|Not allowed|
|Performance|Usually faster in single-threaded use|Often slower due to synchronization|
|Introduced|Java 1.2 Collections Framework|Legacy Java class|
|Iteration|Fail-fast iterator|Enumerator and fail-fast views|
|Modern usage|Commonly used|Generally avoided|

Example:

```
Map<String, String> map = new HashMap<>();

map.put(null, "Java");
map.put("A", null);
```

This is valid for `HashMap`.

But:

```
Hashtable<String, String> table =
        new Hashtable<>();

// table.put(null, "Java"); // NullPointerException
```

For concurrent applications, `ConcurrentHashMap` is generally preferred over `Hashtable`.

## **20. Why does Hashtable not allow null keys or values?**

Hashtable does not allow null keys or values because its implementation and lookup operations treat null as an invalid key/value input.

For example, `get(key)` returns `null` when no mapping is found. Allowing null values would make it harder to distinguish a missing mapping from a mapping explicitly associated with null without an additional check.

It also simplifies the behavior of its legacy synchronized implementation.

**Interview answer:**

"Hashtable does not allow null keys or values because its implementation treats null as an invalid input, and this avoids ambiguity between a missing mapping and a mapping with a null value."

## **21. What is load factor in HashMap?**

The load factor determines how full a HashMap's internal hash table can become before resizing is triggered.

Default load factor:

```
0.75f
```

Example:

```
Map<Integer, String> map = new HashMap<>();
```

Default initial capacity is 16, and the default load factor is 0.75.

Threshold:

\[ 16 \times 0.75 = 12 \]

When the number of entries exceeds the threshold, HashMap resizes its internal table.

## **22. What does default load factor 0.75 mean?**

It means the HashMap resizes when its size exceeds approximately 75% of its current table capacity.

For example:

|Capacity|Load factor|Threshold|
|---|---|---|
|16|0.75|12|
|32|0.75|24|
|64|0.75|48|
|128|0.75|96|

Why 0.75?

It provides a balance between:

- Memory usage.
    
- Hash collisions.
    
- Lookup performance.
    

A lower load factor can reduce collisions but uses more memory. A higher load factor can save memory but may increase collisions.

# **5. SQL**

For the following examples, assume two tables:

**employees**

|id|name|department_id|
|---|---|---|
|1|Amit|10|
|2|Rahul|20|
|3|Priya|30|
|4|Neha|NULL|

**departments**

|id|department_name|
|---|---|
|10|IT|
|20|HR|

## **23. Difference between UNION and UNION ALL**

Both combine results from multiple SELECT queries.

|UNION|UNION ALL|
|---|---|
|Removes duplicate rows|Keeps duplicate rows|
|May require additional sorting/hashing|Usually less work|
|Often slower|Often faster|

Example:

```
SELECT city FROM customers
UNION
SELECT city FROM suppliers;
```

This returns unique cities.

```
SELECT city FROM customers
UNION ALL
SELECT city FROM suppliers;
```

This returns all rows, including duplicates.

Both queries must have compatible column counts and data types.

## **24. Difference between LEFT JOIN and RIGHT JOIN**

**LEFT JOIN:** Returns all records from the left table and matching records from the right table. Unmatched right-side columns become NULL.

```
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.id;
```

**RIGHT JOIN:** Returns all records from the right table and matching records from the left table.

```
SELECT e.name, d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.id;
```

|LEFT JOIN|RIGHT JOIN|
|---|---|
|Preserves all left table records|Preserves all right table records|
|Unmatched right values are NULL|Unmatched left values are NULL|

## **25. When do you use LEFT JOIN?**

Use LEFT JOIN when you need all records from one table, even if related records do not exist in another table.

Example: Display all employees, including employees who are not assigned to a department.

```
SELECT
    e.id,
    e.name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.id;
```

## **26. How do you find records in one table that have no relationship with another?**

Use LEFT JOIN with `IS NULL`, or `NOT EXISTS`.

Example: Find employees without a matching department.

```
SELECT e.*
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.id
WHERE d.id IS NULL;
```

Alternative:

```
SELECT e.*
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.id = e.department_id
);
```

`NOT EXISTS` is often a clear way to express an anti-join.

## **27. How do you handle NULL values and conditional mapping in SQL?**

SQL provides:

- `IS NULL`
    
- `IS NOT NULL`
    
- `COALESCE()`
    
- `NULLIF()`
    
- `CASE WHEN`
    

**COALESCE:** Returns the first non-NULL value.

```
SELECT
    name,
    COALESCE(department_id, 0) AS department_id
FROM employees;
```

**CASE WHEN:** Applies conditional logic.

```
SELECT
    name,
    CASE
        WHEN department_id IS NULL THEN 'Not Assigned'
        ELSE 'Assigned'
    END AS department_status
FROM employees;
```

**NULLIF:**

```
SELECT NULLIF(10, 10);
```

Returns NULL because both values are equal.

## **28. How do you map values like A to Apple, B to Banana in SQL?**

Use `CASE WHEN`.

```
SELECT
    name,
    CASE category
        WHEN 'A' THEN 'Apple'
        WHEN 'B' THEN 'Banana'
        WHEN 'C' THEN 'Cherry'
        ELSE 'Unknown'
    END AS category_name
FROM products;
```

For larger mappings, consider a separate lookup table and JOIN rather than maintaining a very long CASE expression.

## **29. How do you remove duplicates in SQL?**

There are multiple approaches.

**Approach 1: DISTINCT**

Use when you want unique result rows.

```
SELECT DISTINCT department_id
FROM employees;
```

**Approach 2: GROUP BY**

```
SELECT department_id
FROM employees
GROUP BY department_id;
```

**Approach 3: ROW****_****NUMBER()**

Use when you want to delete duplicate records while keeping one record.

Example: Suppose `email` should be unique and you want to retain the lowest `id`.

```
WITH duplicates AS (
    SELECT
        id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY id
        ) AS rn
    FROM customers
)
DELETE FROM customers
WHERE id IN (
    SELECT id
    FROM duplicates
    WHERE rn > 1
);
```

This deletion syntax is supported by MySQL 8+ in this form, but always verify the database dialect and back up data before running destructive queries.

# **6. Hibernate**

## **30. How do you define relationships between tables in Hibernate?**

Hibernate uses JPA annotations to define relationships between entity classes.

For example, suppose one department has multiple employees.

Database relationship:

- One department can have many employees.
    
- Each employee belongs to one department.
    

Entity example:

**Department.java**

```
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department")
    private List<Employee> employees;
}
```

**Employee.java**

```
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;
}
```

Here:

- `@OneToMany` represents one-to-many.
    
- `@ManyToOne` represents many-to-one.
    
- `mappedBy = "department"` identifies the owning relationship field on Employee.
    
- `@JoinColumn` specifies the foreign key column.
    

## **31. What are the types of relationships in Hibernate?**

There are four major relationship types:

[Spring Boot Entities - Home](https://images.openai.com/static-rsc-4/r-biRkuiNik5lTYdRpUn_2q9f-XcLBL9RC_5PYJLDJ0_WyJUXNGhKbP2cZiCNaEUlKM-1NnZBNl3J5M_C-1ynqBPbwneY64WK_PZC2f59NLbJwLFmE-CU28VHMKz8iHn8y4Zd7ceElTY7b_Cng4HTv0oGjISPDE-7ww9tAklF3s?purpose=inline)

**1. One-to-One**

One employee has one identity card.

Annotation: `@OneToOne`

[Understanding Model-Driven Apps and Dataverse Relationships](https://images.openai.com/static-rsc-4/cmFlP_yM6M_4avvnnLfE8RUCRl4zerHNcMISyVFBnzec5-YI6hbCFbMx6qXxIWIWP8e6RtQFhDdKQeMnM_rFdpOsrmr15ZhZWP5_RdpNpT-rtudatUcQh4qj-EYuvYluX6aEvb-joM8FdScpancP78xx9jsNNU1iKC-q5X2Wvyo?purpose=inline)

**2. One-to-Many**

One department has multiple employees.

Annotation: `@OneToMany`

[PPT - High-Level Conceptual Data Modeling for Database Design PowerPoint Presentation - ID:9300066](https://images.openai.com/static-rsc-4/TwwORLakG8YFcDlRFR8dHJEsTOdBkT32duuIFmrZmtUnmRQXSOQMZCBbMtCDYtvq3OlLfcSVCWz-TPMBTsDT3Rivo0jV1VHAJ1IZB1gIeNYxBbGlUjszfmM8Jcuf4PBwy0TEm-JqtbQYFAEdWVibObfp9Dys7GsK5srq9rW0ti8?purpose=inline)

**3. Many-to-One**

Multiple employees belong to one department.

Annotation: `@ManyToOne`

[Medium](https://images.openai.com/static-rsc-4/__2n_ERBaMhs2ofZ6lIiotqCqx16jTO3O_KYEqTmvQL83QSokD17YE3x5SnNg13rQ74BvFt_ctwHM8PelHb4hvzTS9yLghMv5rxKSQSjLF-Vf-WT23D2UN5EpRvyLkI5qujzjaIyKy8wY7kXXRF2QFU1oY8wm53G4cf2cfmI6WM?purpose=inline)

**4. Many-to-Many**

Multiple students can enroll in multiple courses.

Annotation: `@ManyToMany`

Many-to-many example:

```
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();
}
```

**Important interview points:**

- The owning side controls the relationship's foreign key or join-table mapping.
    
- `mappedBy` identifies the inverse side.
    
- Understand lazy vs eager fetching.
    
- Avoid blindly using EAGER fetching because it can cause performance issues.
    
- Watch for N+1 query problems.
    

# **7. Spring Framework**

## **32. Difference between constructor injection and setter injection**

Both are dependency injection techniques used by Spring.

### **Constructor injection**

Dependencies are provided through the constructor.

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

### **Setter injection**

Dependencies are provided through setter methods.

```
@Service
public class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

|Constructor injection|Setter injection|
|---|---|
|Dependency supplied during object creation|Dependency supplied after object creation|
|Suitable for mandatory dependencies|Suitable for optional dependencies|
|Supports immutable final fields|Fields generally remain mutable|
|Easier to ensure object is fully initialized|Object may exist before dependency is provided|
|Recommended for most required dependencies|Useful for optional or changeable dependencies|

**Interview answer:**

"Constructor injection is preferred for mandatory dependencies because it ensures that the object is created with all required dependencies. Setter injection is useful for optional dependencies or dependencies that need to be changed after object creation."

## **33. What happens if you do not use** `@Autowired` **in Spring?**

In modern Spring, `@Autowired` is not always required.

If a Spring bean has exactly one constructor, Spring automatically uses that constructor for dependency injection.

Example:

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

This works without `@Autowired`, assuming `EmployeeRepository` is a Spring-managed bean and no other configuration issue exists.

However, if you have multiple constructors, Spring needs an unambiguous way to determine which constructor to use. You can explicitly annotate the intended constructor.

## **34. How do you perform constructor injection without** `@Autowired`**?**

Use a single constructor.

```
@Repository
public class EmployeeRepository {
}

@Service
public class EmployeeService {

    private final EmployeeRepository employeeRepository;

    public EmployeeService(
            EmployeeRepository employeeRepository) {

        this.employeeRepository = employeeRepository;
    }

    public void getEmployees() {
        System.out.println("Fetching employees");
    }
}
```

Spring automatically injects the `EmployeeRepository` bean into the `EmployeeService` constructor.

**Interview answer:**

"If a Spring bean contains only one constructor, Spring automatically performs constructor injection without requiring the @Autowired annotation. I usually prefer constructor injection because it supports immutability and makes dependencies explicit."

# **8. DSA – Longest Substring Without Repeating Characters**

## **35. Find the longest substring without repeating characters in Java**

**Problem:**

Given a string, find the length of the longest substring that contains no repeated characters.

Example:

```
Input:  "abcabcbb"
Output: 3

Explanation: "abc" is the longest substring.
```

Another example:

```
Input:  "bbbbb"
Output: 1

Explanation: "b" is the longest substring.
```

### **Approach: Sliding Window + HashSet**

Use two pointers:

- `left` represents the beginning of the current window.
    
- `right` represents the end of the current window.
    
- `HashSet` stores characters currently inside the window.
    

[Length of Longest Substring without any Repeating Character - Tutorial](https://images.openai.com/static-rsc-4/2uhvikoQsbWelMBEkWJbLtkLsgUIhvIYzviwKBRQxX3QPXdl6cGpWEn6lBj4b3DNMD4tBYS3cy2was0RnbTcEtKojNf1YXRWdkON0fSNUVh4k2yhHn2dfZAOSrnGaV_LKk3NE3PwBEl0Ph5cfmMYOtztmRjyXnyd4wgvDkgd2J0?purpose=inline)

[takeuforward.org](https://takeuforward.org/data-structure/length-of-longest-substring-without-any-repeating-character?utm_source=chatgpt.com)

### **Java 21 solution**

```
import java.util.HashSet;
import java.util.Set;

public class LongestSubstring {

    public static int lengthOfLongestSubstring(String s) {

        if (s == null || s.isEmpty()) {
            return 0;
        }

        Set<Character> set = new HashSet<>();

        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {

            char current = s.charAt(right);

            while (set.contains(current)) {
                set.remove(s.charAt(left));
                left++;
            }

            set.add(current);

            maxLength = Math.max(
                    maxLength,
                    right - left + 1
            );
        }

        return maxLength;
    }

    public static void main(String[] args) {

        String input = "abcabcbb";

        System.out.println(
                lengthOfLongestSubstring(input)
        );
    }
}
```

Output:

```
3
```

### **Dry run**

Input: `"abcabcbb"`

|Right|Character|Current window|Maximum|
|---|---|---|---|
|0|a|a|1|
|1|b|ab|2|
|2|c|abc|3|
|3|a|bca|3|
|4|b|cab|3|
|5|c|abc|3|
|6|b|cb|3|
|7|b|b|3|

Optimal complexity

- **Time complexity:** \(O(n)\) average time.
    
- **Space complexity:** \(O(\min(n, k))\), where \(k\) is the character-set size.
    

### **Interview explanation**

"I use the sliding window technique with two pointers and a HashSet. The right pointer expands the window by adding characters. If a duplicate character is found, I move the left pointer forward and remove characters until the duplicate is eliminated. At each iteration, I calculate the current window length and update the maximum. This gives O(n) average time complexity because each character is added and removed at most once."