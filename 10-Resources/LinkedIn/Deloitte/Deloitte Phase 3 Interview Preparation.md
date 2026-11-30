# **Part 1: Core Java and Collections**

## **1. What is class metadata in the context of Java class loading?**

**Class metadata** is information maintained by the JVM about a loaded Java class.

It describes the structure and behavior of a class.

It includes:

- Class name and package.
    
- Parent class and implemented interfaces.
    
- Fields and methods.
    
- Constructors and access modifiers.
    
- Runtime constant pool.
    
- Method and field information.
    
- Annotation and generic-related metadata.
    

### **Where is class metadata stored?**

In the HotSpot JVM, class metadata is primarily stored in **Metaspace**, which uses native memory.

Remember:

- Heap stores Java objects.
    
- Metaspace stores class metadata.
    
- Each object contains its own instance field values.
    

### **Class loading process**

**1. Loading**

JVM loads the .class file and creates its runtime representation.

**2. Linking**

Verification → Preparation → Resolution

**3. Initialization**

Executes static initializers and static field initializations.

Example:

```
class Employee {

    private int id;
    private String name;

    public void display() {
        System.out.println(name);
    }
}
```

When `Employee` is loaded, the JVM maintains metadata describing its fields, methods, superclass and other class information.

**Interview-ready answer:**

"Class metadata is the runtime information maintained by the JVM about a loaded class, including its fields, methods, constructors, superclass and interfaces. In HotSpot JVM, this information is primarily stored in Metaspace."

## **2. What happens when we try to reuse a Stream?**

Java Streams are **single-use**.

Once a terminal operation consumes a Stream, it cannot be reused.

Example:

```
List<Integer> numbers = List.of(10, 20, 30, 40);

Stream<Integer> stream = numbers.stream();

stream.forEach(System.out::println);

// Throws IllegalStateException
stream.count();
```

Exception:

```
java.lang.IllegalStateException:
stream has already been operated upon or closed
```

### **Why does this happen?**

A Stream represents a pipeline of operations over a data source.

A terminal operation triggers the pipeline. After consumption, that Stream cannot be used for another independent operation.

### **Correct approach**

Create a new Stream from the original collection.

```
List<Integer> numbers = List.of(10, 20, 30, 40);

long count = numbers.stream().count();

int sum = numbers.stream()
        .mapToInt(Integer::intValue)
        .sum();

System.out.println(count);
System.out.println(sum);
```

**Interview-ready answer:**

"Java Streams are single-use. Once a terminal operation is executed, the Stream is consumed. Reusing it throws IllegalStateException, so we create a new Stream from the original collection whenever we need another pipeline."

## **3. How can null be handled in TreeSet?**

A `TreeSet` stores elements in sorted order.

By default, it uses natural ordering through `Comparable`.

A TreeSet using natural ordering does not support null because null cannot be compared with normal values.

Example:

```
TreeSet<Integer> set = new TreeSet<>();

set.add(10);
set.add(20);

set.add(null); // NullPointerException
```

### **How can we handle null?**

We can provide a null-safe Comparator.

**Null at the beginning:**

```
TreeSet<Integer> set = new TreeSet<>(
    Comparator.nullsFirst(Comparator.naturalOrder())
);

set.add(20);
set.add(10);
set.add(null);

System.out.println(set);
```

Output:

```
[null, 10, 20]
```

**Null at the end:**

```
TreeSet<Integer> set = new TreeSet<>(
    Comparator.nullsLast(Comparator.naturalOrder())
);
```

**Interview-ready answer:**

"TreeSet does not support null with natural ordering because it cannot compare null with other values. We can handle null by supplying a Comparator using Comparator.nullsFirst() or Comparator.nullsLast()."

## **4. How does IdentityHashMap differ from normal HashMap?**

Both implement the `Map` interface, but their key-comparison mechanisms are different.

|Feature|HashMap|IdentityHashMap|
|---|---|---|
|Key comparison|`equals()`|`==`|
|Hash calculation|`hashCode()`|`System.identityHashCode()`|
|Equality|Logical equality|Object identity|
|Null key|One allowed|One allowed|
|Main usage|General-purpose mapping|Identity-based mapping|

### **Example**

```
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);      // false
System.out.println(s1.equals(s2)); // true
```

