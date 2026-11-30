## **1. What improvements were introduced in Java 17 for Garbage Collection?**

Java 17 did not introduce a completely new garbage collector. It brought together improvements from several earlier Java releases and provided mature GC options.

Important collectors available in Java 17:

|Garbage collector|Purpose|
|---|---|
|Serial GC|Simple, single-threaded GC|
|Parallel GC|Prioritizes throughput|
|G1 GC|Balances throughput and pause times|
|ZGC|Very low pause-time collector|
|Shenandoah|Low-pause concurrent collector|

### **Important improvements**

**1. G1 Garbage Collector**

- G1 became the default garbage collector starting with Java 9.
    
- Divides the heap into regions.
    
- Prioritizes regions with the most reclaimable garbage.
    
- Attempts to meet configurable pause-time goals.
    

**2. ZGC**

- Became a production feature in Java 15.
    
- Designed for very low pause times.
    
- Performs most expensive GC work concurrently with application threads.
    
- Java 17 provides the non-generational ZGC.
    

**3. Shenandoah**

- Became a production feature in Java 15.
    
- Performs much of its work concurrently.
    
- Designed to reduce GC pause times, including for large heaps.
    

**4. Better JVM diagnostics**

Java Flight Recorder (JFR), introduced earlier and made freely available in OpenJDK 11, helps investigate allocation patterns, GC events and application performance.

### **Example: Run G1 GC**

```
java -XX:+UseG1GC -jar application.jar
```

### **Example: Run ZGC in Java 17**

```
java -XX:+UseZGC -jar application.jar
```

**Interview answer:**

"Java 17 provides mature garbage collectors such as G1, ZGC and Shenandoah. G1 is the default collector and balances throughput with pause times. ZGC and Shenandoah are designed for low-latency applications by performing much of their garbage collection work concurrently. I would choose a collector based on application workload, heap size and latency requirements."

## **2. What were the GC improvements in Java 8?**

Java 8 included several important JVM memory-management improvements.

**1. Metaspace replaced PermGen**

Before Java 8, class metadata was stored in the Permanent Generation (PermGen).

Java 8 removed PermGen and introduced Metaspace.

|Java 7|Java 8|
|---|---|
|PermGen|Metaspace|
|Fixed/configured memory area|Uses native memory|
|`-XX:MaxPermSize`|`-XX:MaxMetaspaceSize`|

**2. G1 Garbage Collector improvements**

G1 was available before Java 8 but became a more mature option for applications requiring predictable pause times.

**3. Parallel GC improvements**

The Parallel collector continued to be useful for throughput-focused applications.

**4. Better JVM memory management**

Java 8 included JVM and runtime improvements that helped applications manage memory more efficiently.

### **Example: Metaspace configuration**

```
-XX:MetaspaceSize=128m
-XX:MaxMetaspaceSize=512m
```

**Interview answer:**

"One of the most important memory-management changes in Java 8 was replacing PermGen with Metaspace. Metaspace uses native memory for class metadata instead of a fixed PermGen area. Java 8 also included improvements to garbage collection and JVM memory management."

## **3. What is Stream API?**

Stream API was introduced in Java 8.

It provides a functional programming approach to processing collections and other data sources.

With Streams, we can perform operations such as:

- Filtering.
    
- Mapping.
    
- Sorting.
    
- Grouping.
    
- Reducing.
    
- Collecting.
    

Example:

```
List<Integer> numbers =
        Arrays.asList(10, 20, 30, 40, 50);

List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .map(n -> n * 2)
        .toList();

System.out.println(result);
```

Output:

```
[60, 80, 100]
```

### **Stream pipeline**

**Source**

List, Set, Array

**Intermediate operations**

filter(), map(), sorted(), distinct()

**Terminal operation**

collect(), toList(), count(), reduce()

**Result**

**Interview answer:**

"Stream API is used to process data from collections and other sources in a declarative way. It supports operations like filter, map, sorted and collect. It makes collection processing more readable and supports both sequential and parallel execution."

## **4. How does Stream API work internally?**

A Stream uses a pipeline of operations.

There are three important concepts:

1. Source – where the data comes from.
    
2. Intermediate operations – transform or filter data.
    
3. Terminal operation – triggers execution and produces a result or side effect.
    

Example:

```
List<String> names =
        Arrays.asList("Amit", "Rahul", "Anil");

List<String> result = names.stream()
        .filter(name -> name.startsWith("A"))
        .map(String::toUpperCase)
        .toList();
```

### **What happens internally?**

- `names.stream()` creates a stream over the source.
    
- `filter()` registers an intermediate operation.
    
- `map()` registers another intermediate operation.
    
- `toList()` triggers terminal execution.
    
- Elements are processed through the pipeline.
    

A key feature is **lazy evaluation**: intermediate operations are generally not executed until a terminal operation is invoked.

Streams commonly process elements through a `Spliterator` and pipeline stages. They can often process elements one at a time through the pipeline rather than creating a separate collection after every operation.

For example, one element can pass through `filter()` and `map()` before the next element is processed.

**Interview answer:**

"Internally, Stream API uses a pipeline consisting of a source, intermediate operations and a terminal operation. Intermediate operations are lazy, so they are not executed immediately. When a terminal operation is invoked, the stream traverses the source and processes the elements through the pipeline."

## **5. How many times can a Stream be consumed?**

A Stream can be consumed only once.

Example:

```
Stream<String> stream =
        Stream.of("Java", "Spring", "Hibernate");

stream.forEach(System.out::println);
```

After the terminal operation executes, the stream is consumed.

You cannot reuse it.

## **6. What happens if we try to reuse a consumed Stream?**

Java throws:

```
IllegalStateException
```

Example:

```
Stream<String> stream =
        Stream.of("Java", "Spring");

stream.forEach(System.out::println);

// IllegalStateException
stream.count();
```

Correct approach:

Create a new stream from the source whenever needed.

