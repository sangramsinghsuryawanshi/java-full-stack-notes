# **PART 1 – Multitasking, Processes and Threads**

## **1. What is Multitasking?**

Multitasking is the ability of an operating system to manage multiple tasks seemingly or actually at the same time.

For example, on your computer you might:

- Run IntelliJ IDEA.
    
- Listen to music.
    
- Browse the internet.
    
- Download a file.
    

The operating system manages these activities by allocating CPU time and other resources.

### **Types of multitasking**

**1. Process-based multitasking**

Running multiple independent processes.

Example:

- IntelliJ IDEA.
    
- Chrome.
    
- MySQL Server.
    

Each process has its own memory space and resources.

**2. Thread-based multitasking**

Running multiple threads within a process.

Example: A Java application might have:

- One thread handling HTTP requests.
    
- Another thread processing background tasks.
    
- Another thread handling scheduled jobs.
    

### **Concurrency vs Parallelism**

**Concurrency – tasks make progress over overlapping periods**

Illustrative single-core scheduling

Task A

Task B

**Parallelism – tasks execute simultaneously**

Illustrative multi-core scheduling

Task A

Task B

Conceptual illustration, not a real-time CPU measurement.

**Interview answer:**

"Multitasking is the ability of an operating system to manage multiple tasks. It can be process-based or thread-based. Multithreading allows multiple threads within the same process to execute concurrently."

## **2. Difference between Process and Thread**

A **process** is an executing instance of a program.

A **thread** is an independent execution path within a process.

For example, when you start a Java application, the operating system creates a process. That process can contain multiple threads.

### **Process vs Thread**

|Feature|Process|Thread|
|---|---|---|
|Definition|Executing program|Execution unit within a process|
|Memory|Separate address space|Shares process memory|
|Communication|Requires IPC mechanisms|Can communicate through shared memory|
|Creation overhead|Generally higher|Generally lower|
|Failure isolation|Better isolation|A thread failure can affect the process|
|Resources|Own process resources|Shares many process resources|
|Context switching|Generally more expensive|Generally less expensive|

### **Example**

Suppose you run a Spring Boot application.

```
Java Application Process
│
├── Main Thread
├── HTTP Request Thread 1
├── HTTP Request Thread 2
├── Scheduler Thread
├── Garbage Collector Threads
└── Other JVM Threads
```

All these threads belong to the same Java process.

### **Important interview question**

**Q. Do threads share memory?**

Yes, threads in the same process share:

- Heap memory.
    
- Static variables.
    
- Objects accessible through shared references.
    

However, each thread has its own:

- Stack.
    
- Program counter.
    
- Execution state.
    

**Interview answer:**

"A process is an executing program with its own memory space, whereas a thread is a lightweight execution unit inside a process. Threads within the same process share heap memory but have separate stacks. Thread communication is generally easier, but shared mutable data requires proper synchronization."

## **3. What are Threads in Java?**

A thread is the smallest unit of execution scheduled by the operating system or runtime environment.

Java supports multithreading through the `Thread` class and related concurrency APIs.

Example:

```
public class MyTask {

    public static void main(String[] args) {

        System.out.println("Main thread started");

        Thread thread = new Thread(() -> {
            System.out.println("Worker thread running");
        });

        thread.start();

        System.out.println("Main thread completed");
    }
}
```

Possible output:

```
Main thread started
Main thread completed
Worker thread running
```

The output order can vary because the main thread and worker thread execute independently.

### **Why use multithreading?**

1. Improve application responsiveness.
    
2. Handle multiple tasks concurrently.
    
3. Perform background processing.
    
4. Make better use of available CPU cores.
    
5. Handle many I/O-bound operations efficiently.
    

### **Practical backend examples**

- Processing background notifications.
    
- Sending emails asynchronously.
    
- Running scheduled tasks.
    
- Processing uploaded files.
    
- Handling concurrent web requests.
    

Important: Multithreading does not automatically make every program faster. Thread creation, context switching, synchronization and contention also have costs.

## **4. What is the Main Thread in Java?**

When a Java program starts, the JVM creates the main thread.

The main thread executes the `main()` method.

```
public class MainThreadExample {

    public static void main(String[] args) {

        Thread thread = Thread.currentThread();

        System.out.println(thread.getName());
        System.out.println(thread.getId());
        System.out.println(thread.getState());
    }
}
```

Typical output:

```
main
1
RUNNABLE
```

The thread ID shown above is illustrative; exact values can vary.

### **Important methods**

|Method|Purpose|
|---|---|
|`currentThread()`|Returns currently executing thread|
|`getName()`|Gets thread name|
|`setName()`|Changes thread name|
|`getId()`|Gets legacy thread ID|
|`getState()`|Gets thread state|
|`isAlive()`|Checks whether thread is alive|

**Interview question: Can we stop the main thread?**

The main thread is an ordinary Java thread. It can finish when its `main()` method returns, but the JVM generally continues running while other non-daemon threads remain alive.

# **PART 2 – Creating Threads in Java**

## **5. How many ways can we create a thread in Java?**

Two traditional approaches are:

1. Extending the `Thread` class.
    
2. Implementing the `Runnable` interface.
    

