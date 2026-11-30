I'll use **Java 21** for examples and highlight important interview follow-ups. The examples are educational; where a question asks about your own project experience, I'll distinguish a design explanation from something you have actually implemented.

# **1. Core Java**

## **1. What is the difference between** `==` **and** `equals()` **in Java?**

|`==`|`.equals()`|
|---|---|
|Compares primitive values|Compares objects according to their equality implementation|
|For objects, compares references|For objects, checks logical equality if overridden|
|Cannot be overridden|Can be overridden|

Example:

```
public class Main {
    public static void main(String[] args) {

        String s1 = new String("Java");
        String s2 = new String("Java");

        System.out.println(s1 == s2);      // false
        System.out.println(s1.equals(s2)); // true
    }
}
```

**Why?**

- `s1` and `s2` refer to two different String objects.
    
- Both contain the same text.
    
- String overrides `equals()` to compare content.
    

For primitive types:

```
int a = 10;
int b = 10;

System.out.println(a == b); // true
```

**Important interview point:** When overriding `equals()` in a custom class, you should also override `hashCode()`. Equal objects must have equal hash codes, especially when using `HashMap` and `HashSet`.

## **2. Difference between String, StringBuilder and StringBuffer**

|Feature|String|StringBuilder|StringBuffer|
|---|---|---|---|
|Mutability|Immutable|Mutable|Mutable|
|Thread safety|Safe due to immutability|Not synchronized|Synchronized methods|
|Performance for repeated modifications|Less efficient|Usually fastest|Synchronization adds overhead|
|Introduced|Java 1.0|Java 1.5|Java 1.0|
|Typical usage|Fixed text|Single-threaded modification|Shared mutable text with synchronized access|

**String example:**

```
String name = "Java";
name.concat(" Developer");

System.out.println(name); // Java
```

String does not change. `concat()` creates another String.

**StringBuilder example:**

```
StringBuilder sb = new StringBuilder("Java");

sb.append(" Developer");

System.out.println(sb); // Java Developer
```

**StringBuffer example:**

```
StringBuffer buffer = new StringBuffer("Java");

buffer.append(" Developer");

System.out.println(buffer); // Java Developer
```

**Real-world example:**

Suppose you need to construct a SQL query dynamically using a loop.

```
StringBuilder query = new StringBuilder();

query.append("SELECT * FROM employees");

query.append(" WHERE department = 'IT'");
```

Use StringBuilder for ordinary local string construction.

**Interview answer:** String is immutable, while StringBuilder and StringBuffer are mutable. StringBuilder is generally preferred for repeated modifications in single-threaded code. StringBuffer provides synchronized methods for thread-safe access to its operations, although synchronization of the buffer alone does not make a larger multi-operation workflow automatically atomic.

## **3. Difference between** `final`**,** `finally` **and** `finalize()`

|Keyword/method|Purpose|
|---|---|
|`final`|Restricts modification, inheritance or overriding|
|`finally`|Block used for cleanup after try/catch processing|
|`finalize()`|Legacy garbage-collection-related callback, now deprecated for removal|

**final variable:**

```
final int age = 25;

// age = 30; // Compilation error
```

**final method:**

```
class Parent {

    final void display() {
        System.out.println("Hello");
    }
}
```

A child class cannot override this method.

**final class:**

```
final class Employee {
}
```

This class cannot be extended.

**finally example:**

```
try {
    int result = 10 / 2;
    System.out.println(result);
} catch (Exception e) {
    System.out.println(e.getMessage());
} finally {
    System.out.println("Cleanup code");
}
```

The `finally` block normally executes whether an exception occurs or not, except in unusual termination cases such as JVM termination.

**What about finalize()?**

```
@Override
protected void finalize() throws Throwable {
    System.out.println("Object cleanup");
}
```

Do not use this in modern Java.

- It is deprecated for removal.
    
- Its execution is not guaranteed.
    
- It is unsuitable for resource management.
    
- Prefer try-with-resources and `AutoCloseable`.
    

**Interview answer:** `final` restricts changes, `finally` is used for cleanup in exception handling, and `finalize()` is a deprecated legacy method associated with garbage collection. Modern Java applications should use try-with-resources instead of finalization.

## **4. Method overloading vs method overriding**

|Overloading|Overriding|
|---|---|
|Same method name, different parameters|Same method signature in child class|
|Usually in same class|Requires inheritance|
|Compile-time polymorphism|Runtime polymorphism|
|Return type can differ if parameter lists differ and the declaration is valid|Return type must be same or covariant|
|Static methods can be overloaded|Static methods are hidden, not overridden|

**Overloading:**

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

**Overriding:**

```
class Animal {

    void sound() {
        System.out.println("Animal sound");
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

**Interview answer:** Overloading provides compile-time polymorphism by defining methods with different parameters. Overriding provides runtime polymorphism by allowing a child class to provide its own implementation of an inherited instance method.

## **5. What are Functional Interfaces? Give examples from java.util.function.**

A Functional Interface is an interface with exactly one abstract method.

It can contain:

- Default methods.
    
- Static methods.
    
- Private methods.
    
- Methods inherited from `Object` do not count toward the single abstract method requirement.
    

We can mark it with `@FunctionalInterface`.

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

        Calculator calculator = (a, b) -> a + b;

        System.out.println(calculator.add(10, 20));
    }
}
```

### **Important functional interfaces**

|Interface|Abstract method|Purpose|
|---|---|---|
|Predicate|`test()`|Tests a condition|
|Function|`apply()`|Transforms input into output|
|Consumer|`accept()`|Consumes input, returns nothing|
|Supplier|`get()`|Supplies a value|
|BiFunction|`apply()`|Accepts two inputs and returns output|
|UnaryOperator|`apply()`|Input and output have the same type|
|BinaryOperator|`apply()`|Two inputs and same-type output|

**Predicate example:**

```
Predicate<Integer> isEven = n -> n % 2 == 0;

System.out.println(isEven.test(10)); // true
```

**Function example:**

```
Function<String, Integer> length = String::length;

System.out.println(length.apply("Java")); // 4
```

**Consumer example:**

```
Consumer<String> print = System.out::println;

print.accept("Hello Java");
```

**Supplier example:**

```
Supplier<Double> randomValue = Math::random;

System.out.println(randomValue.get());
```

**Interview answer:** A functional interface contains exactly one abstract method and can be implemented using lambda expressions or method references. Java provides Predicate, Function, Consumer and Supplier in `java.util.function`, which are widely used in Streams and functional programming.