```
List<String> languages =
        Arrays.asList("Java", "Python", "JavaScript");

long count = languages.stream().count();

List<String> result = languages.stream()
        .filter(s -> s.startsWith("J"))
        .toList();
```

**Interview answer:**

"A Stream can be consumed only once. After a terminal operation, it is considered consumed. Reusing it throws IllegalStateException. We should create a new stream from the original collection for another operation."

## **7. How can a non-thread-safe collection be used with Stream API?**

A non-thread-safe collection, such as `ArrayList`, can be safely processed using a sequential stream if the collection is not concurrently modified during processing.

Example:

```
List<Integer> numbers =
        new ArrayList<>(Arrays.asList(1, 2, 3, 4));

numbers.stream()
        .filter(n -> n > 2)
        .forEach(System.out::println);
```

This is fine if no other thread modifies the list while the stream is running.

### **What about parallelStream()?**

Parallel streams can process elements concurrently.

However, using a non-thread-safe collection as the source is not automatically unsafe if it remains structurally unchanged during traversal. The problem is concurrent modification of the source or unsafe shared mutable state in the processing logic.

Unsafe example:

```
List<Integer> result = new ArrayList<>();

numbers.parallelStream()
        .forEach(result::add); // Unsafe shared mutation
```

Better:

```
List<Integer> result = numbers.parallelStream()
        .filter(n -> n > 2)
        .toList();
```

The stream framework handles the collection process.

**Interview answer:**

"A non-thread-safe collection can be processed with a sequential stream as long as it is not concurrently modified. With parallel streams, we should avoid modifying shared mutable state. I prefer using collectors or built-in terminal operations instead of adding results to a shared ArrayList."

## **8. What are the different types of thread pools in Java?**

Java provides thread pool implementations through the `ExecutorService` API and `Executors` factory methods.

|Thread pool|Purpose|
|---|---|
|Fixed thread pool|Fixed number of worker threads|
|Cached thread pool|Creates threads as needed and reuses idle threads|
|Single-thread executor|Executes tasks sequentially on one worker|
|Scheduled thread pool|Executes delayed or periodic tasks|
|Work-stealing pool|Workers can steal tasks from other workers|

### **Fixed thread pool**

```
ExecutorService executor =
        Executors.newFixedThreadPool(5);

executor.submit(() -> {
    System.out.println("Task running");
});

executor.shutdown();
```

Use case: Controlled parallel processing.

### **Single-thread executor**

```
ExecutorService executor =
        Executors.newSingleThreadExecutor();
```

Use case: Tasks that must execute sequentially.

### **Scheduled thread pool**

```
ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(2);

scheduler.scheduleAtFixedRate(
        () -> System.out.println("Running"),
        0,
        5,
        TimeUnit.SECONDS
);
```

Use case: Periodic jobs.

### **Cached thread pool**

```
ExecutorService executor =
        Executors.newCachedThreadPool();
```

Use case: Short-lived asynchronous tasks with variable concurrency.

Be careful: it can create a very large number of threads under heavy load.

### **Work-stealing pool**

```
ExecutorService executor =
        Executors.newWorkStealingPool();
```

Useful for suitable parallel, CPU-oriented task workloads.

**Important production point:** For production applications, explicitly configured `ThreadPoolExecutor` instances with bounded queues, suitable limits and rejection policies often provide better control than blindly using the convenience factories.

Java 21 also provides virtual threads, which are lightweight threads suitable for many blocking I/O workloads. They are not a traditional fixed-size platform-thread pool.

# **2. Spring / Spring Boot**

## **9. Where would you use** `@Async`**?**

`@Async` is a Spring annotation used to execute a method asynchronously, typically on a separate thread managed by a Spring task executor.

It is useful when work does not need to finish before the main method returns.

### **Real-world examples**

- Sending email notifications.
    
- Generating reports.
    
- Processing non-critical background tasks.
    
- Writing audit information.
    
- Performing independent external API calls.
    

Example:

```
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");

        executor.initialize();

        return executor;
    }
}
```

Service:

```
@Service
public class EmailService {

    @Async
    public CompletableFuture<String> sendEmail() {

        // Simulate email processing

        return CompletableFuture.completedFuture(
                "Email sent"
        );
    }
}
```

Calling service:

```
@Service
public class OrderService {

    private final EmailService emailService;

    public OrderService(EmailService emailService) {
        this.emailService = emailService;
    }

    public void placeOrder() {

        // Save order first

        emailService.sendEmail();

        // Continue without waiting for email processing
    }
}
```

### **Important interview points**

- Enable it using `@EnableAsync`.
    
- In the usual proxy-based configuration, the call must pass through the Spring proxy. Self-invocation generally does not trigger `@Async`.
    
- Configure a suitable executor.
    
- Handle exceptions properly.
    
- Do not use fire-and-forget asynchronous execution for critical operations that must be durably delivered.
    

**Interview answer:**

"I use @Async for background operations such as email notifications or report generation when the caller does not need to wait for the result. I configure a dedicated executor with suitable thread and queue limits. For critical tasks requiring reliable delivery, I prefer a durable messaging solution such as Kafka rather than relying only on an in-memory asynchronous method."

## **10. What is Spring Cache?**

Spring Cache is an abstraction that allows applications to cache method results without directly depending on a particular caching implementation.

It supports providers such as:

- ConcurrentMap-based caching.
    
- Caffeine.
    
- Redis.
    
- Other supported cache providers.
    

### **Why use caching?**

Suppose an API repeatedly fetches product details from the database.

Without caching:

```
Request → Service → Database
Request → Service → Database
Request → Service → Database
```

With caching:

```
Request → Cache
             |
       Cache miss?
             |
          Database
```

### **Important annotations**

|Annotation|Purpose|
|---|---|
|`@EnableCaching`|Enables Spring caching|
|`@Cacheable`|Returns cached result when available|
|`@CachePut`|Always executes method and updates cache|
|`@CacheEvict`|Removes cached entries|
|`@Caching`|Groups multiple caching annotations|

Example:

```
@Configuration
@EnableCaching
public class CacheConfig {
}
```

Service:

```
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public Product getProduct(Long id) {
        return productRepository.findById(id)
                .orElseThrow();
    }
}
```

When the same ID is requested again, Spring can return the cached result instead of executing the method again.

Updating cache:

```
@CachePut(value = "products", key = "#product.id")
public Product updateProduct(Product product) {
    return productRepository.save(product);
}
```

Evicting cache:

```
@CacheEvict(value = "products", key = "#id")
public void deleteProduct(Long id) {
    productRepository.deleteById(id);
}
```

**Interview answer:**

"Spring Cache provides an abstraction for caching method results. I use @Cacheable to avoid repeated expensive database operations, @CachePut to update cache entries and @CacheEvict to remove stale entries. For distributed applications, Redis can be used as a shared cache."

## **11. Difference between** `@Autowired` **and** `@Qualifier`

`@Autowired` tells Spring to inject a dependency.

`@Qualifier` helps Spring select a specific bean when multiple beans of the same type are available.

Example:

```
public interface PaymentService {
    void pay();
}
```

Implementations:

```
@Service("creditCardService")
public class CreditCardService
        implements PaymentService {

    public void pay() {
        System.out.println("Credit card payment");
    }
}
```

```
@Service("upiService")
public class UpiService
        implements PaymentService {

    public void pay() {
        System.out.println("UPI payment");
    }
}
```

Injection:

```
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upiService")
        PaymentService paymentService
    ) {
        this.paymentService = paymentService;
    }
}
```

### **Difference**

|`@Autowired`|`@Qualifier`|
|---|---|
|Performs dependency injection|Selects a particular candidate|
|Can resolve by type|Narrows selection using qualifier|
|Can be used on constructors, fields and methods|Commonly used with injection points|

**Interview answer:**

"@Autowired tells Spring to inject a dependency. If multiple beans of the same type exist, @Qualifier specifies which bean should be injected."

## **12. What happens when multiple beans of the same type are available?**

Spring tries to resolve the dependency.

If multiple candidates match and no unique candidate can be selected, Spring may throw `NoUniqueBeanDefinitionException`.

Example:

```
public interface NotificationService {
}
```

```
@Service
class EmailNotificationService
        implements NotificationService {
}
```

```
@Service
class SmsNotificationService
        implements NotificationService {
}
```

This can cause ambiguity:

```
@Service
public class UserService {

    public UserService(
            NotificationService notificationService
    ) {
    }
}
```

### **Solutions**

**Option 1:** `@Qualifier`

```
public UserService(
    @Qualifier("emailNotificationService")
    NotificationService notificationService
) {
}
```

**Option 2:** `@Primary`

```
@Primary
@Service
public class EmailNotificationService
        implements NotificationService {
}
```

Spring prefers the primary bean when resolving a single dependency.

**Option 3: Inject all beans**

```
public UserService(
    List<NotificationService> services
) {
}
```

This is useful when you need all implementations.

**Interview answer:**

"When multiple beans of the same type are available, Spring may throw NoUniqueBeanDefinitionException because it cannot determine which bean to inject. I resolve this using @Qualifier or @Primary. If I need all implementations, I inject a List or Map of beans."

## **13. Can two beans have the same name?**

**Not within the same bean registry as separate, independently registered bean definitions.**

Spring bean names are identifiers and are expected to be unique in a bean registry.

Example:

```
@Component("myService")
class ServiceA {
}
```

```
@Component("myService")
class ServiceB {
}
```

This creates a bean-name conflict.

Depending on the configuration and Spring version, duplicate registration can cause an exception or bean-definition overriding may be allowed. Overriding behavior is configuration-dependent and is generally disabled by default in modern Spring Boot applications.

### **How to avoid it?**

Give each bean a unique name:

```
@Component("emailService")
class ServiceA {
}
```

```
@Component("smsService")
class ServiceB {
}
```

**Interview answer:**

"Spring bean names should be unique within the bean registry. If two definitions use the same name, the application can fail with a bean-definition conflict unless overriding is explicitly allowed. I use unique bean names and qualifiers to avoid ambiguity."

## **14. Difference between BeanFactory and ApplicationContext**

Both are Spring IoC container interfaces.

|BeanFactory|ApplicationContext|
|---|---|
|Basic IoC container|More feature-rich container|
|Supports dependency injection|Supports dependency injection|
|Basic bean lifecycle support|Additional lifecycle and application features|
|Supports lazy bean initialization by default|Singleton beans are generally pre-instantiated by default|
|Does not provide the full application event infrastructure by itself|Supports application events|
|Basic resource access|Resource loading support|
|More lightweight|Commonly used in Spring applications|

### **BeanFactory example**

```
BeanFactory factory =
        new XmlBeanFactory(
            new ClassPathResource("beans.xml")
        );
```

This is an older API example; `XmlBeanFactory` is deprecated. Modern applications should generally use `ApplicationContext`.

### **ApplicationContext example**

```
ApplicationContext context =
        new AnnotationConfigApplicationContext(
            AppConfig.class
        );
```

**Interview answer:**

"BeanFactory is the basic Spring IoC container that manages beans and dependency injection. ApplicationContext extends BeanFactory and provides additional features such as event publishing, resource loading and internationalization. ApplicationContext is commonly used in Spring Boot applications."

## **15. How would you handle application errors in production?**

I would follow a structured approach rather than simply restarting the application.

### **Step 1: Identify the impact**

- Is the entire application down?
    
- Is one API failing?
    
- Are errors affecting all users or only specific requests?
    
- Did the issue start after a deployment?
    

### **Step 2: Check monitoring and logs**

Inspect:

- HTTP 4xx and 5xx rates.
    
- Exception logs.
    
- Response time.
    
- CPU and memory.
    
- Database connection pool.
    
- External API availability.
    

### **Step 3: Identify the root cause**

Possible causes:

- NullPointerException.
    
- Database failure.
    
- Timeout.
    
- Connection pool exhaustion.
    