Modern Java also provides:

- `Callable` and `Future`.
    
- `ExecutorService`.
    
- Virtual threads (Java 21).
    

## **6. Creating a Thread by Extending Thread**

Create a class that extends the `Thread` class and override `run()`.

```
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println(
            "Running: " + Thread.currentThread().getName()
        );
    }
}

public class Main {

    public static void main(String[] args) {

        MyThread thread = new MyThread();

        thread.start();
    }
}
```

### **How does it work?**

1. Create an object of MyThread.
    
2. Call `start()`.
    
3. JVM starts a new thread of execution.
    
4. The new thread executes `run()`.
    

### **Important difference: start() vs run()**

**Calling start():**

```
thread.start();
```

Starts a new thread and eventually executes its `run()` method.

**Calling run():**

```
thread.run();
```

Executes the method like a normal method call on the current thread. It does not start a new thread.

This is one of the most common interview questions.

### **Can we call start() twice?**

No.

```
Thread thread = new Thread(() -> {
    System.out.println("Hello");
});

thread.start();
thread.start(); // IllegalThreadStateException
```

A Java Thread object can be started only once.

## **7. Creating a Thread by Implementing Runnable**

Runnable is a functional interface with one abstract method:

```
public interface Runnable {
    void run();
}
```

Example:

```
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println(
            "Task running: " +
            Thread.currentThread().getName()
        );
    }
}

public class Main {

    public static void main(String[] args) {

        MyTask task = new MyTask();

        Thread thread = new Thread(task);

        thread.start();
    }
}
```

### **Using Lambda Expression**

Because Runnable is a functional interface, we can write:

```
public class Main {

    public static void main(String[] args) {

        Thread thread = new Thread(() -> {
            System.out.println("Task executing");
        });

        thread.start();
    }
}
```

### **Thread vs Runnable**

|Extending Thread|Implementing Runnable|
|---|---|
|Extends Thread class|Implements Runnable interface|
|Cannot extend another class|Can extend another class|
|Task and thread are combined|Task and execution are separated|
|Less flexible for reusable tasks|Better separation of concerns|

**Which is preferred?**

Generally, implementing Runnable is preferable because it separates the task from the thread that executes it.

In real backend applications, prefer task submission through `ExecutorService` instead of manually creating a new platform thread for every task.

## **8. Deep Dive into the Thread Class**

The `java.lang.Thread` class provides methods for creating, controlling and inspecting threads.

### **Important methods**

|Method|Explanation|
|---|---|
|`start()`|Starts a new thread|
|`run()`|Contains task logic|
|`sleep()`|Pauses the current thread for a duration|
|`join()`|Waits for another thread to finish|
|`yield()`|Hints that the current thread is willing to yield CPU|
|`interrupt()`|Requests interruption|
|`isInterrupted()`|Checks interrupt status|
|`interrupted()`|Checks and clears current thread's interrupt status|
|`isAlive()`|Checks whether thread has started and not terminated|
|`currentThread()`|Gets current thread|

### **Important distinction: interrupted() vs isInterrupted()**

```
Thread.currentThread().isInterrupted();
```

Checks the current thread's interrupt flag without clearing it.

```
Thread.interrupted();
```

Checks and clears the current thread's interrupt flag.

This difference is important when handling interruption.

# **PART 3 – Synchronization and Concurrency**

## **9. What is Synchronization in Java?**

Synchronization is a mechanism used to control access to shared mutable data by multiple threads.

It helps prevent race conditions and maintains data consistency.

### **Example without synchronization**

Suppose two threads increment the same counter.

```
class Counter {

    int count = 0;

    void increment() {
        count++;
    }
}
```

```
public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        Counter counter = new Counter();

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 100000; i++) {
                counter.increment();
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 100000; i++) {
                counter.increment();
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(counter.count);
    }
}
```

Expected result:

```
200000
```

But the actual result may be smaller.

Why?

Because `count++` is not an atomic operation.

Conceptually, it involves:

1. Read count.
    
2. Add 1.
    
3. Write the new value.
    

Two threads can read the same old value and overwrite each other's updates.

## **10. What is a Race Condition?**

A race condition occurs when the outcome of a program depends on the unpredictable timing or interleaving of multiple threads accessing shared state.

Example:

```
Initial count = 10

Thread 1 reads 10
Thread 2 reads 10

Thread 1 calculates 11
Thread 2 calculates 11

Thread 1 writes 11
Thread 2 writes 11

Final count = 11
```

Expected value was 12.

This is called a lost update.

### **How to prevent race conditions?**

- Synchronization.
    
- Atomic classes.
    
- Locks.
    
- Immutable objects.
    
- Thread-safe data structures.
    
- Avoid unnecessary shared mutable state.
    

## **11. What is Thread Safety?**

A class or operation is thread-safe when it behaves correctly under concurrent access according to its intended contract.

Example of a synchronized counter:

```
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

Now only one thread at a time can execute a synchronized method protected by the same object monitor.

### **Thread-safe examples in Java**

- `ConcurrentHashMap`
    
- `AtomicInteger`
    
- `CopyOnWriteArrayList`
    
- Properly synchronized shared objects.
    
- Immutable objects, when their entire reachable state is safely immutable.
    

Important: A collection being thread-safe does not automatically make all compound operations on that collection atomic.

## **12. What is a Synchronized Method?**

The `synchronized` keyword provides mutual exclusion and memory-visibility guarantees.

Example:

```
class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }
}
```

When one thread enters this instance synchronized method, it acquires the monitor lock associated with that object.

Other threads trying to enter synchronized code protected by the same monitor must wait until the lock is released.

### **What happens internally?**

1. Thread requests the object's monitor.
    
2. If the monitor is available, it acquires it.
    
3. It executes the synchronized method.
    
4. It releases the monitor when the method exits, including through an exception.
    

A synchronized method provides both:

- Mutual exclusion.
    
- Visibility of changes across threads using the same monitor.
    

## **13. What is a Synchronized Block?**

A synchronized block allows you to synchronize only a particular section of code.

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

### **Why use synchronized blocks?**

They provide more control over the critical section.

For example:

```
public void process() {

    // Non-critical operations

    synchronized (lock) {
        // Critical section
    }

    // Other non-critical operations
}
```

### **Synchronized method vs synchronized block**

|Synchronized method|Synchronized block|
|---|---|
|Locks for the method execution|Locks for a selected block|
|Less granular|More granular|
|Uses the method's associated monitor|Can use a chosen lock object|

## **14. Using Objects as Locks**

In Java, every object has an associated monitor that can be used for synchronization.

Example:

```
class SharedResource {

    private final Object lock = new Object();

    public void process() {

        synchronized (lock) {
            System.out.println("Processing");
        }
    }
}
```

Here, `lock` is the object used as the monitor.

### **Why use a separate lock object?**

Using `this` exposes the object's monitor to other code that might also synchronize on the same object.

A private lock gives better control over which code can acquire it.

**Important rule:** Threads must synchronize on the same lock object to coordinate through that monitor.

Synchronizing on two different objects does not protect the same critical section from each other.

## **15. Synchronization in Static Methods**

A static synchronized method locks the class-level monitor, not an individual object monitor.

Example:

```
class SharedResource {

    public static synchronized void process() {

        System.out.println("Static synchronized method");
    }
}
```

This is conceptually equivalent to:

```
class SharedResource {

    public static void process() {

        synchronized (SharedResource.class) {
            System.out.println("Processing");
        }
    }
}
```

### **Instance vs static synchronization**

|Instance synchronized method|Static synchronized method|
|---|---|
|Locks the current object (`this`)|Locks the Class object|
|Different instances have different monitors|All instances share the same class monitor|
|Protects state coordinated through that instance lock|Protects state coordinated through that class lock|

Example:

```
SharedResource obj1 = new SharedResource();
SharedResource obj2 = new SharedResource();
```

Two threads can enter synchronized instance methods on `obj1` and `obj2` simultaneously because these are different monitors.

However, two threads calling the same static synchronized method of `SharedResource` must coordinate on the same class monitor.

## **16. Rules of Synchronization**

Remember these rules for interviews:

1. Every Java object has an intrinsic monitor.
    
2. A thread must acquire the corresponding monitor before entering a synchronized block.
    
3. Only one thread at a time can own a particular monitor.
    
4. A thread that already owns a monitor can acquire it again. This is called reentrancy.
    
5. Exiting a synchronized block releases the monitor.
    
6. Synchronization provides visibility as well as mutual exclusion.
    
7. Different locks do not coordinate with each other.
    
8. Static synchronized methods lock the Class object.
    
9. Synchronization does not automatically protect state accessed without the same locking discipline.
    

### **What is reentrant synchronization?**

Java intrinsic locks are reentrant.

A thread that already owns a monitor can enter another synchronized method or block protected by that same monitor.

```
class Demo {

    public synchronized void method1() {
        method2();
    }

    public synchronized void method2() {
        System.out.println("Inside method2");
    }
}
```

This does not deadlock because the same thread can reacquire its own monitor.

# **PART 4 – Volatile Keyword and Singleton Pattern**

## **17. What is the volatile keyword in Java?**

`volatile` is a keyword used with variables to provide visibility guarantees between threads.

When one thread updates a volatile variable, other threads reading that variable will observe the updated value according to the Java Memory Model's happens-before rules.

### **Example without volatile**

```
class SharedData {

    boolean running = true;

    public void runTask() {

        while (running) {
            // Continue running
        }

        System.out.println("Task stopped");
    }

    public void stopTask() {
        running = false;
    }
}
```

Suppose:

- Thread 1 executes `runTask()`.
    
- Thread 2 executes `stopTask()`.
    

Without proper synchronization, Thread 1 is not guaranteed to observe Thread 2's update promptly. It could continue looping.

### **Solution using volatile**

```
class SharedData {

    volatile boolean running = true;

    public void runTask() {

        while (running) {
            // Continue running
        }

        System.out.println("Task stopped");
    }

    public void stopTask() {
        running = false;
    }
}
```

Now the volatile variable provides the necessary visibility guarantee.

### **What does volatile guarantee?**

1. Visibility of writes to other threads reading the variable.
    
2. Ordering constraints around volatile reads and writes.
    
3. A happens-before relationship: a write to a volatile variable happens-before a subsequent read of that variable.
    

### **What does volatile NOT guarantee?**

It does not make compound operations atomic.

Example:

```
volatile int count = 0;

