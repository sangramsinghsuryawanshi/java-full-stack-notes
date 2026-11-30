# **Round 1 – Technical**

# **Part 1: Core Java & Java 8**

## **1. Wrapper Classes and their implementation**

**What are Wrapper Classes?**

Wrapper classes convert primitive data types into objects.

Java has eight primitive types and their corresponding wrapper classes.

|Primitive|Wrapper class|
|---|---|
|byte|Byte|
|short|Short|
|int|Integer|
|long|Long|
|float|Float|
|double|Double|
|char|Character|
|boolean|Boolean|

### **Why do we need Wrapper Classes?**

Collections work with objects, not primitive types.

For example:

```
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
```

We cannot directly write `List<int>` because Java generics require reference types.

### **Autoboxing and Unboxing**

**Autoboxing:** Automatic conversion of primitive into wrapper object.

```
int number = 100;

Integer obj = number;
```

**Unboxing:** Automatic conversion of wrapper object into primitive.

```
Integer obj = 100;

int number = obj;
```

### **Internal implementation**

Wrapper classes are provided by Java in the `java.lang` package.

For example:

```
Integer number = Integer.valueOf(100);
```

This creates or retrieves an Integer object. For commonly cached Integer values (typically -128 to 127), Java may reuse cached instances.

```
Integer a = 100;
Integer b = 100;

System.out.println(a == b); // true
```

But:

```
Integer a = 200;
Integer b = 200;

System.out.println(a == b); // Usually false
```

Use `.equals()` to compare wrapper values:

```
System.out.println(a.equals(b)); // true
```

**Interview-ready answer:**

Wrapper classes allow primitive values to be treated as objects. They are useful in collections, generics and APIs that require objects. Java provides autoboxing and unboxing to automatically convert between primitives and wrapper objects.

## **2. Generics**

**What are Generics?**

Generics allow us to write classes, interfaces and methods that work with different data types while maintaining compile-time type safety.

Without generics:

```
List list = new ArrayList();

list.add("Java");
list.add(100);

String value = (String) list.get(0);
```

Problems:

- No compile-time type safety.
    
- Manual type casting.
    
- Possibility of `ClassCastException`.
    

With generics:

```
List<String> list = new ArrayList<>();

list.add("Java");
list.add("Spring Boot");

// list.add(100); // Compilation error

String value = list.get(0);
```

### **Types of Generics**

**1. Generic class**

```
class Box<T> {

    private T value;

    public void setValue(T value) {
        this.value = value;
    }

    public T getValue() {
        return value;
    }
}
```

Usage:

```
Box<String> box = new Box<>();

box.setValue("Java");

System.out.println(box.getValue());
```

**2. Generic method**

```
public <T> void printValue(T value) {
    System.out.println(value);
}
```

**3. Bounded generics**

Restrict the allowed types.

```
public <T extends Number> void printNumber(T number) {
    System.out.println(number);
}
```

This accepts `Integer`, `Double`, `Float` and other `Number` subclasses.

### **Wildcards**

|Syntax|Meaning|
|---|---|
|`<?>`|Any type|
|`<? extends Number>`|Number or its subclasses|
|`<? super Integer>`|Integer or its superclasses|

Remember PECS:

- Producer Extends.
    
- Consumer Super.
    

**Interview-ready answer:**

Generics provide compile-time type safety and code reusability. They allow us to create reusable classes and methods without writing separate implementations for different data types. They also reduce explicit type casting.

## **3. Serialization and Deserialization**

**Serialization:** Converting a Java object into a byte stream so it can be stored or transferred.

**Deserialization:** Converting the byte stream back into a Java object.

### **Example**

```
import java.io.Serializable;

public class Employee implements Serializable {

    private static final long serialVersionUID = 1L;

    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

### **Serialization**

```
import java.io.*;

public class SerializationExample {

    public static void main(String[] args) throws IOException {

        Employee employee = new Employee(101, "Rahul");

        try (ObjectOutputStream out =
                new ObjectOutputStream(
                    new FileOutputStream("employee.ser"))) {

            out.writeObject(employee);
        }
    }
}
```

### **Deserialization**

```
try (ObjectInputStream in =
        new ObjectInputStream(
            new FileInputStream("employee.ser"))) {

    Employee employee = (Employee) in.readObject();
}
```

### **Important concepts**

- `Serializable` is a marker interface.
    
- `serialVersionUID` helps check serialization compatibility.
    
- `transient` fields are excluded from default Java serialization.
    
- Static fields belong to the class, not individual serialized object state.
    

### **Real-world usage**

- Persisting object state.
    
- Transferring data between systems.
    
- Caching.
    
- Session replication in some systems.
    

In modern Spring Boot REST APIs, JSON serialization and deserialization are more common than Java native object serialization.

For example, Jackson converts Java objects to JSON and JSON to Java objects.

**Interview-ready answer:**

Serialization converts an object into a byte stream, and deserialization reconstructs the object. Java provides the Serializable interface and ObjectOutputStream/ObjectInputStream for native serialization. In Spring Boot REST APIs, Jackson is commonly used to convert Java objects to and from JSON.

## **4. Lambda Expressions**

**What is a Lambda Expression?**

A lambda expression is a concise way to represent an implementation of a functional interface.

Introduced in Java 8.

Syntax:

```
(parameters) -> expression
```

Example without lambda:

```
Runnable runnable = new Runnable() {
    @Override
    public void run() {
        System.out.println("Thread running");
    }
};
```

With lambda:

```
Runnable runnable = () ->
        System.out.println("Thread running");
```

### **Lambda with collections**

```
List<String> names = Arrays.asList(
        "Rahul", "Amit", "Sagar"
);

names.forEach(name ->
        System.out.println(name)
);
```

### **Lambda with Comparator**

```
List<Integer> numbers =
        Arrays.asList(30, 10, 20);