## **6. What is the use of the volatile keyword?**

`volatile` is used in multithreading to provide visibility of changes to a variable across threads and establish memory-ordering guarantees.

Consider:

```
class SharedData {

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

Without volatile, one thread might continue seeing a stale cached value of `running`.

With volatile, reads and writes have the required visibility guarantees.

**Important:** Volatile does not make compound operations atomic.

```
volatile int count = 0;

count++; // Not atomic
```

`count++` involves reading, incrementing and writing. Concurrent threads can interfere.

For atomic increments, use:

```
AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
```

**Interview answer:** Volatile ensures visibility of a variable's updates across threads and provides memory-ordering guarantees. It does not provide mutual exclusion or make compound operations such as `count++` atomic.

## **7. Abstract class vs Interface (post Java 8)**

|Abstract Class|Interface|
|---|---|
|Can have abstract and concrete methods|Can have abstract, default, static and private methods|
|Can have instance variables|Fields are implicitly public, static and final|
|Can have constructors|Cannot have constructors|
|A class can extend only one class|A class can implement multiple interfaces|
|Can use different access modifiers for members|Abstract interface methods are public|

**Abstract class:**

```
abstract class Vehicle {

    abstract void start();

    void stop() {
        System.out.println("Vehicle stopped");
    }
}
```

**Interface with default method:**

```
interface Payment {

    void pay(double amount);

    default void printReceipt() {
        System.out.println("Receipt generated");
    }

    static void paymentInfo() {
        System.out.println("Payment interface");
    }
}
```

Implementation:

```
class UpiPayment implements Payment {

    @Override
    public void pay(double amount) {
        System.out.println("Paid: " + amount);
    }
}
```

**When to use which?**

- Abstract class: when related classes share state or common implementation.
    
- Interface: when defining a contract or capability that multiple unrelated classes can implement.
    

**Interview answer:** An abstract class is useful when we want to share state and common behavior among related classes. An interface defines a contract and supports multiple inheritance of type. Since Java 8, interfaces can also have default and static methods, and since Java 9 they can have private methods.

## **8. What are Java Streams? Explain map(), filter() and reduce().**

A Stream is a sequence of elements that supports functional-style operations to process data.

Streams were introduced in Java 8.

They do not store data themselves; they process data from sources such as collections and arrays.

### **filter()**

Filters elements based on a condition.

```
List<Integer> numbers =
        List.of(10, 15, 20, 25, 30);

List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .toList();

System.out.println(result); // [25, 30]
```

### **map()**

Transforms each element.

```
List<String> names =
        List.of("amit", "rahul", "priya");

List<String> result = names.stream()
        .map(String::toUpperCase)
        .toList();

System.out.println(result);
// [AMIT, RAHUL, PRIYA]
```

### **reduce()**

Combines elements into a single result.

```
List<Integer> numbers =
        List.of(10, 20, 30, 40);

int sum = numbers.stream()
        .reduce(0, Integer::sum);

System.out.println(sum); // 100
```

### **Combined example**

```
List<Integer> numbers =
        List.of(10, 15, 20, 25, 30);

int result = numbers.stream()
        .filter(n -> n > 15)
        .map(n -> n * 2)
        .reduce(0, Integer::sum);

System.out.println(result); // 150
```

Execution:

1. Filter values greater than 15: `[20, 25, 30]`
    
2. Multiply each by 2: `[40, 50, 60]`
    
3. Add all values: `150`
    

**Important interview points:**

- Intermediate operations: `filter()`, `map()`, `sorted()`, `distinct()`.
    
- Terminal operations: `collect()`, `toList()`, `reduce()`, `forEach()`, `count()`.
    
- Streams are generally lazy until a terminal operation executes.
    
- A Stream cannot normally be reused after a terminal operation.
    

# **2. OOP & Design Principles**

## **9. Explain the four pillars of OOP with real-world examples.**

The four pillars of Object-Oriented Programming are:

1. Encapsulation
    
2. Inheritance
    
3. Polymorphism
    
4. Abstraction
    

### **1. Encapsulation**

Encapsulation means wrapping data and methods together and restricting direct access to internal data.

Real-world example: A bank account. A user should not directly change the account balance. They should deposit or withdraw through controlled methods.

```
class BankAccount {

    private double balance;

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}
```

Here, `balance` is private and accessed through public methods.

### **2. Inheritance**

Inheritance allows one class to acquire properties and behaviors from another class.

Real-world example: A Car and Vehicle.

```
class Vehicle {

    void start() {
        System.out.println("Vehicle started");
    }
}

class Car extends Vehicle {

    void drive() {
        System.out.println("Car is driving");
    }
}
```

```
Car car = new Car();
car.start();
car.drive();
```

### **3. Polymorphism**

Polymorphism means one interface or parent type can represent different implementations.

Real-world example: Different payment methods.

```
interface Payment {
    void pay(double amount);
}

class UpiPayment implements Payment {

    public void pay(double amount) {
        System.out.println("UPI payment: " + amount);
    }
}

class CardPayment implements Payment {

    public void pay(double amount) {
        System.out.println("Card payment: " + amount);
    }
}
```

```
Payment payment = new UpiPayment();
payment.pay(1000);

payment = new CardPayment();
payment.pay(2000);
```

### **4. Abstraction**

Abstraction hides implementation details and exposes only necessary functionality.

Real-world example: When using an ATM, we select Withdraw. We do not need to understand the internal banking processing.

```
abstract class PaymentService {

    abstract void processPayment();
}

class OnlinePayment extends PaymentService {

    @Override
    void processPayment() {
        System.out.println("Processing online payment");
    }
}
```

**Interview answer:** Encapsulation protects data, inheritance enables code reuse, polymorphism allows different implementations through a common type, and abstraction hides implementation details while exposing essential functionality.

## **10. Composition vs Inheritance**

|Inheritance|Composition|
|---|---|
|Represents an IS-A relationship|Represents a HAS-A relationship|
|Uses `extends`|Uses object references|
|Creates a tighter class hierarchy|Allows flexible collaboration|
|Child inherits parent behavior|Class delegates work to another object|

**Inheritance example:**

```
class Vehicle {
    void start() {
        System.out.println("Starting vehicle");
    }
}

class Car extends Vehicle {
}
```

A Car IS-A Vehicle.

**Composition example:**

```
class Engine {

    void start() {
        System.out.println("Engine started");
    }
}

class Car {

    private final Engine engine;

    Car(Engine engine) {
        this.engine = engine;
    }