count++; // Not atomic
```

`count++` still involves reading, incrementing and writing.

Use `AtomicInteger` or synchronization for atomic increments.

## **18. Difference between synchronized and volatile**

This is a very common Java interview question.

|Feature|synchronized|volatile|
|---|---|---|
|Visibility|Yes|Yes|
|Mutual exclusion|Yes|No|
|Atomic compound operations|Yes, when properly protected|No|
|Lock required|Yes, intrinsic monitor|No|
|Typical use|Critical sections|Shared state flags|
|Performance|Locking overhead may apply|Usually lighter|

### **Example: When to use volatile**

```
private volatile boolean shutdown = false;
```

Useful when one thread updates a simple status flag and other threads read it.

### **Example: When to use synchronized**

```
private int balance = 1000;

public synchronized void withdraw(int amount) {
    if (balance >= amount) {
        balance -= amount;
    }
}
```

Useful when multiple operations must execute atomically with respect to the same shared state.

**Interview answer:**

"Volatile guarantees visibility and ordering for a shared variable, but it does not provide mutual exclusion or atomicity for compound operations. Synchronized provides both mutual exclusion and visibility. I use volatile for simple shared flags and synchronized or atomic classes when multiple threads modify shared state."

## **19. Using volatile in the Singleton Design Pattern**

A Singleton ensures that a class has only one instance, with a globally accessible way to obtain it.

### **Double-Checked Locking Singleton**

```
public class Singleton {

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

### **Why do we use double-checked locking?**

Without double-checked locking, synchronizing the entire `getInstance()` method would require every caller to acquire the lock, even after the instance has been created.

With double-checked locking:

1. First check: Avoids locking when the instance already exists.
    
2. Acquire class-level lock if the instance is null.
    
3. Second check: Prevents multiple threads from creating instances after waiting for the lock.
    
4. Create the instance once.
    

### **Why is volatile required?**

The statement:

```
instance = new Singleton();
```

involves allocating memory, initializing the object and publishing its reference.

Without the appropriate memory-ordering guarantee, another thread could observe a reference before construction is safely visible.

`volatile` ensures safe publication in this pattern.

### **Alternative: Initialization-on-demand holder**

For many Java applications, this is a simpler lazy Singleton:

```
public class Singleton {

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

The JVM's class initialization guarantees make this approach thread-safe without explicitly writing synchronized or volatile.

**Interview answer:**

"In double-checked locking, volatile is required to guarantee safe publication and prevent problematic reordering during instance creation. The first null check avoids unnecessary synchronization, while the second check ensures only one instance is created."

# **PART 5 – Producer–Consumer Problem, wait() and notify()**

## **20. What is the Producer–Consumer problem?**

The Producer–Consumer problem is a classic multithreading problem involving two types of threads:

- Producer: Creates data and puts it into a shared buffer.
    
- Consumer: Takes data from the buffer and processes it.
    

The shared buffer has limited capacity.

### **Example**

Imagine an order-processing system:

```
Producer
   |
   | Produces orders
   v
Shared Blocking Queue
   |
   | Consumes orders
   v
Consumer
```

The producer should wait when the buffer is full.

The consumer should wait when the buffer is empty.

### **Why do we need synchronization?**

Without coordination:

- Multiple producers may modify the buffer simultaneously.
    
- Multiple consumers may remove the same item or corrupt shared state.
    
- Consumers may try to retrieve data when no item exists.
    
- Producers may insert data beyond the intended capacity.
    

## **21. What are wait(), notify() and notifyAll()?**

These methods belong to the `Object` class.

|Method|Purpose|
|---|---|
|`wait()`|Releases the object's monitor and waits|
|`notify()`|Wakes one thread waiting on that object's monitor|
|`notifyAll()`|Wakes all threads waiting on that object's monitor|

### **Important rules**

1. These methods must be called while owning the same object's monitor.
    
2. Calling them without owning that monitor causes `IllegalMonitorStateException`.
    
3. `wait()` releases the monitor while waiting.
    
4. `notify()` does not immediately release the monitor.
    
5. The notified thread can continue only after it reacquires the monitor.
    
6. Always check the condition in a loop because spurious wakeups are possible.
    

### **Simple example**

```
class SharedResource {

    private boolean available = false;

    public synchronized void consume()
            throws InterruptedException {

        while (!available) {
            wait();
        }

        System.out.println("Consumed");

        available = false;
        notifyAll();
    }