Using HashMap:

```
Map<String, Integer> map = new HashMap<>();

map.put(s1, 100);
map.put(s2, 200);

System.out.println(map.size()); // 1
```

Why? Both keys have equal content.

Using IdentityHashMap:

```
Map<String, Integer> map = new IdentityHashMap<>();

map.put(s1, 100);
map.put(s2, 200);

System.out.println(map.size()); // 2
```

Why? They are different objects in memory.

### **Where is IdentityHashMap useful?**

- Object graph traversal.
    
- Serialization frameworks.
    
- Tracking object references.
    
- Detecting cycles based on object identity.
    

**Interview-ready answer:**

"HashMap compares keys using equals() and hashCode(), whereas IdentityHashMap uses reference equality (==). IdentityHashMap is useful when two different objects should be treated as separate keys even if their contents are identical."

## **5. What is a cache map? What are the benefits of Streams?**

### **A. Cache Map**

A cache map is a map-like structure used to temporarily store frequently accessed data for faster retrieval.

Instead of repeatedly querying a database or external service, the application can retrieve the data from the cache.

Example:

```
Map<Integer, String> cache = new HashMap<>();

cache.put(101, "Rahul");
cache.put(102, "Amit");

String name = cache.get(101);

System.out.println(name);
```

### **Common caching technologies**

|Technology|Purpose|
|---|---|
|HashMap|Basic in-memory storage|
|ConcurrentHashMap|Thread-safe in-memory mapping|
|Caffeine|High-performance Java cache|
|Redis|Distributed cache|
|Ehcache|Java caching provider|

### **Benefits of caching**

1. Reduces repeated database queries.
    
2. Improves response time.
    
3. Reduces load on external services.
    
4. Improves application scalability.
    

Important caching concepts:

- Cache hit: Requested data exists in the cache.
    
- Cache miss: Requested data does not exist.
    
- TTL: Time To Live.
    
- Eviction: Removing cache entries.
    
- Cache invalidation: Removing or updating stale data.
    

### **B. Benefits of Java Streams**

Streams were introduced in Java 8.

They allow us to process collections using functional-style operations.

Example without Streams:

```
List<Integer> numbers = List.of(10, 15, 20, 25, 30);

List<Integer> result = new ArrayList<>();

for (Integer number : numbers) {
    if (number > 20) {
        result.add(number);
    }
}
```

Using Streams:

```
List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .toList();

System.out.println(result);
```

### **Benefits**

- Less boilerplate code.
    
- Improved readability.
    
- Filtering and mapping.
    
- Sorting and grouping.
    
- Functional programming.
    
- Parallel processing when appropriate.
    

Common operations:

|Method|Purpose|
|---|---|
|`filter()`|Filter elements|
|`map()`|Transform elements|
|`sorted()`|Sort elements|
|`distinct()`|Remove duplicates|
|`collect()`|Collect results|
|`reduce()`|Combine elements|
|`flatMap()`|Flatten nested structures|
|`forEach()`|Perform an action|

**Interview-ready answer:**

"Streams simplify collection processing using operations like filter, map, sorted and collect. They reduce boilerplate code and support functional programming. Parallel streams are also available, but I use them only when the workload benefits from parallel execution."

# **Part 2: Spring Boot and REST APIs**

## **6. What is the life cycle of a Spring Bean?**

A Spring Bean is an object created and managed by the Spring IoC container.

### **Bean lifecycle**

**1**

**Instantiation**

Spring creates the bean object.

**2**

**Dependency Injection**

Spring injects required dependencies.

**3**

**Aware callbacks**

Applicable Aware interfaces are invoked.

**4**

**Before Initialization**

BeanPostProcessor.postProcessBeforeInitialization().

**5**

**Initialization**

@PostConstruct, afterPropertiesSet(), custom init method.

**6**

**After Initialization**

BeanPostProcessor.postProcessAfterInitialization(). Proxies may be created.

**7**

**Bean Ready**

Bean is available for application use.

**8**

**Destruction**

@PreDestroy, DisposableBean.destroy(), custom destroy method.

### **Example**

```
@Component
public class EmployeeService {

    public EmployeeService() {
        System.out.println("Constructor called");
    }

    @PostConstruct
    public void init() {
        System.out.println("Bean initialized");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("Bean destroyed");
    }
}
```