    void startCar() {
        engine.start();
    }
}
```

A Car HAS-A Engine.

**When should we prefer composition?**

Prefer composition when:

- You want flexible behavior.
    
- Classes should not inherit unnecessary methods.
    
- You want to replace implementations easily.
    
- You want to reduce tight coupling.
    

**Interview answer:** Inheritance represents an IS-A relationship, whereas composition represents a HAS-A relationship. I generally prefer composition when behavior can be delegated to separate objects because it provides flexibility and reduces tight coupling. Inheritance is appropriate when there is a genuine subtype relationship.

## **11. Explain Singleton design pattern and how to make it thread-safe.**

Singleton ensures that a class has only one instance within the intended scope and provides a way to access it.

Common use cases include configuration objects and shared application-level services.

### **Approach 1: Eager initialization**

```
class Singleton {

    private static final Singleton INSTANCE =
            new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```

Thread-safe because class initialization is handled by the JVM.

### **Approach 2: Double-checked locking**

```
class Singleton {

    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }

        return instance;
    }
}
```

Why `volatile`?

It ensures safe publication and prevents problematic reordering around instance initialization.

### **Approach 3: Static holder idiom**

```
class Singleton {

    private Singleton() {
    }

    private static class Holder {
        private static final Singleton INSTANCE =
                new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

This is a clean, lazy, thread-safe approach.

### **Approach 4: Enum Singleton**

```
enum Singleton {
    INSTANCE;

    public void show() {
        System.out.println("Singleton");
    }
}
```

Enum singletons provide strong protection against ordinary serialization and reflection-related singleton-breaking techniques.

**Important Spring Boot point:** Spring beans are singleton-scoped by default within an ApplicationContext. That means Spring normally creates one bean instance per bean definition per container. It does not automatically make the bean's mutable fields thread-safe.

**Interview answer:** Singleton ensures one instance of a class within its intended scope. We can implement it using eager initialization, static holder or enum. For double-checked locking, we need a volatile instance and synchronization to ensure thread safety.

## **12. What is Factory design pattern? Where have you used it in your project?**

Factory is a creational design pattern that centralizes object creation and hides the creation logic from the calling code.

Instead of directly creating objects everywhere, we use a factory to decide which implementation to return.

**Example: Payment factory**

```
interface Payment {
    void pay(double amount);
}

class UpiPayment implements Payment {

    public void pay(double amount) {
        System.out.println("UPI payment");
    }
}

class CardPayment implements Payment {

    public void pay(double amount) {
        System.out.println("Card payment");
    }
}
```

Factory:

```
class PaymentFactory {

    public static Payment getPayment(String type) {

        if ("UPI".equalsIgnoreCase(type)) {
            return new UpiPayment();
        }

        if ("CARD".equalsIgnoreCase(type)) {
            return new CardPayment();
        }

        throw new IllegalArgumentException(
                "Unsupported payment type"
        );
    }
}
```

Usage:

```
Payment payment = PaymentFactory.getPayment("UPI");

payment.pay(1000);
```

### **Where have you used it in your project?**

Don't claim a Factory implementation in your FACTS project unless you actually created one.

A truthful interview answer would be:

"I understand the Factory design pattern and how it can be used to create different implementations based on input or business requirements. I haven't independently implemented a dedicated Factory pattern in my professional project. However, I understand how it can be applied to scenarios such as selecting different invoice processing strategies or external API clients."

**Spring-related follow-up:** Spring's dependency injection container also manages bean creation. You can use `@Bean` methods and factory methods to control object creation, but that does not automatically mean you implemented the GoF Factory Method pattern.

## **13. Explain SOLID principles briefly.**

SOLID is a set of five object-oriented design principles that help create maintainable, flexible and testable software.

|Principle|Full form|Meaning|
|---|---|---|
|S|Single Responsibility|A class should have one primary reason to change|
|O|Open/Closed|Open for extension, closed for modification|
|L|Liskov Substitution|Subtypes should be usable wherever their base type is expected|
|I|Interface Segregation|Prefer smaller, focused interfaces|
|D|Dependency Inversion|Depend on abstractions rather than concrete implementations|

### **1. Single Responsibility Principle (SRP)**

A class should have one primary responsibility.

Bad example:

```
class EmployeeService {

    void saveEmployee() { }

    void generateReport() { }

    void sendEmail() { }
}
```

Better:

```
class EmployeeService {
    void saveEmployee() { }
}

class ReportService {
    void generateReport() { }
}

class EmailService {
    void sendEmail() { }
}
```

### **2. Open/Closed Principle (OCP)**

Extend behavior without repeatedly modifying existing code.

```
interface Discount {
    double apply(double amount);
}

class RegularDiscount implements Discount {
    public double apply(double amount) {
        return amount * 0.05;
    }
}

class PremiumDiscount implements Discount {
    public double apply(double amount) {
        return amount * 0.10;
    }
}
```

New discount types can be introduced through new implementations.

### **3. Liskov Substitution Principle (LSP)**

A subtype should be usable wherever its parent type is expected without breaking expected behavior.

For example, if a method expects a `Bird` that can fly, a `Penguin` should not be forced into that contract. A better design separates flying behavior into a `Flyable` interface.

### **4. Interface Segregation Principle (ISP)**

Do not force classes to implement methods they don't need.

Prefer smaller interfaces such as `Printable`, `Scannable` and `Faxable` rather than one large interface requiring every device to support every operation.

### **5. Dependency Inversion Principle (DIP)**

High-level modules should depend on abstractions rather than concrete implementations.

```
interface Notification {
    void send(String message);
}

class EmailNotification implements Notification {
    public void send(String message) {
        System.out.println("Email sent");
    }
}

class NotificationService {

    private final Notification notification;

    NotificationService(Notification notification) {
        this.notification = notification;
    }

    void notifyUser() {
        notification.send("Hello");
    }
}
```

**Interview answer:** SOLID consists of five principles: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation and Dependency Inversion. They help reduce coupling, improve maintainability and make code easier to test and extend.

# **3. Collections Framework**

## **14. Difference between ArrayList and LinkedList**

|Feature|ArrayList|LinkedList|
|---|---|---|
|Internal structure|Dynamic array|Doubly linked list|
|Random access|O(1)|O(n)|
|Search by index|O(1)|O(n)|
|Add at end|Amortized O(1)|O(1)|
|Insert/remove in middle|O(n), due to shifting|O(n) to locate position, then O(1) to relink|
|Memory|Generally less overhead|More overhead due to node references|

**ArrayList example:**

```
List<String> names = new ArrayList<>();

names.add("Amit");
names.add("Rahul");
names.add("Priya");

System.out.println(names.get(1));
```

**LinkedList example:**

```
LinkedList<String> names = new LinkedList<>();

names.add("Amit");
names.addFirst("Rahul");
names.addLast("Priya");

System.out.println(names);
```

### **When to use which?**

Use ArrayList when:

- Frequent reading by index.
    
- Iterating through elements.
    
- Most insertions are at the end.
    
- Memory efficiency matters.
    

Use LinkedList when:

- You need frequent insertion/removal at the beginning or end.
    
- You need deque operations.
    
- You already have a list iterator positioned at the required location.
    

**Interview answer:** ArrayList uses a dynamic array and provides fast random access. LinkedList uses a doubly linked list and provides efficient insertion or removal at a known node, but accessing an element by index takes linear time. In most ordinary application scenarios, ArrayList is the better default choice.

## **15. Difference between HashMap, LinkedHashMap and TreeMap**

|Feature|HashMap|LinkedHashMap|TreeMap|
|---|---|---|---|
|Ordering|No guaranteed iteration order|Insertion order by default|Sorted key order|
|Internal structure|Hash table|Hash table + linked entries|Red-Black tree|
|Average lookup|O(1)|O(1)|O(log n)|
|Null keys|One allowed|One allowed|Normally not allowed with natural ordering|
|Main usage|Fast lookup|Maintain insertion order|Sorted keys|

Example:

```
Map<Integer, String> hashMap = new HashMap<>();

Map<Integer, String> linkedHashMap =
        new LinkedHashMap<>();

Map<Integer, String> treeMap = new TreeMap<>();
```

```
hashMap.put(3, "C");
hashMap.put(1, "A");
hashMap.put(2, "B");

linkedHashMap.put(3, "C");
linkedHashMap.put(1, "A");
linkedHashMap.put(2, "B");

treeMap.put(3, "C");
treeMap.put(1, "A");
treeMap.put(2, "B");
```

Typical iteration:

- HashMap: no ordering guarantee.
    
- LinkedHashMap: 3, 1, 2.
    
- TreeMap: 1, 2, 3.
    

**Interview answer:** HashMap provides fast key-value lookup without guaranteed ordering. LinkedHashMap maintains insertion order by default. TreeMap stores keys in sorted order using a Red-Black tree.

## **16. How does HashMap work internally? What happens on collision?**

This is one of the most important Core Java interview questions.

A HashMap stores data as key-value pairs.

```
Map<Integer, String> map = new HashMap<>();

map.put(101, "Amit");
map.put(102, "Rahul");

System.out.println(map.get(101));
```

### **Internal working**

When we execute:

```
map.put(101, "Amit");
```

The simplified internal process is:

1. HashMap calculates the key's hash.
    
2. It uses the hash to calculate a bucket index.
    
3. It checks the bucket.
    
4. If empty, it inserts a node.
    
5. If occupied, it checks whether the existing key is equal.
    
6. If the key exists, it replaces the value; otherwise, it handles a collision.
    

### **What is a collision?**

A collision happens when two different keys map to the same bucket.

Example:

```
Bucket 0 -> null
Bucket 1 -> Key A -> Key B
Bucket 2 -> Key C
Bucket 3 -> null
```

In Java 8+, a bucket can contain:

- A linked list.
    
- A Red-Black tree when treeification conditions are met.
    

### **Collision handling**

Initially, colliding entries are stored in a linked list.

When a bucket becomes sufficiently large, HashMap may convert the bin into a Red-Black tree, provided the table capacity is sufficiently large.

Common implementation thresholds:

|Constant|Value|
|---|---|
|Default initial capacity|16|
|Default load factor|0.75|
|Treeify threshold|8|
|Minimum capacity for treeification|64|
|Untreeify threshold|6|

The treeification behavior is an implementation detail, not a general API guarantee.

### **What happens when capacity increases?**

When the number of entries crosses the resize threshold:

```
threshold = capacity × load factor
```

For default capacity:

```
16 × 0.75 = 12
```

HashMap resizes when the threshold is exceeded and redistributes entries into the larger table.

### **Importance of equals() and hashCode()**

When using custom objects as keys:

- Equal objects must have equal hash codes.
    
- `equals()` determines whether keys are logically equal.
    
- A mutable key can cause lookup problems if fields involved in `hashCode()` or `equals()` change after insertion.
    

**Interview answer:** HashMap uses hashing to determine the bucket for a key. If multiple keys map to the same bucket, a collision occurs. Java 8+ HashMap handles collisions using linked lists and can convert heavily populated bins into Red-Black trees under suitable conditions. It also resizes when its threshold is exceeded.

## **17. Difference between Fail-Fast and Fail-Safe iterators**

|Fail-Fast|Fail-Safe (informal term)|
|---|---|
|Detects structural modification during iteration|Often iterates over a snapshot or weakly consistent view|
|May throw `ConcurrentModificationException`|Usually does not throw it for concurrent modifications|
|Example: ArrayList iterator|Examples: CopyOnWriteArrayList iterator, ConcurrentHashMap iterators|
|Usually reflects the original collection directly|Behavior depends on the collection's concurrency design|

**Fail-Fast example:**

```
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

for (Integer number : numbers) {

    if (number == 20) {
        numbers.remove(number);
    }
}
```

This may throw `ConcurrentModificationException`.

Correct approach using iterator:

```
Iterator<Integer> iterator = numbers.iterator();

while (iterator.hasNext()) {

    Integer number = iterator.next();

    if (number == 20) {
        iterator.remove();
    }
}
```

**Concurrent collection example:**

```
CopyOnWriteArrayList<Integer> list =
        new CopyOnWriteArrayList<>();

list.add(10);
list.add(20);
list.add(30);

for (Integer number : list) {

    list.add(40);

    System.out.println(number);
}
```

Its iterator uses a snapshot, so it does not see the elements added after the iterator was created.

**Important:** "Fail-Safe" is an informal interview term, not a formal Java iterator contract. ConcurrentHashMap iterators are weakly consistent rather than snapshot-based.

## **18. Difference between Comparable and Comparator**

Both are used to define sorting logic.

|Comparable|Comparator|
|---|---|
|Natural ordering|Custom ordering|
|Implemented by the class being sorted|Separate comparator object|
|Uses `compareTo()`|Uses `compare()`|
|Generally one natural ordering|Multiple sorting strategies possible|

**Comparable example:**

```
class Employee implements Comparable<Employee> {

    private int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.id, other.id);
    }
}
```

```
Collections.sort(employees);
```

**Comparator example:**

```
Comparator<Employee> byName =
        (e1, e2) -> e1.getName()
                     .compareTo(e2.getName());
```

Or:

```
employees.sort(
    Comparator.comparing(Employee::getName)
);
```

Sorting by salary descending:

```
employees.sort(
    Comparator.comparing(Employee::getSalary).reversed()
);
```

**Interview answer:** Comparable defines the natural ordering inside a class using `compareTo()`. Comparator defines external or custom ordering using `compare()`. Comparator is more flexible when we need multiple sorting strategies.

# **4. Multithreading & Concurrency**

## **19. Difference between Thread class and Runnable interface**

|Thread|Runnable|
|---|---|
|Class|Functional interface|
|Extend `Thread`|Implement `Runnable`|
|Cannot extend another class simultaneously|Can extend another class|
|Combines task and thread representation|Separates task from execution|
|Less flexible|More flexible and reusable|

**Using Thread:**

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

**Using Runnable:**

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

**Lambda approach:**

```
Thread thread = new Thread(
    () -> System.out.println("Task running")
);

thread.start();
```

**Why prefer Runnable?**

It separates the work from the mechanism that executes it. The same task can be submitted to a thread, executor or thread pool.

**Interview answer:** Thread is a class representing a thread of execution, whereas Runnable represents a task to be executed. Runnable is generally preferred because it separates task logic from thread management and allows the class to extend another class.

## **20. Difference between synchronized method and synchronized block**

Both provide mutual exclusion using an intrinsic monitor lock.

|Synchronized Method|Synchronized Block|
|---|---|
|Locks the method's monitor|Locks a specified object's monitor|
|Instance method locks `this`|Can lock a selected object|
|Static synchronized method locks the Class object|Can use a selected class-level lock|
|Entire method is synchronized|Only the selected code section is synchronized|

**Synchronized method:**

```
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

**Synchronized block:**

```
class Counter {