    public synchronized void produce()
            throws InterruptedException {

        while (available) {
            wait();
        }

        System.out.println("Produced");

        available = true;
        notifyAll();
    }
}
```

### **What happens internally?**

Suppose the consumer executes first.

1. Consumer acquires the object's monitor.
    
2. It checks `available`.
    
3. Since the resource is unavailable, it calls `wait()`.
    
4. The consumer releases the monitor and enters the waiting state.
    
5. Producer acquires the monitor.
    
6. Producer produces data and calls `notifyAll()`.
    
7. Producer exits the synchronized method and releases the monitor.
    
8. Consumer wakes up, reacquires the monitor, and checks the condition again.
    
9. Consumer processes the data.
    

### **Why use while instead of if?**

Incorrect:

```
if (!available) {
    wait();
}
```

Correct:

```
while (!available) {
    wait();
}
```

After waking up, the condition must be checked again because:

- Another consumer may have already consumed the resource.
    
- A spurious wakeup may occur.
    
- Waking up does not guarantee the condition is satisfied.
    

## **22. Implement a Blocking Queue using wait() and notifyAll()**

This example uses a bounded buffer.

```
import java.util.LinkedList;
import java.util.Queue;

class MyBlockingQueue<T> {

    private final Queue<T> queue = new LinkedList<>();

    private final int capacity;

    public MyBlockingQueue(int capacity) {
        this.capacity = capacity;
    }

    public synchronized void put(T item)
            throws InterruptedException {

        while (queue.size() == capacity) {
            wait();
        }

        queue.add(item);

        System.out.println("Produced: " + item);

        notifyAll();
    }

    public synchronized T take()
            throws InterruptedException {

        while (queue.isEmpty()) {
            wait();
        }

        T item = queue.remove();

        System.out.println("Consumed: " + item);

        notifyAll();

        return item;
    }
}
```

Usage:

```
public class Main {

    public static void main(String[] args) {

        MyBlockingQueue<Integer> queue =
                new MyBlockingQueue<>(3);

        Thread producer = new Thread(() -> {

            try {
                for (int i = 1; i <= 5; i++) {
                    queue.put(i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

        });

        Thread consumer = new Thread(() -> {

            try {
                for (int i = 1; i <= 5; i++) {
                    queue.take();
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

        });

        producer.start();
        consumer.start();
    }
}
```

This is an educational implementation. For production code, Java already provides `BlockingQueue`, which handles the necessary synchronization.

### **Real-world alternative: ArrayBlockingQueue**

```
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(3);
```

Producer:

```
queue.put(100);
```

Consumer:

```
Integer value = queue.take();
```

`put()` waits when the queue is full, and `take()` waits when the queue is empty.

**Interview answer:**

"The Producer–Consumer problem involves coordinating producers and consumers using a shared bounded buffer. In Java, we can implement it using synchronized, wait(), and notifyAll(), or use the built-in BlockingQueue interface. BlockingQueue is generally preferable in production because it already handles thread coordination safely."

# **PART 6 – Thread Lifecycle and States**

## **23. What are the states of a Java thread?**

Java defines six official thread states in `Thread.State`.

**NEW**

Thread object created, start() not called

**RUNNABLE**

Eligible to run or currently executing

**BLOCKED / WAITING / TIMED****_****WAITING**

Waiting for a monitor, condition, or timeout

**TERMINATED**

Execution completed

Conceptual lifecycle: a thread can move between RUNNABLE and waiting states many times before termination.

### **All six official states**

|State|Meaning|
|---|---|
|NEW|Thread created but not started|
|RUNNABLE|Eligible to run or executing|
|BLOCKED|Waiting to acquire a monitor lock|
|WAITING|Waiting indefinitely for another thread's action|
|TIMED_WAITING|Waiting for a specified time|
|TERMINATED|Execution completed|

### **Example**

```
Thread thread = new Thread(() -> {
    System.out.println("Running");
});

System.out.println(thread.getState()); // NEW

thread.start();

System.out.println(thread.getState()); // Could be RUNNABLE
```

Thread states are dynamic. The state observed by `getState()` depends on the exact moment you check it.

### **Important interview question**

**Is RUNNING an official Java thread state?**

No.

Java's official `Thread.State` enum has `RUNNABLE`, which includes both executing and eligible-to-run threads.

## **24. Running and Yielding of a Thread**

`yield()` is a static method that gives the scheduler a hint that the current thread is willing to let other threads execute.

Example:

```
public class YieldExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            for (int i = 1; i <= 5; i++) {
                System.out.println("Thread 1: " + i);

                Thread.yield();
            }
        });

        Thread t2 = new Thread(() -> {

            for (int i = 1; i <= 5; i++) {
                System.out.println("Thread 2: " + i);
            }
        });

        t1.start();
        t2.start();
    }
}
```

### **Important points**

- `yield()` is only a scheduling hint.
    
- It does not guarantee another thread will execute.
    
- It does not release any locks held by the current thread.
    
- It does not guarantee a context switch.
    

**Interview answer:**

"Thread.yield() is a static method that hints to the scheduler that the current thread is willing to yield its CPU time. However, it is not guaranteed that another thread will execute immediately."

## **25. Sleeping and Waking Up a Thread**

`sleep()` pauses the execution of the current thread for a specified duration.

Example:

```
public class SleepExample {

    public static void main(String[] args)
            throws InterruptedException {

        Thread thread = new Thread(() -> {

            for (int i = 1; i <= 3; i++) {

                System.out.println(i);

                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }
            }
        });

