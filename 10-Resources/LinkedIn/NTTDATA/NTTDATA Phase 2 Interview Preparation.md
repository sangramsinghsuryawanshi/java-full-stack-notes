## **1. What is the difference between Sequential Stream and Parallel Stream?**

Both are used to process collections using the Stream API, but they differ in execution.

|Feature|Sequential Stream|Parallel Stream|
|---|---|---|
|Execution|One thread at a time|Multiple threads may process tasks|
|Thread|Usually calling thread|Commonly ForkJoinPool|
|Processing|Sequential|Concurrent/parallel|
|Performance|Good for small or simple operations|Can improve performance for suitable CPU-intensive workloads|
|Ordering|Encounter order is generally maintained|Depends on operations and terminal operation|
|Overhead|Lower|Higher due to task splitting and coordination|

### **Sequential Stream example**

```
List<Integer> numbers =
        List.of(1, 2, 3, 4, 5);

numbers.stream()
        .forEach(System.out::println);
```

### **Parallel Stream example**

```
List<Integer> numbers =
        List.of(1, 2, 3, 4, 5);

numbers.parallelStream()
        .forEach(System.out::println);
```

The output order of `forEach()` in the parallel example is not guaranteed.

If encounter order matters:

```
numbers.parallelStream()
        .forEachOrdered(System.out::println);
```

### **How does parallelStream() work internally?**

1. The source collection is divided into smaller portions.
    
2. Tasks are submitted to a ForkJoinPool.
    
3. Multiple worker threads process different portions.
    
4. Partial results are combined.
    
5. The final result is returned.
    

[java.util.stream Package: Definitive Guide to Java Streams with Examples](https://images.openai.com/static-rsc-4/mcwkyMJJEG2Q0jWVjWOeenXU5q4nG_NO19152Qp2GxrXYuVVn_WEGhYdA5sjz6AXuaWTDcuO22PCRsFSdze5jzGw1IG48a0RYKpGXCHNy66KDQlM9VnHS0NwGRVKcaGVB5Af0WVULkAVcytxFOYHLS5djWlsa7j686dm8383jqg?purpose=inline)

[cleverence.com](https://www.cleverence.com/articles/oracle-documentation/package-java-util-stream-4927/?utm_source=chatgpt.com)

**Interview-ready answer:**

"A sequential Stream processes elements one after another, while a parallel Stream divides work into smaller tasks and processes them using multiple threads, commonly through ForkJoinPool. Parallel streams can improve CPU-intensive processing, but they introduce overhead and are not always faster."

## **2. How does Collectors.groupingBy() work?**

`groupingBy()` is a Java Stream collector used to group elements based on a classification function.

It returns a `Map`.

### **Example: Group employees by department**

```
class Employee {
    private String name;
    private String department;

    public Employee(String name, String department) {
        this.name = name;
        this.department = department;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }
}
```

Data:

```
List<Employee> employees = List.of(
    new Employee("Rahul", "IT"),
    new Employee("Amit", "HR"),
    new Employee("Priya", "IT"),
    new Employee("Neha", "HR"),
    new Employee("Raj", "Finance")
);
```

Grouping:

```
Map<String, List<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment
                ));
```

Possible result:

```
IT      -> [Rahul, Priya]
HR      -> [Amit, Neha]
Finance -> [Raj]
```

### **How does it work?**

```
Collectors.groupingBy(Employee::getDepartment)
```

- `Employee::getDepartment` extracts the grouping key.
    
- `groupingBy()` creates a map.
    
- Employees with the same key are collected into the same list.
    

### **Other useful grouping examples**

**Count employees in each department:**

```
Map<String, Long> count =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.counting()
                ));
```

**Get employee names by department:**

```
Map<String, List<String>> names =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

**Interview-ready answer:**

"`Collectors.groupingBy()` groups Stream elements based on a classifier function and returns a Map. For example, we can group employees by department, count employees per department, or collect employee names for each department."

## **3. What is the difference between groupingBy() and partitioningBy()?**

Both are used to organize Stream elements, but their grouping behavior differs.

|Feature|groupingBy()|partitioningBy()|
|---|---|---|
|Input condition|Classification function|Predicate|
|Output|Map with one or more keys|Map with Boolean keys|
|Number of groups|Depends on distinct keys|Always two Boolean partitions|
|Key type|Any suitable type|Boolean|
|Use case|Group employees by department|Separate employees by salary condition|

### **groupingBy() example**

```
Map<String, List<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment
                ));
```

### **partitioningBy() example**

Suppose we want to divide employees based on salary greater than ₹50,000.

```
Map<Boolean, List<Employee>> result =
        employees.stream()
                .collect(Collectors.partitioningBy(
                        e -> e.getSalary() > 50000
                ));
```

Result:

```
true  -> Employees earning above 50000
false -> Employees earning 50000 or less
```

**Interview-ready answer:**

"`groupingBy()` groups elements based on a classifier and can create multiple groups. `partitioningBy()` divides elements into exactly two groups based on a predicate: true and false."

## **4. When should you avoid using parallelStream()?**

Parallel streams are not suitable for every scenario.

Avoid them in these situations:

1. Small collections where parallel overhead is greater than the benefit.
    
2. I/O-intensive operations such as database calls or HTTP requests.
    
3. Operations with shared mutable state.
    
4. When execution order is important.
    
5. When the common ForkJoinPool is already under heavy load.
    
6. When the workload is not easily divisible.
    
7. When you need strict control over thread count or task isolation.
    

### **Bad example: Shared mutable state**

```
List<Integer> result = new ArrayList<>();

numbers.parallelStream()
        .forEach(result::add);
```

This is unsafe because multiple threads modify an ordinary `ArrayList` concurrently.

### **Better approach**

```
List<Integer> result =
        numbers.parallelStream()
                .filter(n -> n > 10)
                .toList();
```

The Stream framework manages the collection process safely for this operation.

### **Real-world Spring Boot example**

Avoid this pattern:

```
employees.parallelStream()
        .forEach(employee ->
            repository.save(employee)
        );
```

Why?

- Database connections may be exhausted.
    
- Concurrent database writes can increase contention.
    
- The common ForkJoinPool may be blocked by database I/O.
    
- Transaction behavior may not be what you expect.
    

For controlled parallel I/O work, consider a dedicated executor and bounded concurrency.

**Interview-ready answer:**

"I avoid parallel streams for small datasets, blocking I/O, shared mutable state and situations requiring predictable ordering. In Spring Boot, I also avoid using parallel streams for uncontrolled database or HTTP calls because they can exhaust shared resources."

## **5. How would you find duplicate elements using Java Streams?**

We can use `filter()`, `Set` and `distinct()` depending on whether we need duplicate values or duplicate occurrences.

**Approach 1: Using Set**

```
List<Integer> numbers =
        List.of(10, 20, 30, 20, 40, 10, 50);

Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates =
        numbers.stream()
                .filter(n -> !seen.add(n))
                .collect(Collectors.toSet());

System.out.println(duplicates);
```

Output:

```
[10, 20]
```

How it works:

- `seen.add(n)` returns true if the element is new.
    
- It returns false if the element already exists.
    
- `!seen.add(n)` identifies duplicate occurrences.
    

This example is intended for a sequential Stream. The mutable `HashSet` should not be shared this way across parallel Stream operations.

**Approach 2: Using frequency grouping**

```
Map<Integer, Long> frequency =
        numbers.stream()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()
                ));

List<Integer> duplicates =
        frequency.entrySet().stream()
                .filter(e -> e.getValue() > 1)
                .map(Map.Entry::getKey)
                .toList();
```

**Complexity:** Usually O(n) time and O(n) extra space.

**Interview-ready answer:** "I can find duplicates using a HashSet by checking whether add() returns false. Alternatively, I can use groupingBy() with counting() and filter elements whose frequency is greater than one."

## **6. How would you find the frequency of each element using Streams?**

Use `Collectors.groupingBy()` with `Collectors.counting()`.

```
List<Integer> numbers =
        List.of(10, 20, 10, 30, 20, 10);

Map<Integer, Long> frequency =
        numbers.stream()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()
                ));

System.out.println(frequency);
```

Possible output:

```
{10=3, 20=2, 30=1}
```

Explanation:

- `Function.identity()` returns each element unchanged.
    
- `groupingBy()` groups identical elements.
    
- `counting()` counts the elements in each group.
    

For character frequency:

```
String input = "programming";