- Invalid configuration.
    
- Memory pressure.
    
- Third-party service failure.
    

### **Step 4: Mitigate**

Depending on the problem:

- Roll back a bad deployment.
    
- Disable a faulty non-critical feature.
    
- Restore an unavailable dependency.
    
- Apply rate limiting.
    
- Restart only when appropriate and safe.
    

### **Step 5: Fix and prevent recurrence**

- Add proper exception handling.
    
- Add tests for the failure scenario.
    
- Improve logging and metrics.
    
- Add timeouts and circuit breakers.
    
- Document the incident.
    

### **Spring Boot global exception handling example**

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
}
```

**Interview answer:**

"First, I would identify the scope and impact of the issue using monitoring, logs and metrics. Then I would inspect the relevant exception stack traces and dependencies to identify the root cause. I would apply a safe mitigation, such as rolling back a faulty deployment if necessary, and then implement a permanent fix with appropriate testing and monitoring."

## **16. How would you handle an OutOfMemoryError?**

An `OutOfMemoryError` is a JVM-level serious error indicating that the JVM cannot allocate the required memory.

It is different from an ordinary application exception.

### **My investigation approach**

1. Identify the exact type of OutOfMemoryError.
    
2. Check whether the problem is heap, Metaspace, direct memory or native threads.
    
3. Check JVM and container memory.
    
4. Inspect GC logs.
    
5. Capture a heap dump when possible.
    
6. Analyze the heap dump using Eclipse MAT.
    
7. Identify the root cause.
    
8. Fix the issue and verify memory behavior.
    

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
jcmd <pid> Thread.print
```

### **Important production considerations**

- Heap dumps may contain sensitive application data. Store them securely.
    
- Heap dumps can be large and can temporarily affect an already unhealthy application.
    
- A process may be killed by a container's memory limit before the JVM produces a heap dump.
    
- Catching `OutOfMemoryError` and continuing normal operation is generally unsafe.
    

**Interview answer:**

"I would first identify whether the error is caused by heap exhaustion, Metaspace, direct memory or native thread exhaustion. I would check GC logs and memory metrics, capture a heap dump if safe, and analyze it using Eclipse MAT. I would fix the root cause rather than simply increasing the heap size."

# **3. Microservices / Kafka**

## **17. What are the different communication mechanisms between microservices?**

Microservices communicate using synchronous or asynchronous communication.

### **1. Synchronous communication**

The calling service waits for a response from the other service.

Common technologies:

- REST APIs over HTTP.
    
- gRPC.
    
- OpenFeign.
    
- WebClient.
    

Example:

```
Order Service → Payment Service
              ← Payment Response
```

Java example using WebClient:

```
@Service
public class PaymentClient {

    private final WebClient webClient;

    public PaymentClient(WebClient.Builder builder) {
        this.webClient = builder
                .baseUrl("http://payment-service")
                .build();
    }

    public Mono<String> makePayment() {
        return webClient.post()
                .uri("/api/payments")
                .retrieve()
                .bodyToMono(String.class);
    }
}
```

### **2. Asynchronous communication**

The sender sends a message and does not need to wait for the receiver to finish processing it.

Common technologies:

- Apache Kafka.
    
- RabbitMQ.
    
- ActiveMQ.
    
- Cloud messaging services.
    

Example:

```
Order Service → Kafka Topic → Payment Service
```

### **Comparison**

|Synchronous|Asynchronous|
|---|---|
|Caller waits for response|Caller does not wait for processing|
|Tighter runtime dependency|Looser runtime dependency|
|Easier request-response flow|Better for decoupled workflows|
|Can increase latency|Can improve responsiveness|
|HTTP/gRPC|Kafka/RabbitMQ|

**Interview answer:**

"Microservices communicate through synchronous mechanisms such as REST, WebClient, OpenFeign and gRPC, or asynchronous mechanisms such as Kafka and RabbitMQ. I would use synchronous communication when an immediate response is required and asynchronous messaging for background processing or loosely coupled workflows."

## **18. How would you implement asynchronous communication between Service A and Service B?**

A common approach is to use Kafka as a message broker.

Example: Order Service sends an order-created event, and Notification Service processes it asynchronously.

**Service A – Order Service**

Creates order and publishes event

**Kafka – orders topic**

Stores the event for consumers

**Service B – Notification Service**

Consumes event and sends notification

### **Steps**

1. Create a Kafka topic.
    
2. Configure Service A as a Kafka producer.
    
3. Publish an event after the relevant business operation.
    
4. Configure Service B as a Kafka consumer.
    
5. Consume and process the event.
    
6. Handle failures, retries and duplicate messages.
    

**Important:** For reliable event publishing, consider the transactional outbox pattern. It prevents a database update from succeeding while the corresponding event publication is lost.

## **19. What code is required to make service-to-service communication asynchronous?**

There are two different meanings of asynchronous communication, and interviewers may expect you to distinguish them.

### **Option A: Spring** `@Async`

This executes a method on another thread inside the same application.

```
@Configuration
@EnableAsync
public class AsyncConfig {
}
```

```
@Service
public class NotificationService {

    @Async
    public void sendNotification() {
        System.out.println("Sending notification");
    }
}
```

This is asynchronous execution, but it is not durable distributed messaging.

If the application stops, an in-memory task may be lost.

### **Option B: Kafka-based asynchronous communication**

This is actual inter-service messaging.

**Step 1: Add Spring Kafka dependency**

```
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

**Step 2: Configure Kafka**

```
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    consumer:
      group-id: notification-group
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: com.example.events
```

**Step 3: Create an event**

```
public record OrderCreatedEvent(
        Long orderId,
        String customerEmail
) {
}
```

**Step 4: Producer in Service A**

```
@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderCreatedEvent>
            kafkaTemplate;

    public OrderEventPublisher(
            KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderCreatedEvent event) {

        kafkaTemplate.send(
                "orders",
                event.orderId().toString(),
                event
        );
    }
}
```

**Step 5: Consumer in Service B**

```
@Service
public class NotificationConsumer {