        thread.start();
    }
}
```

### **Important points**

- `sleep()` is a static method of Thread.
    
- It pauses the current thread.
    
- It does not release locks held by the thread.
    
- It can throw `InterruptedException`.
    
- After the sleep duration, the thread becomes eligible to run; it does not necessarily execute immediately.
    

### **sleep() vs wait()**

|sleep()|wait()|
|---|---|
|Thread class method|Object class method|
|Pauses for a duration|Waits for notification, interruption or timeout|
|Does not release monitor locks|Releases the monitor of the object on which wait is called|
|Can be called without owning a monitor|Must own the object's monitor|
|Used for timed pausing|Used for thread coordination|

This is a very frequently asked interview comparison.

## **26. Waiting and Notifying a Thread**

A thread can wait for another thread to notify it using `wait()` and `notify()`.

Example:

```
class Shared {

    synchronized void waitForSignal()
            throws InterruptedException {

        System.out.println("Waiting...");

        wait();

        System.out.println("Received notification");
    }

    synchronized void sendSignal() {

        System.out.println("Sending notification");

        notify();
    }
}
```

The important detail is that `notify()` wakes a waiting thread, but the waiting thread must reacquire the monitor before continuing.

Use `notifyAll()` when multiple waiting threads need to recheck their conditions.

## **27. What is a Timed Waiting State?**

A thread enters `TIMED_WAITING` when it waits for a specified duration.

Examples:

```
Thread.sleep(2000);
```

```
thread.join(2000);
```

```
synchronized (lock) {
    lock.wait(2000);
}
```

The thread may resume after the timeout, but actual execution depends on scheduling and lock availability.

## **28. What is Thread Interruption?**

Interruption is a cooperative mechanism for requesting a thread to stop what it is doing or change its behaviour.

It does not forcibly kill a thread.

### **Example**

```
public class InterruptExample {