### **Important annotations**

|Annotation/interface|Purpose|
|---|---|
|`@PostConstruct`|Runs after dependency injection|
|`InitializingBean`|Provides afterPropertiesSet()|
|`@PreDestroy`|Runs before bean destruction|
|`DisposableBean`|Provides destroy()|
|`BeanPostProcessor`|Processes beans before and after initialization|

Note: Spring does not manage prototype-scoped bean destruction in the same way it manages singleton beans.

**Interview-ready answer:**

"The Spring Bean lifecycle starts with instantiation, followed by dependency injection, initialization callbacks and post-processing. The bean then becomes available for use. During container shutdown, destruction callbacks are invoked for managed singleton beans."

## **7. How do you build a REST API in Spring Boot?**

A REST API allows clients to communicate with backend applications through HTTP.

### **Steps**

1. Create a Spring Boot project.
    
2. Add Spring Web dependency.
    
3. Create an entity.
    
4. Create a repository.
    
5. Create a service layer.
    
6. Create a REST controller.
    
7. Implement validation and exception handling.
    
8. Test endpoints using Postman.
    

### **Architecture**

**Client / Postman**

**Controller**

Handles HTTP requests

**Service**

Business logic

**Repository**

Database operations

**MySQL Database**

### **Example: Employee REST API**

Entity:

```
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    // Getters and setters
}
```

Repository:

```
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

Service:

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public Employee save(Employee employee) {
        return repository.save(employee);
    }

    public List<Employee> getAll() {
        return repository.findAll();
    }
}
```

Controller:

```
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    private final EmployeeService service;

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<Employee> create(
            @RequestBody Employee employee) {

        Employee saved = service.save(employee);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(saved);
    }

    @GetMapping
    public ResponseEntity<List<Employee>> getAll() {
        return ResponseEntity.ok(service.getAll());
    }
}
```

### **HTTP endpoints**

|Method|Endpoint|Purpose|
|---|---|---|
|POST|`/api/employees`|Create|
|GET|`/api/employees`|Get all|
|GET|`/api/employees/1`|Get by ID|
|PUT|`/api/employees/1`|Replace/update|
|PATCH|`/api/employees/1`|Partial update|
|DELETE|`/api/employees/1`|Delete|

For production, use DTOs instead of exposing JPA entities directly, and add validation, exception handling, pagination and security.

**Interview-ready answer:**

"I build REST APIs using Spring Boot with a layered architecture. The controller handles HTTP requests, the service contains business logic, and the repository handles database operations using Spring Data JPA. I use DTOs for request and response handling and Postman for API testing."

## **8. What is the difference between POST and PUT?**

|Feature|POST|PUT|
|---|---|---|
|Purpose|Create a resource or process a request|Create or replace a resource at a known URI|
|Idempotent|No, not inherently|Yes|
|URL|Often assigned by server|Usually specified by client|
|Repeated requests|May create multiple resources|Same final resource state|
|Typical use|Create employee|Replace employee details|

### **POST example**

```
POST /api/employees
Content-Type: application/json

{
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

The server may generate employee ID `101`.

### **PUT example**

```
PUT /api/employees/101
Content-Type: application/json