Map<Character, Long> frequency =
        input.chars()
                .mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()
                ));
```

**Complexity:** O(n) time and O(k) space, where k is the number of distinct elements.

## **7. How would you find the second-highest value using Java Streams?**

First clarify whether the interviewer means the second-highest distinct value.

Example:

```
List<Integer> numbers =
        List.of(10, 30, 20, 50, 50, 40);
```

The highest value is 50 and the second-highest distinct value is 40.

**Solution using Streams:**

```
Optional<Integer> secondHighest =
        numbers.stream()
                .distinct()
                .sorted(Comparator.reverseOrder())
                .skip(1)
                .findFirst();

System.out.println(secondHighest.orElse(null));
```

Output:

```
40
```

### **How does it work?**

1. `distinct()` removes duplicates.
    
2. `sorted()` sorts descending.
    
3. `skip(1)` skips the highest.
    
4. `findFirst()` gets the second-highest value.
    

**Complexity:** O(n log n) time due to sorting and O(n) additional space.

For better performance, a single-pass algorithm can find the second-highest distinct value in O(n) time and O(1) extra space.

**Interview-ready answer:** "I use distinct(), sorted(Comparator.reverseOrder()), skip(1) and findFirst(). This gives the second-highest distinct value. For a large dataset, I would consider a single-pass solution to avoid sorting."

## **8. How does Garbage Collection work in Java?**

Garbage Collection (GC) is the JVM's automatic memory-management mechanism.

It identifies objects that are no longer reachable by the application and reclaims their memory.

### **How does it work?**

Suppose:

```
Employee emp = new Employee();

emp = null;
```

Initially, `emp` references an Employee object. After assigning null, that object may become eligible for garbage collection if no other reachable references point to it.

**Important:** Eligible for GC does not mean immediately collected.

### **JVM heap structure**

[How Garbage Collection Works in Java | Uppalapati Naga Vimala posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/-3CxskRQ-gRMvCqkvaFHNccPpqewSYfeh89HAT0eeewdV5U60cCHSJ586__Jl5tKB4vhn0aQQH4S98EL-wBf8QzrbvDgZxiwetV5a5hhG_FtMTqX4Kktz48cHP5kZpvaT4oPaYJtCidcp6wwt_ndUxWkf2ds3NDNbeR-5GP__Ig?purpose=inline)

[linkedin.com](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7392491979718221825/?utm_source=chatgpt.com)

In generational collectors such as G1:

|Area|Purpose|
|---|---|
|Young Generation|Contains newly allocated objects|
|Eden|Initial allocation area|
|Survivor regions|Hold objects surviving young collections|
|Old Generation|Holds longer-lived objects|

G1 uses heap regions rather than requiring one contiguous Eden, Survivor and Old layout.

### **Types of GC**

- Minor/Young GC: Collects young-generation objects.
    
- Mixed GC: In G1, collects young regions and selected old regions.
    
- Full GC: More comprehensive collection, often expensive.
    

### **How does GC identify objects?**

GC uses reachability analysis starting from GC roots, such as:

- Active thread stacks.
    
- Static references.
    
- JNI references.
    
- Other JVM-maintained roots.
    

Objects reachable from these roots are considered live.

**Interview-ready answer:**

"Garbage Collection automatically manages heap memory. JVM identifies objects that are no longer reachable from GC roots and reclaims their memory. Generational collectors optimize this process by collecting short-lived objects frequently and handling long-lived objects separately."

## **9. How can GC affect application performance?**

GC affects performance because garbage collection consumes CPU resources and can introduce pauses.

### **Common impacts**

1. Increased response time.
    
2. Increased CPU usage.
    
3. Stop-the-world pauses.
    
4. Throughput reduction.
    
5. Long GC pauses can cause API timeouts.
    
6. Frequent Full GC can make an application unresponsive.
    

### **Example**

Suppose an API normally responds in 100 ms.

During heavy allocation and GC pressure, response time increases to 2 seconds.

Possible causes:

- Excessive object creation.
    
- Large temporary collections.
    
- Memory leaks.
    
- Oversized caches.
    
- Large request payloads.
    
- Insufficient heap or unsuitable GC configuration.
    

### **Troubleshooting commands**

Enable GC logs on Java 17/21:

```
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Inspect the JVM:

```
jcmd <PID> GC.heap_info
```

```
jstat -gcutil <PID> 1000
```

For deeper analysis, use:

- Java Flight Recorder.
    
- Java Mission Control.
    
- VisualVM.
    
- Eclipse Memory Analyzer (MAT).
    

**Interview-ready answer:**

"GC can affect application performance through CPU overhead and pause times. I would check GC logs, heap utilization, allocation rate and Full GC frequency. If necessary, I would analyze a heap dump to identify memory retention or excessive object creation before changing JVM settings."

# **2. Spring Boot**

## **10. How does Dependency Injection work in Spring Boot?**

Dependency Injection (DI) is a design principle in which an object receives its dependencies from an external container rather than creating them itself.

Spring Boot uses the Spring IoC container to manage objects called beans.

### **Without Dependency Injection**

```
public class EmployeeService {

    private EmployeeRepository repository =
            new EmployeeRepository();
}
```

Problems:

- Tight coupling.
    
- Difficult unit testing.
    
- Harder to replace implementations.
    

### **With Dependency Injection**

```
@Repository
public class EmployeeRepository {
    public String getName() {
        return "Rahul";
    }
}
```

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public String getEmployeeName() {
        return repository.getName();
    }
}
```

Spring creates both beans and injects the repository into EmployeeService.

### **Types of Dependency Injection**

|Type|Explanation|
|---|---|
|Constructor Injection|Dependencies passed through constructor|
|Setter Injection|Dependencies provided through setter|
|Field Injection|Dependencies injected directly into fields|

**Recommended:** Constructor injection, because it supports immutability, makes dependencies explicit and is easy to test.

**Interview-ready answer:**

"Spring Boot uses the IoC container to create and manage beans. Dependency Injection means the container supplies required dependencies instead of classes creating them manually. I prefer constructor injection because it makes dependencies explicit and improves testability."

## **11. Difference between @Component, @Service and @Repository?**

All three are Spring stereotype annotations used to register classes as Spring-managed beans.

|Annotation|Purpose|Typical layer|
|---|---|---|
|`@Component`|General-purpose Spring bean|Any layer|
|`@Service`|Business logic|Service layer|
|`@Repository`|Data-access logic|Repository/DAO layer|

### **Example**

```
@Component
public class EmailUtility {
}
```

```
@Service
public class EmployeeService {
}
```

```
@Repository
public class EmployeeDao {
}
```

### **Important difference**

`@Repository` also participates in persistence exception translation, converting supported persistence-specific exceptions into Spring's `DataAccessException` hierarchy when the relevant infrastructure is configured.

`@Service` mainly provides semantic clarity for the business layer; it does not automatically make a class transactional.

**Interview-ready answer:**

"All three annotations register beans with Spring. Component is generic, Service represents business logic, and Repository represents the data-access layer. Repository also supports persistence exception translation."

## **12. How does Spring Boot handle exceptions globally?**

Spring Boot supports global exception handling through `@ControllerAdvice` or `@RestControllerAdvice`.

Instead of writing try-catch blocks in every controller, we can centralize exception handling.

### **Example**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class
    )
    public ResponseEntity<String> handleNotFound(
            ResourceNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneral(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Something went wrong");
    }
}
```

Custom exception:

```
public class ResourceNotFoundException
        extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

Throwing the exception:

```
public Employee getEmployee(Long id) {

    return repository.findById(id)
            .orElseThrow(() ->
                new ResourceNotFoundException(
                    "Employee not found: " + id
                )
            );
}
```

### **Why is this useful?**

- Centralized exception handling.
    
- Consistent HTTP responses.
    
- Cleaner controller code.
    
- Easier maintenance.
    
- Better logging and monitoring.
    

For production, return a structured error response rather than exposing internal exception details.

Example:

```
{
  "timestamp": "2026-11-30T10:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Employee not found",
  "path": "/api/employees/101"
}
```

**Interview-ready answer:**

"Spring Boot supports global exception handling through @RestControllerAdvice and @ExceptionHandler. We define handlers for different exceptions and return consistent HTTP status codes and error responses."

## **13. What is the purpose of @ControllerAdvice?**

`@ControllerAdvice` provides cross-cutting behavior across multiple controllers.

It can be used for:

1. Global exception handling.
    
2. Shared model attributes.
    
3. Binding configuration.
    

Example:

```
@ControllerAdvice
public class GlobalHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleException(
            Exception ex) {

        return ResponseEntity
                .status(500)
                .body("Internal Server Error");
    }
}
```

### **Difference between @ControllerAdvice and @RestControllerAdvice**

|Annotation|Behavior|
|---|---|
|`@ControllerAdvice`|Global controller advice; response body behavior depends on handler annotations|
|`@RestControllerAdvice`|Combines `@ControllerAdvice` and `@ResponseBody`|

For REST APIs, `@RestControllerAdvice` is usually convenient.

**Interview-ready answer:**

"ControllerAdvice allows us to define common behavior across controllers, especially global exception handling. RestControllerAdvice is commonly used for REST APIs because its handler responses are serialized into the response body."

## **14. How does @Transactional work?**

`@Transactional` manages database transactions.

It ensures that a group of database operations follows transaction rules.

### **ACID properties**

|Property|Meaning|
|---|---|
|Atomicity|All operations succeed or roll back together|
|Consistency|Transaction preserves database constraints and rules|
|Isolation|Concurrent transactions are controlled|
|Durability|Committed changes persist|

### **Example**

```
@Service
public class TransferService {

    private final AccountRepository repository;

    public TransferService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void transfer(
            Long fromId,
            Long toId,
            double amount) {

        Account from = repository.findById(fromId)
                .orElseThrow();

        Account to = repository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        repository.save(from);
        repository.save(to);
    }
}
```

If an applicable unchecked exception occurs, the transaction rolls back by default.

### **How does it work internally?**

Spring commonly uses AOP proxies.

1. Caller invokes the proxied Spring bean method.
    
2. Transaction interceptor checks transaction configuration.
    
3. A transaction is started or joined.
    
4. The target method executes.
    
5. On successful completion, the transaction commits.
    
6. On a rollback-triggering exception, it rolls back.
    

### **Important interview points**

- Default propagation is `REQUIRED`.
    
- Default isolation uses the database's default isolation level.
    
- By default, rollback occurs for `RuntimeException` and `Error`, not checked exceptions.
    
- Use `rollbackFor` when checked exceptions should trigger rollback.
    
- Self-invocation generally bypasses proxy-based transaction interception.
    
- Private methods generally cannot be advised through standard Spring proxy-based transactions.
    

Example:

```
@Transactional(rollbackFor = Exception.class)
public void process() throws Exception {
    // Database operations
}
```

**Interview-ready answer:**

"@Transactional manages database transactions through Spring's transaction infrastructure. Spring commonly uses AOP proxies to start or join a transaction before method execution and commit or roll it back afterward. By default, unchecked exceptions trigger rollback."

## **15. What happens internally when a Spring Boot application starts?**

When we run a Spring Boot application, several initialization steps take place.

Example:

```
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(
                MyApplication.class, args
        );
    }
}
```

### **Startup flow**

**1. SpringApplication.run()**

Application startup begins.

**2. Environment preparation**

Loads properties, profiles and environment configuration.

**3. ApplicationContext creation**

Creates the appropriate Spring application context.

**4. Component scanning**

Discovers components and bean definitions.

**5. Auto-configuration**

Configures beans based on dependencies and conditions.

**6. Bean creation**

Instantiates beans and injects dependencies.

**7. Embedded server startup**

Starts Tomcat, Jetty or another configured server for web applications.

**8. Application ready**

Application runners execute and readiness is established.

### **What does @SpringBootApplication do?**

It combines three annotations:

```
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

|Annotation|Purpose|
|---|---|
|`@SpringBootConfiguration`|Indicates a Spring configuration class|
|`@EnableAutoConfiguration`|Enables conditional auto-configuration|
|`@ComponentScan`|Scans for components|

**Interview-ready answer:**

"When SpringApplication.run() executes, Spring Boot prepares the environment, creates the ApplicationContext, scans components, applies auto-configuration, creates beans and starts the embedded web server. Once startup completes, the application becomes ready to receive requests."

## **16. How would you troubleshoot a Spring Boot application that is slow in production?**

First, identify where the delay occurs rather than immediately changing code or increasing server resources.

### **Step-by-step troubleshooting**

|Step|What to investigate|
|---|---|
|1|CPU and memory usage|
|2|JVM heap and GC pauses|
|3|Thread pool saturation|
|4|Database query performance|
|5|HikariCP connection pool|
|6|External API latency|
|7|Network latency|
|8|Application logs|
|9|Request traces and percentiles|

### **Useful tools**

```
jcmd <PID> Thread.print
```

```
jcmd <PID> GC.heap_info
```

```
jstat -gcutil <PID> 1000
```

For database investigation:

```
EXPLAIN ANALYZE
SELECT *
FROM employee
WHERE department_id = 10;
```

For Spring Boot monitoring, use Actuator and Micrometer metrics.

### **Real-world example**

Suppose an API takes 5 seconds to respond.

Tracing reveals:

- Controller processing: 20 ms.
    
- Database query: 4 seconds.
    
- External service: 500 ms.
    
- Remaining processing: 480 ms.
    

The database query is the primary bottleneck.

Possible fixes:

- Add an appropriate index.
    
- Avoid N+1 queries.
    
- Use pagination.
    
- Fetch only required columns.
    
- Optimize joins.
    

**Interview-ready answer:**

"I would first identify the bottleneck using metrics, logs and distributed tracing. I would check CPU, memory, GC, thread pools, database connections, slow SQL queries and external API latency. After identifying the root cause, I would optimize that component and validate the improvement with load testing."

# **3. REST API**

## **17. How do you optimize a REST API?**

REST API optimization means improving response time, throughput, resource utilization and reliability.

### **Important techniques**

|Technique|Benefit|
|---|---|
|Pagination|Avoids returning huge datasets|
|Caching|Reduces repeated database calls|
|Database indexing|Speeds up queries|
|DTO projections|Fetches only required fields|
|Avoid N+1 queries|Reduces database round trips|
|Compression|Reduces response size|
|Connection pooling|Reuses database connections|
|Async processing|Moves suitable long-running work out of request processing|
|Rate limiting|Protects the API from excessive traffic|
|Load balancing|Distributes traffic|
|Monitoring|Identifies performance bottlenecks|

### **Example: Pagination with Spring Data JPA**

```
@GetMapping
public Page<Employee> getEmployees(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size) {

    Pageable pageable =
            PageRequest.of(page, size);

    return repository.findAll(pageable);
}
```

Instead of returning one million records, the API returns a manageable page.

For production, return a DTO-based response and validate maximum page size.

**Interview-ready answer:**

"I optimize REST APIs by identifying bottlenecks first. Common improvements include pagination, caching, database indexing, DTO projections, avoiding N+1 queries, connection pooling and reducing response payload size. I validate improvements using performance testing and metrics."

## **18. What HTTP methods and status codes do you commonly use?**

### **HTTP methods**

|Method|Purpose|Example|
|---|---|---|
|GET|Retrieve data|Get employee|
|POST|Create or process|Create employee|
|PUT|Replace resource|Replace employee|
|PATCH|Partially update|Update employee email|
|DELETE|Delete resource|Delete employee|

### **HTTP status codes**

|Status|Meaning|When to use|
|---|---|---|
|200|OK|Successful GET or update with response|
|201|Created|Resource successfully created|
|202|Accepted|Request accepted for asynchronous processing|
|204|No Content|Successful operation without response body|
|400|Bad Request|Invalid request|
|401|Unauthorized|Missing or invalid authentication|
|403|Forbidden|Authenticated but not authorized|
|404|Not Found|Resource doesn't exist|
|409|Conflict|Duplicate or conflicting operation|
|422|Unprocessable Content|Request understood but semantically invalid|
|429|Too Many Requests|Rate limit exceeded|
|500|Internal Server Error|Unexpected server error|
|502|Bad Gateway|Invalid response from upstream|
|503|Service Unavailable|Service temporarily unavailable|
|504|Gateway Timeout|Upstream request timed out|