numbers.sort((a, b) -> a.compareTo(b));
```

**Interview-ready answer:**

Lambda expressions were introduced in Java 8 to support functional programming. They reduce boilerplate code and provide a concise way to implement functional interfaces. They are commonly used with Streams, collections, Runnable and Comparator.

## **5. Optional,** `of()` **and** `ofNullable()`

**What is Optional?**

`Optional` is a container object that may or may not contain a non-null value.

It helps us represent potentially missing values and avoid some common null-related errors.

### `Optional.of()`

Use when the value is guaranteed to be non-null.

```
String name = "Java";

Optional<String> optional =
        Optional.of(name);
```

If the value is null, it throws `NullPointerException`.

### `Optional.ofNullable()`

Use when the value might be null.

```
String name = null;

Optional<String> optional =
        Optional.ofNullable(name);
```

This creates an empty Optional when the value is null.

### `Optional.empty()`

```
Optional<String> optional =
        Optional.empty();
```

### **Useful methods**

```
Optional<String> name =
        Optional.ofNullable(getName());

String result = name.orElse("Unknown");
```

Other useful methods:

|Method|Purpose|
|---|---|
|`isPresent()`|Checks whether a value exists|
|`ifPresent()`|Executes an action when value exists|
|`orElse()`|Provides fallback value|
|`orElseGet()`|Provides fallback lazily|
|`orElseThrow()`|Throws exception if empty|
|`map()`|Transforms the contained value|
|`filter()`|Keeps value if condition matches|

### **Real-world Spring Data JPA example**

```
public Employee getEmployee(Long id) {

    return employeeRepository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("Employee not found")
            );
}
```

`findById()` returns `Optional<Employee>`.

**Interview-ready answer:**

Optional was introduced in Java 8 to represent a value that may be absent. `Optional.of()` accepts only non-null values, whereas `Optional.ofNullable()` accepts both null and non-null values. It helps us handle missing values more explicitly.

## **6. Can an abstract class be final?**

**No. An abstract class cannot be final.**

Reason:

- `abstract` means the class is incomplete and must be extended to implement its abstract methods.
    
- `final` means the class cannot be extended.
    

Both have conflicting purposes.

Example:

```
abstract class Animal {
    abstract void sound();
}
```

Valid.

```
final class Animal {
}
```

Also valid.

But:

```
abstract final class Animal {
}
```

Compilation error.

**Interview answer:**

No, an abstract class cannot be final because an abstract class is designed to be inherited, whereas a final class cannot be extended. Both modifiers have contradictory meanings.

## **7. Different ways to create Threads in Java**

There are several approaches.

### **1. Extending Thread class**

```
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println("Thread running");
    }
}

public class Main {
    public static void main(String[] args) {

        MyThread thread = new MyThread();

        thread.start();
    }
}
```

### **2. Implementing Runnable**

```
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println("Task running");
    }
}

public class Main {
    public static void main(String[] args) {

        Thread thread = new Thread(new MyTask());

        thread.start();
    }
}
```

### **3. Using Lambda**

```
Thread thread = new Thread(() ->
        System.out.println("Running using Lambda")
);

thread.start();
```

### **4. Using ExecutorService**

```
ExecutorService executor =
        Executors.newFixedThreadPool(2);

executor.submit(() ->
        System.out.println("Task executed")
);

executor.shutdown();
```

### **5. Using CompletableFuture**

```
CompletableFuture.runAsync(() ->
        System.out.println("Async task")
);
```

This normally uses the common ForkJoinPool unless you supply another executor.

### **6. Using Virtual Threads – Java 21**

```
Thread.startVirtualThread(() ->
        System.out.println("Virtual thread running")
);
```

### **Comparison**

|Approach|When to use|
|---|---|
|Extending Thread|Basic learning or specialized Thread subclass|
|Runnable|Separate task from thread management|
|Lambda|Short task implementation|
|ExecutorService|Managing multiple tasks and thread pools|
|CompletableFuture|Asynchronous operations and task composition|
|Virtual Threads|Large numbers of concurrent blocking tasks|

**Important:** In production Spring Boot applications, prefer managed executors or virtual-thread configuration where appropriate instead of creating unmanaged platform threads for every request.

## **8. Deadlock and how to resolve it**

**What is Deadlock?**

Deadlock occurs when two or more threads wait indefinitely for resources held by each other.

### **Example**

```
public class DeadlockExample {

