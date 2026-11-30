## **1. Core Java**

### **Q1. Method overloading vs method overriding**

|Feature|Overloading|Overriding|
|---|---|---|
|Meaning|Same method name, different parameters|Child class redefines parent method|
|Relationship|Usually within the same class|Requires inheritance|
|Parameters|Must be different|Must be the same signature|
|Return type|Can differ if parameters differ, subject to valid return rules|Same or covariant return type|
|Polymorphism|Compile-time|Runtime|
|Binding|Usually static/compile-time|Dynamic/runtime|

**Overloading example:**

```
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

The compiler chooses the appropriate method based on the arguments.

**Overriding example:**

```
class Animal {
    void sound() {
        System.out.println("Animal makes sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}
```

```
Animal animal = new Dog();
animal.sound(); // Dog barks
```

The actual object determines which overridden method executes.

**Interview answer:** Overloading means defining multiple methods with the same name but different parameter lists. Overriding means providing a new implementation of an inherited method in a child class. Overloading is compile-time polymorphism, whereas overriding is runtime polymorphism.

### **Q2. Can we overload a method by changing only its return type?**

**No.** Java does not allow method overloading by changing only the return type.

```
class Demo {

    int getValue() {
        return 10;
    }

    // Compilation error
    // double getValue() {
    //     return 10.5;
    // }
}
```

Why? Because the compiler identifies overloaded methods using their method name and parameter list. The return type alone does not distinguish a method call.

Valid overloading:

```
int getValue(int number) {
    return number;
}

double getValue(double number) {
    return number;
}
```

**Interview answer:** No, because the method signature used for overloading is based on the method name and parameter types, not the return type. Two methods with identical names and parameters but different return types cause a compilation error.

### **Q3. Difference between** `==` **and** `.equals()`

|`==`|`.equals()`|
|---|---|
|Compares primitive values|Compares objects according to their equality implementation|
|For objects, compares references|For objects, checks logical equality if overridden|
|Cannot be overridden|Can be overridden|

Example:

```
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);      // false
System.out.println(s1.equals(s2)); // true
```

Both variables refer to different String objects, but their contents are equal.

For primitives:

```
int a = 10;
int b = 10;

System.out.println(a == b); // true
```

**Important:** The default implementation of `Object.equals()` behaves like reference equality. Classes such as `String` override it to compare content.

**Interview answer:** `==` compares primitive values or object references. `.equals()` checks logical equality between objects, depending on how the class implements it. For example, two different String objects containing `"Java"` return false with `==` but true with `.equals()`.

### **Q4. Process vs thread**

|Process|Thread|
|---|---|
|An independent executing program|A unit of execution within a process|
|Has its own memory space|Shares process memory with other threads|
|Communication is comparatively expensive|Communication through shared memory is easier|
|Creation is generally more expensive|Creation is generally less expensive|
|Failure is usually isolated from other processes|A thread failure can affect the process|

**Example:**

- Opening IntelliJ IDEA is an example of a process.
    
- IntelliJ may use multiple threads for indexing, background tasks and UI operations.
    

**Java example:**

```
class MyTask extends Thread {

    @Override
    public void run() {
        System.out.println(
            "Running on: " + Thread.currentThread().getName()
        );
    }
}

public class Main {
    public static void main(String[] args) {
        MyTask task = new MyTask();
        task.start();
    }
}
```

**Interview answer:** A process is an independent running program with its own memory space. A thread is a smaller execution unit inside a process. Threads share the process's heap memory, which makes communication easier but requires synchronization when accessing shared mutable data.

## **2. Microservices**

### **Q1. Why Microservices over Monolithic architecture?**

[Monolith vs Microservices vs Modular Monoliths](https://images.openai.com/static-rsc-4/DSL9OEBGJJ0IknitieH2pGJDC8rs_PxF6KCY4SQe_6RtyQbHEop8NXY9kXPMJ_5oEW6j1KbJO9OgSnIQvq7tunUF1OOZYvp2kd7jrOwYFJ-U-t1umdH754eJvFZRm_7AgxKQWw28ZmGQj3kumHE1Mq85o8o-w0PK7VLKKvlb0TM?purpose=inline)

**Monolithic**

Multiple application modules are packaged and deployed together.

[Monolithic vs. Microservices: The Great Architecture Debate | Last9](https://images.openai.com/static-rsc-4/bwoihYOyVxra575pj6OPgPYZYYGDf6K_MmJNWSxlXUwnbjcnU3xIOa5xRx5q1-DuWa7YGbtyaZRjrhgrypQrfVkWIErOj8-ABR6ThLOjCiL2v6-nQSur1YamlApHWPfaIi_LolY4JKSxER0zikizJtehYc7K3x_RG2bpf-2e4PU?purpose=inline)

**Microservices**

Application capabilities are split into independently deployable services.

|Monolithic|Microservices|
|---|---|
|One deployable application|Multiple independently deployable services|
|Often one shared database|Services can own their data|
|Scaling usually means scaling the application|Individual services can be scaled|
|Changes can require redeploying the whole application|A service can often be deployed independently|
|Simpler initially|More distributed-system complexity|

**Why use Microservices?**

1. Independent deployment.
    
2. Independent scaling.
    
3. Better separation of business responsibilities.
    
4. Different teams can own different services.
    
5. Technology flexibility where justified.
    
6. Failure isolation can be designed between services.
    

**Disadvantages:** Network failures, distributed transactions, monitoring complexity, service discovery, deployment overhead and data consistency challenges.

**Interview answer:** Microservices are useful when an application has multiple business capabilities that need independent development, deployment and scaling. However, they introduce distributed-system complexity. For a small application, a modular monolith can be a better starting point.

### **Q2. A microservice has slow DB calls and impacts the overall flow. How would you handle it?**

First identify where the delay occurs rather than immediately increasing threads or database connections.

**Step-by-step approach:**

1. Check API latency, especially p95 and p99.
    
2. Trace the request across services.
    
3. Identify whether the database query is the bottleneck.
    
4. Inspect slow SQL queries and execution plans.
    
5. Check indexes, joins, N+1 queries and connection-pool usage.
    
6. Check whether the service is holding DB connections for too long.
    
7. Optimize the query and reduce unnecessary database calls.
    
8. Add caching or read replicas if the workload justifies them.
    

For example, suppose:

```
Order Service
     |
     v
Inventory Service
     |
     v
Inventory Database (slow)
```

If Inventory Service takes 5 seconds to respond, Order Service may also become slow while waiting.

Possible improvements:

- Set a connection timeout and request timeout.
    
- Use bounded concurrency.
    
- Cache frequently accessed inventory data where consistency requirements allow.
    
- Move noncritical work to asynchronous processing.
    
- Use circuit breakers and fallback behavior where safe.
    

### **Q3. How would you stabilize the flow while investigating the DB bottleneck?**

The objective is to prevent one slow dependency from exhausting resources across the system.

|Technique|Purpose|
|---|---|
|Timeout|Prevent requests from waiting indefinitely|
|Circuit breaker|Stop repeatedly calling an unhealthy dependency|
|Bulkhead|Isolate resources used by different operations|
|Rate limiting|Restrict excessive incoming requests|
|Bounded thread pool|Prevent unlimited concurrent work|
|Fallback|Provide a safe alternative when possible|
|Queue|Buffer work for asynchronous processing|

Example:

```
Client
  |
  v
Order Service
  |
  v
Circuit Breaker
  |
  v
Inventory Service
  |
  v
Database
```

If the Inventory Service becomes unhealthy, the circuit breaker can stop calls temporarily instead of allowing every request to wait for the slow database.

**Important:** A fallback must be business-safe. For example, an order system must not assume inventory is available simply because the inventory service is unavailable.

**Interview answer:** I would first protect the overall flow using timeouts, bounded concurrency, circuit breakers and rate limiting. For noncritical operations, I would consider asynchronous processing. In parallel, I would investigate database latency, slow queries, indexes and connection-pool metrics.

### **Q4. What is Circuit Breaker and why is it used?**

A Circuit Breaker is a resilience pattern that prevents an application from repeatedly calling a failing or slow service.

It has three main states:

**1. CLOSED**

Normal

Requests are allowed through. Failures are monitored.

**2. OPEN**

Blocking

Requests are rejected or sent to a fallback without calling the failing service.

**3. HALF-OPEN**

Testing

A limited number of test requests are allowed to check whether the service has recovered.

Example using Resilience4j:

```
@CircuitBreaker(
    name = "inventoryService",
    fallbackMethod = "inventoryFallback"
)
public String getInventory() {
    return restTemplate.getForObject(
        "http://inventory-service/api/inventory",
        String.class
    );
}

public String inventoryFallback(Exception ex) {
    return "Inventory service temporarily unavailable";
}
```

This is an illustrative example. The fallback should not return misleading business data.

**Why use it?**

- Prevent cascading failures.
    
- Reduce unnecessary requests to an unhealthy service.
    
- Protect application threads and resources.
    
- Give failing dependencies time to recover.
    

### **Q5. A microservice frequently runs out of memory and gets restarted. How would you debug it?**

This is a production troubleshooting question. Avoid immediately increasing JVM heap size.

**Investigation steps:**

1. Check the exact error: `OutOfMemoryError`, container OOM kill, or another restart reason.
    
2. Check JVM heap, non-heap and container memory.
    
3. Inspect GC logs and memory trends.
    
4. Generate a heap dump when safe and appropriate.
    
5. Analyze retained objects and GC roots.
    
6. Inspect application caches, collections, static references and ThreadLocal usage.
    
7. Check whether traffic or batch-processing volume increased.
    
8. Fix the root cause, then validate with load testing.
    

Useful commands:

```
jcmd <PID> GC.heap_info
```

```
jcmd <PID> GC.heap_dump /tmp/heapdump.hprof
```

```
jstat -gcutil <PID> 1000
```

Enable GC logging:

```
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Common causes:

|Cause|Example|
|---|---|
|Memory leak|Objects remain referenced unnecessarily|
|Unbounded cache|Cache grows continuously|
|Large data loading|Fetching millions of rows into memory|
|ThreadLocal leak|Values retained by pooled threads|
|Excessive allocation|Creating too many temporary objects|
|Container limit|Container memory limit is smaller than total JVM memory needs|

**Interview answer:** I would first distinguish a JVM heap OOM from a container-level OOM kill. Then I would inspect memory metrics, GC logs and heap dumps to identify which objects retain memory. I would investigate unbounded collections, caches, large database fetches and ThreadLocal usage. After fixing the root cause, I would validate the service under realistic load.

## **3. Kafka**

### **Q1. Have you worked with MQ/Kafka?**

This question is checking whether you have practical messaging-system experience.

Based on the experience you've shared, you have studied Kafka concepts but haven't used Kafka hands-on in your professional project. Don't claim that you have.

**Honest interview answer:**

"I have understanding of messaging concepts and Kafka fundamentals, including producers, consumers, topics, partitions and consumer groups. However, I haven't worked on Kafka in my professional project yet. I understand how Kafka can be used for asynchronous communication between microservices, and I'm currently strengthening my practical knowledge."

If you have completed a Kafka practice project, you can mention that separately.

### **Q2. How have you used Kafka for microservice communication?**

If you haven't used it professionally, answer this as a design explanation rather than a personal project claim.

**Example: Order and Notification services**

**Order Service**

Creates an order

**Kafka Producer**

Publishes OrderCreated event

**Kafka Topic: order-events**

**Notification Service**

Sends email/SMS

**Analytics Service**

Processes order data

**How it works:**

1. Order Service creates an order.
    
2. Kafka Producer publishes an `OrderCreated` event.
    
3. Kafka stores the event in a topic.
    
4. Notification Service consumes the event and sends a notification.
    
5. Analytics Service can independently consume the same event.
    

**Important Kafka concepts**

|Concept|Meaning|
|---|---|
|Producer|Publishes messages|
|Consumer|Reads messages|
|Topic|Named stream of messages|
|Partition|Divides a topic for parallel processing|
|Consumer group|Consumers that share the work of a topic|
|Offset|Position of a message within a partition|
|Broker|Kafka server that stores and serves messages|

**Interview answer:** Kafka enables asynchronous communication between microservices. A producer publishes events to a topic, and one or more consumer groups process those events independently. This reduces direct service-to-service dependency and helps systems handle high-volume event processing.

**Follow-up questions to prepare:**

- What happens if a consumer fails?
    
- What is a consumer group?
    
- What is an offset?
    
- What is the difference between a queue and a Kafka topic?
    
- How do you avoid processing the same event twice?
    

Remember: Kafka consumers should generally be designed to handle duplicate delivery safely. Use idempotent processing and appropriate database constraints.

## **4. Spring Boot**

### **Q1. What are Spring Profiles and why are they used?**

Spring Profiles allow us to define different configurations for different environments.

For example:

- Development: local database.
    
- Testing: test database.
    
- Production: production database.
    

**Example configuration files:**

`application-dev.properties`

```
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/devdb
```

`application-prod.properties`

```
server.port=8080
spring.datasource.url=${DB_URL}
```

Activate a profile:

```
spring.profiles.active=dev
```

Or through a command:

```
java -jar application.jar --spring.profiles.active=prod
```

You can also conditionally create beans:

```
@Configuration
@Profile("dev")
public class DevConfig {

    @Bean
    public String environmentName() {
        return "Development";
    }
}
```

**Interview answer:** Spring Profiles help maintain environment-specific configurations. We can use different database connections, logging settings and beans for development, testing and production without maintaining separate application codebases.

### **Q2.** `@Controller` **vs** `@RestController`

|`@Controller`|`@RestController`|
|---|---|
|Used mainly for MVC/web applications|Used mainly for REST APIs|
|Returns a view name by default|Returns response data directly|
|Usually uses `@ResponseBody` when returning JSON|Includes `@ResponseBody` behavior|
|Suitable for returning HTML views|Suitable for JSON/XML responses|

**Example using** `@Controller`**:**

```
@Controller
public class HomeController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

This typically resolves the `home` view.

**Example using** `@RestController`**:**

```
@RestController
public class UserController {

    @GetMapping("/users")
    public List<String> getUsers() {
        return List.of("Amit", "Rahul");
    }
}
```

This returns the list as response data, typically JSON.

**Interview answer:** `@Controller` is used in Spring MVC when we want to return views. `@RestController` is a combination of `@Controller` and `@ResponseBody`, so returned objects are written directly to the HTTP response body. It is commonly used for REST APIs.

### **Q3. What is** `@Transactional`**?**

`@Transactional` manages database transaction boundaries in Spring.

A transaction follows ACID principles:

- Atomicity
    
- Consistency
    
- Isolation
    
- Durability
    

**Example:**

Suppose we transfer ₹1,000 from Account A to Account B.

```
@Service
public class AccountService {

    @Transactional
    public void transferMoney() {

        debitAccount(1000);

        creditAccount(1000);
    }
}
```

If crediting Account B fails with a runtime exception, the debit operation can also be rolled back.

Without a transaction, one operation might succeed while the other fails, leaving inconsistent data.

**Important interview points:**

1. Spring commonly implements `@Transactional` using proxies and AOP.
    
2. Default propagation is `REQUIRED`.
    
3. By default, unchecked exceptions (`RuntimeException`) and `Error` trigger rollback.
    
4. Checked exceptions do not trigger rollback by default.
    
5. `rollbackFor` can configure rollback for checked exceptions.
    
6. Self-invocation can bypass the transactional proxy.
    
7. Transactions should generally be kept short.
    

Example for checked exceptions:

```
@Transactional(rollbackFor = Exception.class)
public void processPayment() throws Exception {
    // Database operations
}
```

### **Q4.** `REQUIRED` **vs** `REQUIRES_NEW`

Both are Spring transaction propagation types.

|Feature|REQUIRED|REQUIRES_NEW|
|---|---|---|
|Existing transaction|Joins it|Suspends it|
|New transaction|Only if none exists|Always starts a new one|
|Commit|With the existing transaction|Independently|
|Rollback|Can affect the shared transaction|Independent from outer transaction|

**REQUIRED example:**

```
@Service
public class OrderService {

    @Transactional
    public void createOrder() {
        saveOrder();
        saveOrderDetails();
    }
}
```

Both operations normally participate in the same transaction when their methods are invoked through the transactional proxy.

**REQUIRES****_****NEW example:**

```
@Service
public class AuditService {

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveAuditLog(String message) {
        // Save audit record
    }
}
```

```
@Service
public class OrderService {

    private final AuditService auditService;

    public OrderService(AuditService auditService) {
        this.auditService = auditService;
    }

    @Transactional
    public void createOrder() {

        auditService.saveAuditLog("Order creation started");

        // Save order
        // An exception here can roll back the outer transaction
    }
}
```

The audit transaction can commit independently. If the outer order transaction subsequently rolls back, the audit record can remain committed.

**Note:** This requires the call to go through the Spring transactional proxy, as in the separate-bean example. `REQUIRES_NEW` also requires another database connection while the outer transaction is suspended, so pool capacity matters.

### **Q5. Practical use case for** `REQUIRES_NEW`

A common example is audit logging.

Suppose:

1. An order creation operation begins.
    
2. We save an audit record saying the operation started.
    
3. Order creation fails.
    
4. The order transaction rolls back.
    
5. We still want the audit record to remain.
    

`REQUIRES_NEW` is useful because the audit record is committed independently of the main transaction.

Other possible use cases include independent error logging or recording a processing failure.

**Important:** Do not use `REQUIRES_NEW` automatically for every logging operation. It adds transaction and connection overhead, and audit requirements should be designed carefully.

## **5. Spring Security**

### **Q1. What do you know about Spring Security?**

Spring Security is a framework used to secure Spring applications.

It provides:

1. Authentication — verifying who the user is.
    
2. Authorization — checking what the user is allowed to do.
    
3. Password encoding.
    
4. Role-based and authority-based access control.
    
5. Protection against common web attacks, including CSRF.
    
6. Integration with session-based and token-based authentication, including JWT.
    

**Authentication vs Authorization**

|Authentication|Authorization|
|---|---|
|Verifies identity|Checks permissions|
|Who are you?|What can you access?|
|Login with username/password|Access allowed based on role/authority|

Example:

- A user logs in with a username and password.
    
- Spring Security verifies the credentials.
    
- The application identifies the user's roles.
    
- The user can access only the endpoints permitted by those roles.
    

### **Q2.** `@PreAuthorize` **vs** `@Secured`

|`@PreAuthorize`|`@Secured`|
|---|---|
|Supports Spring Expression Language (SpEL)|Uses role/authority names|
|Supports complex authorization expressions|Simpler access rules|
|Can check roles, permissions and method arguments|Does not provide the same SpEL flexibility|
|More flexible|More limited|

`@PreAuthorize` **example:**

```
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long userId) {
    // Delete user
}
```

Another example:

```
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public void viewReports() {
    // View reports
}
```

`@Secured` **example:**

```
@Secured("ROLE_ADMIN")
public void deleteUser(Long userId) {
    // Delete user
}
```

### **Q3. Which annotation enables method-level security?**

For modern Spring Security configuration:

```
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
}
```

This enables method-level authorization annotations such as:

- `@PreAuthorize`
    
- `@PostAuthorize`
    
- `@PreFilter`
    
- `@PostFilter`
    

For `@Secured` and JSR-250 annotations such as `@RolesAllowed`, enable their respective options:

```
@EnableMethodSecurity(
    securedEnabled = true,
    jsr250Enabled = true
)
```

**Interview answer:** We use `@EnableMethodSecurity` to enable method-level security in modern Spring Security. It allows us to control access to service methods using annotations such as `@PreAuthorize`.

### **Q4. How does role-based authorization work?**

Role-based authorization allows or denies access based on a user's assigned roles.

Example:

|Role|Permission|
|---|---|
|USER|View own profile|
|ADMIN|Manage users|
|MANAGER|View reports|

Example:

```
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
}
```

```
@Service
public class UserService {

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteUser(Long userId) {
        // Admin-only operation
    }