    private int count = 0;

    public void increment() {

        synchronized (this) {
            count++;
        }
    }
}
```

Both examples protect the increment using the same instance monitor.

**Why use synchronized blocks?**

We can keep the critical section smaller and avoid locking unrelated operations.

**Static synchronized method:**

```
public static synchronized void display() {
    // Locks Counter.class
}
```

**Interview answer:** A synchronized method locks the method's associated monitor for its execution. A synchronized block allows us to specify the exact object to lock and limit synchronization to a smaller section of code.

## **21. Explain ExecutorService and thread pools. Why use them over creating raw threads?**

ExecutorService is part of Java's concurrency framework. It manages task execution and can reuse worker threads.

### **Without thread pool**

```
for (int i = 0; i < 100; i++) {

    Thread thread = new Thread(() -> {
        System.out.println(
            Thread.currentThread().getName()
        );
    });

    thread.start();
}
```

This creates many threads.

Problems:

- Thread creation overhead.
    
- Memory consumption.
    
- Scheduling overhead.
    
- Difficult lifecycle management.
    
- Too much concurrency can overwhelm the database or other dependencies.
    

### **With ExecutorService**

```
ExecutorService executor =
        Executors.newFixedThreadPool(5);

for (int i = 0; i < 10; i++) {

    executor.submit(() -> {
        System.out.println(
            Thread.currentThread().getName()
        );
    });
}

executor.shutdown();
```

Only five worker threads execute tasks concurrently; other tasks wait in the queue.

### **How does a thread pool work?**

**Submitted Tasks**

Task 1 · Task 2 · Task 3 · Task 4 · ...

**Task Queue**

Waiting tasks

**Worker** **1**

Thread

**Worker** **2**

Thread

**Worker** **3**

Thread

Workers execute tasks and become available for reuse.

### **Important ExecutorService methods**

|Method|Purpose|
|---|---|
|`execute()`|Executes Runnable|
|`submit()`|Submits task and returns Future|
|`shutdown()`|Stops accepting new tasks|
|`shutdownNow()`|Attempts to interrupt running tasks and returns queued tasks|
|`awaitTermination()`|Waits for termination|

**Production note:** `Executors.newFixedThreadPool()` uses an unbounded task queue. For production systems, a deliberately configured `ThreadPoolExecutor` with a bounded queue and rejection policy is often safer.

**Interview answer:** ExecutorService manages task execution using reusable worker threads. It reduces the overhead of repeatedly creating threads, provides task submission and lifecycle management, and allows us to control concurrency.

## **22. What is deadlock? How do you avoid it?**

Deadlock occurs when two or more threads wait indefinitely for locks held by each other.

**Example:**

```
public class DeadlockExample {