    static final Object lock1 = new Object();
    static final Object lock2 = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (lock1) {

                System.out.println("Thread 1 acquired lock1");

                synchronized (lock2) {
                    System.out.println("Thread 1 acquired lock2");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (lock2) {

                System.out.println("Thread 2 acquired lock2");

                synchronized (lock1) {
                    System.out.println("Thread 2 acquired lock1");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

Possible execution:

- Thread 1 holds lock1 and waits for lock2.
    
- Thread 2 holds lock2 and waits for lock1.
    
- Neither thread can continue.
    

### **Four necessary conditions**

|Condition|Explanation|
|---|---|
|Mutual exclusion|Resource can be held by one thread at a time|
|Hold and wait|Thread holds one resource while waiting for another|
|No preemption|Resource cannot be forcibly taken away|
|Circular wait|Threads form a circular dependency|

### **How to prevent deadlock**

**1. Maintain consistent lock ordering**

Always acquire locks in the same order.

```
synchronized (lock1) {
    synchronized (lock2) {
        // Critical section
    }
}
```

**2. Use tryLock()**

```
ReentrantLock lock = new ReentrantLock();

if (lock.tryLock()) {
    try {
        // Critical section
    } finally {
        lock.unlock();
    }
}
```

For multiple locks, use timed `tryLock()` and release any acquired lock if another cannot be obtained.

**3. Avoid unnecessary nested locks.**

**4. Keep synchronized blocks small.**

### **How to identify deadlock?**

Useful commands:

```
jcmd <pid> Thread.print
```

or:

```
jstack <pid>
```

These can reveal threads blocked while holding and waiting for locks.

**Interview-ready answer:**

Deadlock happens when multiple threads wait indefinitely for locks held by each other. I would prevent it by maintaining consistent lock ordering, minimizing nested synchronization, keeping critical sections small and using tryLock with a timeout where appropriate. I can identify it using thread dumps with jstack or jcmd.

## **9. HashMap internal working**

`HashMap` stores data in key-value pairs.

```
Map<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Spring");
```

### **Internal data structure**

HashMap uses:

- An array of buckets.
    
- Nodes containing hash, key, value and next reference.
    
- Linked lists for bucket collisions.
    
- Red-black trees for sufficiently large collision buckets under the required capacity conditions.
    

### **How does put() work?**

Suppose:

```
map.put(101, "Java");
```

Internally:

1. Java calculates the key's `hashCode()`.
    
2. HashMap spreads the hash bits.
    
3. It calculates the bucket index.
    
4. It checks whether the bucket is empty.
    
5. If empty, it inserts a new node.
    
6. If occupied, it checks keys using hash and equality.
    
7. If the same key exists, it replaces the value.
    
8. Otherwise, it adds a new node to the collision bucket.
    

Simplified bucket-index calculation:

```
index = (capacity - 1) & hash;
```

### **How does get() work?**

```
String value = map.get(101);
```

1. Calculate hash.
    
2. Find bucket.
    
3. Compare hash and key.
    
4. Return matching value.
    

### **Collision handling**

A collision occurs when multiple keys map to the same bucket.

Java 8 HashMap uses linked-list buckets and can convert a sufficiently large bucket into a red-black tree.

Important implementation details:

|Feature|Typical Java 8+ behavior|
|---|---|
|Default capacity|16|
|Default load factor|0.75|
|Resize threshold|Capacity × load factor|
|Average get/put|O(1)|
|Worst-case bucket lookup|O(log n) in tree bins, subject to implementation conditions|
|Null keys|One allowed|
|Null values|Allowed|
|Thread-safe|No|

### **Why are equals() and hashCode() important?**

If two keys are equal according to `equals()`, they must return the same `hashCode()`.

If you override `equals()`, you should also override `hashCode()`.

**Interview-ready answer:**

HashMap uses an array of buckets and calculates the bucket index using the key's hash code. When multiple keys map to the same bucket, it handles collisions using linked lists and, under certain conditions, red-black trees. It uses equals() to identify matching keys. Its average insertion and retrieval time is O(1).

## **10. Java 8 Streams and Functional Interfaces**

### **What is Stream API?**

Stream API was introduced in Java 8 to process collections of data using functional-style operations.

Example:

```
List<Integer> numbers =
        Arrays.asList(10, 20, 30, 40, 50);

List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .map(n -> n * 2)
        .collect(Collectors.toList());

System.out.println(result);
```

Output:

```
[60, 80, 100]
```

### **Stream pipeline**

**Source**

Collection, Array, Stream.of()

**Intermediate operations**

filter(), map(), sorted(), distinct()

**Terminal operation**

collect(), forEach(), count(), reduce()

### **Functional Interface**

A functional interface has exactly one abstract method.

Examples:

|Interface|Abstract method|Purpose|
|---|---|---|
|Predicate|`test()`|Returns boolean|
|Function|`apply()`|Transforms a value|
|Consumer|`accept()`|Consumes a value|
|Supplier|`get()`|Supplies a value|
|Runnable|`run()`|Executes a task|
|Comparator|`compare()`|Compares two values|

Examples:

```
Predicate<Integer> isEven =
        n -> n % 2 == 0;

Function<String, Integer> length =
        String::length;

Consumer<String> print =
        System.out::println;

Supplier<Double> random =
        Math::random;
```

**Interview-ready answer:**

Streams allow us to process data declaratively using operations such as filter, map, sorted and collect. Functional interfaces provide the target type for lambda expressions. Predicate, Function, Consumer and Supplier are commonly used functional interfaces.

# **Part 2: Medium-Level Coding Questions**

For these examples, assume an `Employee` class like this:

```
class Employee {

    private int id;
    private String name;
    private String department;
    private double salary;

    public Employee(int id, String name,
                    String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public double getSalary() {
        return salary;
    }

    @Override
    public String toString() {
        return name + " - " + department + " - " + salary;
    }
}
```

## **11. Remove duplicate elements using Java 8 Streams**

**Problem:** Given a list, remove duplicate elements.

```
List<Integer> numbers =
        Arrays.asList(10, 20, 10, 30, 20, 40);

List<Integer> result = numbers.stream()
        .distinct()
        .collect(Collectors.toList());

System.out.println(result);
```

Output:

```
[10, 20, 30, 40]
```

**Explanation:**

- `stream()` creates a stream.
    
- `distinct()` removes duplicate elements using equality.
    
- `collect()` converts the stream back into a List.
    

Time complexity: Expected O(n) for typical hash-based distinct processing.

Important: For custom objects, `distinct()` depends on correctly implemented `equals()` and `hashCode()`.

## **12. Find the highest-salary employee department-wise using Streams**

**Problem:** Find the employee with the highest salary in each department.

Example data:

```
List<Employee> employees = Arrays.asList(
    new Employee(1, "Amit", "IT", 50000),
    new Employee(2, "Rahul", "IT", 70000),
    new Employee(3, "Priya", "HR", 60000),
    new Employee(4, "Sneha", "HR", 80000),
    new Employee(5, "John", "Finance", 65000)
);
```

### **Solution**

```
Map<String, Optional<Employee>> result =
        employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.maxBy(
                    Comparator.comparingDouble(
                        Employee::getSalary
                    )
                )
            ));

result.forEach((department, employee) ->
        System.out.println(department + " : " + employee.orElse(null))
);
```

### **Alternative: Return Employee directly**

```
Map<String, Employee> result =
        employees.stream()
            .collect(Collectors.toMap(
                Employee::getDepartment,
                Function.identity(),
                BinaryOperator.maxBy(
                    Comparator.comparingDouble(
                        Employee::getSalary
                    )
                )
            ));
```

Output:

```
IT : Rahul
HR : Sneha
Finance : John
```

**Important interview point:** `groupingBy()` creates groups, while `maxBy()` finds the highest element within each group.

## **13. Find duplicate characters and their frequency in a String**

Input:

```
programming
```

Expected duplicate characters:

```
r = 2
g = 2
m = 2
```

### **Solution using Java 8 Streams**

```
String input = "programming";

Map<Character, Long> result =
        input.chars()
            .mapToObj(c -> (char) c)
            .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()
            ));

result.entrySet().stream()
        .filter(entry -> entry.getValue() > 1)
        .forEach(entry ->
            System.out.println(
                entry.getKey() + " = " + entry.getValue()
            )
        );
```

### **Explanation**

1. `chars()` converts the string into an IntStream of UTF-16 code units.
    
2. `mapToObj()` converts each value into a Character.
    
3. `groupingBy()` groups identical characters.
    
4. `counting()` calculates frequency.
    
5. `filter()` keeps characters appearing more than once.
    

Note: For basic English-character interview questions, this works well. For full Unicode code-point handling, use `codePoints()` instead of `chars()`.

## **14. Group employees based on department using Streams**

**Problem:** Group employees by department.

```
Map<String, List<Employee>> result =
        employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment
            ));
```

Print the result:

```
result.forEach((department, employeeList) -> {

    System.out.println("Department: " + department);

    employeeList.forEach(System.out::println);
});
```

Output conceptually:

```
Department: IT
Amit - IT - 50000
Rahul - IT - 70000

Department: HR
Priya - HR - 60000
Sneha - HR - 80000
```

### **Follow-up: Count employees department-wise**

```
Map<String, Long> result =
        employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.counting()
            ));
```

### **Follow-up: Calculate average salary department-wise**

```
Map<String, Double> result =
        employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.averagingDouble(
                    Employee::getSalary
                )
            ));
```

# **Part 3: Spring Boot & Microservices**

## **15. application.properties vs application.yml**

Both files are used to configure Spring Boot applications.

### **application.properties**

```
server.port=8081

spring.application.name=employee-service

spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
```

### **application.yml**

```
server:
  port: 8081

spring:
  application:
    name: employee-service

  datasource:
    url: jdbc:mysql://localhost:3306/employee_db
    username: root
    password: root

  jpa:
    hibernate:
      ddl-auto: update
```

### **Comparison**

|Feature|Properties|YAML|
|---|---|---|
|Format|Key-value|Hierarchical|
|Indentation|Not important|Important|
|Readability|Good for simple config|Good for nested config|
|Lists|Indexed keys|Native list syntax|
|Environment profiles|Supported|Supported|

Example YAML list:

```
app:
  allowed-origins:
    - http://localhost:3000
    - https://example.com
```

Both support Spring profiles, environment-variable placeholders and external configuration.

**Interview-ready answer:**

Both application.properties and application.yml configure Spring Boot applications. Properties uses key-value pairs, while YAML uses hierarchical indentation. YAML is often easier to read for nested configuration, but both provide the same core configuration capabilities.

## **16. Exception handling in Spring Boot**

Exception handling ensures that application errors are handled consistently and meaningful HTTP responses are returned to clients.

### **Types of exceptions**

**1. Checked exceptions**

Checked at compile time.

Examples:

- IOException
    
- SQLException
    

**2. Unchecked exceptions**

Occur at runtime.

Examples:

- NullPointerException
    
- IllegalArgumentException
    
- ArithmeticException
    

### **Local exception handling**

```
@GetMapping("/{id}")
public Employee getEmployee(@PathVariable Long id) {

    return employeeRepository.findById(id)
        .orElseThrow(() ->
            new RuntimeException("Employee not found")
        );
}
```

### **Global exception handling**

Create a custom exception:

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

Use it in service:

```
public Employee getEmployee(Long id) {

    return employeeRepository.findById(id)
        .orElseThrow(() ->
            new EmployeeNotFoundException(
                "Employee not found with ID: " + id
            )
        );
}
```

Global handler:

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            EmployeeNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

For a production API, use a structured error response containing fields such as timestamp, status, error, message and request path. Spring's `ProblemDetail` is another useful option.

## **17. Core Spring Boot annotations**

|Annotation|Purpose|
|---|---|
|`@SpringBootApplication`|Main Spring Boot application annotation|
|`@Configuration`|Declares configuration class|
|`@Bean`|Registers an object as a Spring bean|
|`@Component`|Generic Spring-managed component|
|`@Service`|Service-layer component|
|`@Repository`|Repository/data-access component|
|`@Controller`|MVC controller|
|`@RestController`|REST controller returning response bodies|
|`@Autowired`|Dependency injection|
|`@Qualifier`|Selects a particular bean|
|`@Primary`|Sets a preferred bean|
|`@Value`|Injects configuration values|
|`@ConfigurationProperties`|Binds grouped configuration|
|`@RequestMapping`|Maps requests|
|`@GetMapping`|Maps GET requests|
|`@PostMapping`|Maps POST requests|
|`@PutMapping`|Maps PUT requests|
|`@DeleteMapping`|Maps DELETE requests|
|`@PathVariable`|Reads URL path variables|
|`@RequestParam`|Reads query parameters|
|`@RequestBody`|Reads request body|
|`@Transactional`|Manages transaction boundaries|
|`@RestControllerAdvice`|Global REST exception handling|
|`@ExceptionHandler`|Handles specific exceptions|
|`@Valid`|Triggers Bean Validation|

### **What does** `@SpringBootApplication` **contain?**

It combines:

```
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

## **18. Explain Microservices Architecture**

Microservices architecture is an architectural approach where an application is divided into small, independently deployable services.

Each service handles a specific business capability.

### **Example: E-commerce application**

**Client / Frontend**

**API Gateway**

**User Service**

**Order Service**

**Payment Service**

**Inventory Service**

Each service owns its business logic and data boundaries.

### **Main characteristics**

1. Independent deployment.
    
2. Business-capability-based services.
    
3. Independent scaling.
    
4. Service-to-service communication.
    
5. Fault isolation.
    
6. Decentralized data ownership.
    
7. Independent technology choices where justified.
    

### **Advantages**

- Independent deployment.
    
- Easier scaling of specific services.
    
- Better team ownership.
    
- Fault isolation when designed properly.
    

### **Disadvantages**

- Distributed system complexity.
    
- Network failures.
    
- Data consistency challenges.
    
- More complex monitoring.
    
- Deployment and infrastructure overhead.
    

**Interview-ready answer:**

Microservices architecture divides an application into independently deployable services, each responsible for a specific business capability. Services communicate using REST APIs or message brokers such as Kafka. This provides independent deployment and scaling, but introduces challenges such as distributed transactions, network failures and service monitoring.

## **19. Message Broker – Producer and Consumer**

A message broker enables asynchronous communication between applications or services.

### **Producer**

The producer sends messages to the broker.

### **Consumer**

The consumer receives and processes messages from the broker.

Example: Order processing.

**Order Service – Producer**

**Kafka – Topic: order-created**

**Inventory Consumer**

**Notification Consumer**

### **Kafka Producer example**

```
@Service
public class OrderProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public OrderProducer(
            KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void sendOrder(String order) {

        kafkaTemplate.send(
            "order-created",
            order
        );
    }
}
```

### **Kafka Consumer example**

```
@Service
public class OrderConsumer {

    @KafkaListener(
        topics = "order-created",
        groupId = "inventory-group"
    )
    public void consume(String order) {

        System.out.println("Received: " + order);
    }
}
```

### **Why use a message broker?**

- Decouples services.
    
- Supports asynchronous processing.
    
- Handles traffic spikes using queues or retained messages.
    
- Enables event-driven architecture.
    
- Allows consumers to process messages independently.
    

Important: Kafka and traditional message queues differ in their storage and consumption models. Kafka retains records and consumers track offsets; RabbitMQ commonly uses queue-based delivery and acknowledgement semantics.

## **20. Feign Client vs RestTemplate**

Both are used for HTTP communication between services.

### **RestTemplate**

RestTemplate is a synchronous, imperative HTTP client.

```
RestTemplate restTemplate = new RestTemplate();

Employee employee = restTemplate.getForObject(
    "http://employee-service/api/employees/101",
    Employee.class
);
```

### **Feign Client**

Feign is a declarative HTTP client. You define an interface and Spring Cloud OpenFeign provides the implementation.

```
@FeignClient(name = "employee-service")
public interface EmployeeClient {

    @GetMapping("/api/employees/{id}")
    Employee getEmployee(@PathVariable("id") Long id);
}
```

Usage:

```
@Service
public class DepartmentService {

    private final EmployeeClient employeeClient;

    public DepartmentService(EmployeeClient employeeClient) {
        this.employeeClient = employeeClient;
    }

    public Employee getEmployee(Long id) {
        return employeeClient.getEmployee(id);
    }
}
```

### **Comparison**

|Feature|RestTemplate|Feign|
|---|---|---|
|Style|Imperative|Declarative|
|Code|More boilerplate|Less boilerplate|
|Configuration|Manual/client config|Interface-based|
|Service discovery|Needs integration/configuration|Can integrate with Spring Cloud LoadBalancer|
|Readability|Direct HTTP calls|Interface-based|

**Important:** RestTemplate is in maintenance mode in Spring's ecosystem. For new applications, consider Spring HTTP Service Clients, OpenFeign where Spring Cloud fits, or WebClient for reactive/non-blocking needs.

# **Round 2 – Technical**

# **Part 4: Project Architecture and OOP**

## **21. Explain your project architecture**

This question is extremely important because interviewers want to know what you personally developed.

For your FACTS project, explain only the architecture and responsibilities you actually worked with. Do not claim that the project used microservices, Kafka, Redis, AWS or Docker unless you can verify that it did.

### **Suggested architecture explanation**

Your project is a financial accounting and customer management application in the travel and tourism domain.

A typical layered Spring application has:

**Client / UI**

**Controller Layer**

Receives HTTP requests and returns responses

**Service Layer**

Business logic and validations

**Repository / DAO Layer**

Database access

**Database**

### **Explain each layer**

**Controller layer**

- Handles HTTP requests.
    
- Accepts request parameters and request bodies.
    
- Calls the service layer.
    
- Returns HTTP responses.
    

**Service layer**

- Contains business logic.
    
- Performs validations.
    
- Coordinates repository calls.
    
- Handles business workflows.
    

**Repository layer**

- Communicates with the database.
    
- Performs CRUD operations.
    
- Uses JPA/Hibernate or SQL depending on implementation.
    

### **Your actual contribution**

You can explain your CO₂ emissions API integration as a concrete contribution:

1. The invoice workflow required CO₂ emission information.
    
2. The application integrated with a third-party CO₂ emissions API.
    
3. The integration involved sending a request and handling the API response.
    
4. The returned information was used in the invoice workflow.
    

Only describe the exact request structure, response fields, error handling and implementation details you personally worked on.

### **Interview-ready answer**

I worked on the FACTS financial accounting and customer management application in the travel and tourism domain. The application uses a layered backend structure involving Controller, Service and Repository layers. The Controller handles incoming requests, the Service layer manages business logic, and the Repository layer handles database operations.

My work included debugging application issues and contributing to the integration of a third-party CO₂ emissions API into the invoice workflow. I also worked with Java, Spring and database-related operations.

## **22. OOP concepts with real-time examples**

Java has four major OOP principles.

### **1. Encapsulation**

Wrapping data and methods inside a class and restricting direct access to internal data.

```
class Employee {

    private double salary;

    public void setSalary(double salary) {
        if (salary > 0) {
            this.salary = salary;
        }
    }

    public double getSalary() {
        return salary;
    }
}
```

Real-world example: An employee's salary should not be changed directly without validation.

### **2. Inheritance**

One class acquires properties and methods of another class.

```
class Vehicle {
    void start() {
        System.out.println("Vehicle started");
    }
}

class Car extends Vehicle {
}
```

Real-world example: A Car inherits common vehicle behavior.

### **3. Polymorphism**

One interface or parent type can represent different implementations.

**Compile-time polymorphism – overloading**

```
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

**Runtime polymorphism – overriding**

```
class Payment {
    void pay() {
        System.out.println("Payment");
    }
}

class UpiPayment extends Payment {

    @Override
    void pay() {
        System.out.println("UPI payment");
    }
}
```

### **4. Abstraction**

Hiding implementation details and exposing essential functionality.

```
interface PaymentService {
    void processPayment();
}

class CardPayment implements PaymentService {

    @Override
    public void processPayment() {
        System.out.println("Processing card payment");
    }
}
```

Real-world example: A client calls `processPayment()` without needing to know the internal payment-processing implementation.

**Interview tip:** Be ready to explain why composition is often preferred over inheritance when you want to combine independent behaviors without creating a rigid class hierarchy.

## **23. ArrayList vs LinkedList**

|Feature|ArrayList|LinkedList|
|---|---|---|
|Internal structure|Dynamic array|Doubly linked list|
|Random access|O(1)|O(n)|
|Add at end|Amortized O(1)|O(1)|
|Insert/delete in middle|O(n) due to shifting|O(n) to locate; O(1) once positioned|
|Memory|Generally lower|Higher due to node links|
|Cache locality|Better|Usually poorer|

### **ArrayList example**

```
List<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

System.out.println(list.get(1));
```

### **LinkedList example**

```
LinkedList<Integer> list = new LinkedList<>();

list.add(10);
list.addFirst(5);
list.addLast(20);
```

### **When to use?**

- Use ArrayList for frequent indexed access and general-purpose list operations.
    
- Use LinkedList when you need deque operations at both ends and its linked-node behavior is useful.
    

**Interview-ready answer:**

ArrayList uses a dynamic array and provides O(1) indexed access. LinkedList uses a doubly linked list and requires O(n) time for indexed access. ArrayList is generally preferred for most application use cases because of better cache locality and lower memory overhead.

## **24. Checked vs Unchecked Exceptions**

|Checked exception|Unchecked exception|
|---|---|
|Checked at compile time|Occurs at runtime|
|Must be caught or declared|Not compulsory to catch or declare|
|Subclasses of Exception excluding RuntimeException|RuntimeException and its subclasses|
|Example: IOException|Example: NullPointerException|

### **Checked exception**

```
public void readFile() throws IOException {

    FileReader reader =
            new FileReader("data.txt");
}
```

### **Unchecked exception**

```
public void calculate() {

    int result = 10 / 0;
}
```

This causes `ArithmeticException`.

### **When to use?**

Use checked exceptions when callers are reasonably expected to recover from a condition and the API contract requires handling or declaration.

Use unchecked exceptions for programming errors and many application-level failures where forcing every caller to catch the exception would not be useful.

## **25. Multithreading and ExecutorService**

**Multithreading** allows multiple threads to execute tasks concurrently within a process.

Example:

```
ExecutorService executor =
        Executors.newFixedThreadPool(3);

for (int i = 1; i <= 5; i++) {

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

### **Why ExecutorService?**

Creating threads manually for every task is expensive and difficult to manage.

ExecutorService:

- Reuses threads.
    
- Manages task execution.
    
- Supports task submission.
    
- Provides shutdown operations.
    
- Supports Future results.
    

### **Important methods**

|Method|Purpose|
|---|---|
|`execute()`|Executes a Runnable|
|`submit()`|Submits task and returns Future|
|`shutdown()`|Stops accepting new tasks|
|`shutdownNow()`|Attempts to interrupt running tasks|
|`awaitTermination()`|Waits for termination|

### **Real-world Spring Boot usage**

For background processing:

```
@Service
public class ReportService {

    private final ExecutorService executor =
            Executors.newFixedThreadPool(5);

    public void generateReport() {

        executor.submit(() -> {
            System.out.println("Generating report...");
        });
    }
}
```

For an actual Spring application, prefer a managed executor configured as a Spring bean and shut down with the application lifecycle. Don't create unmanaged executors inside services.

## **26. Global Exception Handling using @RestControllerAdvice**

`@RestControllerAdvice` is used to handle exceptions globally across REST controllers.

Example:

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleException(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Something went wrong");
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleBadRequest(
            IllegalArgumentException ex) {

        return ResponseEntity
                .badRequest()
                .body(ex.getMessage());
    }
}
```

### **Why use it?**

Without global handling, every controller might implement similar try-catch blocks.

With `@RestControllerAdvice`:

- Centralized exception handling.
    
- Consistent API responses.
    
- Cleaner controller code.
    
- Easier maintenance.
    

In production, log the exception with a correlation ID and return a safe error response. Avoid exposing stack traces or internal details to clients.

## **27. Dependency Injection in Spring**

Dependency Injection is a design pattern where an object receives its dependencies from an external container rather than creating them itself.

### **Without Dependency Injection**

```
class EmployeeService {

    private EmployeeRepository repository =
            new EmployeeRepository();
}
```

This tightly couples the service to a concrete repository.

### **With Dependency Injection**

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

Spring creates and injects the dependency.

### **Types of Dependency Injection**

1. Constructor injection.
    
2. Setter injection.
    
3. Field injection.
    

**Recommended:** Constructor injection.

Advantages:

- Loose coupling.
    
- Easier unit testing.
    
- Clear dependencies.
    
- Supports immutable fields.
    
- Avoids reflection-based field injection.
    

## **28. REST API validation**

Validation ensures that incoming API data follows business and technical rules.

Spring Boot commonly uses Jakarta Bean Validation.

### **Example DTO**

```
import jakarta.validation.constraints.*;

public class EmployeeRequest {

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Invalid email")
    private String email;

    @NotNull(message = "Salary is required")
    @Positive(message = "Salary must be positive")
    private Double salary;

    // Getters and setters
}
```

### **Controller**

```
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    @PostMapping
    public ResponseEntity<String> createEmployee(
            @Valid @RequestBody EmployeeRequest request) {

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body("Employee created");
    }
}
```

### **Common validation annotations**

|Annotation|Purpose|
|---|---|
|`@NotNull`|Value cannot be null|
|`@NotBlank`|String cannot be null or blank|
|`@NotEmpty`|Collection/string cannot be empty|
|`@Size`|Restricts size|
|`@Email`|Validates email format|
|`@Min`|Minimum numeric value|
|`@Max`|Maximum numeric value|
|`@Positive`|Must be positive|
|`@Pattern`|Matches regular expression|

**Interview-ready answer:**

I use Bean Validation annotations on DTOs to validate incoming request data. In the controller, I use `@Valid` with `@RequestBody`. If validation fails, Spring raises a validation exception, which I can handle centrally using `@RestControllerAdvice` and return a meaningful 400 Bad Request response.

## **29. Feign Client vs RestTemplate vs WebClient**

|Feature|Feign Client|RestTemplate|WebClient|
|---|---|---|---|
|Programming style|Declarative|Imperative|Fluent/reactive|
|Blocking|Typically blocking|Blocking|Supports non-blocking|
|Configuration|Interface-based|Manual|Builder-based|
|Spring ecosystem|Spring Cloud OpenFeign|Spring Web|Spring WebFlux|
|Best fit|Declarative service calls|Existing synchronous code|Reactive/non-blocking HTTP|

### **Feign**

```
@FeignClient(name = "payment-service")
public interface PaymentClient {

    @GetMapping("/api/payments/{id}")
    Payment getPayment(@PathVariable("id") Long id);
}
```

### **RestTemplate**

```
Payment payment = restTemplate.getForObject(
    "http://localhost:8082/api/payments/101",
    Payment.class
);
```

### **WebClient**

```
WebClient webClient = WebClient.builder()
        .baseUrl("http://localhost:8082")
        .build();

Mono<Payment> payment = webClient.get()
        .uri("/api/payments/101")
        .retrieve()
        .bodyToMono(Payment.class);
```

### **When should you use each?**

- Feign: Simple declarative HTTP calls in Spring Cloud applications.
    
- RestTemplate: Existing synchronous applications; maintenance mode for new development.
    
- WebClient: Reactive and non-blocking HTTP workflows, or when its API is preferred.
    

Important: WebClient can also be used synchronously by blocking, but that loses its non-blocking advantages. Don't call `.block()` in a reactive event-loop workflow.

## **30. Circuit Breaker & Resilience4j**

**What is a Circuit Breaker?**

Circuit Breaker is a resilience pattern that prevents repeated calls to a failing downstream service.

Example:

Order Service calls Payment Service.

If Payment Service is unavailable, repeatedly calling it can consume threads and connections and worsen the outage.

Circuit Breaker temporarily stops calls.

### **Three states**

CLOSED

**Requests are allowed**

Failure rate is below the configured threshold.

OPEN

**Requests are blocked**

The failure threshold has been reached.

HALF-OPEN

**Limited test requests are allowed**

Checks whether the downstream service has recovered.

Healthy → CLOSED; failing → OPEN

### **Resilience4j example**

```
@Service
public class PaymentService {

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    public String makePayment() {

        return "Payment successful";
    }

    public String paymentFallback(Exception ex) {

        return "Payment service is temporarily unavailable";
    }
}
```

Configuration:

```
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
```

### **Other resilience patterns**

|Pattern|Purpose|
|---|---|
|Retry|Attempts a failed operation again|
|Circuit Breaker|Stops calls to failing services|
|Timeout|Limits waiting time|
|Bulkhead|Isolates resources|
|Rate Limiter|Restricts request rate|
|Fallback|Provides an alternative response|

**Important:** Don't blindly retry non-idempotent operations such as payment creation. Use idempotency keys and bounded retries with backoff.

## **31. API Gateway & Service Discovery**

### **API Gateway**

An API Gateway acts as a single entry point for clients accessing multiple microservices.

Responsibilities can include:

- Request routing.
    
- Authentication.
    
- Rate limiting.
    
- Logging.
    
- Load balancing integration.
    
- Request/response filtering.
    

Example:

```
Client
  |
API Gateway
  |
  |---- User Service
  |
  |---- Order Service
  |
  |---- Payment Service
```

### **Service Discovery**

Service Discovery helps services find the network locations of other services dynamically.

For example, the Order Service needs to call the Payment Service.

Instead of hardcoding:

```
http://192.168.1.10:8082
```

It can use a service name:

```
http://payment-service
```

A service registry maintains service instances and their locations.

### **Common technologies**

- Eureka.
    
- Consul.
    
- Kubernetes service discovery.
    
- Spring Cloud Gateway.
    

### **Interview-ready answer**

API Gateway provides a single entry point for client requests and handles routing and cross-cutting concerns. Service Discovery allows microservices to locate each other dynamically instead of depending on hardcoded IP addresses. Eureka and Kubernetes service discovery are common examples.

## **32. Inter-service communication**

Microservices communicate using synchronous or asynchronous communication.

### **1. Synchronous communication**

Examples:

- REST API.
    
- WebClient.
    
- Feign Client.
    
- gRPC.
    

Flow:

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

The caller waits for a response.

### **2. Asynchronous communication**

Examples:

- Kafka.
    
- RabbitMQ.
    

Flow:

```
Order Service
     |
     v
Message Broker
     |
     v
Payment Service
```

The producer sends a message without waiting for the consumer to complete the business operation.

### **Comparison**

|Synchronous|Asynchronous|
|---|---|
|Caller waits|Caller does not need to wait|
|Immediate response|Eventual processing|
|REST, gRPC|Kafka, RabbitMQ|
|Direct dependency|More decoupled|
|Timeout risk|Delivery/retry complexity|

**Interview-ready answer:**

For immediate request-response operations, I would use REST or Feign. For background workflows, event-driven processing and loose coupling, I would consider Kafka or RabbitMQ. The choice depends on latency requirements, consistency, reliability and business workflow.

## **33. Handling failures between microservices**

Distributed systems can fail for several reasons:

- Downstream service unavailable.
    
- Network timeout.
    
- Connection refused.
    
- Database failure.
    
- Message processing failure.
    
- Invalid response.
    
- Duplicate messages.
    

### **How to handle failures?**

**1. Set timeouts**

Never wait indefinitely for a downstream service.

**2. Use bounded retries**

Retry temporary failures using exponential backoff and jitter.

**3. Use Circuit Breaker**

Stop repeatedly calling a failing service.

**4. Use fallback**

Provide an alternative response when possible.

**5. Use message brokers**

For asynchronous operations, durable messaging can help decouple services.

**6. Implement idempotency**

Ensure repeated requests or messages don't perform the same business operation multiple times.

**7. Use Dead Letter Queues**

Messages that repeatedly fail can be moved to a DLQ for investigation.

**8. Monitor and log**

Use centralized logs, metrics and distributed tracing.

### **Real-world example**

Suppose Order Service sends a payment request, but Payment Service is unavailable.

A reasonable approach:

1. Set a timeout.
    
2. Apply bounded retries for transient failures.
    
3. Use circuit breaker to prevent repeated calls during an outage.
    
4. Keep the order in a suitable pending state.
    
5. Retry or reconcile the payment through a controlled workflow.
    
6. Use an idempotency key to prevent duplicate charges.
    

**Interview-ready answer:**

I would handle inter-service failures using timeouts, bounded retries with exponential backoff, circuit breakers and bulkheads. For asynchronous communication, I would use retry mechanisms and dead-letter queues. I would also implement idempotency, proper logging and distributed tracing to ensure that failures can be detected and recovered safely.

# **Part 5: SQL**

## **34. SQL Joins**

Joins combine rows from multiple tables using related columns.

Suppose we have two tables:

**Employee**

|id|name|department_id|
|---|---|---|
|1|Amit|101|
|2|Rahul|102|
|3|Priya|103|
|4|Sneha|NULL|

**Department**

|id|department_name|
|---|---|
|101|IT|
|102|HR|
|103|Finance|
|104|Marketing|

### **1. INNER JOIN**

Returns only matching records.

```
SELECT e.name, d.department_name
FROM Employee e
INNER JOIN Department d
ON e.department_id = d.id;
```

### **2. LEFT JOIN**

Returns all records from the left table and matching records from the right table.

```
SELECT e.name, d.department_name
FROM Employee e
LEFT JOIN Department d
ON e.department_id = d.id;
```

Sneha will appear with a NULL department name.

### **3. RIGHT JOIN**

Returns all records from the right table and matching records from the left table.

```
SELECT e.name, d.department_name
FROM Employee e
RIGHT JOIN Department d
ON e.department_id = d.id;
```

Marketing will appear with NULL employee details.

### **4. FULL OUTER JOIN**

Returns matching and non-matching rows from both tables.

```
SELECT e.name, d.department_name
FROM Employee e
FULL OUTER JOIN Department d
ON e.department_id = d.id;
```

MySQL does not directly support `FULL OUTER JOIN`; it can be emulated with `UNION` of left and right joins.

### **Join comparison**

|Join|Result|
|---|---|
|INNER JOIN|Matching rows|
|LEFT JOIN|All left + matching right|
|RIGHT JOIN|All right + matching left|
|FULL OUTER JOIN|All rows from both sides|
|CROSS JOIN|Cartesian product|

## **35. Find the second-highest salary**

This is a very common SQL interview question.

Suppose the Employee table contains:

|id|name|salary|
|---|---|---|
|1|Amit|50000|
|2|Rahul|70000|
|3|Priya|90000|
|4|Sneha|70000|
|5|John|60000|

### **Approach 1: Subquery with MAX()**

```
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

Output:

```
70000
```

Why?

1. Inner query finds the highest salary: 90000.
    
2. Outer query considers salaries less than 90000.
    
3. `MAX()` finds the next-highest distinct salary: 70000.
    

### **Approach 2: Using DISTINCT and LIMIT**

For MySQL and PostgreSQL:

```
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

### **Approach 3: Using DENSE_RANK()**

```
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM Employee
) ranked
WHERE salary_rank = 2;
```

This returns all employees with the second-highest distinct salary if you select their other columns too:

```
SELECT id, name, salary
FROM (
    SELECT id,
           name,
           salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM Employee
) ranked
WHERE salary_rank = 2;
```

### **ROW_NUMBER vs RANK vs DENSE_RANK**

|Function|Behavior|
|---|---|
|ROW_NUMBER()|Assigns unique sequential numbers|
|RANK()|Ties share rank, next rank is skipped|
|DENSE_RANK()|Ties share rank, no rank is skipped|

Example salaries: `90000, 70000, 70000, 60000`

|Salary|ROW_NUMBER (one possible ordering)|RANK|DENSE_RANK|
|---|---|---|---|
|90000|1|1|1|
|70000|2|2|2|
|70000|3|2|2|
|60000|4|4|3|

**Interview-ready answer:**

I can find the second-highest distinct salary using a subquery with MAX(), excluding the overall maximum salary. Alternatively, I can use DENSE_RANK() over salary in descending order and select records with rank 2. DENSE_RANK is useful when multiple employees have the same second-highest salary.