{
  "name": "Rahul Sharma",
  "email": "rahul@example.com"
}
```

PUT replaces the resource representation at that URI.

### **Other HTTP methods**

|Method|Purpose|
|---|---|
|GET|Retrieve data|
|POST|Create/process|
|PUT|Replace resource|
|PATCH|Partially update|
|DELETE|Delete resource|
|HEAD|Retrieve headers only|
|OPTIONS|Discover supported communication options|

**Important:** PUT is idempotent. POST is not inherently idempotent, although an application can implement idempotency using an idempotency key.

**Interview-ready answer:**

"POST is generally used to create resources, whereas PUT is used to replace a resource at a specific URI. PUT is idempotent, while POST is not inherently idempotent."

## **9. What is the main infrastructure required to support microservices?**

Microservices require supporting infrastructure for communication, discovery, configuration, monitoring, scaling and fault tolerance.

|Component|Purpose|Examples|
|---|---|---|
|API Gateway|Single entry point|Spring Cloud Gateway|
|Service Discovery|Discover service instances|Eureka, Consul|
|Load Balancer|Distribute traffic|NGINX, Spring Cloud LoadBalancer|
|Config Server|Central configuration|Spring Cloud Config|
|Message Broker|Asynchronous communication|Kafka, RabbitMQ|
|Database|Persistent storage|MySQL, PostgreSQL|
|Monitoring|Monitor metrics|Prometheus, Grafana|
|Distributed Tracing|Track requests|OpenTelemetry, Zipkin|
|Containerization|Package applications|Docker|
|Orchestration|Deploy and scale containers|Kubernetes|
|Secrets Management|Manage credentials|Vault|

### **Architecture**

[Microservices Architecture for Cloud Solutions](https://images.openai.com/static-rsc-4/9G2AEex003AwymZv_jm16CDD7TXjQy_NR1wNUjQvkoiITV44JTndaGSSYc3mmyWIKQifMoUn20geyMCBZPr5Ok7nqJvFAYFYef_ADDQyFuaPT2Q_4yanW2AZf2SbO6Z_Vq4LNthxchlcGUSa_kjUsdBd0_UCBKETCRWlgQs7y_w?purpose=inline)

[linkedin.com](https://www.linkedin.com/top-content/technology/cloud-computing-solutions/microservices-architecture-for-cloud-solutions/?utm_source=chatgpt.com)

**How it works:**

1. Client sends a request to API Gateway.
    
2. Gateway routes it to the required microservice.
    
3. Service discovery identifies available service instances.
    
4. Load balancing distributes requests.
    
5. Services communicate through REST or messaging.
    
6. Monitoring and tracing help identify problems.
    

**Interview-ready answer:**

"Microservices require infrastructure such as API Gateway, service discovery, centralized configuration, load balancing, message brokers, monitoring, distributed tracing, Docker and Kubernetes. These components help services communicate, scale and recover from failures."

## **10. What happens if a microservice fails? How do you handle it?**

Suppose:

- Order Service calls Payment Service.
    
- Payment Service becomes unavailable.
    
- Order Service requests start failing or waiting.
    
- Eventually, Order Service may also become unavailable.
    

This is called **cascading failure**.

### **Failure-handling techniques**

|Technique|Purpose|
|---|---|
|Timeout|Avoid waiting indefinitely|
|Retry|Retry temporary failures|
|Circuit Breaker|Stop repeated calls to unhealthy service|
|Fallback|Provide controlled alternative behavior|
|Bulkhead|Isolate resources|
|Monitoring|Detect failures|
|Message Queue|Support asynchronous processing|
|Idempotency|Prevent duplicate operations|

### **Resilience4j example**

```
@Service
public class PaymentClient {

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    public String processPayment() {
        return "Payment successful";
    }