    private static final Object LOCK1 = new Object();
    private static final Object LOCK2 = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (LOCK1) {

                System.out.println("Thread 1 has LOCK1");

                synchronized (LOCK2) {
                    System.out.println("Thread 1 has LOCK2");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (LOCK2) {

                System.out.println("Thread 2 has LOCK2");

                synchronized (LOCK1) {
                    System.out.println("Thread 2 has LOCK1");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

Possible situation:

```
Thread 1 holds LOCK1 and waits for LOCK2.
Thread 2 holds LOCK2 and waits for LOCK1.
```

Neither can proceed.

### **Four necessary deadlock conditions**

1. Mutual exclusion.
    
2. Hold and wait.
    
3. No preemption.
    
4. Circular wait.
    

### **How to avoid deadlock?**

- Acquire locks in a consistent global order.
    
- Avoid unnecessary nested locks.
    
- Keep synchronized sections short.
    
- Avoid blocking network/database operations while holding locks.
    
- Use `ReentrantLock.tryLock()` with a timeout where appropriate.
    
- Reduce shared mutable state.
    

**Example of consistent ordering:**

Always acquire LOCK1 before LOCK2 in every thread.

**How to debug?**

```
jcmd <PID> Thread.print
```

Or:

```
jstack <PID>
```

Look for threads marked as deadlocked and inspect the locks they hold and are waiting for.

**Interview answer:** Deadlock occurs when threads wait for each other's locks indefinitely. We can avoid it by acquiring locks in a consistent order, reducing nested synchronization, keeping critical sections short and using timed lock acquisition when appropriate.

## **23. Explain CompletableFuture and how it is used for asynchronous programming.**

CompletableFuture is a Java concurrency API used to execute asynchronous operations and compose their results.

It is useful when we need to execute independent tasks without blocking the calling thread while they run.

### **Basic example**

```
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "Hello Java";
        });

future.thenAccept(System.out::println);

future.join();
```

### **Important methods**

|Method|Purpose|
|---|---|
|`supplyAsync()`|Runs a task and returns a value|
|`runAsync()`|Runs a task without returning a value|
|`thenApply()`|Transforms the result|
|`thenAccept()`|Consumes the result|
|`thenCompose()`|Chains another asynchronous operation|
|`thenCombine()`|Combines two independent futures|
|`exceptionally()`|Provides recovery for an exception|
|`handle()`|Handles success or failure|
|`allOf()`|Waits for multiple futures|
|`join()`|Gets result, throwing unchecked CompletionException on failure|

### **Real-world example: Fetching two independent services**

Suppose an API needs employee details and department details.

```
CompletableFuture<String> employeeFuture =
        CompletableFuture.supplyAsync(
            () -> "Employee Details"
        );

CompletableFuture<String> departmentFuture =
        CompletableFuture.supplyAsync(
            () -> "Department Details"
        );

CompletableFuture<String> result =
        employeeFuture.thenCombine(
            departmentFuture,
            (employee, department) ->
                employee + " | " + department
        );

System.out.println(result.join());
```

The two independent tasks can run concurrently.

### **Exception handling**

```
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            if (true) {
                throw new RuntimeException("Service failed");
            }

            return "Success";
        }).exceptionally(ex -> {
            return "Fallback response";
        });

System.out.println(future.join());
```

### **Important production points**

- Default async methods commonly use the common ForkJoinPool.
    
- Use a custom Executor for workloads needing isolated resource management.
    
- Avoid blocking operations on inappropriate shared pools.
    
- Configure timeouts and exception handling.
    
- Do not create unlimited asynchronous tasks.
    

**Interview answer:** CompletableFuture allows us to execute tasks asynchronously and compose their results using methods such as `thenApply`, `thenCompose` and `thenCombine`. It is useful when multiple independent operations, such as calls to different services, can execute concurrently.

# **5. Exception Handling**

## **24. Difference between checked and unchecked exceptions**

|Checked Exception|Unchecked Exception|
|---|---|
|Checked at compile time|Not checked at compile time|
|Must be caught or declared|Catching or declaring is optional|
|Subclasses of Exception excluding RuntimeException|RuntimeException and its subclasses|
|Often represents recoverable external conditions|Often represents programming errors or invalid runtime states|

**Checked exception example:**

```
import java.io.FileReader;
import java.io.IOException;

public class Main {

    public static void main(String[] args) {

        try {
            FileReader reader =
                    new FileReader("test.txt");

            reader.close();

        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

**Unchecked exception example:**

```
public class Main {

    public static void main(String[] args) {

        int result = 10 / 0;
    }
}
```

This causes `ArithmeticException`.

### **Common examples**

|Checked|Unchecked|
|---|---|
|IOException|NullPointerException|
|SQLException|ArithmeticException|
|ClassNotFoundException|ArrayIndexOutOfBoundsException|
|FileNotFoundException|IllegalArgumentException|

**Spring Boot interview connection:** Spring's default `@Transactional` rollback behavior rolls back for unchecked exceptions and Errors, but not checked exceptions unless configured with `rollbackFor`.

**Interview answer:** Checked exceptions are verified by the compiler and must be caught or declared. Unchecked exceptions occur at runtime and do not require mandatory handling. IOException is an example of a checked exception, while NullPointerException is unchecked.

## **25. Can we have a try block without a catch block? Explain try-with-resources.**

**Yes.** A try block can exist without a catch block if it has a `finally` block, or if it is a try-with-resources statement.

### **Try with finally**

```
try {
    System.out.println("Executing");
} finally {
    System.out.println("Cleanup");
}
```

### **Try-with-resources**

Try-with-resources automatically closes resources that implement `AutoCloseable`.

Example:

```
try (BufferedReader reader =
         new BufferedReader(
             new FileReader("test.txt")
         )) {

    System.out.println(reader.readLine());

} catch (IOException e) {
    System.out.println(e.getMessage());
}
```

The reader is automatically closed when the try block finishes, whether normally or exceptionally.

### **Multiple resources**

```
try (
    FileInputStream input =
        new FileInputStream("input.txt");

    FileOutputStream output =
        new FileOutputStream("output.txt")
) {
    input.transferTo(output);
}
```

Resources are closed in reverse order of initialization.

**Why use it?**

- Prevents resource leaks.
    
- Reduces manual cleanup code.
    
- Works with `AutoCloseable` resources.
    
- Makes exception handling easier.
    

**Interview answer:** Yes, try can exist without catch when it has finally, or when using try-with-resources. Try-with-resources automatically closes resources implementing AutoCloseable, such as file readers, streams and JDBC resources.

# **6. Spring & Spring Boot**

## **26. Explain Dependency Injection and Inversion of Control in Spring.**

### **Inversion of Control (IoC)**

IoC means the framework controls object creation, dependency management and lifecycle instead of the developer manually managing all objects.

Without Spring:

```
EmployeeRepository repository =
        new EmployeeRepository();

EmployeeService service =
        new EmployeeService(repository);
```

With Spring:

```
@Repository
public class EmployeeRepository {
}
```

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

Spring creates and manages these objects as beans.

### **Dependency Injection (DI)**

DI is the mechanism through which Spring provides the required dependencies to an object.

**Relationship:**

- IoC is the principle.
    
- DI is a way of implementing IoC.
    

### **Types of Dependency Injection**

1. Constructor injection.
    
2. Setter injection.
    
3. Field injection.
    

**Preferred approach: Constructor Injection**

```
@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
```

Benefits:

- Loose coupling.
    
- Easy unit testing.
    
- Immutable dependencies using `final`.
    
- Required dependencies are explicit.
    

**Interview answer:** IoC means Spring manages the creation and lifecycle of objects. Dependency Injection is the process by which Spring provides dependencies to those objects. I prefer constructor injection because it improves testability, maintainability and immutability.

## **27. Difference between** `@Component`**,** `@Service`**,** `@Repository` **and** `@Controller`

All four are Spring stereotype annotations used to register classes as Spring-managed beans.

|Annotation|Layer|Purpose|
|---|---|---|
|`@Component`|General|Generic Spring-managed component|
|`@Service`|Service|Business logic|
|`@Repository`|Persistence|Database access|
|`@Controller`|Presentation|Handles web requests and MVC views|

### **@Component**

```
@Component
public class EmailUtility {

    public void sendEmail() {
        System.out.println("Email sent");
    }
}
```

Used for general-purpose components.

### **@Service**

```
@Service
public class EmployeeService {

    public void createEmployee() {
        // Business logic
    }
}
```

Used for business logic.

### **@Repository**

```
@Repository
public class EmployeeRepository {

    public void saveEmployee() {
        // Database operations
    }
}
```

Used for persistence logic. It also supports persistence exception translation into Spring's `DataAccessException` hierarchy when the relevant infrastructure is configured.

### **@Controller**

```
@Controller
public class HomeController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

Used in Spring MVC to handle web requests and return views.

For REST APIs, use:

```
@RestController
public class EmployeeController {

    @GetMapping("/employees")
    public List<String> getEmployees() {
        return List.of("Amit", "Rahul");
    }
}
```

**Interview answer:** All these annotations register Spring beans. `@Component` is generic, `@Service` represents business logic, `@Repository` represents the persistence layer, and `@Controller` handles web requests. Their specialized names make the application easier to understand and maintain.

## **28. How does Spring Boot auto-configuration work? Explain @SpringBootApplication.**

### **What is auto-configuration?**

Spring Boot Auto-Configuration automatically configures application components based on:

- Dependencies available on the classpath.
    
- Existing application beans.
    
- Configuration properties.
    
- Conditions defined by Spring Boot.
    

For example, if Spring Boot detects the required web dependencies, it can configure a web application and embedded server.

If Spring Data JPA and a suitable database driver are available and the relevant conditions are satisfied, Spring Boot can configure database-related infrastructure.

### **How does it work?**

A simplified flow:

**SpringApplication.run()**

**Create ApplicationContext**

**Component Scanning**

**Auto-Configuration Evaluation**

Classpath, beans and configuration conditions

**Create and Configure Beans**

Auto-configuration is not magic. Spring Boot uses conditional configuration classes to decide which beans should be created.

Examples of conditional annotations:

- `@ConditionalOnClass`
    
- `@ConditionalOnMissingBean`
    
- `@ConditionalOnProperty`
    
- `@ConditionalOnBean`
    

### **What is @SpringBootApplication?**

`@SpringBootApplication` combines three important annotations:

```
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

Example:

```
@SpringBootApplication
public class EmployeeApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            EmployeeApplication.class,
            args
        );
    }
}
```

**Purpose of each annotation:**

|Annotation|Purpose|
|---|---|
|`@SpringBootConfiguration`|Marks the class as a Spring configuration class|
|`@EnableAutoConfiguration`|Enables Spring Boot auto-configuration|
|`@ComponentScan`|Scans for Spring components in the package hierarchy|

**Important interview point:** The main application class should normally be in a root package above the application's components, so component scanning can discover them.

**Interview answer:** Spring Boot auto-configuration configures beans based on classpath dependencies, existing beans and configuration conditions. `@SpringBootApplication` combines `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`, making it the main annotation used to bootstrap a Spring Boot application.

# **7. JVM & Persistence**

## **29. Explain JVM memory structure (Heap, Stack, Metaspace) and how Garbage Collection works.**

The JVM manages memory while executing Java applications.

The major runtime memory areas include:

[Java Memory Management - Complete explanation](https://images.openai.com/static-rsc-4/cr1sXHdfUlwJhCeSw_8kxrx7OlAgOU_1xA_FA33fcqPllwT5iR3KBtbFknGpYHydk7Y-ke9HYijglQr2ACXTDqYwCUKDETwy6ma4rREILLv75UpX6Y0DujmMaviimD3Foe594n8iEpoV7ojD2VFiuEVH0-XG4McN2auOz9WTz-w?purpose=inline)

[sanjaydev.tech](https://sanjaydev.tech/blog/java-memory-management-complete-explanation?utm_source=chatgpt.com)

### **1. Heap Memory**

Heap stores Java objects and arrays.

Example:

```
Employee employee = new Employee();
```

The Employee object is generally allocated on the heap, although JVM optimizations can sometimes eliminate or transform allocations.

Heap is shared among application threads.

**Important points:**

- Managed by Garbage Collector.
    
- Stores objects and arrays.
    
- Can cause `OutOfMemoryError: Java heap space`.
    
- Usually configured using `-Xms` and `-Xmx`.
    

Example:

```
java -Xms512m -Xmx2g -jar app.jar
```

### **2. Stack Memory**

Each thread has its own JVM stack.

It contains stack frames for method execution, including:

- Local variables.
    
- Method parameters.
    
- Operand stacks.
    
- Return information.
    

Example:

```
public class Main {

    public static void main(String[] args) {
        int a = 10;
        int b = 20;

        calculate(a, b);
    }

    static void calculate(int x, int y) {
        int result = x + y;
    }
}
```

Each method call creates a stack frame.

**Important points:**

- Each thread has its own stack.
    
- Method calls create stack frames.
    
- Frames are removed when methods return.
    
- Deep recursion can cause `StackOverflowError`.
    

### **3. Metaspace**

Metaspace stores class metadata and related runtime information.

Examples include:

- Class metadata.
    
- Method metadata.
    
- Runtime structures associated with loaded classes.
    

Important points:

- Introduced in Java 8, replacing PermGen.
    
- Uses native memory rather than the Java heap.
    
- Can grow as classes are loaded.
    
- Can cause `OutOfMemoryError: Metaspace`.
    

### **Comparison**

|Feature|Heap|Stack|Metaspace|
|---|---|---|---|
|Stores|Objects and arrays|Method frames and local execution data|Class metadata|
|Shared?|Shared across threads|Per-thread|Shared JVM area|
|Managed by|Garbage Collector|Method execution lifecycle|Class unloading and JVM memory management|
|Common error|Heap OOM|StackOverflowError|Metaspace OOM|

### **How does Garbage Collection work?**

Garbage Collection automatically reclaims memory occupied by objects that are no longer reachable.

Example:

```
public class Main {

    public static void main(String[] args) {

        Employee employee = new Employee();

        employee = null;
    }
}
```

After assigning null, the Employee object may become eligible for garbage collection if no other references exist.

**How does GC identify objects?**

It starts from GC roots, such as:

- References from active thread stacks.
    
- Static references.
    
- JNI references.
    
- Other JVM-defined roots.
    

It identifies reachable objects and can reclaim unreachable objects.

### **Generational Garbage Collection**

Many JVM collectors use generational concepts.

**Heap – Simplified generational view**

**Young Generation**

**Eden**

**S0**

**S1**

Many newly allocated objects start in Eden. Surviving objects may be copied between survivor spaces.

**Old Generation**

Longer-lived objects may be promoted here.

**Minor/young collections:** Reclaim objects in the young generation.

**Major/old collections:** A commonly used term for collections involving the old generation, though terminology and behavior depend on the collector.

**Full GC:** A broader collection operation, often involving substantial heap processing. Exact behavior depends on the collector.

Not all collectors use this same generational structure. For example, Java 21's ZGC supports both generational and non-generational modes.

### **How to troubleshoot memory problems?**

Useful commands:

```
jcmd <PID> GC.heap_info
```

```
jcmd <PID> GC.heap_dump /tmp/heap.hprof
```

```
jstat -gcutil <PID> 1000
```

GC logging:

```
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Tools:

- Java Flight Recorder (JFR).
    
- Java Mission Control (JMC).
    
- VisualVM.
    
- Eclipse Memory Analyzer (MAT).
    

**Interview answer:** Heap stores objects, Stack stores per-thread method execution frames and Metaspace stores class metadata. Garbage Collection identifies unreachable objects from GC roots and reclaims their memory. We can investigate memory issues using GC logs, heap dumps and tools such as Eclipse MAT or JFR.

## **30. Difference between @OneToMany and @ManyToMany in JPA/Hibernate; explain lazy vs eager loading.**

### **What is JPA?**

JPA (Jakarta Persistence in modern versions) is a specification for object-relational mapping.

Hibernate is a popular implementation of this specification.

It maps Java entities to database tables and handles persistence operations.

### **@OneToMany**

One parent can have multiple child records.

Real-world example:

One Department has multiple Employees.

```
Department
    |
    | One
    |
    v
Employee
    | Many
```

**Entity example:**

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

- One Department has many Employees.
    
- Each Employee belongs to one Department.
    
- The foreign key `department_id` is stored in the Employee table.
    
- The Employee side owns the relationship because it contains the foreign key.
    

### **@ManyToMany**

Multiple records on both sides can be related to each other.

Real-world example:

- One Student can enroll in multiple Courses.
    
- One Course can have multiple Students.
    

```
Student             Course
   |                   |
   | Many              | Many
   |                   |
   +------ Join Table -+
```

**Entity example:**

```
@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();
}
```

```
@Entity
public class Course {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String courseName;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();
}
```

The join table contains:

|student_id|course_id|
|---|---|
|1|101|
|1|102|
|2|101|

**Important:** If the relationship needs additional attributes such as enrollment date, status or marks, prefer an explicit join entity such as `StudentCourse` instead of a direct `@ManyToMany`.

### **@OneToMany vs @ManyToMany**

|Feature|@OneToMany|@ManyToMany|
|---|---|---|
|Relationship|One parent to many children|Many on both sides|
|Database mapping|Usually foreign key in child table|Join table|
|Example|Department → Employees|Students ↔ Courses|
|Complexity|Usually simpler|More complex|
|Extra relationship fields|Often modeled in child entity|Usually requires explicit join entity|

### **Lazy vs Eager loading**

These are fetch strategies that determine when related entities are loaded.

**Lazy loading**

Related data is fetched when it is accessed, subject to persistence-context and provider behavior.

```
@OneToMany(
    mappedBy = "department",
    fetch = FetchType.LAZY
)
private List<Employee> employees;
```

**Eager loading**

Related data is fetched eagerly as part of loading the entity, though the exact SQL strategy is provider-dependent.

```
@ManyToOne(fetch = FetchType.EAGER)
@JoinColumn(name = "department_id")
private Department department;
```

### **Comparison**

|Lazy Loading|Eager Loading|
|---|---|
|Loads related data when accessed|Loads related data eagerly|
|Can reduce unnecessary data fetching|Can fetch data that isn't needed|
|May cause LazyInitializationException outside the persistence context|Can increase query cost and loaded data|
|Can lead to N+1 queries if used carelessly|Can create unexpectedly large result sets|

**Important default fetch types in JPA:**

|Relationship|Default fetch|
|---|---|
|`@OneToOne`|EAGER|
|`@ManyToOne`|EAGER|
|`@OneToMany`|LAZY|
|`@ManyToMany`|LAZY|

### **What is LazyInitializationException?**

It can occur when code tries to access an uninitialized lazy relationship after the persistence context has closed.

Example:

```
Department department =
        departmentRepository.findById(1L).orElseThrow();

// If the persistence context is closed,
// accessing an uninitialized collection may fail.
department.getEmployees().size();
```

### **How to solve it?**

1. Use `JOIN FETCH` when the related data is needed.
    
2. Use DTO projections.
    
3. Access relationships inside a suitable service-layer transaction.
    
4. Use entity graphs when appropriate.
    
5. Avoid blindly changing everything to EAGER.
    

**JOIN FETCH example:**

```
@Query("""
    SELECT d
    FROM Department d
    LEFT JOIN FETCH d.employees
    WHERE d.id = :id
""")
Optional<Department> findByIdWithEmployees(
        @Param("id") Long id
);
```

**Interview answer:** `@OneToMany` represents one parent having multiple child records, whereas `@ManyToMany` represents multiple records related on both sides through a join table. Lazy loading fetches related data when accessed, while eager loading fetches it eagerly. I generally prefer LAZY for collections and explicitly fetch the required data using JOIN FETCH or DTO projections to avoid unnecessary database queries and N+1 problems.

# **8. Final Interview Revision**

These are the 15 points I would prioritize before your next Java Backend interview.

|Priority|Topic|Must-know point|
|---|---|---|
|1|HashMap|Hashing, collisions, resizing, equals/hashCode|
|2|Streams|filter, map, reduce, groupingBy|
|3|Functional interfaces|Predicate, Function, Consumer, Supplier|
|4|volatile|Visibility, not atomicity|
|5|OOP|Four pillars|
|6|SOLID|Five principles|
|7|Singleton|Thread-safe implementation|
|8|Multithreading|Synchronization, deadlock|
|9|ExecutorService|Thread pools and bounded queues|
|10|CompletableFuture|Async composition and exception handling|
|11|Spring DI|IoC and constructor injection|
|12|Spring Boot|Auto-configuration and profiles|
|13|Transactions|REQUIRED vs REQUIRES_NEW|
|14|JPA|Relationships, lazy/eager, N+1|
|15|JVM|Heap, Stack, Metaspace and GC|