    @PreAuthorize("hasAnyRole('USER', 'ADMIN')")
    public String getProfile() {
        return "User profile";
    }
}
```

**Important:** `hasRole("ADMIN")` normally checks for the authority `ROLE_ADMIN`. The `ROLE_` prefix is automatically added by the role-checking expression.

In a JWT-based application, the authentication process validates the token and converts its claims into Spring Security authorities. The authorization rules then check those authorities.

## **6. Dependency Injection (DI) and Inversion of Control (IoC)**

### **Q1. What is Dependency Injection?**

Dependency Injection is a design technique in which an object receives its required dependencies from an external source instead of creating them itself.

**Without DI:**

```
class EmployeeService {

    private EmployeeRepository repository =
            new EmployeeRepository();
}
```

Here, `EmployeeService` creates its own dependency. This creates tight coupling.

**With DI:**

```
@Repository
class EmployeeRepository {
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

Spring creates and injects the repository bean into the service.

**Benefits:**

- Loose coupling.
    
- Easier unit testing.
    
- Better maintainability.
    
- Easier replacement of implementations.
    
- Centralized object management.
    

**Interview answer:** Dependency Injection means providing an object's dependencies from outside rather than creating them inside the class. In Spring Boot, the IoC container manages beans and injects the required dependencies.

### **Q2. What is Inversion of Control?**

Inversion of Control means transferring control of object creation and dependency management from application code to a framework or container.

Normally, the developer creates objects:

```
EmployeeService service = new EmployeeService();
```

With Spring IoC, the container manages the object:

```
@Service
public class EmployeeService {
}
```

Spring detects the component, creates the bean and manages its lifecycle.

**Relationship:**

- IoC is the broader principle.
    
- DI is one way to implement IoC.
    

**Interview answer:** IoC means the framework controls object creation and lifecycle instead of the application manually managing everything. Dependency Injection is one of the main ways Spring implements IoC.

### **Q3. What are the types of Dependency Injection?**

There are three commonly discussed types:

|Type|Explanation|
|---|---|
|Constructor Injection|Dependencies are provided through a constructor|
|Setter Injection|Dependencies are provided through setter methods|
|Field Injection|Dependencies are injected directly into fields|

**Constructor Injection:**

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

**Setter Injection:**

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

**Field Injection:**

```
@Service
public class EmployeeService {

    @Autowired
    private EmployeeRepository repository;
}
```

### **Q4. Constructor vs field injection—which is preferred and why?**

Recommended: Constructor Injection

|Constructor Injection|Field Injection|
|---|---|
|Dependencies are explicit|Dependencies are less visible|
|Supports `final` fields|Cannot use `final` for normal field injection|
|Easier unit testing|Often requires Spring or reflection for injection|
|Ensures required dependencies are provided|Object can exist before injection|
|Recommended for required dependencies|Generally discouraged|

**Why constructor injection?**

1. Makes required dependencies explicit.
    
2. Supports immutable fields using `final`.
    
3. Makes unit testing easier.
    
4. Prevents creating objects without required dependencies.
    
5. Helps identify circular dependencies.
    

**Interview answer:** I prefer constructor injection because it makes dependencies explicit, allows fields to be final, improves testability and ensures required dependencies are available when the object is created. It is the recommended approach for mandatory dependencies in Spring applications.

## **7. SQL / PostgreSQL**

### **Q1. Difference between WHERE and HAVING?**

|WHERE|HAVING|
|---|---|
|Filters individual rows|Filters grouped results|
|Applied before GROUP BY|Applied after GROUP BY|
|Normally cannot use aggregate functions directly|Can use aggregate functions|
|Used for row-level conditions|Used for group-level conditions|

Example table: `employees`

|id|name|department|salary|
|---|---|---|---|
|1|Amit|IT|50000|
|2|Rahul|IT|60000|
|3|Priya|HR|45000|
|4|Neha|HR|55000|
|5|Karan|Finance|40000|

**WHERE example:**

```
SELECT *
FROM employees
WHERE salary > 45000;
```

This filters individual employee rows.

**HAVING example:**

```
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

This filters departments based on their average salary.

### **Q2. Can aggregate functions be used with HAVING?**

**Yes.**

Common aggregate functions include:

- `COUNT()`
    
- `SUM()`
    
- `AVG()`
    
- `MIN()`
    
- `MAX()`
    

Example:

```
SELECT department, COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

This returns only departments having more than two employees.

### **Q3. Can aggregate functions be used with WHERE?**

**Generally, no.** You cannot use aggregate functions directly in the `WHERE` clause because `WHERE` filters rows before grouping and aggregation.

Invalid example:

```
SELECT department, COUNT(*)
FROM employees
WHERE COUNT(*) > 2
GROUP BY department;
```

Correct:

```
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

If you need to filter based on an aggregate in an earlier stage, use a subquery or a window function where appropriate.

### **Q4. Write a query using WHERE, GROUP BY and HAVING.**

**Question:** Find departments where employees earn more than ₹40,000 and the department has at least two such employees.

```
SELECT
    department,
    COUNT(*) AS total_employees,
    AVG(salary) AS average_salary
FROM employees
WHERE salary > 40000
GROUP BY department
HAVING COUNT(*) >= 2;
```

**Execution order (simplified):**

**FROM — select source table**

**WHERE — filter individual rows**

**GROUP BY — create groups**

**HAVING — filter groups**

**SELECT — return selected columns**

**ORDER BY — sort results**

**Interview answer:** WHERE filters records before grouping, whereas HAVING filters groups after GROUP BY. Aggregate functions such as COUNT, SUM and AVG are used in HAVING, not directly in WHERE.

## **8. Testing: Integration Testing, JUnit, Selenium and TestNG**

### **Q1. What is Integration Testing?**

Integration testing verifies whether multiple application components work correctly together.

For example, in a Spring Boot application:

```
Controller
    |
    v
Service
    |
    v
Repository
    |
    v
MySQL Database
```

An integration test can verify that:

1. An HTTP request reaches the controller.
    
2. The controller calls the service.
    
3. The service executes business logic.
    
4. The repository interacts with the database.
    
5. The expected response is returned.
    

**Unit testing vs Integration testing**

|Unit Testing|Integration Testing|
|---|---|
|Tests an individual unit|Tests multiple components together|
|Dependencies are often mocked|Uses real or test implementations of dependencies|
|Usually faster|Usually slower|
|Finds isolated logic defects|Finds integration/configuration defects|

### **Q2. How would you write an integration test involving a DB transaction?**

In Spring Boot, we can use:

- `@SpringBootTest`
    
- `@Transactional`
    
- `@Test`
    
- `@Autowired`
    
- A test database such as H2 or a dedicated PostgreSQL/MySQL test database
    

Example:

```
@SpringBootTest
@Transactional
class EmployeeIntegrationTest {