### **Important difference: 401 vs 403**

- 401: Authentication is missing or invalid.
    
- 403: User is authenticated but lacks permission.
    

**Interview-ready answer:**

"I commonly use GET, POST, PUT, PATCH and DELETE for REST operations. For responses, I use 200 for success, 201 for creation, 400 for invalid requests, 401 for authentication failure, 403 for authorization failure, 404 for missing resources, 409 for conflicts and 500 for unexpected server errors."

## **19. How would you handle API failures and exceptions?**

Use centralized exception handling, meaningful HTTP status codes, structured error responses and appropriate logging.

### **Example response structure**

```
{
  "timestamp": "2026-11-30T12:00:00",
  "status": 404,
  "error": "Not Found",
  "message": "Employee not found",
  "path": "/api/employees/101"
}
```

### **Implementation**

```
public record ApiError(
        LocalDateTime timestamp,
        int status,
        String error,
        String message,
        String path
) {}
```

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request) {

        ApiError error = new ApiError(
                LocalDateTime.now(),
                404,
                "Not Found",
                ex.getMessage(),
                request.getRequestURI()
        );

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(error);
    }
}
```

### **Additional practices**

- Validate requests using `@Valid`.
    
- Use custom exceptions.
    
- Log errors with correlation IDs.
    
- Avoid exposing stack traces or internal SQL details.
    
- Set appropriate timeouts for downstream calls.
    
- Use retries only for retryable failures.
    
- Monitor error rates.
    

**Interview-ready answer:**

"I handle API failures through global exception handling using @RestControllerAdvice. I return consistent error responses with appropriate HTTP status codes, validate incoming requests and log errors with correlation IDs. For downstream failures, I use timeouts and controlled retries where appropriate."

## **20. How would you improve an API receiving 10,000 requests per second?**

This is a high-throughput system-design question.

First, I would identify whether 10,000 requests per second is the sustained rate or the peak rate, and understand the request type, response size, latency target and read/write ratio.

### **Architecture**

[The Only System Design Interview Framework You Need in 2026 | by Suresh Kumar Ariya Gowder | Think in AI Agents | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/B2ETIxn5qRHTMNkBmpdoSfyxtsgMwdxxHYGVoJRZRHPEXjeGbfgA5mnlbfznJh4tZ0e40w4aoea4hY35cUfphJmlpjloA1Za83fDfiM30jJF79pfbD5zUEO3X2QpLhuv6U4xAcUqjnJRhUwa97rIaD9sgLzshN2qZZJkt448kpY?purpose=inline)

[medium.com](https://medium.com/system-design-mastery-series/the-only-system-design-interview-framework-you-need-in-2026-931639038930?utm_source=chatgpt.com)

### **Key strategies**

**1. Horizontal scaling**

Run multiple stateless Spring Boot instances behind a load balancer.

**2. Caching**

Use Redis or another suitable cache for frequently accessed data.

**3. Database optimization**

- Appropriate indexes.
    
- Query optimization.
    
- Connection pooling.
    
- Read replicas for read-heavy workloads.
    
- Partitioning when justified.
    

**4. Asynchronous processing**

For non-immediate tasks, use Kafka or RabbitMQ.

For example, a request may be accepted immediately while email notifications or reporting run asynchronously.

**5. Resource management**

- Configure bounded thread pools.
    
- Set connection-pool limits.
    
- Apply request timeouts.
    
- Use rate limiting and backpressure.
    

**6. Monitoring**

Track:

- Requests per second.
    
- p50, p95 and p99 latency.
    
- Error rate.
    
- CPU and memory.
    
- Database pool utilization.
    
- Cache hit ratio.
    
- Queue lag.
    

**Important:** 10,000 requests per second cannot be solved by simply increasing the thread count. The entire system, including database and downstream services, must support the load.

**Interview-ready answer:**

"I would use horizontal scaling, load balancing, caching, database optimization and asynchronous processing for suitable operations. I would also configure bounded thread and connection pools, apply rate limiting and monitor p95/p99 latency, throughput and error rates. Finally, I would validate capacity through realistic load testing."

## **21. How would you reduce API response time?**

Start by measuring where the time is spent.

An API response time can be broken down into:

\[ T_{\text{total}} = T_{\text{network}}+ T_{\text{application}}+ T_{\text{database}}+ T_{\text{downstream}} \]

### **Practical improvements**

1. Optimize SQL queries and add appropriate indexes.
    
2. Avoid N+1 queries in Hibernate.
    
3. Use DTO projections.
    
4. Introduce caching.
    
5. Reduce unnecessary object creation.
    
6. Reduce JSON payload size.
    
7. Avoid unnecessary external service calls.
    
8. Use connection pooling.
    
9. Apply timeouts.
    
10. Use asynchronous processing where appropriate.
    

### **Example: Avoid returning unnecessary entity fields**

Instead of retrieving every column:

```
@Query("""
    select new com.example.EmployeeDto(
        e.id, e.name
    )
    from Employee e
    """)