    @KafkaListener(
        topics = "orders",
        groupId = "notification-group"
    )
    public void consume(OrderCreatedEvent event) {

        System.out.println(
                "Processing order: " + event.orderId()
        );

        // Send notification
    }
}
```

### **Interview answer**

"I can use Spring's @Async for background execution within an application. For asynchronous communication between independent microservices, I would use a message broker such as Kafka. The producer publishes an event, and the consumer processes it independently. I would also handle retries, duplicate events and failed messages."

## **20. Where are Kafka partitions used?**

Partitions are the units into which a Kafka topic is divided.

A topic can have multiple partitions, and Kafka distributes them across brokers.

[All things Kafka - DEV Community](https://images.openai.com/static-rsc-4/DqEEx-xDjrg5xHA14DxSX52W9GJHkrUypD-yPUoFpY9KkD5eA8pCHjWW8I54BlPfiagvxaX8lEElYTxs50EEeem53qqfevYzhlpkp6boL7E9CPD5rkGHcNHDkgfd-AKMLzUnihPTo3CSJ-X1XPWUaQAlBORYa1hIhbB9zzW5SZY?purpose=inline)

[dev.to](https://dev.to/alamfatima1999/all-things-kafka-3cdb?utm_source=chatgpt.com)

### **Why are partitions important?**

1. **Parallelism:** Multiple consumers in the same consumer group can process different partitions concurrently.
    
2. **Scalability:** Partitions can be distributed across multiple brokers.
    
3. **Ordering:** Kafka guarantees ordering within a partition, not across all partitions of a topic.
    
4. **Throughput:** More partitions can enable greater parallel consumption, subject to broker and consumer capacity.
    

Example:

```
Topic: orders

Partition 0 → Consumer 1
Partition 1 → Consumer 2
Partition 2 → Consumer 3
```

If a consumer group has more consumers than partitions, some consumers will remain idle.

**Interview answer:**

"Kafka partitions divide a topic into smaller ordered logs. They allow data to be distributed across brokers and enable parallel consumption. Each partition maintains message ordering, and within a consumer group a partition is assigned to only one consumer at a time."

## **21. How many partitions can a Kafka topic have?**

There is no single universal fixed maximum that applies to every Kafka deployment.

The number depends on:

- Kafka version and configuration.
    
- Broker resources.
    
- Cluster size.
    
- Replication factor.
    
- Workload and operational limits.
    

Kafka partition counts can be very large, but creating too many partitions has costs:

- More metadata.
    
- More file handles and log segments.
    
- More leader and replica management.
    
- More memory and recovery overhead.
    
- More operational complexity.
    

### **How do you choose partition count?**

Consider:

1. Required throughput.
    
2. Number of consumers in a consumer group.
    
3. Ordering requirements.
    
4. Expected growth.
    
5. Broker capacity.
    

For example, if a consumer group needs five active consumers processing a topic in parallel, it needs at least five partitions for all five consumers to be assigned work.

**Interview answer:**

"A Kafka topic can have multiple partitions, and there is no universal fixed partition count suitable for every cluster. I would determine the count based on throughput, consumer parallelism, ordering requirements and broker capacity. More partitions do not automatically mean better performance."

## **22. What would you do if a Kafka consumer gets stuck in production?**

First, determine whether the consumer is actually stuck or simply processing messages slowly.

### **Investigation checklist**

1. Check consumer application logs.
    
2. Check whether the consumer process is alive.
    
3. Check consumer lag.
    
4. Check whether the consumer is repeatedly failing on one message.
    
5. Check database and external API dependencies.
    
6. Check thread dumps if the consumer thread appears blocked.
    
7. Check consumer group rebalancing and broker health.
    

### **Common causes**

|Cause|Possible action|
|---|---|
|Poison message|Handle or route failed message appropriately|
|Database unavailable|Restore dependency and retry safely|
|Slow processing|Optimize processing|
|Infinite retry|Use bounded retries and dead-letter handling|
|Consumer crash|Inspect exceptions and restart after fixing cause|
|Rebalancing|Investigate membership and heartbeat behavior|

**Interview answer:**

"I would first check consumer logs and lag metrics to determine whether the consumer is stopped, slow or repeatedly failing on a particular message. Then I would inspect thread dumps and downstream dependencies. I would implement bounded retries and a dead-letter topic for messages that cannot be processed, while ensuring that processing is idempotent."

## **23. How would you handle consumer lag or a consumer that isn't processing messages?**

**Consumer lag** is the difference between the latest available offset and the consumer group's committed or current position.

Example:

```
Latest offset:       10000
Consumer position:   8000
Lag:                  2000
```

The consumer has approximately 2,000 messages to catch up on, subject to the exact lag metric and offset definition.

### **Causes of consumer lag**

- Insufficient consumers.
    
- Slow message processing.
    
- Slow database queries.
    
- External API delays.
    
- Frequent consumer restarts.
    
- Too few partitions for required parallelism.
    
- Large messages or expensive deserialization.
    

### **Solutions**

1. Monitor lag over time, not just one reading.
    
2. Optimize consumer processing.
    
3. Scale consumer instances up to available partition parallelism.
    
4. Increase partitions if appropriate and carefully planned.
    
5. Batch database operations where suitable.
    
6. Avoid unnecessary blocking calls.
    
7. Use bounded retry mechanisms.
    
8. Monitor failed-message and dead-letter counts.
    

Useful Kafka command:

```
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group notification-group
```

**Interview answer:**

"I would monitor consumer lag and determine whether the issue is caused by slow processing, insufficient consumers, downstream dependency latency or repeated failures. I would optimize processing, scale consumers within partition limits and inspect database and external API performance. I would also configure retries and dead-letter handling."

## **24. How do you trace a request across Service A → Service B → Service C?**

Use distributed tracing.

Distributed tracing tracks one request across multiple services.

A typical implementation uses:

- OpenTelemetry.
    
- Micrometer Tracing.
    
- Zipkin.
    
- Jaeger.
    
- Grafana Tempo.
    

[API Development Series Part 12: Monitoring & Analytics - Wasil Zafar](https://images.openai.com/static-rsc-4/MryaBe1-u8mTEIgB0S8frsTwhkQ486iiTqFriKJwV9LcoO8WVTw4YFnrkVq_Shcj6qaMhhXJNYaNDOUABo6Zp-dgyCKfzufmHWOp3eMR94PTME96lZ2eT-2edyenMlPZaWiRtJ4HfvOE3QGBCTW1KNa-xENyUCxo6YH0Aqaq4ZI?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/api-development/api-dev-monitoring-analytics.html?utm_source=chatgpt.com)

### **Example flow**

```
Client Request
     |
     v
