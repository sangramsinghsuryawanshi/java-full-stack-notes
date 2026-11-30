# **Part 1 – Core Java and JVM**

## **1. How does Garbage Collection work internally in Java?**

**Garbage Collection (GC)** is the JVM process of automatically identifying and removing objects from heap memory that are no longer reachable by the application.

The main purpose is to reclaim unused heap memory.

### **How does it work?**

Consider:

```
public class GarbageCollectionExample {

    public static void main(String[] args) {

        Employee emp1 = new Employee();

        Employee emp2 = new Employee();

        emp1 = null;

        emp2 = null;

        System.gc();
    }
}
```

Initially, two Employee objects are created in the heap.

When both references become null, neither object can be reached through those references.

They may become eligible for garbage collection.

Important: `System.gc()` only requests garbage collection. It does not guarantee that GC will run immediately.

### **Internal working**

**Heap Memory**

Objects are allocated here

**Identify GC Roots**

Thread stacks, static references, JNI references and other roots

**Mark Reachable Objects**

Trace references starting from GC roots

**Reclaim Unreachable Objects**

Collector-specific reclamation and compaction

The traditional conceptual phases are:

1. **Mark:** Identify reachable objects.
    
2. **Sweep:** Reclaim memory occupied by unreachable objects.
    
3. **Compact:** Move surviving objects together to reduce fragmentation, when supported by the collector.
    

Not every garbage collector uses exactly these phases in the same way.

### **Generational Garbage Collection**

Most traditional Java garbage collectors use the observation that many objects have short lifetimes.

The heap is commonly described using:

|Area|Purpose|
|---|---|
|Young Generation|Newly allocated objects|
|Eden|Most new objects are initially allocated here|
|Survivor spaces|Objects that survive young collections|
|Old Generation|Objects that survive long enough to be promoted|

[How Garbage Collection Works in Java | Uppalapati Naga Vimala posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/-3CxskRQ-gRMvCqkvaFHNccPpqewSYfeh89HAT0eeewdV5U60cCHSJ586__Jl5tKB4vhn0aQQH4S98EL-wBf8QzrbvDgZxiwetV5a5hhG_FtMTqX4Kktz48cHP5kZpvaT4oPaYJtCidcp6wwt_ndUxWkf2ds3NDNbeR-5GP__Ig?purpose=inline)

[linkedin.com](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7392491979718221825/?utm_source=chatgpt.com)

**Minor GC:** Traditionally refers to collection of the young generation.

**Major GC:** Often used to describe old-generation collection, although terminology varies between collectors.

**Full GC:** A broader collection that may involve the entire heap and additional work, depending on the collector.

### **Types of Garbage Collectors**

|Collector|Main purpose|
|---|---|
|Serial GC|Simple, single-threaded collection|
|Parallel GC|Focuses on throughput|
|G1 GC|Balanced throughput and pause-time goals|
|ZGC|Very low pause times|
|Shenandoah|Low-pause garbage collection|

For modern Java applications, G1 is the default collector in typical server configurations. Java 21 also supports Generational ZGC.

### **How do you investigate GC problems?**

Useful JVM options:

```
-Xms512m
-Xmx2g
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Useful diagnostic commands:

```
jcmd <pid> GC.heap_info
```

```
jcmd <pid> GC.class_histogram
```

```
jcmd <pid> JFR.start
```

For memory leaks, collect a heap dump and inspect it using Eclipse MAT.

**Interview-ready answer:**

Java Garbage Collection automatically manages heap memory. The JVM identifies reachable objects starting from GC roots. Objects that are no longer reachable become eligible for collection. Modern collectors use different strategies to reclaim memory, reduce fragmentation and minimize application pauses. I would investigate GC issues using GC logs, heap dumps and tools such as JFR and Eclipse MAT.

## **2. How does HashMap work internally?**

HashMap stores data in key-value pairs.

```
Map<Integer, String> map = new HashMap<>();