List<EmployeeDto> findEmployeeSummaries();
```

This retrieves only the required data.

**Interview-ready answer:**

"I would measure the API using tracing and metrics, identify whether the bottleneck is in application code, SQL, network or downstream services, and optimize the relevant component. Common improvements include indexing, caching, DTO projections and reducing unnecessary network calls."

## **22. How would you scale a read-heavy API?**

A read-heavy API receives significantly more read requests than write requests.

For example, an e-commerce product listing API.

### **Architecture**

[Building Scalable & Resilient Redis Architecture](https://images.openai.com/static-rsc-4/e-K6cfrNQEX1xh7EfAC31oVGmRxbjHnWdy98sl1gTijZO2zwqFIrP3chj3xg9tQEYP1LBcBJMquqgS0og1YmTCOIsop8R2Bkeg1BUDE8UZzQguFbhi62ptOiyUl6K6SZZJaJtuE3iHp7cPGAz15t7ANKrdsPM9Xmmj0x5tjlx8k?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/building-scalable-resilient-redis-architecture-sachin-sarangamath-svtyc?utm_source=chatgpt.com)

### **Techniques**

1. Redis caching for frequently accessed data.
    
2. Cache-aside pattern.
    
3. Database read replicas.
    
4. CDN caching for suitable public/static responses.
    
5. Pagination.
    
6. Appropriate indexes.
    
7. Horizontal scaling of stateless API instances.
    
8. Cache invalidation after updates.
    
9. Read/write separation when justified.
    

### **Cache-aside example**

```
public Employee getEmployee(Long id) {

    Employee employee =
            redisTemplate.opsForValue()
                    .get("employee:" + id);

    if (employee != null) {
        return employee;
    }

    Employee result =
            repository.findById(id)
                    .orElseThrow();

    redisTemplate.opsForValue()
            .set("employee:" + id, result);

    return result;
}
```

This is illustrative; production code should handle serialization, TTL, cache failures and invalidation.

**Interview-ready answer:**

"For a read-heavy API, I would use caching, read replicas, database indexing and horizontal scaling. Redis can reduce repeated database queries, while read replicas distribute database read traffic. I would also manage cache invalidation to prevent stale data."

# **4. Database & SQL**

## **23. SQL vs NoSQL — when would you choose each?**

|Feature|SQL|NoSQL|
|---|---|---|
|Data model|Relational tables|Document, key-value, column or graph|
|Schema|Usually predefined|Often flexible or model-specific|
|Relationships|Strong relational support|Depends on database type|
|Transactions|Strong transaction support|Varies by database|
|Query language|SQL|Database-specific|
|Common use|Financial and transactional applications|Flexible documents, high-scale key-value workloads|

### **SQL examples**

- MySQL
    
- PostgreSQL
    
- Oracle
    
- Microsoft SQL Server
    

### **NoSQL examples**

- MongoDB
    
- Redis
    
- Cassandra
    
- DynamoDB
    

### **When to choose SQL?**

- Financial transactions.
    
- Complex joins.
    
- Relational data.
    
- Strong transactional requirements.
    
- Structured reporting.
    

Example: Banking transactions or invoice management.

### **When to choose NoSQL?**

- Flexible document structures.
    
- High-volume key-value access.
    
- Specific distributed data workloads.
    
- Workloads where a relational model is not the best fit.
    

Example: Redis for caching, MongoDB for suitable document-oriented data.

**Interview-ready answer:**

"I choose SQL when the application has relational data, complex joins and transactional consistency requirements. I consider NoSQL when flexible document storage, key-value access or a specific distributed data model better fits the workload. The decision depends on access patterns and consistency requirements, not simply scalability."

## **24. How do database indexes improve query performance?**

An index is a data structure that helps the database find rows without scanning the entire table.

Many relational databases use B-tree or B+ tree structures for common indexes.

### **Without an index**

```
SELECT *
FROM employee
WHERE email = 'rahul@example.com';
```

The database may perform a full table scan.

### **With an index**

```
CREATE INDEX idx_employee_email
ON employee(email);
```

The database can use the index to locate matching rows more efficiently.

[Database Indexing Explained: How It Improves Query Performance | by Isurika Sathsarani | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/maHVLlUEj6-5f19Ajp-OYq8c2M0bnyb90cUDY1qO_DumOxBOUVQ-FsYwbY2VRtiUALA2XbRGxJUZUBQ6r8WNFD_i6DI30EHrmuQRHkFNwIEnl5CsgOvrXBAPgcM6mB6ydmEWXsDLWtFY9wJggfOprddLeDUdHU35UJtfuV7fb-0?purpose=inline)

[medium.com](https://medium.com/%40sathsaraniisurika129/database-indexing-explained-how-it-improves-query-performance-3e3b93710120?utm_source=chatgpt.com)

### **Benefits**

- Faster filtering.
    
- Faster joins.
    
- Faster sorting in suitable queries.
    
- Faster lookups for indexed columns.
    

### **Disadvantages**

- Additional storage.
    
- Slower inserts.
    
- Slower updates to indexed columns.
    
- Slower deletes due to index maintenance.
    

### **Types of indexes**

- Primary key index.
    
- Unique index.
    
- Composite index.
    
- Clustered index (database-specific behavior).
    
- Non-clustered/secondary index.
    

### **Composite index example**

```
CREATE INDEX idx_employee_dept_status
ON employee(department_id, status);
```

Column order matters. The index is generally most useful for queries that filter using the leading column or a suitable leftmost prefix.

**Interview-ready answer:**

"An index improves query performance by helping the database locate rows efficiently instead of scanning the entire table. However, indexes consume storage and add overhead to INSERT, UPDATE and DELETE operations, so I create indexes based on actual query patterns and execution plans."

## **25. What causes database connection pool exhaustion?**

Connection pool exhaustion occurs when all available database connections are occupied and new requests cannot obtain a connection.

Spring Boot commonly uses HikariCP as its default JDBC connection pool.

### **Common causes**

1. Slow SQL queries.
    
2. Long-running transactions.
    
3. Connections not released correctly.
    
4. Too many concurrent requests.
    
5. Insufficient pool size.
    
6. Database server overload.
    
7. External calls made inside long transactions.
    
8. Connection leaks.
    

### **Example**

Suppose:

```
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      connection-timeout: 30000
```

The pool can provide up to 10 connections.

If all 10 are occupied and another request needs a connection, it waits until a connection is available or the timeout is reached.

### **Typical symptom**

```
Connection is not available,
request timed out after 30000ms
```

**Interview-ready answer:**

"Connection pool exhaustion happens when all available database connections are busy or leaked. Common causes include slow queries, long transactions, excessive concurrency and connection leaks. I would investigate HikariCP metrics, SQL execution time and transaction duration."

## **26. How would you troubleshoot connection pool exhaustion?**

Follow a systematic approach.

**Step 1: Check HikariCP metrics**

Useful metrics include:

- Active connections.
    
- Idle connections.
    
- Maximum connections.
    
- Pending threads.
    
- Connection acquisition time.
    

**Step 2: Check database queries**

Look for:

- Slow SQL.
    
- Lock waits.
    
- Long-running transactions.
    
- Missing indexes.
    

**Step 3: Check application code**

Look for:

- Transactions containing external HTTP calls.
    
- Connections held longer than necessary.
    
- Manual connection handling without proper closing.
    
- Excessive concurrent DB work.
    

**Step 4: Check database capacity**

The application pool size multiplied by the number of application instances must be considered.

For example:

```
5 application instances × 20 connections
= 100 possible database connections
```

The database must be capable of handling the total.

**Step 5: Tune only after investigation**

Adjust pool size, query performance, timeouts and concurrency based on measured capacity.

**Interview-ready answer:**

"I would check HikariCP active, idle and pending connection metrics, investigate slow queries and long transactions, and review connection usage in application code. I would also calculate total connections across all application instances before increasing maximum pool size."

## **27. How would you optimize a slow SQL query?**

### **Step-by-step approach**

1. Identify the slow query.
    
2. Run `EXPLAIN` or `EXPLAIN ANALYZE`.
    
3. Check whether the query uses appropriate indexes.
    
4. Avoid unnecessary `SELECT *`.
    
5. Optimize joins and subqueries.
    
6. Check for full table scans.
    
7. Use pagination.
    
8. Avoid functions on indexed columns when they prevent index use.
    
9. Check locks and database load.
    
10. Measure again after changes.
    

### **Example**

Potentially inefficient:

```
SELECT *
FROM employee
WHERE YEAR(created_at) = 2026;
```

Applying a function to the column may prevent an ordinary index on `created_at` from being used efficiently.

A range query is often preferable:

```
SELECT id, name, created_at
FROM employee
WHERE created_at >= '2026-01-01'
  AND created_at < '2027-01-01';
```

**Interview-ready answer:**

"I first use EXPLAIN or EXPLAIN ANALYZE to understand the execution plan. Then I check indexes, joins, full table scans, selected columns and pagination. I make one change at a time and compare query execution time and resource usage."

## **28. How would you handle millions or billions of records?**

Handling very large datasets requires efficient data access, storage and processing.

### **Important strategies**

|Technique|Purpose|
|---|---|
|Indexing|Improve data retrieval|
|Partitioning|Divide large tables into manageable parts|
|Pagination|Fetch records in batches|
|Keyset pagination|Efficiently navigate large ordered datasets|
|Batch processing|Process records in controlled chunks|
|Archiving|Move historical data out of active tables|
|Read replicas|Distribute read workload|
|Sharding|Distribute data across database servers|
|Streaming|Process records without loading everything into memory|

### **Example: Keyset pagination**

Instead of using a very large offset:

```
SELECT *
FROM employee
ORDER BY id
LIMIT 1000 OFFSET 500000;
```

Use the last processed ID:

```
SELECT *
FROM employee
WHERE id > 500000
ORDER BY id
LIMIT 1000;
```

This is useful when the ordering key is indexed and suitable for the pagination requirements.

### **Spring Data batch-processing example**

```
int page = 0;
int size = 1000;

Page<Employee> result;

do {
    result = repository.findAll(
            PageRequest.of(page, size)
    );

    for (Employee employee : result.getContent()) {
        process(employee);
    }

    page++;

} while (result.hasNext());
```

For millions of records, also consider persistence-context memory management, JDBC batch operations, checkpointing and restartability.

**Interview-ready answer:**

"For large datasets, I would avoid loading everything into memory. I would use pagination or keyset pagination, batch processing, appropriate indexes and partitioning where needed. At larger scale, I would evaluate archival, read replicas and sharding based on access patterns."

# **5. Multithreading & Concurrency**

## **29. How does thread-pool configuration affect application performance?**

A thread pool manages a fixed or bounded number of worker threads that execute submitted tasks.

Instead of creating a new thread for every request or task, the application reuses existing threads.

### **Example**

```
ExecutorService executor =
        Executors.newFixedThreadPool(5);

for (int i = 0; i < 10; i++) {

    int taskId = i;

    executor.submit(() ->
        System.out.println(
            "Task " + taskId +
            " executed by " +
            Thread.currentThread().getName()
        )
    );
}