Service A
Trace ID: ABC123
     |
     v
Service B
Trace ID: ABC123
     |
     v
Service C
Trace ID: ABC123
```

Each service creates its own span while the overall request shares a trace identity.

### **Important terminology**

|Term|Meaning|
|---|---|
|Trace ID|Identifies the complete distributed request|
|Span ID|Identifies one operation within the trace|
|Parent Span ID|Connects a child span to its parent|
|Trace context|Carries tracing information between services|

**Interview answer:**

"I would use distributed tracing with OpenTelemetry and a tracing backend such as Jaeger or Zipkin. Each service creates spans and propagates the trace context to downstream services. This allows us to follow a request across Service A, Service B and Service C and identify which service contributes most to the latency."

## **25. How is the Trace ID propagated between services?**

Trace context is commonly propagated through HTTP headers using the W3C Trace Context standard.

The main header is:

```
traceparent
```

It contains:

- Version.
    
- Trace ID.
    
- Parent ID.
    
- Trace flags.
    

Example:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The HTTP client instrumentation propagates the context to the downstream service, and server instrumentation extracts it.

### **How does this work?**

1. Service A receives a request.
    
2. Tracing instrumentation creates or extracts a trace context.
    
3. Service A makes an HTTP request to Service B.
    
4. The trace context is propagated in HTTP headers.
    
5. Service B extracts the context.
    
6. Service B creates a child span.
    
7. The process continues to Service C.
    

For Kafka, trace context can be propagated through message headers.

**Important:** Don't manually generate a completely new trace ID for each service call. Use instrumentation that propagates the existing context. Also distinguish a trace ID from a simple application correlation ID.

**Interview answer:**

"Trace context is propagated through HTTP headers, commonly using the W3C traceparent header. The downstream service extracts the existing trace context and creates a child span. For Kafka, we can propagate the trace context through message headers. OpenTelemetry instrumentation can automate much of this process."

# **4. PostgreSQL**

## **26. How does PostgreSQL handle concurrency?**

PostgreSQL primarily uses **MVCC (Multi-Version Concurrency Control)** to handle concurrent transactions.

MVCC allows transactions to work with different versions of rows rather than forcing every reader to wait for every writer.

### **Example**

Suppose two users access the same employee record.

- Transaction A reads employee salary.
    
- Transaction B updates the salary.
    
- Transaction A can continue reading its transaction-visible version while the update is in progress, depending on its isolation level.
    

This reduces unnecessary blocking between readers and writers.

### **Important PostgreSQL mechanisms**

|Mechanism|Purpose|
|---|---|
|MVCC|Maintains multiple row versions|
|Row-level locks|Protect individual rows during conflicting updates|
|Table-level locks|Coordinate operations affecting tables|
|Transaction isolation|Controls visibility and consistency|
|WAL|Records changes for durability and recovery|
|VACUUM|Reclaims space and maintains database health|

### **Example: Row-level locking**

```
BEGIN;

SELECT *
FROM accounts
WHERE id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 500
WHERE id = 101;

COMMIT;
```

`FOR UPDATE` locks the selected row against conflicting updates until the transaction finishes.

**Interview answer:**

"PostgreSQL uses MVCC to manage concurrent transactions. It maintains multiple row versions so readers can often access a consistent snapshot without blocking writers. For conflicting updates, it uses locks such as row-level locks. Transaction isolation levels control which data changes are visible."

## **27. What are transaction isolation levels?**

Transaction isolation levels define how concurrent transactions interact and what changes they can see.

PostgreSQL supports four SQL isolation level names, but `READ UNCOMMITTED` behaves like `READ COMMITTED` in PostgreSQL.

### **Four isolation levels**

|Isolation level|Dirty reads|Non-repeatable reads|Phantom reads|
|---|---|---|---|
|Read Uncommitted|Not possible in PostgreSQL|Possible|Possible|
|Read Committed|Prevented|Possible|Possible|
|Repeatable Read|Prevented|Prevented|Prevented in PostgreSQL's implementation|
|Serializable|Prevented|Prevented|Prevented|

### **1. Read Uncommitted**

SQL standard permits dirty reads, but PostgreSQL treats this level as Read Committed.

### **2. Read Committed**

This is PostgreSQL's default isolation level.

Each statement sees a snapshot of data committed before that statement began.

Example:

```
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT balance
FROM accounts
WHERE id = 101;

COMMIT;
```

A second SELECT within the same transaction may see a newer committed value.

### **3. Repeatable Read**

The transaction works with a stable snapshot established by its first non-transaction-control statement.

Repeated reads see the same snapshot, and PostgreSQL prevents phantom reads at this isolation level. However, serialization anomalies can still occur.

### **4. Serializable**

This provides the strongest isolation level.

PostgreSQL uses Serializable Snapshot Isolation (SSI) to detect potentially unsafe transaction interactions. A transaction may be aborted with a serialization failure, so applications must be prepared to retry the entire transaction.

### **Example: Setting isolation level**

```
BEGIN TRANSACTION
ISOLATION LEVEL SERIALIZABLE;

-- SQL statements