    public String paymentFallback(Exception ex) {
        return "Payment service unavailable";
    }
}
```

This is a simplified example. In a real payment system, a fallback must not falsely report payment success. The application should track pending or unknown payment status and reconcile the actual transaction result.

**Interview-ready answer:**

"If a microservice fails, I would prevent cascading failures using timeouts, controlled retries, circuit breakers and bulkheads. I would monitor the failure through logs and metrics. For asynchronous workflows, Kafka or RabbitMQ can help with message processing and recovery."

# **Part 3: Microservices, Security and Kafka**

## **11. What is an API Gateway? What features does it support?**

An **API Gateway** acts as a single entry point between clients and backend microservices.

Instead of clients directly communicating with multiple services, they communicate through the gateway.

[From Monolith to Microservices: Key Patterns Explained | by Satyananda Sahu (Satya) | Medium](https://images.openai.com/static-rsc-4/tTRcc9eNct17bggyPxFvnYDOB2jD3o-bYnCK5OHYnBl_4c9eywXtMy4C3CTo9TXYq3XjZjoahVlVtk2DTyszv9jZMLoEbswNZdT-GikvIRU8ODOIjTYGNucDLYsDJu2imAwC8Oh2atyLhd9xfI1IuONg6YvIHf5Sffk_i_2pY-k?purpose=inline)

[medium.com](https://medium.com/%40satyaa.sahu/from-monolith-to-microservices-key-patterns-explained-696ff607fd9f?utm_source=chatgpt.com)

### **Main features**

|Feature|Explanation|
|---|---|
|Routing|Sends requests to the appropriate service|
|Authentication|Validates user identity or token|
|Authorization|Enforces access rules|
|Rate Limiting|Restricts excessive requests|
|Load Balancing|Distributes traffic|
|CORS|Manages cross-origin requests|
|Logging|Records API requests|
|Monitoring|Collects metrics|
|Request Transformation|Modifies request/response|
|SSL/TLS Termination|Handles secure connections|
|Circuit Breaker|Protects downstream services when configured|
|API Versioning|Routes requests by version|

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

A request to:

```
http://localhost:8080/api/employees
```

will be routed to the Employee Service on port `8081`.

**Interview-ready answer:**

"API Gateway acts as a single entry point for microservices. It supports routing, authentication, rate limiting, logging, load balancing, CORS and request transformation. Spring Cloud Gateway is commonly used in Spring-based microservice architectures."

## **12. How do you handle authentication? What is the structure of a JWT?**

Authentication verifies the identity of a user.

In Spring Boot, JWT-based authentication is commonly implemented using Spring Security.

JWT stands for **JSON Web Token**.

### **Three parts of JWT**

**1. Header**

Contains token type and signing algorithm.

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**2. Payload**

Contains claims such as subject, role and expiration.

```
{
  "sub": "101",
  "role": "USER",
  "exp": 1900000000
}
```

**3. Signature**

Verifies the token's integrity.

```
HMACSHA256(
  base64Url(header) + "." +
  base64Url(payload),
  secret
)
```

JWT format:

```
header.payload.signature
```

### **JWT authentication flow**

**1. User Login**

Client sends username and password.

**2. Credential Validation**

Spring Security validates credentials.

**3. Token Generation**

Backend generates a signed JWT.

**4. Client Stores Token**

Client stores the token securely.

**5. API Request**

Client sends Authorization: Bearer <token>.

**6. Token Validation**

Security filter validates signature and expiration.

**7. Authorization**

Application checks roles and permissions.

Example HTTP request:

```
GET /api/employees
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### **Important security points**

- JWT payload is encoded, not encrypted by default.
    
- Never store passwords in JWT claims.
    
- Validate signature, issuer, audience and expiry.
    
- Use HTTPS.
    
- Keep signing keys secure.
    
- Use appropriate access-token expiration and refresh-token strategies.
    

**Interview-ready answer:**

"I implement JWT authentication using Spring Security. After successful credential validation, the backend generates a signed JWT. The client sends the token in the Authorization header for subsequent requests. A security filter validates the token and establishes the authenticated user context before authorization checks."

## **13. How do you implement a Circuit Breaker? How do you set up thresholds?**

A Circuit Breaker prevents an application from continuously calling an unavailable downstream service.

It has three states:

CLOSED

**Normal operation**

Requests are allowed and failures are monitored.

OPEN

**Calls blocked**

When the configured threshold is reached, calls are rejected or sent to a fallback without invoking the downstream service.

HALF_OPEN

**Recovery testing**

A limited number of test requests are allowed to check whether the service has recovered.

### **Resilience4j configuration**