executor.shutdown();
```

Here, 10 tasks are processed using 5 worker threads.

### **Important configuration parameters**

|Parameter|Purpose|
|---|---|
|Core pool size|Minimum/initial worker count|
|Maximum pool size|Maximum number of workers|
|Queue capacity|Number of waiting tasks|
|Keep-alive time|Idle worker retention time|
|Rejection policy|What happens when capacity is exhausted|

### **Impact of incorrect configuration**

- Too few threads: low throughput and increased waiting.
    
- Too many threads: context switching and resource contention.
    
- Unbounded queue: possible memory exhaustion.
    
- Blocking operations: threads remain occupied.
    
- Too many DB workers: connection pool exhaustion.
    

**Interview-ready answer:**

"Thread-pool configuration directly affects throughput and resource usage. If the pool is too small, tasks wait; if it is too large, context switching and resource contention increase. I configure pool size, queue capacity and rejection policies based on workload and downstream capacity."

## **30. What happens when the thread pool is exhausted?**

When a thread pool reaches its configured capacity, the behavior depends on its queue and rejection policy.

For a `ThreadPoolExecutor`, capacity is reached when the maximum worker count has been reached and the work queue cannot accept another task.

### **Possible outcomes**

1. Task waits in the queue if capacity remains.
    
2. Task is rejected if the queue is full and no more threads can be created.
    
3. Caller-runs policy executes the task on the submitting thread.
    
4. Custom rejection policy may handle the overload.
    

### **Example**

```
ThreadPoolExecutor executor =
        new ThreadPoolExecutor(
                2,
                4,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(10),
                new ThreadPoolExecutor.AbortPolicy()
        );
```

This configuration has:

- 2 core threads.
    
- 4 maximum threads.
    
- Queue capacity of 10.
    
- Rejection when no capacity remains.
    

**Interview-ready answer:**

"When a thread pool is exhausted, new tasks may wait in the queue or be rejected, depending on available capacity and the rejection policy. I would monitor active threads, queue size and rejected tasks, then investigate blocking operations and tune capacity carefully."

## **31. Difference between ExecutorService and CompletableFuture?**

Both help with asynchronous task execution, but they offer different abstractions.

|Feature|ExecutorService|CompletableFuture|
|---|---|---|
|Main purpose|Manage and execute tasks|Compose asynchronous computations|
|Return type|Future or submitted result|CompletableFuture|
|Chaining|Limited|Supports chaining|
|Combining tasks|Requires additional coordination|`thenCombine()`, `allOf()`|
|Error handling|Future.get() exceptions|`exceptionally()`, `handle()`|
|Use case|Task submission and lifecycle management|Async workflows|

### **ExecutorService example**

```
ExecutorService executor =
        Executors.newFixedThreadPool(2);

Future<Integer> future =
        executor.submit(() -> 10 + 20);

try {
    System.out.println(future.get());
} catch (InterruptedException ex) {
    Thread.currentThread().interrupt();
} catch (ExecutionException ex) {
    throw new RuntimeException(ex);
} finally {
    executor.shutdown();
}
```

### **CompletableFuture example**

```
CompletableFuture<Integer> future =
        CompletableFuture.supplyAsync(() -> 10 + 20);

future.thenApply(result -> result * 2)
      .thenAccept(System.out::println);
```

Output:

```
60
```

### **Combining asynchronous operations**

```
CompletableFuture<String> user =
        CompletableFuture.supplyAsync(
                () -> "Rahul"
        );

CompletableFuture<Integer> age =
        CompletableFuture.supplyAsync(
                () -> 25
        );

CompletableFuture<String> result =
        user.thenCombine(
                age,
                (name, userAge) ->
                        name + " - " + userAge
        );
```

**Interview-ready answer:**

"ExecutorService manages thread pools and task execution, while CompletableFuture provides a higher-level API for asynchronous computations, chaining, combining and exception handling. CompletableFuture can also use an ExecutorService when we need control over the execution pool."

## **32. What is a race condition?**

A race condition occurs when multiple threads access shared mutable data concurrently and the final result depends on their execution timing.

### **Example**

```
class Counter {

    int count = 0;

    public void increment() {
        count++;
    }
}
```

Suppose two threads execute `increment()` simultaneously.

`count++` is not an atomic operation. It involves reading, incrementing and writing.

Both threads may read 0 and write 1.

Expected result:

```
2
```

Possible actual result:

```
1
```

### **How to prevent it?**

**1. synchronized**

```
public synchronized void increment() {
    count++;
}
```

**2. AtomicInteger**

```
AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
```

**3. Locks**

Use `ReentrantLock` when explicit lock control is needed.

**4. Concurrent collections**

Use `ConcurrentHashMap` for appropriate concurrent map operations.

**Interview-ready answer:**

"A race condition occurs when multiple threads access shared mutable data without sufficient coordination, producing unpredictable results. We can prevent it using synchronized blocks, locks, atomic classes and concurrent collections."

## **33. How would you handle concurrent requests modifying the same data?**

Suppose two users update the same employee record simultaneously.

Both read salary as ₹50,000.

- Request A adds ₹5,000.
    
- Request B adds ₹10,000.
    
- Both write their results.
    

One update may overwrite the other. This is called a lost update.

### **Approach 1: Optimistic locking**

Use `@Version`.

```
@Entity
public class Employee {

    @Id
    private Long id;

    private double salary;

    @Version
    private Long version;
}
```

JPA uses the version value to detect concurrent modifications.

If another transaction updates the record first, the second update may fail with an optimistic locking exception.

### **Approach 2: Pessimistic locking**

```
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT e FROM Employee e WHERE e.id = :id")
Optional<Employee> findByIdForUpdate(
        @Param("id") Long id
);
```

This obtains a database lock while the transaction is working.

### **Approach 3: Atomic SQL update**

```
UPDATE employee
SET salary = salary + 5000
WHERE id = 101;
```

The database executes this as one atomic statement.

**Which approach should you use?**

|Situation|Approach|
|---|---|
|Low contention|Optimistic locking|
|High contention|Pessimistic locking, if appropriate|
|Simple atomic increment|Atomic SQL update|

**Interview-ready answer:**

"I would use optimistic locking with @Version when conflicts are relatively uncommon. For high-contention operations, I would consider pessimistic locking. For simple numeric updates, an atomic SQL update can also prevent lost updates."

# **6. Transactions & Distributed Systems**

## **34. How would you maintain transaction consistency?**

Transaction consistency means ensuring that operations preserve business rules and database constraints.

For a single database, use ACID transactions.

For distributed systems, maintaining consistency across multiple services is more challenging because each service may own its own database.

### **Single-service transaction**

Example: Transferring money between two accounts.

```
@Transactional
public void transfer(
        Long fromId,
        Long toId,
        BigDecimal amount) {

    Account from = repository.findById(fromId)
            .orElseThrow();

    Account to = repository.findById(toId)
            .orElseThrow();

    if (from.getBalance().compareTo(amount) < 0) {
        throw new IllegalArgumentException(
                "Insufficient balance"
        );
    }

    from.setBalance(from.getBalance().subtract(amount));

    to.setBalance(to.getBalance().add(amount));
}
```

Both updates happen in the same database transaction.

If the transaction rolls back, both updates are rolled back.

### **Distributed transaction**

Suppose an order workflow involves:

```
Order Service
     |
     v
Payment Service
     |
     v
Inventory Service
```

A single local `@Transactional` annotation cannot atomically control three independent service databases.

Possible solutions:

- Saga pattern.
    
- Transactional Outbox pattern.
    
- Idempotent consumers.
    
- Retry and reconciliation.
    
- Distributed transactions such as two-phase commit where justified and supported.
    

### **Saga pattern**

A Saga breaks a distributed business transaction into smaller local transactions.

If one step fails, compensating actions reverse earlier business effects where possible.

**Interview-ready answer:**

"For operations within one database, I use ACID transactions with @Transactional. For distributed workflows involving multiple services, I consider Saga, transactional outbox, idempotency and compensating transactions to maintain business consistency."

## **35. What happens if payment succeeds but your service crashes before updating the order?**

This is a critical distributed-systems scenario.

Suppose:

1. Order Service creates an order.
    
2. It calls Payment Service.
    
3. Payment succeeds.
    
4. Order Service crashes before updating the order status.
    

Now the payment is successful, but the order still appears pending.

This is a **partial failure**.

### **How to handle it?**

**1. Use payment transaction IDs**

Store the external payment provider's transaction reference.

**2. Maintain payment states**

For example:

```
CREATED
   |
   v
PAYMENT_PENDING
   |
   +----> PAYMENT_SUCCESS
   |
   +----> PAYMENT_FAILED
   |
   +----> UNKNOWN