    public static void main(String[] args) {

        Thread worker = new Thread(() -> {

            while (!Thread.currentThread().isInterrupted()) {

                System.out.println("Working...");

                try {
                    Thread.sleep(500);
                } catch (InterruptedException e) {

                    Thread.currentThread().interrupt();
                    break;
                }
            }

            System.out.println("Worker stopped");
        });

        worker.start();

        worker.interrupt();
    }
}
```

### **How does interruption work?**

1. One thread calls `interrupt()` on another thread.
    
2. The target thread's interrupt status is set.
    
3. If the target thread is blocked in an interruptible method such as `sleep()`, `wait()` or `join()`, it can receive `InterruptedException`.
    
4. The target thread should respond appropriately.
    

### **What is the correct way to handle InterruptedException?**

If you cannot propagate the exception, restore the interrupt status:

```
catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

This preserves the interruption signal for higher-level code.

**Interview answer:**

"Thread interruption is a cooperative cancellation mechanism. Calling interrupt() sets the interrupt status, or causes an InterruptedException when the thread is blocked in certain interruptible operations. The thread should handle the request and stop or clean up gracefully rather than being forcibly terminated."

## **29. What is Thread Joining?**

`join()` makes one thread wait until another thread completes.

Example:

```
public class JoinExample {

    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(() -> {
            System.out.println("Thread 1 started");

            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            }

            System.out.println("Thread 1 completed");
        });

        t1.start();

        t1.join();

        System.out.println("Main thread continues");
    }
}
```

Possible output:

```
Thread 1 started
Thread 1 completed
Main thread continues
```

### **How does join() work?**

When the main thread calls:

```
t1.join();
```

The main thread waits until `t1` terminates.

Once `t1` finishes, the main thread can continue.

### **Important interview question: Does join() prevent deadlock?**

No.

Consider:

```
Thread t1 = new Thread(() -> {
    try {
        t2.join();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

Thread t2 = new Thread(() -> {
    try {
        t1.join();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});
```

If both threads start and each waits for the other to finish, neither can finish.

This creates a deadlock-like indefinite waiting situation.

**Interview answer:**

"join() is used when one thread needs to wait for another thread to complete. It does not prevent deadlock. If two threads wait for each other's termination, they can wait indefinitely."

# **PART 7 – Thread Priority and Thread Scheduler**

## **30. What is Thread Priority in Java?**

Thread priority is a value that provides a scheduling hint to the JVM and operating system.

Java defines priorities from 1 to 10.

|Constant|Value|
|---|---|
|`Thread.MIN_PRIORITY`|1|
|`Thread.NORM_PRIORITY`|5|
|`Thread.MAX_PRIORITY`|10|

Example:

```
public class PriorityExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() ->
                System.out.println("Thread 1")
        );

        Thread t2 = new Thread(() ->
                System.out.println("Thread 2")
        );

        t1.setPriority(Thread.MIN_PRIORITY);
        t2.setPriority(Thread.MAX_PRIORITY);

        t1.start();
        t2.start();
    }
}
```

### **Does higher priority guarantee execution first?**

No.

Higher priority does not guarantee that a thread executes before a lower-priority thread.

Actual scheduling depends on the JVM, operating system, and available CPU resources.

**Interview answer:**

"Java thread priorities range from 1 to 10, with 5 being the normal priority. They provide scheduling hints, but they do not guarantee execution order or CPU allocation."

## **31. What is a Thread Scheduler?**

A thread scheduler decides which eligible thread gets CPU execution time.

In Java, platform-thread scheduling is primarily handled by the operating system.

For virtual threads, the JVM has its own scheduler that schedules virtual threads onto carrier platform threads.

### **How does scheduling work?**

Suppose three threads are ready:

```
Thread 1 ─┐
Thread 2 ─┼──> Scheduler ──> CPU
Thread 3 ─┘
```

The scheduler determines which thread gets CPU time.

### **Important points**

- Java does not guarantee a particular thread execution order.
    
- Thread priority does not guarantee execution order.
    
- Context switching has overhead.
    
- A thread can be interrupted or paused while another thread executes.
    

# **PART 8 – Deadlock in Java**

## **32. What is Deadlock?**

Deadlock is a situation where two or more threads wait indefinitely for resources held by each other.

### **Simple real-world example**

Imagine:

- Person A holds a pen and waits for a notebook.
    
- Person B holds a notebook and waits for a pen.
    

Neither person can proceed.

This is similar to deadlock in multithreading.

### **Java example**

```
public class DeadlockExample {

    private static final Object lock1 = new Object();
    private static final Object lock2 = new Object();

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

### **How does deadlock happen?**

## **Deadlock scenario**

**Thread 1**

Holds Lock 1

Waiting for Lock 2

**Thread 2**

Holds Lock 2

Waiting for Lock 1

**Circular waiting: Neither thread can continue.**

### **Four necessary conditions for deadlock**

Deadlock requires all four Coffman conditions:

|Condition|Explanation|
|---|---|
|Mutual Exclusion|A resource can be held by only one thread at a time|
|Hold and Wait|A thread holds one resource while waiting for another|
|No Preemption|Resources cannot simply be forcibly taken away|
|Circular Wait|Threads form a circular chain of resource dependencies|

Breaking at least one of these conditions can prevent this type of deadlock.

## **33. How to prevent deadlock?**

### **1. Maintain a consistent lock order**

Always acquire locks in the same order.

```
synchronized (lock1) {

    synchronized (lock2) {

        // Critical section
    }
}
```

All threads should follow the same ordering.

### **2. Use tryLock() with a timeout**

`ReentrantLock` provides `tryLock()`.

```
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class Resource {

    private final ReentrantLock lock1 = new ReentrantLock();
    private final ReentrantLock lock2 = new ReentrantLock();

    public void process() throws InterruptedException {

        boolean firstLock = false;
        boolean secondLock = false;

        try {
            firstLock = lock1.tryLock(1, TimeUnit.SECONDS);

            if (!firstLock) {
                return;
            }

            secondLock = lock2.tryLock(1, TimeUnit.SECONDS);

            if (!secondLock) {
                return;
            }

            System.out.println("Processing resources");

        } finally {

            if (secondLock) {
                lock2.unlock();
            }

            if (firstLock) {
                lock1.unlock();
            }
        }
    }
}
```

If the second lock cannot be acquired within the timeout, the thread releases the first lock in `finally`.

This avoids indefinite waiting in this particular locking pattern.

### **3. Avoid unnecessary nested locks**

Keep critical sections small and avoid holding locks while performing slow operations such as external API calls.

### **4. Use thread-safe utilities**

Where appropriate, use:

- ConcurrentHashMap.
    
- BlockingQueue.
    
- AtomicInteger.
    
- ExecutorService.
    
- Higher-level concurrency utilities.
    

### **5. Diagnose deadlocks**

Useful tools:

```
jcmd <pid> Thread.print
```

Or:

```
jstack <pid>
```

These can provide thread dumps that help identify threads waiting on each other's locks.

In Java, you can also use `ThreadMXBean` to detect monitor and ownable synchronizer deadlocks.

**Interview answer:**

"Deadlock occurs when multiple threads wait indefinitely for resources held by each other. The four necessary conditions are mutual exclusion, hold and wait, no preemption, and circular wait. We can prevent deadlocks through consistent lock ordering, avoiding unnecessary nested locks, using timed tryLock(), and keeping critical sections small."

## **34. How to create a deadlock in Java?**

An interviewer may ask you to demonstrate a deadlock.

Use two shared locks and acquire them in opposite orders.

```
public class CreateDeadlock {

    private static final Object A = new Object();
    private static final Object B = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (A) {

                System.out.println("T1 holds A");

                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }

                synchronized (B) {
                    System.out.println("T1 holds B");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (B) {

                System.out.println("T2 holds B");

                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }

                synchronized (A) {
                    System.out.println("T2 holds A");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

The sleep makes it more likely that each thread acquires its first lock before attempting the second one. However, thread scheduling is nondeterministic, so this example does not guarantee deadlock every time.

**Warning:** Run this demonstration as a separate program. If deadlock occurs, the application may not terminate normally.

# **PART 9 – Important Comparisons for Interviews**

These are especially useful for quick revision.

## **35. wait() vs sleep() vs join()**

|Feature|wait()|sleep()|join()|
|---|---|---|---|
|Class|Object|Thread|Thread|
|Purpose|Wait for coordination|Pause execution|Wait for another thread|
|Releases monitor|Yes|No|Does not release locks held by caller|
|Must own a monitor?|Yes|No|No|
|Can be interrupted?|Yes|Yes|Yes|
|Typical use|Producer–Consumer|Delay execution|Thread coordination|

## **36. Runnable vs Callable**

|Runnable|Callable|
|---|---|
|`run()` method|`call()` method|
|Does not return a result|Can return a result|
|Cannot declare checked exceptions|Can throw checked exceptions|
|Used with Thread and executors|Commonly used with executors and Future|

Example:

```
Callable<Integer> task = () -> {
    return 100;
};

ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<Integer> future = executor.submit(task);

try {
    System.out.println(future.get());
} finally {
    executor.shutdown();
}
```

Output:

```
100
```

## **37. AtomicInteger vs synchronized vs volatile**

|Feature|AtomicInteger|synchronized|volatile|
|---|---|---|---|
|Visibility|Yes|Yes|Yes|
|Atomic increment|Yes|Yes, if protected|No|
|Mutual exclusion|No intrinsic monitor lock|Yes|No|
|Best use|Atomic counter operations|Multi-step critical sections|Simple shared flags|

Example:

```
AtomicInteger counter = new AtomicInteger(0);

counter.incrementAndGet();
```

This is useful when multiple threads need to increment a shared counter.

## **38. notify() vs notifyAll()**

|notify()|notifyAll()|
|---|---|
|Wakes one waiting thread|Wakes all waiting threads|
|JVM chooses which one|All become eligible to compete for the monitor|
|May be appropriate for simple single-condition coordination|Often safer for multiple waiting conditions|

Neither method transfers ownership of the monitor immediately.

# **PART 10 – Modern Java Concurrency (Java 21)**

The video focuses mainly on traditional multithreading, but for your Java 21 interviews, also understand these modern APIs.

## **39. What is ExecutorService?**

`ExecutorService` manages task execution and separates task submission from thread management.

Instead of creating threads manually:

```
Thread t1 = new Thread(task);
t1.start();
```

Use:

```
ExecutorService executor =
        Executors.newFixedThreadPool(5);

try {
    executor.submit(() -> {
        System.out.println("Task executed");
    });
} finally {
    executor.shutdown();
}
```

### **Why use ExecutorService?**

- Reuses platform threads.
    
- Controls concurrency.
    
- Supports task submission.
    
- Provides Future results.
    
- Provides graceful shutdown.
    

## **40. What are Virtual Threads?**

Virtual threads were finalized in Java 21.

They are lightweight JVM-managed threads intended to make high-concurrency, blocking I/O applications easier to scale.

Example:

```
try (ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    executor.submit(() -> {
        System.out.println(
            Thread.currentThread()
        );
    });
}
```

### **Platform vs Virtual Threads**

|Platform Threads|Virtual Threads|
|---|---|
|OS-backed execution threads|JVM-managed lightweight threads|
|More resource-intensive at very high counts|Can support very large numbers of concurrent tasks|
|Often managed through thread pools|Usually one virtual thread per task|
|Good for general-purpose execution|Particularly useful for blocking I/O|

Virtual threads do not make CPU-bound work faster, and they do not remove limitations such as database connection pool capacity.

## **41. CompletableFuture**

`CompletableFuture` represents an asynchronous computation that can be composed with other operations.

Example:

```
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "Employee Data";
        });

future.thenApply(data -> data.toUpperCase())
      .thenAccept(System.out::println);
```

Useful methods:

|Method|Purpose|
|---|---|
|`supplyAsync()`|Executes an asynchronous task that returns a result|
|`runAsync()`|Executes a task without a result|
|`thenApply()`|Transforms the result|
|`thenAccept()`|Consumes the result|
|`thenCompose()`|Chains another asynchronous operation|
|`thenCombine()`|Combines two independent results|
|`exceptionally()`|Handles exceptional completion|
|`allOf()`|Waits for multiple futures to complete|

Remember: `CompletableFuture` is an abstraction for asynchronous computation; it is not itself a thread type.

# **PART 11 – Most Important Interview Questions**

Use these to test your understanding.

|No.|Interview question|Key concept|
|---|---|---|
|1|What is multitasking?|Process and thread multitasking|
|2|Process vs Thread?|Memory and resource sharing|
|3|How do you create threads in Java?|Thread and Runnable|
|4|start() vs run()?|New execution vs normal method call|
|5|What is synchronization?|Mutual exclusion and visibility|
|6|What is a race condition?|Shared mutable state|
|7|What is thread safety?|Correct concurrent behaviour|
|8|synchronized vs volatile?|Locking vs visibility|
|9|What is the difference between wait() and sleep()?|Monitor release|
|10|What is the Producer–Consumer problem?|BlockingQueue and coordination|
|11|What are thread states?|Six official states|
|12|What is thread interruption?|Cooperative cancellation|
|13|What is join()?|Waiting for thread termination|
|14|Does join() prevent deadlock?|No|
|15|What is deadlock?|Circular resource waiting|
|16|How can deadlocks be prevented?|Lock ordering and tryLock|
|17|What is ThreadLocal?|Per-thread data|
|18|Runnable vs Callable?|Result and exception handling|
|19|ExecutorService vs CompletableFuture?|Execution management vs async composition|
|20|Platform vs Virtual Threads?|Traditional vs lightweight threads|