map.put(101, "Java");
map.put(102, "Spring");
```

### **Internal structure**

In Java 8+, HashMap uses:

- An array of buckets.
    
- Nodes containing hash, key, value and next reference.
    
- Linked lists for collisions.
    
- Red-black trees for sufficiently large collision buckets when the capacity requirements are met.
    

### **How does** `put()` **work?**

Suppose:

```
map.put(101, "Java");
```

The process:

1. Calls `hashCode()` on the key.
    
2. Spreads the hash bits.
    
3. Calculates the bucket index.
    
4. Checks whether the bucket is empty.
    
5. If empty, inserts a new node.
    
6. If occupied, compares the hash and key.
    
7. If the same key exists, replaces its value.
    
8. Otherwise, handles the collision using a linked list or tree bin.
    

Simplified index calculation:

```
index = (capacity - 1) & hash;
```

### **What happens when two keys have the same hash code?**

Suppose:

```
class Employee {

    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return 100;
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

All Employee keys have the same hash code.

HashMap puts them into the same bucket, then uses `equals()` to distinguish different keys.

### **Important internal values**

|Property|Value|
|---|---|
|Default initial capacity|16|
|Default load factor|0.75|
|Default resize threshold|12|
|Average insertion|O(1) expected|
|Average retrieval|O(1) expected|
|Tree-bin lookup|O(log n) under suitable conditions|

### **What happens during resizing?**

When the number of entries exceeds the threshold:

\[ \text{Threshold} = \text{Capacity} \times \text{Load Factor} \]

HashMap increases its capacity, typically doubling it, and redistributes existing entries into the new bucket array.

### **Important interview follow-up**

**Why should we override both** `equals()` **and** `hashCode()`**?**

Because equal objects must have the same hash code. If we override `equals()` without correctly overriding `hashCode()`, HashMap may not find logically equivalent keys as expected.

**Interview-ready answer:**

HashMap uses an array of buckets and calculates a bucket index from the key's hash code. When collisions occur, it uses equals() to distinguish keys in the same bucket. Java 8 introduced tree bins for sufficiently large collision buckets, improving worst-case lookup behavior. HashMap provides expected O(1) insertion and retrieval.

## **3. HashMap vs HashSet**

|Feature|HashMap|HashSet|
|---|---|---|
|Data structure|Hash table of key-value pairs|Set backed by HashMap|
|Stores|Key-value pairs|Unique elements|
|Duplicate keys/elements|Duplicate keys not allowed|Duplicate elements not allowed|
|Null|One null key and multiple null values|One null element|
|Thread-safe|No|No|
|Main operations|put(), get(), remove()|add(), contains(), remove()|

### **HashMap example**

```
Map<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Spring");

System.out.println(map.get(1));
```

### **HashSet example**

```
Set<String> technologies = new HashSet<>();

technologies.add("Java");
technologies.add("Spring");
technologies.add("Java");

System.out.println(technologies);
```

Output contains only one `"Java"`.

### **How does HashSet work internally?**

This is an important interview question.

HashSet internally uses a HashMap.

Conceptually:

```
private transient HashMap<E, Object> map;

private static final Object PRESENT = new Object();
```

When you write:

```
set.add("Java");
```

Internally, it is approximately:

```
map.put("Java", PRESENT);
```

The element becomes the key, and a dummy object becomes the value.

**Interview-ready answer:**

HashMap stores key-value pairs, whereas HashSet stores unique elements. Internally, HashSet uses a HashMap and stores its elements as keys with a common dummy value. Both use hashing and depend on equals() and hashCode().

## **4. Different types of Class Loaders in Java and how they work**

A ClassLoader loads Java class definitions into the JVM.

Java uses a class-loading mechanism to load classes when they are required.

### **Main ClassLoaders**

|ClassLoader|Responsibility|
|---|---|
|Bootstrap|Loads core Java classes|
|Platform|Loads platform modules and classes|
|Application/System|Loads application classes from the classpath or module path|

### **1. Bootstrap ClassLoader**

Loads core Java classes, such as classes from `java.lang`.

Examples:

```
String.class
Object.class
Integer.class
```

It is implemented in the JVM and is commonly represented by `null` when inspecting its parent through Java APIs.

### **2. Platform ClassLoader**

Loads platform classes that are not part of the bootstrap set.

### **3. Application ClassLoader**

Loads application classes from the classpath or module path.

For example:

```
ClassLoader loader =
        Employee.class.getClassLoader();

System.out.println(loader);
```

### **Parent Delegation Model**

Java generally uses parent delegation.

**Application ClassLoader**

**Platform ClassLoader**

**Bootstrap ClassLoader**

When a class needs to be loaded:

1. The requesting class loader checks whether the class is already loaded.
    
2. It delegates to its parent.
    
3. The parent delegates further up.
    
4. If the parent cannot find the class, the child tries to load it.
    

This helps protect core Java classes from being replaced by application classes with the same names.

### **Can we create our own ClassLoader?**

Yes. We can extend `ClassLoader` and customize class-loading behavior.

This is useful in:

- Application servers.
    
- Plugin architectures.
    
- Dynamic module loading.
    
- Specialized class-loading environments.
    

**Interview-ready answer:**

Java has Bootstrap, Platform and Application class loaders. They load core Java classes, platform classes and application classes respectively. Java generally follows parent delegation, where a class loader asks its parent to load a class before attempting to load it itself.

## **5. What is ClassNotFoundException and why does it occur?**

`ClassNotFoundException` is a checked exception that occurs when an application tries to load a class dynamically but the class cannot be found.

### **Example**

```
public class Main {

    public static void main(String[] args)
            throws ClassNotFoundException {

        Class.forName("com.example.Employee");
    }
}
```

If the class is not available to the relevant class loader, it throws `ClassNotFoundException`.

### **Common causes**

1. Required dependency is missing.
    
2. Incorrect fully qualified class name.
    
3. Classpath is configured incorrectly.
    
4. Dependency is available during compilation but missing at runtime.
    
5. Wrong class loader is being used.
    

### **How to fix it?**

- Check Maven dependencies.
    
- Check package and class name.
    
- Check runtime classpath.
    
- Check application deployment packaging.
    
- Check whether the dependency is excluded or marked with an inappropriate scope.
    

Useful Maven command:

```
mvn dependency:tree
```

### **ClassNotFoundException vs NoClassDefFoundError**

|ClassNotFoundException|NoClassDefFoundError|
|---|---|
|Checked exception|Error|
|Often occurs during explicit dynamic loading|JVM cannot find a class definition needed during normal execution|
|Example: Class.forName()|A previously available class is missing at runtime, or class initialization failed|

**Interview-ready answer:**

ClassNotFoundException occurs when Java dynamically loads a class but cannot locate it through the specified class loader. Common causes include missing dependencies, incorrect class names and classpath problems. I would check the Maven dependency tree and runtime packaging.

## **6. Why doesn't Java support multiple inheritance with classes?**

Java does not allow a class to extend multiple classes.

Example:

```
class A {
    void display() {
        System.out.println("A");
    }
}

class B {
    void display() {
        System.out.println("B");
    }
}

// Invalid Java:
// class C extends A, B {}
```

### **Why?**

One important reason is ambiguity, commonly illustrated by the Diamond Problem.

[🚫 Why doesn't Java Support Multiple Inheritance with Classes?](https://images.openai.com/static-rsc-4/DKByuSHm4_fbWLzheGJRxRBBcCwpWC6v5r4wojZo0g_ajra5wgXozf_3EXjNYfAUaelaGXXlHXcw2pUf-wb-3AfVBZqipBcvSZxddZw_WuNyMb5INUk_JED7my0hpo9wp5nNNh3p33HjzRzJUPtmMgeEqR0esMEA-51sYbwdbys?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/why-doesnt-java-support-multiple-inheritance-classes-aditya-upadhyay-xkt7c?utm_source=chatgpt.com)

Suppose:

- Class A defines `display()`.
    
- Class B extends A and overrides `display()`.
    
- Class C also extends A and overrides `display()`.
    
- Class D inherits from both B and C.
    

Which `display()` implementation should D use?

This creates ambiguity without an explicit conflict-resolution mechanism.

### **How does Java solve this?**

Java supports:

- Single inheritance with classes.
    
- Multiple inheritance of type through interfaces.
    

```
interface Printable {
    void print();
}

interface Showable {
    void show();
}

class Document implements Printable, Showable {

    public void print() {
        System.out.println("Printing");
    }

    public void show() {
        System.out.println("Showing");
    }
}
```

If two interfaces have conflicting default methods, the implementing class must resolve the conflict explicitly.

**Interview-ready answer:**

Java does not support multiple inheritance with classes mainly to avoid ambiguity and complexity associated with the diamond problem. Instead, Java supports implementing multiple interfaces, which provides multiple inheritance of type while requiring explicit resolution of conflicting default methods.

## **7. Abstract Class vs Interface**

|Feature|Abstract class|Interface|
|---|---|---|
|Declaration|`abstract class`|`interface`|
|Constructors|Yes|No|
|Instance fields|Yes|No|
|Abstract methods|Yes|Yes|
|Concrete methods|Yes|Yes|
|Static methods|Yes|Yes|
|Default methods|Not an interface feature|Yes|
|Multiple inheritance|A class extends one class|A class can implement multiple interfaces|

### **Abstract class example**

```
abstract class Vehicle {

    String brand;

    Vehicle(String brand) {
        this.brand = brand;
    }

    abstract void start();

    void displayBrand() {
        System.out.println(brand);
    }
}
```

### **Interface example**

```
interface Payment {

    void pay();

    default void printReceipt() {
        System.out.println("Receipt generated");
    }
}
```

### **When to use?**

Use an abstract class when related classes need to share state, constructors and common implementation.

Use an interface when you want to define a contract that different and potentially unrelated classes can implement.

**Interview-ready answer:**

An abstract class is useful when related classes share common state and behavior. An interface defines a contract that multiple classes can implement. A Java class can extend only one class but can implement multiple interfaces.

# **Part 2 – Spring Framework and Spring Boot**

## **8. What is Dependency Injection? How does it work internally in Spring?**

**Dependency Injection (DI)** is a design pattern in which an object receives its required dependencies from an external container instead of creating those dependencies itself.

Spring implements DI through its IoC container.

### **Without Dependency Injection**

```
class EmployeeService {

    private EmployeeRepository repository =
            new EmployeeRepository();
}
```

Here, `EmployeeService` creates its own repository. This creates tight coupling.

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

Spring creates the repository bean and injects it into EmployeeService.

### **How does Spring DI work internally?**

1. Spring starts the application.
    
2. It reads configuration classes and scans packages for components.
    
3. It discovers classes annotated with `@Component`, `@Service`, `@Repository`, `@Controller`, etc.
    
4. It registers bean definitions in the BeanFactory.
    
5. The ApplicationContext manages bean creation and lifecycle.
    
6. Spring resolves dependencies between beans.
    
7. It injects dependencies, invokes relevant lifecycle callbacks and makes beans available.
    

**Spring Application starts**

**Component scanning and configuration**

**Bean definitions registered**

**Beans created and dependencies injected**

**ApplicationContext manages beans**

### **How does Spring resolve dependencies?**

Suppose there are two implementations:

```
interface PaymentService {
    void pay();
}

@Service
class CardPaymentService implements PaymentService {

    public void pay() {
        System.out.println("Card payment");
    }
}

@Service
class UpiPaymentService implements PaymentService {

    public void pay() {
        System.out.println("UPI payment");
    }
}
```

Now this constructor has an ambiguity:

```
public OrderService(PaymentService paymentService) {
    this.paymentService = paymentService;
}
```

Spring finds two matching beans.

We can resolve it using `@Primary` or `@Qualifier`.

### **Three types of DI**

1. Constructor injection – recommended.
    
2. Setter injection.
    
3. Field injection.
    

**Interview-ready answer:**

Dependency Injection means an object receives its dependencies from the Spring container instead of creating them itself. Spring discovers components, registers bean definitions, creates bean instances and resolves dependencies using its IoC container. Constructor injection is preferred because it makes dependencies explicit, supports immutability and simplifies testing.

## **9. When do we get HTTP 429 and 403 status codes?**

These are different HTTP status codes with different meanings.

### **HTTP 429 – Too Many Requests**

This occurs when a client sends too many requests within a specified time period and exceeds a rate limit.

Example:

Suppose an API allows 100 requests per minute.

If a client sends 150 requests in one minute, the server may return:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

Meaning: The client should wait before retrying.

Common reasons:

- API rate limits exceeded.
    
- Too many login attempts.
    
- Excessive API requests.
    
- Abuse protection.
    

Possible solutions:

- Rate limiting.
    
- Request throttling.
    
- Exponential backoff.
    
- Respecting the `Retry-After` header.
    

### **HTTP 403 – Forbidden**

This occurs when the server understands the request but refuses to authorize access to the requested resource.

Example:

A normal USER tries to access an ADMIN-only endpoint.

```
@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/admin/reports")
public String getReports() {
    return "Admin reports";
}
```

If the user is authenticated but does not have the required role, access is denied.

### **401 vs 403 vs 429**

|Status|Meaning|Example|
|---|---|---|
|401|Authentication required or invalid|Expired JWT|
|403|Access forbidden|USER accessing ADMIN API|
|429|Too many requests|Rate limit exceeded|

**Interview-ready answer:**

HTTP 429 occurs when the client exceeds the server's configured rate limit. HTTP 403 occurs when the client is not permitted to access a resource, even though the request is understood. For example, an authenticated USER trying to access an ADMIN endpoint may receive 403.

## **10.** `@Primary` **vs** `@Qualifier` **in Spring**

Both annotations resolve ambiguity when multiple beans of the same type are available.

### `@Primary`

Marks one bean as the preferred default when Spring needs to select among multiple matching candidates.

```
interface NotificationService {
    void send();
}

@Service
@Primary
class EmailService implements NotificationService {

    public void send() {
        System.out.println("Email notification");
    }
}

@Service
class SmsService implements NotificationService {

    public void send() {
        System.out.println("SMS notification");
    }
}
```

Injection:

```
@Service
class NotificationManager {

    private final NotificationService service;

    public NotificationManager(NotificationService service) {
        this.service = service;
    }
}
```

Spring selects `EmailService` because it is marked `@Primary`.

### `@Qualifier`

Specifies exactly which bean should be injected.

```
@Service
class NotificationManager {

    private final NotificationService service;

    public NotificationManager(
            @Qualifier("smsService")
            NotificationService service) {

        this.service = service;
    }
}
```

Spring injects `SmsService`.

### **Comparison**

|@Primary|@Qualifier|
|---|---|
|Marks default bean|Selects a specific bean|
|Used when no more specific selection is made|Used at the injection point|
|One preferred candidate|Explicitly identifies a candidate|
|Useful for application-wide defaults|Useful for different dependencies needing different implementations|

**Interview-ready answer:**

`@Primary` tells Spring which bean should be preferred by default when multiple beans of the same type exist. `@Qualifier` explicitly selects a particular bean at the injection point. We can use both together, and the explicit qualifier determines the requested bean.

# **Part 3 – Angular Fundamentals**

These topics are from the frontend side. Since your primary target is Java backend development, understand the concepts and be able to explain a simple example rather than spending too much time on advanced Angular internals.

## **11. What is Lazy Loading in Angular?**

Lazy Loading is an Angular feature that loads a feature's code only when the user navigates to the corresponding route.

### **Without Lazy Loading**

Suppose an application has:

- Dashboard.
    
- Employee.
    
- Reports.
    
- Admin.
    

If everything is eagerly loaded, the initial application bundle may include code for all these features.

This can increase initial loading time.

### **With Lazy Loading**

The application loads only the code needed for the current route. Other feature code is loaded when the user navigates to those routes.

### **Example using Angular routes**

Modern Angular supports lazy loading standalone components:

```
import { Routes } from '@angular/router';

export const routes: Routes = [

  {
    path: 'dashboard',
    loadComponent: () =>
      import('./dashboard/dashboard.component')
        .then(m => m.DashboardComponent)
  },

  {
    path: 'employees',
    loadChildren: () =>
      import('./employees/employee.routes')
        .then(m => m.EMPLOYEE_ROUTES)
  }
];
```

### **Advantages**

- Reduces initial JavaScript bundle size.
    
- Improves initial loading performance.
    
- Loads feature code when required.
    
- Helps organize large applications.
    

### **Lazy Loading vs Eager Loading**

|Lazy Loading|Eager Loading|
|---|---|
|Loads code when required|Loads code during initial application loading|
|Can reduce initial bundle|May increase initial bundle|
|Useful for large features|Useful for small, commonly used features|

**Interview-ready answer:**

Lazy Loading means loading Angular feature code only when the user navigates to the corresponding route. It reduces the initial application bundle size and can improve startup performance. Angular supports this through `loadChildren` and `loadComponent`.

## **12. How do you create a Custom Pipe in Angular?**

A Pipe transforms data for display in an Angular template.

Angular provides built-in pipes such as:

- `uppercase`
    
- `lowercase`
    
- `date`
    
- `currency`
    
- `decimal`
    
- `json`
    

A custom pipe is used when we need our own transformation logic.

### **Example: Create a custom pipe**

Suppose we want to convert a name into uppercase.

```
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'customUppercase',
  standalone: true
})
export class CustomUppercasePipe implements PipeTransform {

  transform(value: string): string {

    if (!value) {
      return '';
    }

    return value.toUpperCase();
  }
}
```

### **Use the custom pipe**

```
import { Component } from '@angular/core';
import { CustomUppercasePipe } from './custom-uppercase.pipe';

@Component({
  selector: 'app-employee',
  standalone: true,
  imports: [CustomUppercasePipe],
  template: `
    <h2>{{ employeeName | customUppercase }}</h2>
  `
})
export class EmployeeComponent {

  employeeName = 'rahul';
}
```

Output:

```
RAHUL
```

### **Important points**

- `@Pipe` declares a custom pipe.
    
- `PipeTransform` defines the `transform()` method.
    
- `transform()` contains the conversion logic.
    
- The pipe can accept additional arguments.
    
- Pipes are pure by default, so Angular runs them when their input values or arguments change.
    

**Interview-ready answer:**

We create a custom Angular pipe using the `@Pipe` decorator and implement the `PipeTransform` interface. The transform method contains the logic for modifying the displayed value. We then import the pipe into the component and use it in the HTML template.

## **13. What is trackBy in Angular?**

`trackBy` is used with Angular's `NgFor` to help Angular identify list items by a unique identifier instead of treating each object reference as a completely different item.

This improves DOM reuse when a list is updated.

### **Without trackBy**

Suppose the backend returns employee records.

```
employees = [
  { id: 1, name: 'Amit' },
  { id: 2, name: 'Rahul' }
];
```

Later, the application receives a refreshed array containing new JavaScript object instances with the same employee IDs.

Angular may recreate more DOM elements than necessary because the object references have changed.

### **With trackBy**

```
trackByEmployeeId(index: number, employee: any): number {
  return employee.id;
}
```

Template using traditional `*ngFor`:

```
<div *ngFor="let employee of employees;
            trackBy: trackByEmployeeId">

  {{ employee.name }}

</div>
```

Angular can identify employees by their IDs and reuse existing DOM elements where appropriate.

### **Modern Angular alternative:** `@for`

Modern Angular supports built-in control flow:

```
@for (employee of employees; track employee.id) {
  <div>{{ employee.name }}</div>
}
```

### **Interview-ready answer**

`trackBy` helps Angular identify list items using a unique property such as an ID. When a list is refreshed, Angular can reuse existing DOM elements rather than unnecessarily recreating them. In modern Angular, the equivalent tracking mechanism is available through `track` in the `@for` block.

# **Part 4 – Java Concurrency and Java 8**

## **14. Runnable vs Callable – differences and use cases**

Both Runnable and Callable represent tasks that can be executed by threads or executor services.

### **Runnable**

Runnable does not return a result.

```
Runnable task = () -> {
    System.out.println("Task executing");
};
```

Its method is:

```
public void run();
```

### **Callable**

Callable can return a result and throw checked exceptions.

```
Callable<Integer> task = () -> {
    return 100 + 200;
};
```

Its method is:

```
V call() throws Exception;
```

### **Comparison**

|Runnable|Callable|
|---|---|
|Introduced before Java 8|Introduced in Java 5|
|`run()` method|`call()` method|
|No return value|Returns a value|
|Cannot declare checked exceptions from `run()`|Can throw checked exceptions|
|Can be submitted to ExecutorService|Can be submitted to ExecutorService|
|Can be used with Thread|Typically submitted to ExecutorService|

### **Runnable example with ExecutorService**

```
ExecutorService executor =
        Executors.newSingleThreadExecutor();

executor.submit(() -> {
    System.out.println("Runnable executed");
});

executor.shutdown();
```

### **Callable example**

```
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Callable<Integer> task = () -> 100 + 200;

Future<Integer> future = executor.submit(task);

try {
    Integer result = future.get();

    System.out.println(result);

} catch (Exception e) {
    e.printStackTrace();
} finally {
    executor.shutdown();
}
```

Output:

```
300
```

### **When to use?**

- Runnable: Background tasks that do not need to return a result.
    
- Callable: Tasks that need to calculate or retrieve a result.
    

**Interview-ready answer:**

Runnable represents a task that does not return a result, whereas Callable returns a result and can throw checked exceptions. When I need to execute a task and retrieve its result through Future, I use Callable with ExecutorService.

## **15. What is a Functional Interface and why was it introduced?**

A Functional Interface is an interface with exactly one abstract method.

It can have:

- One abstract method.
    
- Multiple default methods.
    
- Multiple static methods.
    
- Methods inherited from Object do not count toward the single abstract method requirement.
    

### **Example**

```
@FunctionalInterface
interface Calculator {

    int add(int a, int b);
}
```

Using a lambda:

```
public class Main {

    public static void main(String[] args) {

        Calculator calculator =
                (a, b) -> a + b;

        System.out.println(
                calculator.add(10, 20)
        );
    }
}
```

Output:

```
30
```

### **Why was it introduced?**

Functional interfaces provide the target types for lambda expressions and method references.

They support functional programming in Java 8 and reduce boilerplate code.

### **Important built-in functional interfaces**

|Interface|Method|Purpose|
|---|---|---|
|Predicate|`test()`|Tests a condition|
|Function|`apply()`|Transforms data|
|Consumer|`accept()`|Consumes data|
|Supplier|`get()`|Supplies data|
|BiFunction|`apply()`|Accepts two inputs and returns a result|

### **Example**

```
Predicate<Integer> isEven =
        number -> number % 2 == 0;

System.out.println(isEven.test(10));
```

Output:

```
true
```

**Interview-ready answer:**

A Functional Interface has exactly one abstract method. It was important for Java 8 because lambda expressions and method references need a functional interface as their target type. Examples include Predicate, Function, Consumer and Supplier.

## **16. Why were default and static methods introduced in Java 8?**

Before Java 8, adding a new abstract method to an existing interface could break all classes implementing that interface.

Default methods were introduced to allow interfaces to evolve while maintaining backward compatibility.

### **Default method**

```
interface Vehicle {

    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }
}
```

Implementing class:

```
class Car implements Vehicle {

    public void start() {
        System.out.println("Car started");
    }
}
```

The Car class receives the default implementation of `stop()` without implementing it itself.

### **Static method**

Interfaces can also contain static methods.

```
interface Calculator {

    static int add(int a, int b) {
        return a + b;
    }
}
```

Calling it:

```
int result = Calculator.add(10, 20);
```

### **Differences**

|Default method|Static method|
|---|---|
|Belongs to an implementing object's interface behavior|Belongs to the interface itself|
|Can be overridden|Cannot be overridden as an instance method|
|Called through an implementing object|Called using interface name|
|Supports interface evolution|Provides utility functionality|

### **Why were they introduced?**

- Default methods support backward-compatible interface evolution.
    
- Static methods allow related utility methods to live inside the interface.
    
- They helped Java add functional-style APIs without breaking existing implementations.
    

**Interview-ready answer:**

Default methods were introduced mainly to allow new behavior to be added to existing interfaces without forcing every implementing class to change. Static methods allow interfaces to contain utility methods that are called using the interface name.

## **17. Intermediate vs Terminal operations in Java Streams**

Stream operations are divided into two main categories.

### **Intermediate operations**

These transform or filter a stream and return another stream.

Examples:

- `filter()`
    
- `map()`
    
- `flatMap()`
    
- `distinct()`
    
- `sorted()`
    
- `limit()`
    
- `skip()`
    

### **Terminal operations**

These trigger stream processing and produce a result or side effect.

Examples:

- `collect()`
    
- `forEach()`
    
- `count()`
    
- `reduce()`
    
- `findFirst()`
    
- `anyMatch()`
    

### **Example**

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

Here:

- `filter()` is intermediate.
    
- `map()` is intermediate.
    
- `collect()` is terminal.
    

### **Important concept: Lazy evaluation**

Intermediate operations are lazy. They are not executed until a terminal operation is invoked.

Example:

```
Stream<Integer> stream = numbers.stream()
        .filter(n -> {
            System.out.println("Filtering " + n);
            return n > 20;
        });
```

At this point, the filter has not executed.

When we call:

```
stream.collect(Collectors.toList());
```

Processing starts.

**Interview-ready answer:**

Intermediate operations return another stream and are lazily evaluated. Terminal operations trigger the execution of the pipeline and produce a final result or side effect. For example, filter and map are intermediate operations, while collect and forEach are terminal operations.

## **18. Important features introduced in Java 11**

Java 11 was released in September 2018 and is an LTS release.

Important features include:

### **1. String methods**

`isBlank()`

```
String value = "   ";

System.out.println(value.isBlank()); // true
```

`strip()`

```
String value = "  Java  ";

System.out.println(value.strip()); // Java
```

`lines()`

```
String text = "Java\nSpring\nHibernate";

text.lines().forEach(System.out::println);
```

`repeat()`

```
System.out.println("Java ".repeat(3));
```

Output:

```
Java Java Java
```

### **2. New HTTP Client API**

Java 11 standardized the modern HTTP Client API.

```
HttpClient client = HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com"))
        .GET()
        .build();

HttpResponse<String> response =
        client.send(
            request,
            HttpResponse.BodyHandlers.ofString()
        );

System.out.println(response.body());
```

It supports:

- HTTP/1.1.
    
- HTTP/2.
    
- Synchronous requests.
    
- Asynchronous requests.
    

### **3. Local-variable syntax for lambda parameters**

```
(var a, var b) -> a + b;
```

This allows `var` in lambda parameter declarations, with type inference.

### **4. Files API improvements**

```
Path path = Path.of("data.txt");

String content = Files.readString(path);

System.out.println(content);
```

Also:

```
Files.writeString(path, "Hello Java 11");
```

### **5. Running a single source-file program**

You can execute a Java source file directly:

```
java HelloWorld.java
```

Without explicitly compiling it first using a separate `javac` command.

### **6. Nest-Based Access Control**

Java 11 introduced nest-based access control to support more natural access between related nested classes at the JVM level.

### **Interview-ready answer**

Java 11 introduced useful String methods such as isBlank, strip, lines and repeat. It standardized the HTTP Client API, added Files.readString and Files.writeString, enabled single-file source execution and introduced nest-based access control.

# **Part 5 – Java Stream Coding**

## **19. Given a list of employees, find the second-highest salary in each department**

This is an important medium-level Java 8 Streams question.

### **Problem statement**

Consider the following employees:

```
List<Employee> employees = Arrays.asList(

    new Employee(1, "Amit", "IT", 50000),
    new Employee(2, "Rahul", "IT", 80000),
    new Employee(3, "Priya", "IT", 70000),

    new Employee(4, "Sneha", "HR", 60000),
    new Employee(5, "John", "HR", 90000),
    new Employee(6, "Neha", "HR", 80000),

    new Employee(7, "Raj", "Finance", 40000),
    new Employee(8, "Kiran", "Finance", 60000)
);
```

Expected output:

```
IT       = 70000
HR       = 80000
Finance  = 40000
```

### **Approach 1: Using groupingBy, mapping, sorting and skip**

```
Map<String, Optional<Double>> result =
        employees.stream()

            .collect(Collectors.groupingBy(
                Employee::getDepartment,

                Collectors.mapping(
                    Employee::getSalary,

                    Collectors.collectingAndThen(
                        Collectors.toSet(),

                        salaries -> salaries.stream()
                            .sorted(Comparator.reverseOrder())
                            .skip(1)
                            .findFirst()
                    )
                )
            ));

result.forEach((department, salary) ->
        System.out.println(
            department + " = " + salary.orElse(null)
        )
);
```

### **Explanation**

1. `groupingBy()` groups employees department-wise.
    
2. `mapping()` extracts their salaries.
    
3. `toSet()` removes duplicate salaries.
    
4. `sorted()` sorts salaries in descending order.
    
5. `skip(1)` skips the highest salary.
    
6. `findFirst()` retrieves the second-highest salary.
    

**Why use** `toSet()`**?**

Because the question asks for the second-highest distinct salary.

For example:

```
90000, 80000, 80000, 70000
```

The second-highest distinct salary is 80000, not 80000's duplicate position or 70000.

### **Approach 2: Using a simpler grouping and processing approach**

This is sometimes easier to explain during an interview.

```
Map<String, Optional<Double>> result =
        employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment,

                Collectors.collectingAndThen(
                    Collectors.toList(),

                    list -> list.stream()
                        .map(Employee::getSalary)
                        .distinct()
                        .sorted(Comparator.reverseOrder())
                        .skip(1)
                        .findFirst()
                )
            ));
```

### **What if the interviewer asks for the actual employee instead of the salary?**

Then we should return all employees who have the second-highest distinct salary in their department.

One readable solution:

```
Map<String, List<Employee>> result =
        employees.stream()
            .collect(Collectors.groupingBy(
                Employee::getDepartment
            ));

result.forEach((department, departmentEmployees) -> {

    Optional<Double> secondHighest =
            departmentEmployees.stream()
                .map(Employee::getSalary)
                .distinct()
                .sorted(Comparator.reverseOrder())
                .skip(1)
                .findFirst();

    List<Employee> matchingEmployees =
            secondHighest.map(salary ->
                departmentEmployees.stream()
                    .filter(e -> e.getSalary() == salary)
                    .collect(Collectors.toList())
            ).orElse(Collections.emptyList());

    System.out.println(
        department + " = " + matchingEmployees
    );
});
```

For real financial or payroll calculations, prefer `BigDecimal` over `double` for salary values. If using `BigDecimal`, compare with `compareTo()` rather than relying on `equals()` because `equals()` also considers scale.

### **Complexity**

For each department with \(m\) employees:

- Grouping: expected O(n) overall.
    
- Sorting each department's distinct salaries: O(m log m).
    
- Additional space: O(n).
    

**Interview-ready answer:**

I would first group employees by department using groupingBy. Then I would extract salaries, remove duplicate values using distinct, sort in descending order, skip the highest salary and retrieve the next value using findFirst. This gives the second-highest distinct salary department-wise.

# **Part 6 – Spring Transactions**

## **20. Explain** `@Transactional` **and how it works internally**

`@Transactional` is a Spring annotation used to manage database transaction boundaries.

A transaction is a group of database operations treated as a single logical unit.

### **Example**

Suppose we transfer ₹1,000 from Account A to Account B.

Two operations must happen:

1. Debit ₹1,000 from Account A.
    
2. Credit ₹1,000 to Account B.
    

If the debit succeeds but the credit fails, we don't want the database to retain a partially completed transfer.

### **Example using Spring Boot**

```
@Service
public class TransferService {

    private final AccountRepository accountRepository;

    public TransferService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Transactional
    public void transfer(Long fromId, Long toId,
                         BigDecimal amount) {

        Account from = accountRepository.findById(fromId)
                .orElseThrow();

        Account to = accountRepository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance().subtract(amount));

        to.setBalance(to.getBalance().add(amount));

        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

The transaction manager manages the database transaction around the method.

### **How does** `@Transactional` **work internally?**

Spring generally uses AOP proxies to provide declarative transaction management.

**Controller calls Service**

**Spring AOP Proxy**

Intercepts the method invocation

**Transaction Manager**

Begins or joins a transaction

**Target Service Method**

Executes database operations

**Commit**

Successful completion

**Rollback**

Rollback-triggering failure

The simplified process:

1. The caller invokes the Spring bean through its proxy.
    
2. The transaction interceptor reads the transaction attributes.
    
3. The transaction manager starts a transaction or joins an existing one.
    
4. The target method executes.
    
5. If it completes successfully, the transaction is committed.
    
6. If a rollback-triggering exception occurs, the transaction is rolled back.
    

### **Default rollback behavior**

By default, Spring rolls back for:

- `RuntimeException`.
    
- `Error`.
    

It does not automatically roll back for checked exceptions.

Example:

```
@Transactional(rollbackFor = Exception.class)
public void processPayment() throws Exception {

    // Database operations

    throw new Exception("Payment failed");
}
```

Here, `rollbackFor` includes checked exceptions.

### **Important interview follow-up: Why might** `@Transactional` **not work?**

**1. Self-invocation**

```
@Service
public class EmployeeService {

    public void methodA() {
        methodB();
    }

    @Transactional
    public void methodB() {
        // Database operations
    }
}
```

If `methodA()` invokes `methodB()` on the same object using `this`, the call bypasses the Spring proxy. The transactional advice on `methodB()` will not be applied through the proxy.

**2. Private method**

Spring's standard proxy-based transaction management does not intercept private method calls as transactional entry points.

**3. Object not managed by Spring**

If you create the service using `new`, Spring's proxy and transaction management are bypassed.

**4. Incorrect transaction manager**

If multiple transaction managers exist, the wrong one may be selected.

### **Interview-ready answer**

`@Transactional` manages transaction boundaries in Spring. Internally, Spring generally uses an AOP proxy and a transaction interceptor. The interceptor starts or joins a transaction, executes the target method, and commits or rolls back based on the outcome and rollback rules. By default, unchecked exceptions and errors cause rollback, while checked exceptions do not.

## **21. Explain Transaction Propagation in Spring**

Transaction propagation defines how a method behaves when it is called within an existing transaction.

Spring provides several propagation types.

### **Main propagation types**

|Propagation|Behavior|
|---|---|
|REQUIRED|Joins existing transaction or creates a new one|
|REQUIRES_NEW|Suspends existing transaction and starts a new one|
|SUPPORTS|Joins existing transaction if available; otherwise executes without one|
|NOT_SUPPORTED|Suspends existing transaction and executes without one|
|MANDATORY|Requires an existing transaction|
|NEVER|Fails if an existing transaction is present|
|NESTED|Uses a nested transaction when supported, commonly through savepoints|

### **1. REQUIRED – Default**

```
@Transactional(propagation = Propagation.REQUIRED)
public void saveEmployee() {
    // Database operation
}
```

If a transaction exists, join it.

If no transaction exists, create a new one.

### **2. REQUIRES_NEW**

```
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void saveAuditLog() {
    // Independent transaction
}
```

Suspends the outer transaction and starts a separate transaction.

Example:

- Outer transaction saves employee.
    
- Inner transaction saves audit record.
    
- Inner transaction commits.
    
- Outer transaction later rolls back.
    

The audit record can remain committed because it belongs to the independent inner transaction.

### **3. SUPPORTS**

```
@Transactional(propagation = Propagation.SUPPORTS)
public void getEmployee() {
}
```

Uses an existing transaction if available. Otherwise, executes without a transaction.

### **4. MANDATORY**

```
@Transactional(propagation = Propagation.MANDATORY)
public void updateEmployee() {
}
```

Throws an exception if there is no existing transaction.

### **5. NEVER**

```
@Transactional(propagation = Propagation.NEVER)
public void process() {
}
```

Throws an exception if an existing transaction is present.

### **6. NOT_SUPPORTED**

```
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public void processReport() {
}
```

Suspends an existing transaction and runs without one.

### **7. NESTED**

```
@Transactional(propagation = Propagation.NESTED)
public void updateDetails() {
}
```

Can use a savepoint within an existing transaction, if supported by the transaction manager.

### **REQUIRED vs REQUIRES_NEW**

This is a very common interview question.

|REQUIRED|REQUIRES_NEW|
|---|---|
|Joins existing transaction|Suspends existing transaction|
|Creates transaction if none exists|Creates independent transaction|
|Participates in outer transaction|Has independent commit/rollback|
|Outer rollback affects shared transaction work|Inner commit can survive outer rollback|

### **Real-world example**

Suppose an employee creation operation also saves an audit record.

- If audit logging is business-critical and must succeed or fail with employee creation, `REQUIRED` may be appropriate.
    
- If the audit record must commit independently even when employee creation rolls back, `REQUIRES_NEW` may be appropriate.
    

However, independent transactions consume additional database connections and should be used carefully.

**Interview-ready answer:**

Transaction propagation defines how a method participates in an existing transaction. REQUIRED joins the current transaction or creates one if needed. REQUIRES_NEW suspends the existing transaction and starts an independent transaction. Other propagation types control whether a method requires, supports, suspends or rejects an existing transaction.

# **Part 7 – Understanding the Citi Karat Interview Format**

You mentioned that the Citi client interview was conducted through Karat and included a large program with bugs, followed by additional functionality.

This is an important clue about what to practice.

A Karat-style technical assessment can test your ability to work with unfamiliar code, understand requirements, debug defects and extend an existing implementation—not just write isolated DSA solutions.

## **22. How to approach a large debugging program**

Don't start changing code immediately.

Follow this sequence:

1. **Understand the existing code**
    
    Identify the entry point, classes, methods, dependencies and data flow.
    
2. **Understand expected behavior**
    
    Read the problem statement and determine what the program should do.
    
3. **Reproduce the bug**
    
    Run the program with the given input and observe the actual output.
    
4. **Find the root cause**
    
    Inspect conditions, loops, collection usage, null values, indexes and data transformations.
    
5. **Fix the smallest relevant part**
    
    Avoid unnecessary refactoring that can introduce new defects.
    
6. **Run regression tests**
    
    Check that existing functionality still works.
    
7. **Implement the new functionality**
    
    Understand the additional requirements, modify the design carefully and test edge cases.
    

## **23. Common bugs you should be able to identify**

| Bug category | Example |  
|---|---|  
| Null handling | Calling methods on null references |  
| Incorrect condition | Using `&&` instead of `||` |  
| Loop boundary | `i <= array.length` |  
| String comparison | Using `==` instead of `.equals()` |  
| Collection modification | Modifying a list while iterating |  
| HashMap key behavior | Incorrect `equals()`/`hashCode()` |  
| Duplicate handling | Forgetting to check existing values |  
| Sorting | Incorrect comparator |  
| Integer overflow | Using `int` for large calculations |  
| Concurrency | Race conditions and shared mutable state |  
| Exception handling | Swallowing exceptions |  
| Resource management | Not closing streams or database resources |

### **Example debugging question**

Find the bug:

```
public static int calculateTotal(List<Integer> numbers) {

    int total = 0;

    for (int i = 0; i <= numbers.size(); i++) {
        total += numbers.get(i);
    }

    return total;
}
```

**Bug:** The loop uses `i <= numbers.size()`.

The final iteration attempts to access an index equal to the list size, which is invalid.

Correct:

```
public static int calculateTotal(List<Integer> numbers) {

    int total = 0;

    for (int i = 0; i < numbers.size(); i++) {
        total += numbers.get(i);
    }

    return total;
}
```

### **Example: Additional functionality**

Suppose the original program calculates the total transaction amount for each account.

The interviewer then asks you to add functionality to find the highest transaction per account.

You should:

1. Understand the existing data model.
    
2. Reuse the existing account grouping logic if suitable.
    
3. Add the required calculation.
    
4. Preserve existing behavior.
    
5. Test empty input, duplicate accounts and negative amounts.
    

The important point is to extend existing code rather than unnecessarily rewrite the entire program.

# **Part 8 – What I recommend prioritizing for the next interview**

Considering your Java backend experience and your target roles, use this priority order:

**Priority 1 – Must be strong**

Highest priority

- HashMap internal working and collisions.
    
- Garbage Collection and JVM memory.
    
- Runnable vs Callable.
    
- Java 8 Streams and Functional Interfaces.
    
- Department-wise second-highest salary.
    
- `@Transactional` and propagation.
    
- Dependency Injection.
    
- Debugging large Java programs.
    

**Priority 2 – Spring and backend**

- `@Primary` vs `@Qualifier`.
    
- HTTP 401, 403 and 429.
    
- Abstract class vs interface.
    
- ClassLoaders and ClassNotFoundException.
    
- REST API error handling.
    
- Database transactions and exception handling.
    

**Priority 3 – Frontend awareness**

- Angular Lazy Loading.
    
- Custom Pipes.
    
- trackBy.
    
- Basic TypeScript and Angular component communication.
    

## **My recommendation for Karat-style preparation**

Don't prepare only by memorizing answers. Spend time reading, running and modifying unfamiliar Java programs.

For each coding problem, practice:

- Explaining the existing code.
    
- Identifying bugs.
    
- Correcting the implementation.
    
- Adding a new requirement.
    
- Testing edge cases.
    
- Explaining time and space complexity.
    

# **Practical mock debugging challenge**

Let's simulate the type of assessment you described.

**Problem: Employee Salary Processing**

The following program is supposed to calculate the highest salary in each department. It contains bugs.

Your task is to identify and fix them. Don't rewrite the program from scratch.

Debugging challenge – Medium

```

import java.util.*;

class Employee {
    private String name;
    private String department;
    private int salary;

    public Employee(String name, String department, int salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public int getSalary() {
        return salary;
    }
}

public class EmployeeProcessor {

    public static Map<String, Employee> highestSalaryByDepartment(
            List<Employee> employees) {

        Map<String, Employee> result = new HashMap<>();

        for (Employee employee : employees) {

            String department = employee.getDepartment();

            if (result.containsKey(department)) {

                Employee existing = result.get(department);

                if (employee.getSalary() < existing.getSalary()) {
                    result.put(department, employee);
                }

            } else {
                result.put(department, employee);
            }
        }

        return result;
    }

    public static void main(String[] args) {

        List<Employee> employees = Arrays.asList(
            new Employee("Amit", "IT", 50000),
            new Employee("Rahul", "IT", 80000),
            new Employee("Priya", "HR", 60000),
            new Employee("Sneha", "HR", 90000)
        );

        Map<String, Employee> result =
                highestSalaryByDepartment(employees);

        result.forEach((department, employee) ->
            System.out.println(
                department + " : " +
                employee.getName() + " : " +
                employee.getSalary()
            )
        );
    }
}
```

**Your tasks:**

1. Identify the bug.
    
2. Correct the code.
    
3. Explain why the bug occurred.
    
4. Explain the time complexity.
    
5. Additional requirement: Modify the program to return the second-highest distinct salary in each department.
    

Submit debugging solution