```

**3. Use idempotency keys**

The same payment operation should not create a second charge when retried.

**4. Reconciliation**

A background process checks pending or unknown payments against the payment provider and updates the order accordingly.

**5. Webhooks or events**

The payment provider can notify the application of the final payment result. Webhooks must be authenticated and processed idempotently.

**6. Transactional Outbox**

Persist an event in the same local database transaction as the order-state update. A separate publisher sends the event to Kafka or another broker.

**Interview-ready answer:**

"I would track the payment provider transaction ID and maintain explicit payment states. If the service crashes after payment success, a reconciliation process or authenticated payment webhook can identify the successful payment and update the order. I would also use idempotency keys to prevent duplicate charges."

## **36. How would you prevent duplicate payment processing?**

Duplicate payments can happen because of:

- Client retries.
    
- Network timeouts.
    
- Duplicate messages.
    
- Users clicking the payment button multiple times.
    
- Service crashes after payment success.
    

### **Solution: Idempotency key**

The client sends a unique key for one logical payment operation.

Example:

```
POST /api/payments
Idempotency-Key: payment-order-101
```

The server stores the key with the payment result.

### **Example database table**

|idempotency_key|payment_id|status|
|---|---|---|
|payment-order-101|PAY-001|SUCCESS|

If the same key arrives again, return the existing result instead of initiating another payment.

### **Important implementation points**

1. Create a unique database constraint on the idempotency key, within the appropriate customer or merchant scope.
    
2. Use atomic reservation of the key.
    
3. Track `IN_PROGRESS`, `SUCCESS` and `FAILED` states.
    
4. Handle concurrent requests using database constraints and transactions.
    
5. Pass an appropriate idempotency key to the payment provider if supported.
    
6. Reconcile uncertain outcomes before initiating another charge.
    

**Interview-ready answer:**

"I prevent duplicate payment processing using an idempotency key and a database unique constraint. When the same logical request arrives again, the application checks the existing payment status and returns the previous result instead of processing another payment."

## **37. What is idempotency and why is it important?**

Idempotency means performing the same operation multiple times produces the same final state as performing it once.

### **Example**

Consider:

```
PUT /api/employees/101
```

Sending the same update multiple times should leave the employee with the same final details.

### **Payment example**

Suppose the client sends a payment request but does not receive the response due to a network timeout.

The client retries.

Without idempotency, the customer may be charged twice.

With an idempotency key, the server recognizes the repeated request and returns the previous result.

### **Idempotent HTTP methods**

|Method|Idempotent?|
|---|---|
|GET|Yes|
|PUT|Yes|
|DELETE|Yes|
|HEAD|Yes|
|OPTIONS|Yes|
|POST|Not inherently|
|PATCH|Depends on the operation|

**Interview-ready answer:**

"Idempotency means repeating the same operation produces the same final state. It is important in distributed systems because network failures and retries can cause duplicate requests. Idempotency keys are especially useful in payment APIs."

## **38. How would you handle retries in a distributed system?**

Retries help recover from temporary failures such as network timeouts or temporary service unavailability.

However, unlimited retries can overload an already failing service.

### **Best practices**

1. Set a connection timeout.
    
2. Set a response/read timeout.
    
3. Use limited retry attempts.
    
4. Apply exponential backoff.
    
5. Add jitter to avoid synchronized retries.
    
6. Retry only appropriate failures.
    
7. Ensure operations are idempotent.
    
8. Use a circuit breaker.
    
9. Monitor retry counts and failures.
    

### **Exponential backoff example**

Suppose the initial delay is 1 second.

|Attempt|Delay|
|---|---|
|1|1 second|
|2|2 seconds|
|3|4 seconds|
|4|8 seconds|

Jitter adds a random variation to the delay.

### **Example using Resilience4j**

```
resilience4j:
  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 1s
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
```

Use retry annotations/configuration only for operations where retrying is safe.

**Do not blindly retry payment requests.** First ensure the operation is idempotent and understand whether the previous request might already have succeeded.

**Interview-ready answer:**

"I use retries for transient failures with a limited number of attempts, exponential backoff and jitter. I combine retries with timeouts and circuit breakers, and ensure that operations are idempotent so retries do not create duplicate business actions."

# **7. DSA & Coding**

For coding interviews, explain the approach first, then code, then complexity. The following examples use Java 17/21.

## **39. How would you find duplicate elements in an array?**

**Approach: HashSet**

```
public static Set<Integer> findDuplicates(int[] arr) {

    Set<Integer> seen = new HashSet<>();
    Set<Integer> duplicates = new HashSet<>();

    for (int num : arr) {

        if (!seen.add(num)) {
            duplicates.add(num);
        }
    }

    return duplicates;
}
```

Example:

```
int[] arr = {1, 2, 3, 2, 4, 1, 5};

System.out.println(findDuplicates(arr));
```

Output:

```
[1, 2]
```

**Complexity:**

- Time: O(n) expected.
    
- Space: O(n).
    

## **40. How would you count the frequency of elements?**

**Approach: HashMap**

```
public static Map<Integer, Integer> frequency(int[] arr) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int num : arr) {
        map.put(num, map.getOrDefault(num, 0) + 1);
    }

    return map;
}
```

Example:

```
int[] arr = {1, 2, 2, 3, 1, 1};

System.out.println(frequency(arr));
```

Output:

```
{1=3, 2=2, 3=1}
```

**Complexity:**

- Time: O(n) expected.
    
- Space: O(k), where k is the number of distinct values.
    

## **41. How would you find the second-largest element?**

We will find the second-largest **distinct** element.

### **Optimal approach: Single pass**

```
public static Integer secondLargest(int[] arr) {

    if (arr == null || arr.length < 2) {
        return null;
    }

    Integer largest = null;
    Integer secondLargest = null;

    for (int num : arr) {

        if (largest == null || num > largest) {

            if (largest != null) {
                secondLargest = largest;
            }

            largest = num;

        } else if (num != largest &&
                (secondLargest == null ||
                 num > secondLargest)) {

            secondLargest = num;
        }
    }

    return secondLargest;
}
```

Example:

```
int[] arr = {10, 30, 20, 50, 50, 40};

System.out.println(secondLargest(arr));
```

Output:

```
40
```

**Complexity:**

- Time: O(n).
    
- Space: O(1).
    

## **42. How would you remove duplicates from an array?**

There are multiple approaches depending on whether order must be maintained.

### **Approach 1: LinkedHashSet**

```
public static int[] removeDuplicates(int[] arr) {

    Set<Integer> set = new LinkedHashSet<>();

    for (int num : arr) {
        set.add(num);
    }

    return set.stream()
            .mapToInt(Integer::intValue)
            .toArray();
}
```

Example:

```
int[] arr = {1, 2, 2, 3, 1, 4};

System.out.println(
    Arrays.toString(removeDuplicates(arr))
);
```

Output:

```
[1, 2, 3, 4]
```

**Complexity:**

- Time: O(n) expected.
    
- Space: O(n).
    

### **Approach 2: Java Streams**

```
int[] result = Arrays.stream(arr)
        .distinct()
        .toArray();
```

`distinct()` preserves encounter order for an ordered stream.

## **43. How would you solve these problems using Java Streams?**

Here are all four patterns together.

**A. Find duplicates**

```
Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates =
        Arrays.stream(arr)
                .filter(n -> !seen.add(n))
                .collect(Collectors.toSet());
```

Use a sequential Stream here because the shared `HashSet` is mutable.

**B. Frequency count**

```
Map<Integer, Long> frequency =
        Arrays.stream(arr)
                .boxed()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()
                ));
```

**C. Second-largest distinct element**

```
OptionalInt secondLargest =
        Arrays.stream(arr)
                .distinct()
                .boxed()
                .sorted(Comparator.reverseOrder())
                .skip(1)
                .mapToInt(Integer::intValue)
                .findFirst();
```

**D. Remove duplicates**

```
int[] unique =
        Arrays.stream(arr)
                .distinct()
                .toArray();