    @Autowired
    private EmployeeRepository employeeRepository;

    @Test
    void shouldSaveEmployee() {

        Employee employee = new Employee();
        employee.setName("Amit");
        employee.setDepartment("IT");

        Employee saved = employeeRepository.save(employee);

        assertNotNull(saved.getId());

        assertTrue(
            employeeRepository.findById(saved.getId()).isPresent()
        );
    }
}
```

**What does** `@Transactional` **do here?**

Spring Test typically runs the test inside a transaction and rolls it back after the test completes. This helps prevent test data from remaining in the database.

**Important interview follow-up: How do you verify that data was actually committed?**

A test-level transaction can hide commit-related problems because it is rolled back at the end. To test actual commit behavior, you can:

- Use `TestTransaction` to end the test transaction explicitly.
    
- Query the database in a separate transaction.
    
- Use `@Commit` or `@Rollback(false)` when appropriate, with proper test-data cleanup.
    

Also, if the application code uses `REQUIRES_NEW`, that independent transaction may commit even when the outer test transaction rolls back.

**Interview answer:** I would write a Spring Boot integration test using `@SpringBootTest` and a test database. I would save an entity through the repository or call the application service, verify the result, and use `@Transactional` to roll back test data after execution. If I need to verify commit behavior, I would explicitly test outside the rollback-only test transaction.

### **Q3. Selenium & TestNG experience?**

Selenium and TestNG are commonly used together for web UI automation.

**Selenium** is a browser automation framework. It can automate user actions such as:

- Opening a browser.
    
- Navigating to a URL.
    
- Entering text.
    
- Clicking buttons.
    
- Verifying displayed results.
    

**TestNG** is a testing framework used to organize and execute test cases.

**Honest answer for your experience:**

"My primary professional testing experience has been manual testing and debugging of Java backend functionality. I understand Selenium as a browser automation tool and TestNG as a test execution framework, but I haven't used them extensively in a professional automation project."

If you have actually practised them, you can add that separately.

### **Q4. How did you structure test scenarios?**

A good test scenario structure includes:

1. Test scenario ID.
    
2. Feature or module.
    
3. Preconditions.
    
4. Test steps.
    
5. Test data.
    
6. Expected result.
    
7. Actual result.
    
8. Pass/Fail status.
    

**Example: Employee API**

|Test case|Input|Expected result|
|---|---|---|
|Valid employee creation|Valid name and department|201 Created|
|Missing employee name|Name is null|400 Bad Request|
|Duplicate employee ID|Existing ID|409 Conflict, if the API defines this behavior|
|Employee not found|Unknown ID|404 Not Found|
|Invalid salary|Negative salary|400 Bad Request, if validation is configured|

Also test:

- Positive scenarios.
    
- Negative scenarios.
    
- Boundary values.
    
- Validation failures.
    
- Database persistence.
    
- Authorization failures.
    
- Error handling.
    

**Interview answer:** I structure test scenarios around positive, negative and boundary cases. I define preconditions, input data, execution steps and expected results. For backend APIs, I verify response status, response body and database behavior.

### **Q5. JUnit vs TestNG?**

Both are Java testing frameworks.

|Feature|JUnit 5|TestNG|
|---|---|---|
|Main purpose|Unit and integration testing|Unit, integration and automation testing|
|Test annotation|`@Test`|`@Test`|
|Setup|`@BeforeEach`|`@BeforeMethod`|
|Teardown|`@AfterEach`|`@AfterMethod`|
|Grouping|Tags|Groups|
|Dependencies between tests|Not a primary built-in test-ordering feature|Supports test dependencies|
|Data-driven testing|Parameterized tests|`@DataProvider`|
|Parallel execution|Supported|Supported|

**JUnit example:**

```
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @Test
    void shouldAddNumbers() {
        int result = 10 + 20;
        assertEquals(30, result);
    }
}
```

**TestNG example:**

```
import org.testng.annotations.Test;
import static org.testng.Assert.assertEquals;