```
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

Example service:

```
@Service
public class PaymentService {

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "fallback"
    )
    public String callPaymentService() {
        return "Payment processed";
    }

    public String fallback(Exception ex) {
        return "Payment service unavailable";
    }
}
```

### **Understanding the configuration**

|Property|Meaning|
|---|---|
|`slidingWindowSize`|Number of recent calls evaluated|
|`minimumNumberOfCalls`|Minimum calls before calculating failure rate|
|`failureRateThreshold`|Failure percentage that opens the circuit|
|`waitDurationInOpenState`|Time before recovery testing|
|`permittedNumberOfCallsInHalfOpenState`|Number of test calls allowed|

**Interview-ready answer:**

"I implement Circuit Breaker using Resilience4j. I configure the sliding window size, minimum number of calls, failure-rate threshold, open-state wait duration and half-open permitted calls. When the failure rate reaches the configured threshold, the circuit opens and temporarily blocks downstream calls."

## **14. What is the purpose of a threshold? How does it work?**

A threshold is a predefined limit used to trigger an action.

In a Circuit Breaker, it helps identify when a downstream service is unhealthy.

### **Example**

Configuration:

```
failureRateThreshold: 50
minimumNumberOfCalls: 5
```

Suppose five requests produce these results:

|Request|Result|
|---|---|
|1|Success|
|2|Failure|
|3|Failure|
|4|Success|
|5|Failure|

Failure rate:

\[ \frac{3}{5}\times100=60\% \]

Configured threshold = 50%.

Since 60% is greater than 50%, the Circuit Breaker opens.

### **Other important thresholds**

- `failureRateThreshold`: Maximum permitted failure percentage.
    
- `slowCallRateThreshold`: Percentage of slow calls that triggers the breaker.
    
- `slowCallDurationThreshold`: Duration after which a call is considered slow.
    
- `minimumNumberOfCalls`: Minimum sample size for evaluation.
    

**Interview-ready answer:**

"A threshold is a configured limit that triggers an action. In Resilience4j, the failure-rate threshold determines when the circuit opens based on the percentage of failed calls, after the minimum number of calls has been reached."

## **15. What is Kafka Schema Registry?**

Schema Registry is a service used to centrally store, manage and validate schemas for Kafka messages.

It commonly supports:

- Apache Avro.
    
- Protocol Buffers.
    
- JSON Schema.
    

### **Why do we need it?**

Suppose a producer initially sends:

```
{
  "id": 101,
  "name": "Rahul"
}
```

Later, it changes the message:

```
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

An older consumer might not understand the changed structure, depending on its deserialization logic.

Schema Registry helps producers and consumers manage schema versions and compatibility.

### **How it works**