```

## **44. What would be the time and space complexity?**

This is an important interview follow-up.

Let `n` be the number of array elements and `k` be the number of distinct elements.

|Problem|Approach|Time|Extra space|
|---|---|---|---|
|Find duplicates|HashSet|O(n) expected|O(n)|
|Frequency count|HashMap|O(n) expected|O(k)|
|Second-largest|Single pass|O(n)|O(1)|
|Remove duplicates|LinkedHashSet|O(n) expected|O(n)|
|Remove duplicates|Stream `distinct()`|O(n) expected|O(n)|
|Second-largest|Stream + sorting|O(n log n)|O(n)|

### **Important interview distinction**

A solution can be correct but not optimal.

For example:

- Sorting to find the second-largest value: O(n log n).
    
- Single-pass approach: O(n).
    

If the interviewer asks for optimization, explain why the single-pass approach is better.

# **8. System Design**

## **45. How would you design a URL Shortener?**

A URL Shortener converts a long URL into a short URL.

Example:

```
Original:
https://example.com/products/electronics/mobile/12345

Short:
https://short.ly/aB91xK
```

When a user opens the short URL, the system redirects them to the original URL.

### **Requirements**

**Functional requirements:**

1. Generate a short URL.
    
2. Redirect to the original URL.
    
3. Avoid short-code collisions.
    
4. Support URL expiration if required.
    
5. Track click statistics if required.
    

**Non-functional requirements:**

- Low latency.
    
- High availability.
    
- Scalability.
    
- Durable URL mappings.
    
- Collision resistance.
    
- Abuse protection.
    

### **Architecture**

[Building a High-Performance URL Shortener: System Design Deep Dive | by Jitesh Pahwa | Medium](https://images.openai.com/static-rsc-4/G5GGlwib1FgukkFccQZICmw5YBcPdNpnlLRAfTEF3TlxTS4bSWqGmTu4O2PLyvpfXj_oeaMSYinvPrgn9rPpz82Uu-20y3rtc7btcg-tsDMfP2ZfXTYAD5bNXbnAd6KgQ0WoKCrbcDIi3dhBhVWXQyDcb1czDOgAxEWi9iWlgD8?purpose=inline)

[medium.com](https://medium.com/%40jiteshofficial2004/building-a-high-performance-url-shortener-system-design-deep-dive-5a77d51938b0?utm_source=chatgpt.com)

### **Components**

|Component|Responsibility|
|---|---|
|API Gateway|Entry point|
|URL Service|Generate short codes|
|Database|Store URL mappings|
|Redis|Cache popular mappings|
|Load Balancer|Distribute traffic|
|Analytics Service|Track clicks asynchronously|

### **Database design**

Table: `url_mapping`

|Column|Type|
|---|---|
|id|BIGINT|
|short_code|VARCHAR|
|original_url|TEXT|
|created_at|TIMESTAMP|
|expires_at|TIMESTAMP|
|user_id|BIGINT|

Add a unique constraint on `short_code`.

### **API design**

Create short URL:

```
POST /api/urls
Content-Type: application/json

{
  "originalUrl": "https://example.com/products/123"
}
```

Response:

```
{
  "shortUrl": "https://short.ly/aB91xK"
}
```

Redirect:

```
GET /aB91xK
```

Response:

```
HTTP/1.1 302 Found
Location: https://example.com/products/123
```

A temporary redirect (302 or 307) is often preferable when redirect targets may change or analytics/caching behavior needs control. A permanent redirect can be appropriate for immutable mappings.

### **Short-code generation**

Possible approaches:

1. Generate a unique database ID and encode it using Base62.
    
2. Generate random Base62 strings and enforce a unique database constraint.
    
3. Use a distributed ID-generation strategy for very high scale.
    

Base62 uses:

```
0–9
a–z
A–Z
```

That gives 62 possible characters per position.

For a six-character code, the theoretical keyspace is:

\[ 62^6 = 56,800,235,584 \]

The code generator must still prevent collisions.

**Interview-ready answer:**

"I would build a URL Shortener using a REST API, a URL mapping database and Redis caching. The URL service generates a unique short code, stores the mapping and returns the short URL. When someone accesses the short code, the service looks up the original URL and redirects the client."

## **46. How would you prevent duplicate URLs?**

First clarify what duplicate means:

- Same original URL for the same user?
    
- Same original URL globally?
    
- Same URL with different query parameters?
    
- Same URL with different expiration settings?
    

For a simple design, suppose we want one short code per normalized original URL globally.

### **Approach 1: Database unique constraint**

Create a unique constraint on the normalized URL.

```
CREATE TABLE url_mapping (
    id BIGINT PRIMARY KEY,
    original_url TEXT NOT NULL,
    short_code VARCHAR(20) NOT NULL UNIQUE,
    UNIQUE (original_url)
);
```

For very long URLs, a practical design may use a fixed-length hash column instead of a unique index on the full URL.

### **Approach 2: Hashing**

Calculate a hash of the normalized URL.

```
String hash = DigestUtils.sha256Hex(originalUrl);
```

Store the hash and original URL.

A hash alone is not proof of equality because hash collisions are theoretically possible. Verify the original URL before reusing a mapping.

### **Approach 3: Check before insert**

```
Optional<UrlMapping> existing =
        repository.findByOriginalUrl(originalUrl);

if (existing.isPresent()) {
    return existing.get();
}
```

However, a check-then-insert operation alone is not safe under concurrency.

Two requests can both see no existing record and attempt insertion.

Use a database unique constraint and handle duplicate-key conflicts.

**Interview-ready answer:**

"I would normalize the URL, calculate a hash if useful, and enforce uniqueness at the database level. Before generating a new short code, I would check whether the URL already exists. Because concurrent requests can race, the database unique constraint is the final protection against duplicate mappings."

## **47. How would you scale the system for millions of users?**

Start with horizontal scaling and remove bottlenecks.

### **Scaling strategy**

**Users / Clients**

**Load Balancer + API Gateway**

**Multiple URL Service Instances**

**Redis Cache**

Fast lookups

**Database**

Persistent mappings

**Kafka / Analytics Workers**

Asynchronous click tracking

### **Important strategies**

**1. Horizontal scaling**

Run multiple stateless URL service instances.

**2. Redis caching**

Cache popular short-code mappings to reduce database reads.

**3. Database scaling**

- Read replicas.
    
- Appropriate indexes.
    
- Partitioning.
    
- Sharding when required.
    

**4. Distributed ID generation**

Avoid depending on one application instance to generate all identifiers.

**5. Asynchronous analytics**

Do not delay redirection while click statistics are written.

**6. CDN and edge caching**

Cache suitable redirects when their semantics permit it.

**7. Monitoring**

Track:

- Redirect requests per second.
    
- Cache hit ratio.
    
- Database latency.
    
- Error rate.
    
- p95 and p99 response time.
    
- Queue lag.
    

**Interview-ready answer:**

"I would scale the URL Shortener using multiple stateless application instances behind a load balancer. Redis would cache popular URL mappings, and database read replicas could handle read traffic. I would process analytics asynchronously using Kafka and introduce partitioning or sharding only when the database workload requires it."

# **Final Interview Revision Sheet**

These are the concepts I recommend being particularly comfortable explaining in a Java Backend interview.

|Priority|Topics|What you should be able to explain|
|---|---|---|
|High|Java Streams|`groupingBy`, `partitioningBy`, duplicates, frequency, second-highest|
|High|Garbage Collection|Heap, GC roots, generations, GC logs|
|High|Spring Boot|DI, bean lifecycle, exception handling, `@Transactional`|
|High|REST APIs|Optimization, status codes, 10K RPS, caching|
|High|SQL|Indexes, slow queries, connection pool exhaustion|
|High|Concurrency|Thread pools, race conditions, optimistic locking|
|High|Distributed Systems|Idempotency, retries, payment consistency|
|Medium|DSA|HashMap, HashSet, Streams, time and space complexity|
|Medium|System Design|URL Shortener, Redis, load balancing, scaling|

## **How to answer scenario-based questions**

For questions such as "How would you handle 10,000 requests per second?" or "What happens if payment succeeds but the service crashes?", follow this structure:

1. **Identify the problem:** Explain what can go wrong.
    
2. **Explain the root cause:** Identify the possible bottleneck or failure.
    
3. **Propose a solution:** Mention relevant Java/Spring/database technologies.
    
4. **Explain the trade-offs:** Discuss reliability, performance and consistency.
    
5. **Explain validation:** Mention metrics, logs and testing.