COMMIT;
```

### **Interview answer**

"Transaction isolation levels control how concurrent transactions see each other's changes. PostgreSQL supports Read Uncommitted, Read Committed, Repeatable Read and Serializable. Read Committed is the default. For stronger consistency, Repeatable Read or Serializable can be used, but Serializable transactions may fail and need retry handling."

# **5. AWS / Kubernetes / DevOps**

## **28. What is the maximum size of a single S3 object?**

Current AWS limit

Amazon S3 supports an object size of up to **50 TB**.

For larger objects, you must use multipart upload.

|Upload method|Maximum size|
|---|---|
|Single API PUT operation|5 GB|
|Multipart upload|50 TB|
|S3 console upload|160 GB|

Multipart upload divides a large object into parts, which can be uploaded independently and in parallel.

Important multipart constraints:

- Maximum 10,000 parts.
    
- Each part can be 5 MB to 5 GB, except the last part, which can be smaller.
    
- Parts are assembled when multipart upload is completed.
    

**Interview answer:**

"Amazon S3 supports a maximum object size of 50 TB. For large objects, we use multipart upload, which divides the file into smaller parts and uploads them independently. A single API PUT operation supports up to 5 GB."

Sources: AWS [S3 object limits](https://docs.aws.amazon.com/us_en/AmazonS3/latest/userguide/UsingObjects.html?utm_source=chatgpt.com), [upload methods](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html?utm_source=chatgpt.com) and [multipart limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html?utm_source=chatgpt.com).

Amazon Simple Storage Service+2

## **29. What would you do if a production deployment pipeline fails midway?**

First, I would identify which stage failed and whether production is still running the previous version or has been partially updated.

### **Typical deployment stages**

```
Code Commit
    |
Build
    |
Unit Tests
    |
Artifact Creation
    |
Deployment
    |
Health Checks
    |
Production
```

### **Investigation steps**

1. Identify the failed pipeline stage.
    
2. Open the corresponding job logs.
    
3. Check whether an artifact was generated.
    
4. Determine whether production deployment started.
    
5. Check application and infrastructure health.
    
6. Roll back or restore the previous stable version if necessary.
    
7. Fix the root cause and rerun the pipeline after validation.
    

### **Example scenarios**

|Failure|Action|
|---|---|
|Maven build failure|Check compilation errors and dependencies|
|Unit test failure|Inspect test reports|
|Docker image build failure|Check Dockerfile and image dependencies|
|Registry push failure|Check registry credentials and connectivity|
|Kubernetes deployment failure|Inspect rollout status and pod events|
|Health-check failure|Inspect application startup and dependency errors|

Useful Kubernetes commands:

```
kubectl rollout status deployment/my-app
```

```
kubectl rollout history deployment/my-app
```

Rollback:

```
kubectl rollout undo deployment/my-app
```

**Interview answer:**

"If a production pipeline fails midway, I would first identify the failed stage from the pipeline logs and determine whether production has been partially changed. If the application is unhealthy, I would use the approved rollback procedure to restore the last stable version. Then I would investigate the root cause, validate the fix and rerun the pipeline."

## **30. Where would you check CI/CD pipeline logs?**

CI/CD pipeline logs are available in the CI/CD platform that executes the pipeline.

Examples:

|Platform|Where to check|
|---|---|
|Jenkins|Build history → Console Output|
|GitHub Actions|Repository → Actions → Workflow run → Job|
|GitLab CI/CD|Project → Build → Pipelines → Job logs|
|Azure DevOps|Pipelines → Runs → Job logs|
|AWS CodePipeline|Pipeline execution → Stage/action details; underlying CodeBuild logs where applicable|

### **What do you look for?**

- Failed commands.
    
- Maven compilation errors.
    
- Unit test failures.
    
- Dependency download failures.
    
- Docker build errors.
    
- Permission or authentication errors.
    
- Deployment failures.
    
- Health-check failures.
    

**Interview answer:**

"I would open the failed pipeline execution in the CI/CD platform and inspect the logs of the failed job. I would identify the exact command and error message, then check whether it is a build, test, artifact, authentication or deployment issue."

## **31. Where would you check Kubernetes pod logs?**

Use `kubectl logs`.

### **1. List pods**

```
kubectl get pods
```

### **2. View pod logs**

```
kubectl logs my-pod
```

### **3. Follow live logs**

```
kubectl logs -f my-pod
```

### **4. View logs from a particular container**

```
kubectl logs my-pod -c my-container
```

### **5. View previous container logs**

Useful when a container has restarted:

```
kubectl logs my-pod --previous
```

### **6. Inspect pod details and events**

```
kubectl describe pod my-pod
```

### **7. Specify namespace**

```
kubectl logs my-pod -n production
```

**Interview answer:**

"I use kubectl logs to check application logs inside a Kubernetes pod. For live logs, I use -f. If the container restarted, I use --previous to inspect the previous container logs. I also use kubectl describe pod to check events, restart information and scheduling issues."

## **32. Which tools can be used for centralized production logging?**

Centralized logging collects logs from multiple application instances and services into one searchable location.

Instead of logging into every server separately, developers can search logs centrally.

### **Common tools**

[Building an SSH Honeypot and analysing the results with Elastic Stack | jgandrews.com](https://images.openai.com/static-rsc-4/Qh-3fmA2smDY9l1X-8XCti2o1_Bd5DXBJMK2474wovb1VC2EjcvGPdK_35YMn14b5NdcT-FB1Q_7QznviqUk_yOxG-umJTIfuAElRLFGyLf7M8Kdx0bxTXGM0Vt0lX5t7t5yp6watZ62BD_RfXrUeBDZZZNnwCx3g5uHwiVEPcw?purpose=inline)

**ELK Stack**

Elasticsearch, Logstash and Kibana.

Used to collect, store, search and visualize logs.

[Working with structured metadata in Grafana Loki | rudimartinsen.com](https://images.openai.com/static-rsc-4/8H6-AyAbYfY__K7NxtdgQvthwpzhjslDxoKnpQWopFC-OXYkIEd06JxmCT28M2y8JnXPM54P-TzpuqTsQC49T-0ub8j9JueCCPvSRBF-YoTgHDqitgUQS9zzMj9FnvdpV3G1Jz6b4g45g3Fw3tjJ7qmdhNbo6JOaMHj-Dfj4DNo?purpose=inline)

**Grafana Loki**

Log aggregation system commonly used with Grafana.

[Homepage](https://images.openai.com/static-rsc-4/lNS0BFlBbHeb4KJFVcpmCjv6i-HDRR5oXND5crrN09-r1gFNW3U75xrmYkctXkkjvTmvPdgUFTiRXTb-pcfUlJzE4hxiz4dujkTmOSTt2cHr8wZhaUC8EFjUVpwYqoxOlr7uL-eCz0afLZzDkbfa5ZJ9cvEwe6cpI_4eUshB3io?purpose=inline)

**Splunk**

Enterprise platform for log collection, searching and analysis.

[Aws Cloudwatch PNG Logo — Download Free Transparent Logo](https://images.openai.com/static-rsc-4/XqfVDZBcUnbm8_lzhkb1beisiWeUjqAthnEuiTSpKszydZv7OCi7pIkjMDvaqXOETbK4pIX4cR3iiQlbQOQvbB-ZD7TqydthH7zNKAmCXvz_Rp38_rSb8RrwGHDn3JvkPfMvuV9UpsV4kE9N1nug93as64x-794A3VPZC9z7dDc?purpose=inline)

**AWS CloudWatch Logs**

Centralized logging and monitoring for AWS workloads.

Other options include:

- Graylog.
    
- Fluent Bit.
    
- OpenSearch.
    
- Datadog.
    

### **Typical architecture**

```
Spring Boot Service A ─┐
Spring Boot Service B ─┼──> Log Collector
Spring Boot Service C ─┘         |
                                 v
                         Central Log Storage
                                 |
                                 v
                         Search / Dashboard