[Getting Started with Confluent Schema Registry | PDF](https://images.openai.com/static-rsc-4/ke2nrsFWTNA_Ok2N4SmmryoJ9CrfDr36CH0wdKUHlE48har6lVyLHWFjsJKwZZQzNXDAo2XfTqY6Mmx_iZJg1N1t9ko1xUH4NJzeYgqjHtGyJh9umzYu-JKbHwHEuZEZwgd2ET1vkxQ8u4BJAHRpzHDFubo5tZICJUwINQDAp9E?purpose=inline)

[slideshare.net](https://www.slideshare.net/slideshow/getting-started-with-confluent-schema-registry/238433511?utm_source=chatgpt.com)

1. Producer registers or retrieves a schema.
    
2. Schema Registry assigns a schema ID.
    
3. Producer serializes the message using the schema.
    
4. Kafka stores the message.
    
5. Consumer reads the message.
    
6. Consumer uses the schema ID to retrieve the schema and deserialize the message.
    

### **Schema compatibility**

|Compatibility|Meaning|
|---|---|
|BACKWARD|New schema can read data written using the previous schema|
|FORWARD|Previous schema can read data written using the new schema|
|FULL|Both backward and forward compatibility|
|NONE|No compatibility checks|

There are also transitive versions that check compatibility against multiple earlier schema versions.

**Interview-ready answer:**

"Kafka Schema Registry centrally manages message schemas for Kafka producers and consumers. It helps maintain compatibility when message structures change and supports formats such as Avro, Protobuf and JSON Schema."

## **16. Have you worked on microservices? Explain the 12-factor principles.**

The 12-Factor App is a methodology for building maintainable, scalable and deployable applications, particularly cloud-native applications.

It is applicable to microservices, but it is not itself a definition of microservices.

### **The 12 factors**

|No.|Factor|Explanation|
|---|---|---|
|1|Codebase|One codebase tracked in version control|
|2|Dependencies|Explicitly declare dependencies|
|3|Config|Store configuration outside application code|
|4|Backing Services|Treat databases and brokers as attached resources|
|5|Build, Release, Run|Separate build, release and execution|
|6|Processes|Run applications as stateless processes|
|7|Port Binding|Export services through a port|
|8|Concurrency|Scale through multiple processes or instances|
|9|Disposability|Start quickly and shut down gracefully|
|10|Dev/Prod Parity|Keep environments as similar as possible|
|11|Logs|Treat logs as event streams|
|12|Admin Processes|Run administrative tasks separately|

### **Practical Spring Boot examples**

- Factor 3: Environment variables and external configuration.
    
- Factor 4: MySQL, Kafka and Redis as external services.
    
- Factor 5: Build a JAR, package a Docker image and deploy it.
    
- Factor 6: Avoid storing important application state only in local memory.
    
- Factor 8: Run multiple service instances.
    
- Factor 9: Implement graceful shutdown.
    
- Factor 11: Send logs to centralized logging systems.
    

### **How should you answer "Have you worked on microservices?"**

Be truthful about your hands-on experience.

**Suggested interview answer:**

"I have primarily worked on Java and Spring Boot backend development. I understand microservice architecture, including API Gateway, service discovery, centralized configuration, REST communication, Kafka messaging and fault-tolerance patterns. I have also been learning these concepts through practical development. I can explain how the components work together, while distinguishing my hands-on implementation from concepts I have studied."

If you have implemented a particular service or component, describe exactly what you built and tested.

## **17. What is the DRY principle?**

DRY stands for **Don't Repeat Yourself**.

It means that the same business logic or knowledge should not be duplicated unnecessarily across multiple places in an application.

### **Without DRY**

```
public class EmployeeService {

    public double calculateBonus(double salary) {
        return salary * 0.10;
    }
}

public class ManagerService {

    public double calculateBonus(double salary) {
        return salary * 0.10;
    }
}
```

The same logic is duplicated.

### **With DRY**

```
public class BonusCalculator {

    public double calculateBonus(double salary) {
        return salary * 0.10;
    }
}
```

Both services can use the same component.

### **Benefits**

- Less duplicate code.
    
- Easier maintenance.
    
- Improved reusability.
    
- Fewer inconsistent implementations.
    
- Easier testing.
    

**Interview-ready answer:**

"DRY means Don't Repeat Yourself. It encourages keeping business logic in a single reusable place instead of duplicating it across multiple classes. This improves maintainability and reduces inconsistent behavior."

# **Part 4: HTTP and JUnit Testing**

## **18. What is the difference between PUT and QUERY methods in HTTP?**

There is no standard HTTP method named `QUERY` in the commonly used HTTP method set.

The interviewer may mean **GET**.

### **GET vs PUT**

|Feature|GET|PUT|
|---|---|---|
|Purpose|Retrieve data|Create or replace a resource|
|Request body|Usually not used|Typically contains resource representation|
|Changes server state|Intended to be safe|Can change server state|
|Idempotent|Yes|Yes|
|Caching|Commonly cacheable|Not normally cached|

GET example:

```
GET /api/employees/101
```

PUT example:

```
PUT /api/employees/101
Content-Type: application/json

{
  "name": "Rahul Sharma",
  "email": "rahul@example.com"
}
```

### **What does idempotent mean?**

Executing the same request multiple times should produce the same final server state as executing it once.

**Interview-ready answer:**

"GET retrieves a resource and should not change server state. PUT creates or replaces a resource at a known URI and is idempotent. There is no standard QUERY method in the commonly used HTTP methods, so I would clarify whether the interviewer means GET."

## **19. What is parameterized testing in JUnit?**

Parameterized testing allows us to execute the same test method multiple times with different input values.

JUnit 5 provides `@ParameterizedTest`.

### **Example 1: @ValueSource**

```
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class NumberTest {

    @ParameterizedTest
    @ValueSource(ints = {2, 4, 6, 8, 10})
    void shouldCheckEvenNumbers(int number) {

        assertEquals(0, number % 2);
    }
}
```

JUnit executes the same test with five different values.

### **Example 2: @CsvSource**

```
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    int add(int a, int b) {
        return a + b;
    }

    @ParameterizedTest
    @CsvSource({
        "10, 20, 30",
        "5, 5, 10",
        "2, 3, 5",
        "100, 200, 300"
    })
    void shouldAddNumbers(int a, int b, int expected) {

        assertEquals(expected, add(a, b));
    }
}
```

### **Common annotations**

|Annotation|Purpose|
|---|---|
|`@ValueSource`|Provides simple values|
|`@CsvSource`|Provides comma-separated arguments|
|`@CsvFileSource`|Reads data from CSV files|
|`@MethodSource`|Provides arguments through a method|
|`@EnumSource`|Provides enum values|
|`@NullSource`|Supplies null|
|`@EmptySource`|Supplies empty values|
|`@NullAndEmptySource`|Supplies null and empty values|

**Interview-ready answer:**

"Parameterized testing in JUnit 5 allows us to execute the same test method with multiple input values using annotations such as @ValueSource, @CsvSource and @MethodSource. It reduces duplicate test code and helps test different scenarios efficiently."

## **20. What is the difference between @Mock and @Spy in JUnit?**

This question refers to Mockito annotations, which are commonly used with JUnit 5.

|Feature|`@Mock`|`@Spy`|
|---|---|---|
|Object|Creates mock object|Wraps or creates a spy around a real object|
|Real methods|Not executed by default|Executed by default|
|Method behavior|Returns default values unless stubbed|Executes real implementation unless stubbed|
|Usage|Isolate dependencies|Partially mock behavior|

### **A. @Mock example**

Suppose EmployeeService depends on EmployeeRepository.

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public String getEmployeeName(Long id) {

        Employee employee = repository.findById(id)
                .orElseThrow();

        return employee.getName();
    }
}
```

Test:

```
@ExtendWith(MockitoExtension.class)
class EmployeeServiceTest {

    @Mock
    private EmployeeRepository repository;

    @InjectMocks
    private EmployeeService service;

    @Test
    void shouldReturnEmployeeName() {

        Employee employee = new Employee();
        employee.setName("Rahul");

        when(repository.findById(1L))
                .thenReturn(Optional.of(employee));

        String result = service.getEmployeeName(1L);

        assertEquals("Rahul", result);

        verify(repository).findById(1L);
    }
}
```

Explanation:

- `@Mock`: Creates a fake repository.
    
- `@InjectMocks`: Creates EmployeeService and injects its mock dependency.
    
- `when().thenReturn()`: Defines mock behavior.
    
- `verify()`: Checks whether a method was called.
    

### **B. @Spy example**

```
@ExtendWith(MockitoExtension.class)
class CalculatorTest {

    @Spy
    private Calculator calculator;

    @Test
    void shouldCallRealMethod() {

        int result = calculator.add(10, 20);

        assertEquals(30, result);
    }
}
```

Calculator class:

```
class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }
}
```

We can override one method:

```
doReturn(100)
    .when(calculator)
    .add(10, 20);