public class CalculatorTest {

    @Test
    public void shouldAddNumbers() {
        int result = 10 + 20;
        assertEquals(result, 30);
    }
}
```

### **Q6. Why use TestNG?**

TestNG provides features useful for organizing larger test suites:

1. Grouping test methods.
    
2. Data-driven testing with `@DataProvider`.
    
3. Test dependencies using `dependsOnMethods`.
    
4. Parallel execution.
    
5. Flexible configuration through annotations.
    
6. XML-based suite configuration.
    
7. Integration with Selenium automation.
    

### **Q7. Benefits of TestNG for automation?**

Suppose we are testing an employee management application.

We can create separate groups:

```
@Test(groups = {"smoke"})
public void loginTest() {
    // Login validation
}

@Test(groups = {"regression"})
public void createEmployeeTest() {
    // Employee creation
}

@Test(groups = {"regression"})
public void updateEmployeeTest() {
    // Employee update
}
```

We can also use a `DataProvider`:

```
@DataProvider(name = "loginData")
public Object[][] loginData() {
    return new Object[][] {
        {"admin", "password123"},
        {"user", "user123"}
    };
}

@Test(dataProvider = "loginData")
public void loginTest(String username, String password) {
    // Test login using supplied data
}
```

**Interview answer:** TestNG is useful in automation because it supports grouping, data-driven testing, parallel execution, test dependencies and suite-level configuration. These features help organize and execute large automation test suites efficiently.

# **9. Quick Revision Sheet**

|Topic|Remember this key point|
|---|---|
|Overloading|Same name, different parameters|
|Overriding|Child class redefines parent method|
|`==` vs `.equals()`|Reference/value comparison vs logical object equality|
|Process vs Thread|Independent program vs execution unit|
|Microservices|Independent deployment and scaling|
|Circuit Breaker|Closed, Open, Half-Open|
|Memory issue|GC logs, heap dump, retained objects|
|Kafka|Producer → Topic → Consumer|
|Spring Profiles|Environment-specific configuration|
|`@RestController`|`@Controller` + `@ResponseBody`|
|`@Transactional`|Transaction management|
|REQUIRED|Join existing transaction or create one|
|REQUIRES_NEW|Suspend existing transaction and start independent one|
|Spring Security|Authentication and authorization|
|`@PreAuthorize`|Flexible SpEL-based authorization|
|`@EnableMethodSecurity`|Enables method-level security|
|IoC|Container controls object lifecycle|
|DI|Container provides dependencies|
|Constructor injection|Preferred for required dependencies|
|WHERE|Filters rows|
|HAVING|Filters groups|
|Integration testing|Tests components working together|
|JUnit|Common Java unit/integration testing framework|
|TestNG|Groups, data providers, dependencies, parallel execution|