```

### **What should application logs contain?**

- Timestamp.
    
- Log level.
    
- Service name.
    
- Environment.
    
- Trace ID or correlation ID.
    
- Request or transaction identifier, where appropriate.
    
- Meaningful error details.
    

Never log passwords, authentication tokens, sensitive payment details or other secrets.

**Interview answer:**

"Centralized logging tools include ELK Stack, Splunk, Grafana Loki, Graylog and AWS CloudWatch Logs. They collect logs from multiple application instances and provide centralized search, filtering and dashboards. I would also include trace IDs in structured logs to correlate requests across microservices."

# **6. Testing – Mockito**

## **33. What is the difference between Mockito** `@Mock` **and** `@Spy`**?**

Both annotations are used in Mockito unit testing, but they behave differently.

### `@Mock`

Creates a mock object.

- Does not execute the actual methods of the original class.
    
- Methods return default values unless configured.
    
- You can define behavior using `when()` and `thenReturn()`.
    

Example:

```
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    @Mock
    private PaymentRepository paymentRepository;

    @Test
    void testPayment() {

        when(paymentRepository.getStatus(101L))
                .thenReturn("SUCCESS");

        String result =
                paymentRepository.getStatus(101L);

        assertEquals("SUCCESS", result);

        verify(paymentRepository).getStatus(101L);
    }
}
```

### `@Spy`

Creates a spy around a real object.

- Real methods execute by default.
    
- You can override the behavior of selected methods.
    
- Useful when you want most real behavior but need to control specific methods.
    

Example:

```
@ExtendWith(MockitoExtension.class)
class CalculatorTest {

    @Spy
    private Calculator calculator;

    @Test
    void testSpy() {

        doReturn(100)
                .when(calculator)
                .add(10, 20);

        assertEquals(100, calculator.add(10, 20));

        // Real method executes
        assertEquals(30, calculator.add(10, 15));
    }
}
```

### **Difference table**

|Feature|`@Mock`|`@Spy`|
|---|---|---|
|Object|Mock object|Spy around a real object|
|Real methods|Not executed by default|Executed by default|
|Behavior|Must be configured where needed|Real behavior unless stubbed|
|Use case|Isolate dependencies|Partially mock real behavior|

### **Important Mockito detail**

With spies, this can call the real method during stubbing:

```
when(spy.getValue()).thenReturn("Mocked");
```

Prefer:

```
doReturn("Mocked")
        .when(spy)
        .getValue();
```

This avoids executing the real method while configuring the spy.

**Interview answer:**

"@Mock creates a mock object where methods do not execute their real implementation by default. @Spy wraps a real object, so actual methods execute unless we override their behavior. I use @Mock to isolate dependencies and @Spy when I need partial mocking."

# **7. Additional Java 21 Interview Points**

Since you are learning Java 21, remember these two important improvements when discussing Java 8, 17 and 21.

## **Java 21 – Generational ZGC**

Java 21 introduced Generational ZGC as an experimental feature. It became a production feature in Java 23.

It separates objects into young and old generations, allowing the collector to focus more frequently on young objects.

Java 21 example:

```
java -XX:+UseZGC -XX:+ZGenerational -jar app.jar
```

Don't confuse Java 21's experimental Generational ZGC with the non-generational ZGC available in Java 17.

## **Java 21 – Virtual Threads**

Virtual threads became a permanent feature in Java 21.

They are lightweight threads managed by the JVM and are particularly useful for applications that perform many blocking I/O operations.

Example:

```
try (var executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {

        executor.submit(() -> {
            System.out.println(
                    Thread.currentThread()
            );
        });
    }
}
```

### **Platform threads vs virtual threads**

|Platform threads|Virtual threads|
|---|---|
|Typically backed by OS threads|Scheduled by JVM over carrier threads|
|More expensive to create in large numbers|Lightweight|
|Suitable for many workloads|Particularly useful for blocking I/O workloads|
|Thread pools often used to limit resource usage|Often one virtual thread per task|

**Important:** Virtual threads do not make CPU-bound operations faster, and they do not increase database connection capacity. You still need database pool limits, timeouts and backpressure.