```

Other methods still execute their real implementations by default.

**Important:** With spies, prefer `doReturn().when()` for stubbing when calling the real method during setup could cause side effects.

### **C. What is @InjectMocks?**

`@InjectMocks` creates the class under test and attempts to inject its mock or spy dependencies.

```
@Mock
EmployeeRepository repository;

@InjectMocks
EmployeeService service;
```

### **D. @Mock vs @MockitoBean**

A useful additional Spring testing distinction:

|Annotation|Purpose|
|---|---|
|`@Mock`|Mockito mock for a unit test|
|`@Spy`|Mockito spy|
|`@InjectMocks`|Injects mocks into the class under test|
|`@MockitoBean`|Overrides a bean in the Spring test context with a Mockito mock|
|`@MockBean`|Older Spring Boot testing annotation; deprecated in Spring Boot 3.4 in favor of `@MockitoBean`|

**Interview-ready answer:**

"@Mock creates a mock object where methods return configured values. @Spy wraps a real object and executes real methods by default. We use mocks to isolate dependencies and spies when we want to test real behavior while selectively overriding some methods."

# **Final Revision: 20 Questions at a Glance**

|No.|Topic|Key concept|
|---|---|---|
|1|Class metadata|Metaspace|
|2|Stream reuse|Single-use pipeline|
|3|TreeSet null|Null-safe Comparator|
|4|IdentityHashMap|`==` vs `equals()`|
|5|Cache and Streams|Performance and functional processing|
|6|Spring Bean lifecycle|Initialization and destruction|
|7|REST API|Controller-Service-Repository|
|8|POST vs PUT|Idempotency|
|9|Microservice infrastructure|Gateway, discovery, monitoring|
|10|Microservice failure|Resilience patterns|
|11|API Gateway|Routing and security|
|12|JWT|Header, Payload, Signature|
|13|Circuit Breaker|Closed, Open, Half-Open|
|14|Threshold|Failure percentage|
|15|Schema Registry|Schema evolution|
|16|12-Factor App|Cloud-native principles|
|17|DRY|Avoid duplicate knowledge|
|18|PUT vs GET|HTTP semantics|
|19|Parameterized testing|Multiple test inputs|
|20|Mock vs Spy|Mock behavior vs real behavior|