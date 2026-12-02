# **Part 1: Core Java**

## **1. How does HashMap work internally?**

`HashMap` is a Java collection that stores data in key-value pairs.

```
Map<Integer, String> map = new HashMap<>();

map.put(101, "Rahul");
map.put(102, "Amit");
map.put(103, "Priya");

System.out.println(map.get(101));
```

Output:

```
Rahul
```

### **Internal structure**

HashMap internally uses:

- An array called a bucket table.
    
- Nodes to store key-value pairs.
    
- Hash codes to calculate bucket positions.
    
- Linked lists when multiple keys collide.
    
- Red-black trees for sufficiently large collision bins.
    

[Java HashMap Internal Working Explained | Pallavi Jadhav posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/__yWIrbnVxVcB2T6il6dzZmcuWDivX6Ps6rnFnVfBsCuoDay3_GWMgk2xH5LkH7L8K2yD0XGY12hytde8NIbmtBkuKIZdOmIkH6uJOhXdxCnu2X3eyErZKESKC3dxYx1SZvFi8XZD4XKSqgFlgsSzfnpXvulWiIdXQRdQ--VYwI?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/pallavijadhav52_java-hashmap-programming-activity-7450225172764188672-Judk?utm_source=chatgpt.com)

A simplified node structure:

```
static class Node<K, V> {

    final int hash;
    final K key;
    V value;
    Node<K, V> next;
}
```

### **How does put() work?**

Consider:

```
map.put("Java", 100);
```

**Step 1: Calculate hash**

HashMap calculates a hash from the key's `hashCode()`.

In Java 8+ implementations, the hash is spread approximately like this:

```
static final int hash(Object key) {

    int h;

    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

This helps distribute hash bits across the bucket index.

**Step 2: Calculate bucket index**

For a table with capacity 16:

```
index = (capacity - 1) & hash;
```

The result identifies the bucket.

**Step 3: Store the entry**

If the bucket is empty, the new node is inserted.

If another entry is already present, a hash collision has occurred.

**Step 4: Handle collisions**

HashMap checks:

- Hash values.
    
- Key reference equality.
    
- Key equality using `equals()`.
    

If the keys are equal, it updates the existing value.

Otherwise, it adds another node to the collision bin.

In Java 8+, a sufficiently large collision bin can be converted into a red-black tree, subject to capacity and treeification thresholds.

### **What happens when HashMap grows?**

Default initial capacity: 16.

Default load factor: 0.75.

Threshold:

\[ 16 \times 0.75 = 12 \]

When the number of entries exceeds the threshold, HashMap resizes its table, normally doubling its capacity.

This helps maintain efficient lookup performance.

### **Time complexity**

|Operation|Average|Worst case|
|---|---|---|
|put()|O(1)|O(n) in general; O(log n) for tree bins under suitable conditions|
|get()|O(1)|O(n) in general; O(log n) for tree bins under suitable conditions|
|remove()|O(1)|O(n) in general|

**Interview-ready answer:**

"HashMap internally uses an array of buckets. It calculates the key's hash code and uses it to identify a bucket. If multiple keys map to the same bucket, a collision occurs. HashMap handles collisions using linked lists and, under certain conditions, red-black trees. It uses equals() to identify whether an existing key is the same key. When the load-factor threshold is exceeded, it resizes the bucket array."

## **2. Why should equals() and hashCode() be overridden together?**

Java uses these two methods when comparing objects in hash-based collections such as HashMap and HashSet.

### **Contract of hashCode()**

If two objects are equal according to `equals()`, they must return the same hash code.

```
a.equals(b) == true

Therefore:

a.hashCode() == b.hashCode()
```

However, two objects with the same hash code do not necessarily have to be equal.

### **Example**

Suppose you have an Employee class.

```
class Employee {

    private int id;
    private String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) return true;

        if (!(obj instanceof Employee other)) {
            return false;
        }

        return this.id == other.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

Now:

```
Employee e1 = new Employee(101, "Rahul");
Employee e2 = new Employee(101, "Rahul");

System.out.println(e1.equals(e2)); // true

Set<Employee> set = new HashSet<>();

set.add(e1);
set.add(e2);

System.out.println(set.size()); // 1
```

Both objects represent the same employee because their IDs are equal.

### **What if you override only equals()?**

Suppose two objects are equal according to `equals()`, but they inherit the default `hashCode()` implementation from Object.

They may produce different hash codes.

HashMap may place them in different buckets, and the collection may fail to recognize them as the same logical key.

**Interview-ready answer:**

"equals() checks logical equality, while hashCode() helps hash-based collections determine the bucket location. If two objects are equal, they must have the same hash code. If I override equals() without overriding hashCode(), HashMap and HashSet can behave incorrectly for logically equal objects. That's why both methods should be overridden together."

## **3. HashMap vs ConcurrentHashMap**

Both store key-value pairs, but they differ in thread safety and concurrency handling.

|Feature|HashMap|ConcurrentHashMap|
|---|---|---|
|Thread-safe|No|Yes, for its supported operations|
|Multiple threads|Requires external coordination for shared mutation|Designed for concurrent access|
|Null key|One allowed|Not allowed|
|Null values|Allowed|Not allowed|
|Concurrent reads/writes|Not safe without synchronization|Supported|
|Iterator|Fail-fast, best-effort detection|Weakly consistent|
|Performance|Good for single-threaded use|Good for concurrent workloads|

### **How does ConcurrentHashMap work internally?**

In Java 8 and later, it uses:

1. CAS (Compare-And-Swap) for certain updates, particularly inserting into an empty bucket.
    
2. Synchronization at the bin level for contended updates.
    
3. Volatile fields and memory-ordering mechanisms for visibility.
    
4. Red-black trees for sufficiently large collision bins.
    

It does not use the old Java 7 segment-locking implementation.

[Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium](https://images.openai.com/static-rsc-4/VjKCrgAMoE8IJss1zhC6mf_xcul1cFu6AVueVmzsBYvVtdlbWBu8GdvfeB6apPOUjmitcoTohg6DMqYcGjfNog6YD9wrrYE5KXFQInfIodr3-dfhnhNthm_6YQaYrzNCrK10VknZf8R0b-sdQTesICmV-feBNRyFcxL-NGHshfQ?purpose=inline)

[medium.com](https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com)

### **Example**

```
Map<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(101, "Rahul");
map.put(102, "Amit");

System.out.println(map.get(101));
```

### **When do you use ConcurrentHashMap?**

Suppose multiple threads in a Spring Boot application update shared in-memory counters or maintain a shared lookup map.

```
private final Map<String, Integer> counters =
    new ConcurrentHashMap<>();

public void increment(String key) {
    counters.merge(key, 1, Integer::sum);
}
```

`merge()` performs the map update atomically for the key.

Important: thread-safe map operations do not automatically make a sequence of multiple operations atomic. Use `compute`, `merge`, or appropriate coordination when the operation needs atomicity.

**Interview-ready answer:**

"HashMap is not thread-safe, while ConcurrentHashMap is designed for concurrent access. In Java 8+, ConcurrentHashMap uses CAS and synchronized bin-level updates instead of locking the entire map. It also provides weakly consistent iterators and doesn't allow null keys or values. I use it when multiple threads need to access and modify a shared map."

## **4. Why is String immutable in Java?**

An immutable object cannot be changed after it is created.

In Java, String is immutable.

```
String name = "Java";

name.concat(" Developer");

System.out.println(name);
```

Output:

```
Java
```

Why? Because `concat()` returns a new String. It doesn't modify the original object.

```
name = name.concat(" Developer");

System.out.println(name);
```

Output:

```
Java Developer
```

The variable now refers to a different String object.

### **Why did Java make String immutable?**

**1. Security**

Strings are frequently used for:

- File paths.
    
- Database connection URLs.
    
- Class names.
    
- Authentication-related values.
    

Immutability prevents accidental modification of a shared String object.

**2. String pool**

Java can reuse string literals from the string pool because their contents cannot change.

```
String a = "Java";
String b = "Java";

System.out.println(a == b); // true
```

**3. Thread safety**

Immutable strings can be safely shared between threads without synchronization for their contents.

**4. HashMap key reliability**

Strings are commonly used as HashMap keys. Their hash code and equality behaviour remain stable after insertion.

### **String vs StringBuilder vs StringBuffer**

|Feature|String|StringBuilder|StringBuffer|
|---|---|---|---|
|Mutable|No|Yes|Yes|
|Thread-safe for mutation|Safe to share due to immutability|No|Yes, synchronized methods|
|Performance for repeated appends|Can create many objects|Generally faster|Synchronization overhead|
|Use case|Fixed text|Single-threaded modifications|Shared mutable text with synchronized access|

**Interview-ready answer:**

"String is immutable for security, thread safety, string-pool reuse, and reliable hash-based collection behaviour. When I need frequent string modifications, I use StringBuilder instead of repeatedly creating new String objects."

## **5. Interface vs Abstract Class**

Both are used to achieve abstraction in Java, but they serve different purposes.

### **Interface**

An interface defines a contract that implementing classes must follow.

```
interface Payment {

    void pay(double amount);

    default void printStatus() {
        System.out.println("Payment initiated");
    }
}
```

Implementation:

```
class UpiPayment implements Payment {

    @Override
    public void pay(double amount) {
        System.out.println(
            "UPI payment: " + amount
        );
    }
}
```

### **Abstract class**

An abstract class can contain abstract methods, concrete methods, instance fields, and constructors.

```
abstract class Vehicle {

    protected String brand;

    Vehicle(String brand) {
        this.brand = brand;
    }

    abstract void start();

    void displayBrand() {
        System.out.println(brand);
    }
}
```

Implementation:

```
class Car extends Vehicle {

    Car(String brand) {
        super(brand);
    }

    @Override
    void start() {
        System.out.println("Car started");
    }
}
```

### **Comparison**

|Feature|Interface|Abstract class|
|---|---|---|
|Methods|Abstract, default, static, private|Abstract and concrete|
|Instance state|No ordinary per-instance fields|Can maintain instance fields|
|Constructor|No|Yes|
|Multiple inheritance|A class can implement multiple interfaces|A class can extend only one class|
|Access|Interface methods are public by default when abstract|Different access modifiers|
|Main purpose|Define capabilities/contracts|Share common state and behaviour|

**Java 8+ note:** Interfaces support default and static methods. Private interface methods were introduced in Java 9.

**Interview-ready answer:**

"I use an interface when I want to define a contract that multiple unrelated classes can implement. I use an abstract class when related classes need to share common state, constructors, or reusable implementation. Java allows a class to implement multiple interfaces but extend only one class."

# **Part 2: DSA Coding Questions**

For DSA interviews, explain your approach first, then write code, and finally discuss time and space complexity.

All solutions below use Java 21 and are suitable for practice.

## **6. Find the longest substring without repeating characters**

**Problem:**

Given a string, find the length of the longest substring that contains no repeated characters.

Example:

```
Input:  "abcabcbb"
Output: 3

Longest substring: "abc"
```

Other examples:

```
Input:  "bbbbb"
Output: 1

Input:  "pwwkew"
Output: 3
```

### **Approach: Sliding Window + HashSet**

Maintain:

- `left`: start of the current window.
    
- `right`: end of the current window.
    
- `HashSet`: characters currently in the window.
    
- `maxLength`: longest valid window found.
    

When a duplicate character appears, remove characters from the left until the duplicate is removed.

### **Java solution**

```
import java.util.HashSet;
import java.util.Set;

public class LongestSubstring {

    public static int lengthOfLongestSubstring(
            String s) {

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

        System.out.println(
            lengthOfLongestSubstring("abcabcbb")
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

|Character|Current window|Maximum|
|---|---|---|
|a|a|1|
|b|ab|2|
|c|abc|3|
|a|bca|3|
|b|cab|3|
|c|abc|3|

The maximum length is 3.

### **Complexity**

- Time: O(n), because each character enters and leaves the window at most once.
    
- Space: O(min(n, alphabet size)) for the set.
    

**Interview tip:** This is a classic sliding-window problem. Remember the difference between a substring (contiguous) and a subsequence (not necessarily contiguous).

## **7. Find the first non-repeating character in a string**

**Problem:**

Find the first character that occurs exactly once.

Example:

```
Input:  "swiss"
Output: "w"
```

Frequency:

```
s → 3
w → 1
i → 1
```

The first non-repeating character is `w`.

### **Approach: LinkedHashMap**

Why `LinkedHashMap`?

- HashMap stores key-value pairs.
    
- LinkedHashMap additionally preserves insertion order.
    
- We need the first character whose frequency is one.
    

### **Java solution**

```
import java.util.LinkedHashMap;
import java.util.Map;

public class FirstNonRepeating {

    public static Character findFirst(String s) {

        Map<Character, Integer> map =
            new LinkedHashMap<>();

        for (char ch : s.toCharArray()) {
            map.merge(ch, 1, Integer::sum);
        }

        for (Map.Entry<Character, Integer> entry
                : map.entrySet()) {

            if (entry.getValue() == 1) {
                return entry.getKey();
            }
        }

        return null;
    }

    public static void main(String[] args) {

        System.out.println(findFirst("swiss"));
    }
}
```

Output:

```
w
```

### **Complexity**

- Time: O(n).
    
- Space: O(k), where k is the number of distinct characters.
    

### **Alternative approach**

Use an integer frequency array when the input is restricted to ASCII characters.

For general Unicode text, remember that Java `char` represents a UTF-16 code unit, not necessarily a complete Unicode character. For interview problems restricted to ordinary English characters, the `char` approach is usually acceptable.

**Interview-ready answer:**

"I use LinkedHashMap to count the frequency of each character while preserving insertion order. Then I iterate over the entries and return the first character whose count is one. This takes O(n) time."

## **8. Merge overlapping intervals**

**Problem:**

Given a list of intervals, merge all overlapping intervals.

Example:

```
Input:

[[1,3], [2,6], [8,10], [15,18]]

Output:

[[1,6], [8,10], [15,18]]
```

Because `[1,3]` and `[2,6]` overlap, they are merged into `[1,6]`.

### **Approach: Sorting + Greedy**

1. Sort intervals by their starting point.
    
2. Create a result list.
    
3. Compare the current interval with the last merged interval.
    
4. If they overlap, merge them.
    
5. Otherwise, add a new interval.
    

[LeetCode Feels Random Until You See These 14 Shapes | by Noah Byteforge | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/3HwYbdpIRLHhtSPFsxKplZSrC6bb4aXyy6gdv11aMRdBNC0x6loUD1DRKuMHfjggzLucRDeTm3kehhS4VX9BkZ3qU23bvL7Ne0jd8fAcaux6vceM3QuanASHicdmFYuJuXgZAZqKskCKkg_kGFcN4SomSVlXeDwwuYytWZUIPh0?purpose=inline)

[medium.com](https://medium.com/%40noahblogwriter2025/leetcode-feels-random-until-you-see-these-14-shapes-23b200dcd160?utm_source=chatgpt.com)

### **Java solution**

```
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class MergeIntervals {

    public static int[][] merge(int[][] intervals) {

        if (intervals == null || intervals.length == 0) {
            return new int[0][];
        }

        Arrays.sort(
            intervals,
            (a, b) -> Integer.compare(a[0], b[0])
        );

        List<int[]> result = new ArrayList<>();

        for (int[] interval : intervals) {

            if (result.isEmpty()) {
                result.add(interval);
                continue;
            }

            int[] last =
                result.get(result.size() - 1);

            if (interval[0] <= last[1]) {

                last[1] = Math.max(
                    last[1],
                    interval[1]
                );

            } else {

                result.add(interval);
            }
        }

        return result.toArray(new int[0][]);
    }

    public static void main(String[] args) {

        int[][] intervals = {
            {1, 3},
            {2, 6},
            {8, 10},
            {15, 18}
        };

        int[][] merged = merge(intervals);

        for (int[] interval : merged) {
            System.out.println(
                Arrays.toString(interval)
            );
        }
    }
}
```

Output:

```
[1, 6]
[8, 10]
[15, 18]
```

### **Complexity**

- Sorting: O(n log n).
    
- Merging: O(n).
    
- Total: O(n log n).
    
- Extra space: O(n) for the output, excluding sorting implementation details.
    

**Important:** This implementation modifies the input array through sorting and reuses its interval arrays. If the original input must remain unchanged, copy the intervals first.

**Interview-ready answer:**

"I sort intervals by their starting value. Then I iterate through them and compare each interval with the last interval in my result. If they overlap, I update the ending value to the maximum of both endpoints. Otherwise, I add a new interval. The overall time complexity is O(n log n)."

## **9. Find the Top K frequent elements**

**Problem:**

Given an integer array, return the K most frequent elements.

Example:

```
Input:
nums = [1,1,1,2,2,3]
k = 2

Output:
[1,2]
```

Frequency:

```
1 → 3 times
2 → 2 times
3 → 1 time
```

### **Approach: HashMap + PriorityQueue**

First calculate frequencies using HashMap.

Then use a min-heap of size K to keep only the K most frequent elements.

### **Java solution**

```
import java.util.*;

public class TopKFrequent {

    public static int[] topKFrequent(
            int[] nums, int k) {

        if (nums == null || k <= 0) {
            return new int[0];
        }

        Map<Integer, Integer> frequency =
            new HashMap<>();

        for (int num : nums) {
            frequency.merge(num, 1, Integer::sum);
        }

        if (k > frequency.size()) {
            throw new IllegalArgumentException(
                "k cannot exceed distinct elements"
            );
        }

        PriorityQueue<Integer> minHeap =
            new PriorityQueue<>(
                Comparator.comparingInt(
                    frequency::get
                )
            );

        for (int num : frequency.keySet()) {

            minHeap.offer(num);

            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        int[] result = new int[k];

        for (int i = 0; i < k; i++) {
            result[i] = minHeap.poll();
        }

        return result;
    }

    public static void main(String[] args) {

        int[] nums = {1, 1, 1, 2, 2, 3};

        System.out.println(
            Arrays.toString(topKFrequent(nums, 2))
        );
    }
}
```

One valid output:

```
[2, 1]
```

The order is not guaranteed to be descending by frequency.

### **Complexity**

Let:

- n = number of array elements.
    
- m = number of distinct elements.
    
- k = requested number of results.
    

|Operation|Complexity|
|---|---|
|Build frequency map|O(n)|
|Maintain min-heap|O(m log k)|
|Extract K elements|O(k log k)|
|Total|O(n + m log k)|

Space: O(m + k).

### **Alternative: Bucket sort**

Because a frequency cannot exceed n, we can create buckets indexed by frequency.

This can achieve O(n) time for this problem, using O(n) additional space.

**Interview-ready answer:**

"I first count frequencies using HashMap. Then I use a min-heap of size K. Whenever the heap size exceeds K, I remove the least frequent element. At the end, the heap contains the K most frequent elements. The time complexity is O(n + m log k), where m is the number of distinct elements."

# **Part 3: Multithreading and Java 8+**

## **10. synchronized vs volatile**

Both `synchronized` and `volatile` are used in multithreaded programming, but they solve different problems.

### **What is synchronized?**

`synchronized` is used to control access to shared resources and provide mutual exclusion.

Only one thread at a time can execute a synchronized block protected by the same monitor lock.

Example:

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

Without synchronization, multiple threads might read the same value and overwrite each other's updates.

### **What is volatile?**

`volatile` ensures visibility of changes to a variable across threads and establishes memory-ordering guarantees.

Example:

```
class SharedResource {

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

When one thread changes `running`, another thread reading it will observe the volatile write according to Java's memory model.

### **Important: volatile does not make compound operations atomic**

Consider:

```
private volatile int count = 0;

public void increment() {
    count++;
}
```

This is not thread-safe.

Why?

`count++` involves multiple steps:

```
1. Read count
2. Add 1
3. Write count
```

Two threads can interfere with each other.

Use `synchronized` or `AtomicInteger` instead.

### **Comparison**

|Feature|synchronized|volatile|
|---|---|---|
|Visibility|Yes|Yes|
|Mutual exclusion|Yes|No|
|Atomic compound operations|Yes, inside the same lock|No|
|Locking|Acquires monitor|No monitor lock|
|Typical use|Critical sections|Shared status/flags|

### **Interview-ready answer**

"`synchronized` provides mutual exclusion and visibility by using monitor locks. `volatile` provides visibility and ordering guarantees but does not provide mutual exclusion. I use volatile for simple shared flags and synchronized or atomic classes when multiple threads perform updates that must be atomic."

## **11. What is a deadlock? How can you prevent it?**

A deadlock occurs when two or more threads wait indefinitely for resources held by each other.

### **Example**

Suppose:

- Thread 1 holds Lock A and waits for Lock B.
    
- Thread 2 holds Lock B and waits for Lock A.
    

[All About Thread Deadlocks & Ways to Prevent Them (Java Example) | by Rezaur Rahman | Medium](https://images.openai.com/static-rsc-4/4poUIzi_NL9y6xiX1Ep_SXn5zXreWMVo0-6zTn3TFBdof8VWoJjvOWSOT8rg4yTGILQL_tYfF0JcggnyVV8awHdkrK-TePobdj7vOSR8GYyAB2OH9hT9b0nh_3rhWauH4Y0ioowFbpUVs-quM3lpFdHNdNtRCjTtan_5tt4VUM8?purpose=inline)

[medium.com](https://medium.com/%40rezaur.official/all-about-thread-deadlocks-ways-to-prevent-them-java-example-0c0bebb35e5c?utm_source=chatgpt.com)

### **Java example**

```
public class DeadlockExample {

    private static final Object lockA =
        new Object();

    private static final Object lockB =
        new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (lockA) {

                System.out.println("T1 acquired A");

                synchronized (lockB) {
                    System.out.println("T1 acquired B");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (lockB) {

                System.out.println("T2 acquired B");

                synchronized (lockA) {
                    System.out.println("T2 acquired A");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

This program can deadlock if each thread acquires its first lock before the other thread acquires its second lock.

### **Four necessary conditions for deadlock**

1. **Mutual exclusion:** A resource can be held by only one thread at a time.
    
2. **Hold and wait:** A thread holds one resource while waiting for another.
    
3. **No preemption:** Resources cannot simply be taken away.
    
4. **Circular wait:** Threads form a circular dependency.
    

Breaking at least one of these conditions prevents deadlock.

### **How can you prevent deadlock?**

**1. Maintain a consistent lock order**

Always acquire Lock A before Lock B.

```
synchronized (lockA) {
    synchronized (lockB) {
        // Critical section
    }
}
```

All code paths must follow the same order.

**2. Use tryLock()**

`ReentrantLock` supports timed lock acquisition.

```
ReentrantLock lockA = new ReentrantLock();
ReentrantLock lockB = new ReentrantLock();

if (lockA.tryLock()) {

    try {

        if (lockB.tryLock()) {

            try {
                // Perform work
            } finally {
                lockB.unlock();
            }
        }

    } finally {
        lockA.unlock();
    }
}
```

This example demonstrates the idea; production code should also handle interruption, retries, backoff, and lock acquisition policy.

**3. Keep synchronized blocks small**

Avoid holding locks while:

- Calling external APIs.
    
- Performing slow database operations.
    
- Waiting for user input.
    
- Performing unnecessary processing.
    

**4. Avoid unnecessary nested locks**

Reduce the number of shared locks and nested synchronization points.

### **How do you identify a deadlock?**

Use a thread dump:

```
jcmd <pid> Thread.print
```

Or:

```
jstack <pid>
```

Look for threads waiting on locks and deadlock detection information.

### **Does Thread.join() prevent deadlock?**

No.

`join()` makes one thread wait for another thread to finish.

If Thread A waits for Thread B and Thread B waits for Thread A, `join()` can itself be part of a deadlock.

**Interview-ready answer:**

"Deadlock happens when threads wait indefinitely for locks held by one another. I prevent it by acquiring locks in a consistent order, avoiding unnecessary nested locks, keeping critical sections small, and using timed lock acquisition such as tryLock() where appropriate. I can investigate deadlocks using thread dumps."

## **12. ExecutorService vs CompletableFuture**

Both are important for asynchronous programming in Java.

### **What is ExecutorService?**

`ExecutorService` manages a pool of worker threads and executes submitted tasks.

Instead of manually creating threads, we submit tasks to the executor.

Example:

```
import java.util.concurrent.*;

public class ExecutorExample {

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(3);

        try {

            Future<Integer> future =
                executor.submit(() -> 100 + 200);

            System.out.println(future.get());

        } catch (Exception e) {

            e.printStackTrace();

        } finally {

            executor.shutdown();
        }
    }
}
```

Output:

```
300
```

### **What is CompletableFuture?**

`CompletableFuture` represents the result of an asynchronous computation and provides methods to chain, combine, and handle asynchronous tasks.

Example:

```
import java.util.concurrent.*;

public class CompletableFutureExample {

    public static void main(String[] args) {

        CompletableFuture<Integer> future =
            CompletableFuture.supplyAsync(
                () -> 100 + 200
            );

        future.thenAccept(System.out::println);

        future.join();
    }
}
```

### **Important CompletableFuture methods**

|Method|Purpose|
|---|---|
|supplyAsync()|Execute task that returns a result|
|runAsync()|Execute task without a result|
|thenApply()|Transform result|
|thenAccept()|Consume result|
|thenCompose()|Chain another asynchronous computation|
|thenCombine()|Combine two independent results|
|exceptionally()|Recover from an exception|
|handle()|Process result or exception|
|allOf()|Wait for multiple futures|
|anyOf()|Complete when any one future completes|
|join()|Wait for completion and retrieve result|

### **Practical backend example**

Suppose an API needs to fetch:

- Customer information.
    
- Order information.
    
- Payment information.
    

These calls are independent, so they can run concurrently.

```
CompletableFuture<Customer> customerFuture =
    CompletableFuture.supplyAsync(
        () -> customerService.getCustomer(id),
        executor
    );

CompletableFuture<List<Order>> orderFuture =
    CompletableFuture.supplyAsync(
        () -> orderService.getOrders(id),
        executor
    );

CompletableFuture<Payment> paymentFuture =
    CompletableFuture.supplyAsync(
        () -> paymentService.getPayment(id),
        executor
    );

CompletableFuture.allOf(
    customerFuture,
    orderFuture,
    paymentFuture
).join();

Customer customer = customerFuture.join();
List<Order> orders = orderFuture.join();
Payment payment = paymentFuture.join();
```

Here, `executor` is a separately configured `ExecutorService`.

In production, configure timeouts, exception handling, cancellation behaviour, and bounded thread-pool capacity.

### **Comparison**

|Feature|ExecutorService|CompletableFuture|
|---|---|---|
|Main purpose|Execute and manage tasks|Compose asynchronous computations|
|Task submission|submit(), execute()|supplyAsync(), runAsync()|
|Result|Future|CompletableFuture|
|Chaining|Limited|Rich chaining APIs|
|Combining tasks|Manual coordination|thenCombine(), allOf(), anyOf()|
|Error handling|Usually manual Future handling|exceptionally(), handle()|
|Thread management|Executor manages threads|Uses an executor, common pool by default for many async methods|

### **Important interview point**

`CompletableFuture` does not automatically create a dedicated thread for every operation.

Many async methods without an explicit executor use `ForkJoinPool.commonPool()`.

For backend applications, it is often better to provide a dedicated, appropriately sized executor for blocking tasks.

**Interview-ready answer:**

"ExecutorService manages thread pools and executes submitted tasks. CompletableFuture provides a higher-level API for asynchronous computation, chaining, combining, and exception handling. I use ExecutorService when I need explicit control over task execution and thread pools, and CompletableFuture when I need to compose multiple asynchronous operations."

## **13. Explain Streams, Lambda Expressions, and Optional**

These are important Java 8 features.

### **A. Lambda Expressions**

A lambda expression is a concise way to represent an implementation of a functional interface.

Before Java 8:

```
Runnable runnable = new Runnable() {

    @Override
    public void run() {
        System.out.println("Running");
    }
};
```

With a lambda:

```
Runnable runnable = () ->
    System.out.println("Running");
```

Syntax:

```
(parameters) -> expression
```

Example:

```
(a, b) -> a + b
```

### **Functional interface**

A functional interface contains exactly one abstract method.

```
@FunctionalInterface
interface Calculator {

    int add(int a, int b);
}
```

Usage:

```
Calculator calculator =
    (a, b) -> a + b;

System.out.println(calculator.add(10, 20));
```

Output:

```
30
```


# **14. What are Virtual Threads in Java 21?**

**Virtual Threads are lightweight threads introduced as a final feature in Java 21 under Project Loom.**

They are designed to handle a large number of concurrent tasks efficiently, especially when applications perform blocking I/O operations such as database queries, REST API calls, and file operations.

## **1. Why were Virtual Threads introduced?**

Consider a Spring Boot application handling 10,000 HTTP requests.

Each request performs:

1. Receive an HTTP request.
    
2. Fetch data from a database.
    
3. Call an external REST API.
    
4. Wait for the response.
    
5. Return the result.
    

With traditional platform threads, a thread may remain occupied while waiting for I/O.

Creating and managing thousands of platform threads can consume significant memory and operating-system resources.

Virtual threads help solve this scalability problem.

## **2. Platform Threads vs Virtual Threads**

[Java Virtual Threads and Enterprise Scalability | by Viraj Shetty | Medium](https://images.openai.com/static-rsc-4/uIMXBncq-Dw__onVIfRvGSvtyU3zAMqjdYJYTcWqsoi1C1l49FijF9hTyC7vuVnmZVIylAWlXn7hgl3FsLNe4LOnd1V8yGOQQcDPxgGT6MvDgHyNKWtbivNuknvzWV1Lwq_nEbIX_br18B4EEGPgXbD0znpDm4NZaGJLLzji4bY?purpose=inline)

[medium.com](https://medium.com/%40viraj_63415/java-virtual-threads-and-enterprise-scalability-603fce70930d?utm_source=chatgpt.com)

|Feature|Platform Thread|Virtual Thread|
|---|---|---|
|Managed by|OS and JVM|JVM|
|Resource consumption|Relatively higher|Lightweight|
|Scheduling|OS scheduler|JVM scheduler|
|Creation|More expensive at scale|Lightweight|
|Best suited for|General-purpose tasks|High-concurrency blocking I/O|
|Thread pooling|Commonly used|Usually one virtual thread per task|

### **How do Virtual Threads work internally?**

Virtual threads are scheduled by the JVM onto platform threads called **carrier threads**.

- Virtual thread: Lightweight thread representing a task.
    
- Carrier thread: Platform thread that executes a virtual thread.
    
- Scheduler: JVM component that schedules virtual threads onto available carrier threads.
    

When a virtual thread performs certain blocking operations, the JVM can suspend it and release its carrier thread to execute another virtual thread.

When the operation completes, the virtual thread can be scheduled again.

This allows many virtual threads to share a smaller number of carrier threads.

## **3. How to create Virtual Threads in Java 21?**

**Approach 1: Thread.ofVirtual()**

```
public class VirtualThreadExample {

    public static void main(String[] args) {

        Thread thread = Thread.ofVirtual().start(() -> {

            System.out.println(
                "Running: " +
                Thread.currentThread()
            );

        });

    }
}
```

**Approach 2: Executors.newVirtualThreadPerTaskExecutor()**

This is particularly useful for backend applications.

```
import java.util.concurrent.*;

public class VirtualThreadExample {

    public static void main(String[] args) {

        try (ExecutorService executor =
                Executors.newVirtualThreadPerTaskExecutor()) {

            for (int i = 1; i <= 1000; i++) {

                int taskId = i;

                executor.submit(() -> {

                    System.out.println(
                        "Task: " + taskId +
                        " Thread: " +
                        Thread.currentThread()
                    );

                });
            }
        }
    }
}
```

Here:

- 1,000 tasks are submitted.
    
- Each task gets its own virtual thread.
    
- The JVM schedules virtual threads onto carrier threads.
    
- Try-with-resources closes the executor and waits for submitted tasks to finish.
    

## **4. Where should we use Virtual Threads?**

Virtual threads are especially useful for I/O-bound applications.

Examples:

- Spring Boot REST APIs.
    
- Database operations.
    
- External API integrations.
    
- File processing involving blocking I/O.
    
- Applications handling many concurrent requests.
    

### **Example: Backend API scenario**

Suppose an application needs to fetch customer details from an external service.

```
ExecutorService executor =
    Executors.newVirtualThreadPerTaskExecutor();

Future<String> future = executor.submit(() -> {

    return restClient.get()
            .uri("https://example.com/customers/101")
            .retrieve()
            .body(String.class);

});
```

This illustrates running a blocking REST call on a virtual thread. In a real application, manage the executor lifecycle and configure HTTP timeouts.

## **5. Are Virtual Threads faster than Platform Threads?**

Not necessarily.

Their main advantage is **scalability, not faster execution of individual tasks**.

|Workload|Virtual Threads|
|---|---|
|Many concurrent REST API calls|Very useful|
|Many blocking database operations|Useful, subject to DB connection limits|
|CPU-intensive calculations|Usually no significant benefit|
|Image processing|Not inherently faster|
|Large numbers of waiting tasks|Very useful|

For example, if your database connection pool supports only 30 connections, creating 10,000 virtual threads will not give you 10,000 database connections.

You still need connection-pool management, timeouts and concurrency limits.

## **6. What is Virtual Thread Pinning?**

This is an important Java 21 interview question.

In Java 21, a virtual thread can become pinned to its carrier thread in certain situations, including when it blocks inside a `synchronized` block or method.

Example:

```
synchronized void process() {

    callExternalApi(); // Potentially blocking
}
```

If the external API call blocks while the virtual thread holds this monitor, the carrier thread can remain occupied.

This can reduce scalability.

**How to avoid it?**

- Avoid long-running blocking operations inside synchronized sections.
    
- Keep synchronized blocks small.
    
- Don't hold locks unnecessarily while waiting for external services.
    

Note: Virtual-thread pinning behaviour has evolved in later Java versions. This explanation specifically describes Java 21.

## **7. How to enable Virtual Threads in Spring Boot?**

For Spring Boot versions supporting virtual threads, you can configure:

```
spring.threads.virtual.enabled=true
```

Requirements:

- Java 21 or compatible newer Java.
    
- A Spring Boot version that supports this property.
    
- Compatible application components and infrastructure.
    

Enabling virtual threads does not automatically remove database, HTTP connection-pool or downstream service limits.

# **1. Spring Boot & Microservices**

## **Q1. What is Dependency Injection (DI)?**

**Dependency Injection is a design pattern in which an object receives its dependencies from an external source instead of creating them itself.**

In Spring Boot, the Spring IoC container manages objects (beans) and injects their dependencies.

### **Without Dependency Injection**

```
public class EmployeeService {

    private EmployeeRepository repository =
            new EmployeeRepository();

}
```

Problems:

- EmployeeService is tightly coupled to EmployeeRepository.
    
- Difficult to replace the implementation.
    
- Unit testing becomes harder.
    

### **With Dependency Injection**

```
@Repository
public class EmployeeRepository {

    public void save() {
        System.out.println("Employee saved");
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

    public void saveEmployee() {
        repository.save();
    }
}
```

Spring automatically creates the repository bean and injects it into EmployeeService.

### **Types of Dependency Injection**

|Type|Description|
|---|---|
|Constructor Injection|Dependencies passed through constructor|
|Setter Injection|Dependencies passed through setter|
|Field Injection|Dependencies injected directly into fields|

**Recommended:** Constructor injection because it supports immutability, makes dependencies explicit, and is easier to unit test.

### **What is IoC?**

IoC stands for Inversion of Control.

Normally, our application creates and manages objects. With Spring IoC, the Spring container takes responsibility for creating, configuring, and managing beans.

**Interview answer:**

"Dependency Injection is a technique where Spring provides the required dependencies to a class rather than the class creating them itself. It is an implementation of Inversion of Control and helps achieve loose coupling, maintainability, and testability. I generally prefer constructor injection."

## **Q2. @Component vs @Service vs @Repository**

All three annotations are Spring stereotype annotations used to register classes as Spring-managed beans.

|Annotation|Purpose|Typical layer|
|---|---|---|
|`@Component`|Generic Spring bean|Any layer|
|`@Service`|Business logic|Service layer|
|`@Repository`|Database access|Repository/DAO layer|

### **@Component**

Used for general-purpose Spring-managed classes.

```
@Component
public class EmailUtility {

    public void sendEmail() {
        System.out.println("Email sent");
    }
}
```

### **@Service**

Used to represent business logic.

```
@Service
public class EmployeeService {

    public void createEmployee() {
        // Business logic
    }
}
```

### **@Repository**

Used for database access classes.

```
@Repository
public class EmployeeDao {

    // Database operations
}
```

An important difference: `@Repository` also participates in Spring's persistence exception translation, converting supported persistence exceptions into Spring's `DataAccessException` hierarchy.

`@Service` and `@Component` do not provide this specific persistence exception translation.

**Interview answer:**

"All three annotations register beans in the Spring container. Component is a generic stereotype, Service identifies business logic, and Repository identifies the data-access layer and supports persistence exception translation."

## **Q3. How does @Transactional work?**

`@Transactional` is used to manage database transactions declaratively in Spring.

It ensures that a group of database operations can be committed together or rolled back when an applicable failure occurs.

### **Example**

```
@Service
public class AccountService {

    private final AccountRepository repository;

    public AccountService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void transferMoney(
            Long fromId,
            Long toId,
            BigDecimal amount) {

        Account from = repository.findById(fromId)
                .orElseThrow();

        Account to = repository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        repository.save(from);
        repository.save(to);
    }
}
```

If an applicable exception occurs, Spring can roll back the transaction rather than leaving only one account updated.

### **How does it work internally?**

**Client calls Spring service**

**Spring AOP proxy intercepts the call**

**Transaction manager begins or joins a transaction**

**Business method executes**

**Success**

Commit

**Applicable failure**

Rollback

### **Important interview points**

1. Spring commonly uses proxy-based AOP for `@Transactional`.
    
2. By default, unchecked exceptions (`RuntimeException`) and `Error` cause rollback.
    
3. Checked exceptions do not cause rollback by default. Use `rollbackFor` when required.
    
4. The default propagation is `REQUIRED`.
    
5. A transaction generally applies to the configured transaction manager and its resources; it does not automatically create a distributed transaction across independent microservice databases.
    

### **What is the self-invocation problem?**

```
@Service
public class EmployeeService {

    public void process() {
        saveEmployee();
    }

    @Transactional
    public void saveEmployee() {
        // Database operation
    }
}
```

Here, `saveEmployee()` is called from the same class using an internal call.

In Spring's default proxy mode, this call bypasses the proxy, so the `@Transactional` annotation on `saveEmployee()` is not independently applied.

**Solution:** Move the transactional method into another Spring bean and call it through that bean's injected proxy.

**Interview answer:**

"Spring implements @Transactional mainly through AOP proxies. When an external caller invokes the proxied method, Spring's transaction interceptor starts or joins a transaction, executes the method, and commits or rolls back according to the transaction rules. By default, RuntimeException and Error trigger rollback, whereas checked exceptions do not."

## **Q4. What is the N+1 query problem in Hibernate/JPA?**

The N+1 problem occurs when Hibernate executes:

- One query to fetch a list of parent records.
    
- Additional N queries to fetch associated data for each parent.
    

### **Example**

Suppose we have:

- Department
    
- Employee
    

One department can have many employees.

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

Suppose we fetch 100 departments:

```
List<Department> departments =
        departmentRepository.findAll();

for (Department department : departments) {
    System.out.println(department.getEmployees().size());
}
```

Hibernate might execute:

```
SELECT * FROM department;
```

Then for each department:

```
SELECT * FROM employee
WHERE department_id = ?;
```

Total: 1 + 100 = 101 queries.

This is the N+1 problem.

### **How to solve it?**

**1. Fetch Join**

```
@Query("""
    SELECT DISTINCT d
    FROM Department d
    LEFT JOIN FETCH d.employees
""")
List<Department> findAllWithEmployees();
```

This fetches the departments and associated employees together.

**2. EntityGraph**

```
@EntityGraph(attributePaths = "employees")
List<Department> findAll();
```

**3. Batch Fetching**

Configure Hibernate batch fetching so that associated entities can be loaded in groups instead of one query per parent.

**4. DTO Projection**

Fetch only the columns required by the API rather than loading complete entity graphs.

### **Interview answer**

"The N+1 problem occurs when Hibernate first executes one query to fetch parent entities and then executes additional queries for each associated entity. It increases database round trips and affects API performance. We can solve it using fetch joins, EntityGraph, batch fetching, or DTO projections, depending on the use case."

## **Q5. How does JWT authentication work with Spring Security?**

JWT stands for JSON Web Token.

It is a compact token format commonly used to carry claims between a client and a server.

### **JWT structure**

A JWT contains three parts:

```
Header.Payload.Signature
```

1. Header: Token type and signing algorithm.
    
2. Payload: Claims such as user ID, subject, and roles.
    
3. Signature: Used to verify token integrity and authenticity.
    

Important: JWT payload is Base64URL encoded, not encrypted by default. Never store passwords or secrets in it.

### **JWT authentication flow**

**1. Client sends username and password**

**2. Spring Security authenticates credentials**

**3. Server generates signed JWT**

**4. Client sends JWT with subsequent requests**

**5. JWT filter validates token**

**6. SecurityContext is populated and authorization is checked**

### **Important Spring Security components**

|Component|Responsibility|
|---|---|
|AuthenticationManager|Coordinates authentication|
|UserDetailsService|Loads user information|
|PasswordEncoder|Verifies encoded passwords|
|JWT service|Generates and validates tokens|
|OncePerRequestFilter|Processes JWT on requests|
|SecurityContextHolder|Holds the current security context|
|SecurityFilterChain|Configures security rules|

### **Example request**

```
GET /api/employees/101
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

The JWT filter validates the token, establishes the authenticated user in the SecurityContext, and allows Spring Security to check the user's permissions.

**Interview answer:**

"In Spring Security, JWT authentication generally works through a custom OncePerRequestFilter. After successful login, the server generates a signed JWT. The client sends it in the Authorization Bearer header with subsequent requests. The filter validates the signature and expiry, extracts the claims, and establishes authentication in the SecurityContextHolder. Spring Security then checks authorization."

## **Q6. How do microservices communicate with each other?**

Microservices generally communicate using two approaches.

### **1. Synchronous communication**

The calling service waits for a response.

Examples:

- REST APIs over HTTP.
    
- gRPC.
    

Example:

```
Order Service
     |
     | HTTP request
     v
Payment Service
     |
     | HTTP response
     v
Order Service
```

Spring example using RestClient:

```
@Service
public class PaymentClient {

    private final RestClient restClient;

    public PaymentClient(RestClient.Builder builder) {
        this.restClient = builder
                .baseUrl("http://payment-service")
                .build();
    }

    public String getPaymentStatus(Long orderId) {

        return restClient.get()
                .uri("/payments/{id}", orderId)
                .retrieve()
                .body(String.class);
    }
}
```

### **2. Asynchronous communication**

The sending service publishes a message or event. The receiving service processes it independently.

Common technologies:

- Apache Kafka
    
- RabbitMQ
    

Example:

```
Order Service
      |
      | OrderCreated event
      v
    Kafka
      |
      v
Inventory Service
```

### **Comparison**

|Synchronous|Asynchronous|
|---|---|
|Waits for response|Does not require immediate response|
|Tightly coupled in runtime|More decoupled in runtime|
|REST, gRPC|Kafka, RabbitMQ|
|Immediate response use cases|Event-driven workflows|
|Downstream failure can affect caller|Can buffer work, but introduces eventual consistency|

### **When should we use which?**

- REST: When an immediate response is needed.
    
- Kafka: When event streaming, replay, or high-throughput event processing is important.
    
- RabbitMQ: When message routing, task queues, or delivery patterns are important.
    

**Interview answer:**

"Microservices communicate using synchronous protocols like REST and gRPC or asynchronous messaging systems like Kafka and RabbitMQ. I would choose REST when an immediate response is required and messaging when services should be loosely coupled or process events asynchronously."

# **2. SQL & Databases**

## **Q7. INNER JOIN vs LEFT JOIN**

JOIN combines rows from two or more tables based on a related column.

Consider these tables:

**Employee**

|id|name|department_id|
|---|---|---|
|1|Amit|10|
|2|Rahul|20|
|3|Priya|30|
|4|Sneha|NULL|

**Department**

|id|department_name|
|---|---|
|10|IT|
|20|HR|
|40|Finance|

### **INNER JOIN**

Returns only matching records from both tables.

```
SELECT e.name, d.department_name
FROM Employee e
INNER JOIN Department d
    ON e.department_id = d.id;
```

Result:

|name|department_name|
|---|---|
|Amit|IT|
|Rahul|HR|

Priya and Sneha are excluded because they do not have matching departments.

### **LEFT JOIN**

Returns all records from the left table and matching records from the right table.

```
SELECT e.name, d.department_name
FROM Employee e
LEFT JOIN Department d
    ON e.department_id = d.id;
```

Result:

|name|department_name|
|---|---|
|Amit|IT|
|Rahul|HR|
|Priya|NULL|
|Sneha|NULL|

### **Difference**

|INNER JOIN|LEFT JOIN|
|---|---|
|Only matching rows|All left-table rows|
|Non-matching left rows excluded|Non-matching right values become NULL|
|Useful for matching records|Useful when unmatched records must also be shown|

**Interview answer:**

"INNER JOIN returns only matching records from both tables, whereas LEFT JOIN returns all records from the left table and matching records from the right table. If no match exists, the right-side columns contain NULL."

## **Q8. How do indexes improve query performance?**

An index is a database data structure that helps locate rows faster without scanning the entire table.

Think of an index in a book: instead of reading every page to find a topic, you use the index to locate the relevant page.

### **Without an index**

```
SELECT *
FROM Employee
WHERE email = 'amit@example.com';
```

The database may perform a full table scan.

### **With an index**

```
CREATE INDEX idx_employee_email
ON Employee(email);
```

The database can use the index to locate matching rows more efficiently.

### **Common index types**

|Index|Purpose|
|---|---|
|B-tree|General-purpose indexing for equality and range searches|
|Unique|Prevents duplicate indexed values|
|Composite|Index on multiple columns|
|Full-text|Text search|
|Hash|Efficient equality lookups in supported database engines|

### **Composite index example**

```
CREATE INDEX idx_employee_dept_salary
ON Employee(department_id, salary);
```

This index can be useful for queries filtering by `department_id`, and often for queries filtering by both `department_id` and `salary`.

Column order matters. A composite index on `(department_id, salary)` generally does not provide the same usefulness for a query filtering only by `salary`.

### **Disadvantages of indexes**

- Consume additional storage.
    
- Slow down INSERT, UPDATE, and DELETE operations because indexes may need maintenance.
    
- Too many indexes can hurt write performance.
    
- Indexes may not help queries that return a large proportion of the table.
    

**Interview answer:**

"Indexes improve query performance by reducing the number of rows the database must scan. They are especially useful for frequently filtered, joined, or sorted columns. However, indexes consume storage and add overhead to insert, update, and delete operations, so they should be created based on actual query patterns."

## **Q9. Explain ACID properties.**

ACID represents four important properties of database transactions.

|Property|Meaning|
|---|---|
|Atomicity|All operations succeed or the transaction is rolled back|
|Consistency|A transaction preserves database constraints and rules|
|Isolation|Concurrent transactions are isolated according to the selected isolation level|
|Durability|Committed changes survive failures according to the database's durability guarantees|

### **Example: Bank transfer**

Suppose ₹1,000 is transferred from Account A to Account B.

1. Deduct ₹1,000 from A.
    
2. Add ₹1,000 to B.
    

**Atomicity:** Both operations succeed or neither does.

**Consistency:** Account balance and business constraints remain valid.

**Isolation:** Concurrent transactions should not cause invalid balance updates.

**Durability:** After successful commit, the transaction remains persisted even after a database restart, subject to the database's durability configuration.

**Interview answer:**

"ACID ensures reliable database transactions. Atomicity means all or nothing, Consistency maintains valid database states, Isolation controls the effects of concurrent transactions, and Durability ensures committed changes persist."

## **Q10. What are transaction isolation levels?**

Isolation levels control how concurrent transactions interact with each other.

### **Four standard isolation levels**

|Isolation level|Dirty reads|Non-repeatable reads|Phantom reads|
|---|---|---|---|
|READ UNCOMMITTED|Possible|Possible|Possible|
|READ COMMITTED|Prevented|Possible|Possible|
|REPEATABLE READ|Prevented|Prevented|Possible under the SQL standard|
|SERIALIZABLE|Prevented|Prevented|Prevented|

Actual behaviour can vary by database engine and implementation.

### **1. Dirty Read**

A transaction reads uncommitted changes from another transaction.

### **2. Non-repeatable Read**

A transaction reads the same row twice and gets different values because another transaction updated and committed it in between.

### **3. Phantom Read**

A transaction repeats a query and sees additional or missing rows because another transaction inserted or deleted matching rows.

### **Example in Spring Boot**

```
@Transactional(
    isolation = Isolation.READ_COMMITTED
)
public void updateEmployee() {

    // Database operations
}
```

Spring supports setting isolation through the `@Transactional` annotation, subject to the transaction manager and database.

### **Interview answer**

"Transaction isolation levels control how transactions see changes made by concurrent transactions. The four standard levels are Read Uncommitted, Read Committed, Repeatable Read, and Serializable. Higher isolation generally provides stronger consistency but can reduce concurrency and increase locking or contention."

## **Q11. How would you optimize a slow SQL query?**

I would follow a systematic approach instead of immediately adding indexes.

### **Step-by-step approach**

**Step 1: Identify the slow query**

Use:

- Database slow query logs.
    
- Application performance monitoring.
    
- Query execution metrics.
    

**Step 2: Examine the execution plan**

```
EXPLAIN
SELECT *
FROM Employee
WHERE department_id = 10;
```

For supported databases, `EXPLAIN ANALYZE` can provide actual execution information.

Look for:

- Full table scans.
    
- Unused or unsuitable indexes.
    
- Expensive joins.
    
- Large sorts.
    
- High row estimates or actual row counts.
    

**Step 3: Create appropriate indexes**

```
CREATE INDEX idx_employee_department
ON Employee(department_id);
```

Do this only when the query pattern and execution plan justify it.

**Step 4: Avoid unnecessary columns**

Instead of:

```
SELECT *
FROM Employee;
```

Prefer:

```
SELECT id, name, salary
FROM Employee;
```

**Step 5: Optimize joins and filters**

- Use appropriate join conditions.
    
- Avoid unnecessary joins.
    
- Check data types in comparison conditions.
    
- Avoid applying functions to indexed columns where that prevents efficient index use.
    

**Step 6: Check application-level issues**

Sometimes the SQL query itself is not the main problem.

Check:

- Hibernate N+1 queries.
    
- Database connection pool exhaustion.
    
- Long-running transactions.
    
- Lock waits.
    
- Excessive data transfer.
    
- Missing pagination.
    

**Interview answer:**

"First, I identify the slow query using logs or monitoring. Then I analyze its execution plan using EXPLAIN or EXPLAIN ANALYZE. I check table scans, indexes, joins, filtering conditions, and the number of rows processed. I also check for Hibernate N+1 queries, connection pool issues, and unnecessary data retrieval. Finally, I measure the query again to confirm the improvement."

# **3. System Design & Production Scenarios**

## **Q12. How would you implement Redis caching in Spring Boot?**

Redis is an in-memory data store commonly used as a cache to reduce database load and improve response times.

### **Why use Redis?**

Suppose an API frequently retrieves employee details.

Without caching:

```
Client → Spring Boot → MySQL → Response
```

Every request queries the database.

With Redis:

```
Client → Spring Boot → Redis
                         |
                  Cache hit? 
                    /    \
                  Yes     No
                  |        |
               Response  MySQL
                           |
                      Store in Redis
                           |
                        Response
```

### **Implement Redis caching using Spring Boot**

**Step 1: Add dependencies**

For Spring Boot with Maven:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

**Step 2: Configure Redis**

```
spring.data.redis.host=localhost
spring.data.redis.port=6379
```

**Step 3: Enable caching**

```
@SpringBootApplication
@EnableCaching
public class EmployeeApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            EmployeeApplication.class, args
        );
    }
}
```

**Step 4: Use @Cacheable**

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    @Cacheable(value = "employees", key = "#id")
    public Employee getEmployee(Long id) {

        System.out.println("Fetching from database");

        return repository.findById(id)
                .orElseThrow();
    }
}
```

When the same employee ID is requested again, Spring checks the cache first. If a cached value exists, the database method does not need to execute.

**Step 5: Update the cache**

```
@CachePut(value = "employees", key = "#employee.id")
public Employee updateEmployee(Employee employee) {

    return repository.save(employee);
}
```

**Step 6: Evict cache**

```
@CacheEvict(value = "employees", key = "#id")
public void deleteEmployee(Long id) {

    repository.deleteById(id);
}
```

### **Important caching concepts**

|Annotation|Purpose|
|---|---|
|`@EnableCaching`|Enables Spring caching|
|`@Cacheable`|Reads from cache or executes method and stores result|
|`@CachePut`|Always executes method and updates cache|
|`@CacheEvict`|Removes cached data|

### **What problems should you consider?**

- Cache expiration (TTL).
    
- Cache invalidation after updates.
    
- Cache stampede when many requests miss simultaneously.
    
- Serialization and deserialization.
    
- Redis availability and fallback behaviour.
    
- Sensitive information in cached values.
    
- Cache consistency across application instances.
    

**Interview answer:**

"I would use Redis to cache frequently accessed data. In Spring Boot, I can integrate Redis using Spring Data Redis and enable caching with @EnableCaching. I would use @Cacheable to retrieve and cache data, @CachePut to update cached values, and @CacheEvict to remove stale entries. I would also configure TTL and consider cache consistency."

## **Q13. Design a rate limiter for a REST API.**

A rate limiter controls how many requests a client can send within a specified time period.

### **Why is rate limiting required?**

Suppose one client sends 10,000 requests per minute to an API.

This can:

- Overload application servers.
    
- Exhaust database connections.
    
- Increase response times.
    
- Affect other users.
    
- Enable abuse or denial-of-service behaviour.
    

### **Example requirement**

Allow each authenticated user:

- 100 requests per minute.
    
- Reject requests exceeding the limit.
    
- Return HTTP 429 Too Many Requests.
    

### **Common rate-limiting algorithms**

|Algorithm|Explanation|
|---|---|
|Fixed Window|Allows a fixed number of requests per time window|
|Sliding Window|Tracks requests across a moving time window|
|Token Bucket|Requests consume tokens; tokens refill over time|
|Leaky Bucket|Processes requests at a controlled rate|

### **Token Bucket example**

Suppose:

- Bucket capacity = 100 tokens.
    
- Refill rate = 100 tokens per minute.
    
- Each request consumes one token.
    

If tokens are available, allow the request.

If no tokens are available, reject it.

## **Token Bucket**

**Bucket capacity**

# **100**

Illustrative state: 65 tokens remaining

Request allowed: token available

Request rejected: no token

### **How would you implement it in microservices?**

A possible architecture:

```
Client
  |
  v
API Gateway
  |
  v
Rate Limiter
  |
  v
Redis
  |
  v
Microservice
```

Redis can maintain request counters or token-bucket state across multiple application instances.

For atomic updates, use Redis Lua scripts or another suitable atomic operation. A simple GET followed by SET is not sufficient for concurrent requests.

### **Response when the limit is exceeded**

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

### **What would you use as the rate-limit key?**

Depending on the application:

- User ID.
    
- API key.
    
- Tenant ID.
    
- IP address.
    
- Combination of user and endpoint.
    

For authenticated APIs, user ID or API key is often more reliable than IP alone.

**Interview answer:**

"I would implement rate limiting at the API Gateway or application layer using Redis to maintain shared request state across instances. I would consider the Token Bucket or Sliding Window algorithm. When the client exceeds its limit, I would return HTTP 429 with a Retry-After header. Redis atomic operations are important to handle concurrent requests correctly."

## **Q14. How would you prevent duplicate processing when an API request is retried?**

This is an important production-level question, especially for payments, orders, and financial transactions.

### **Problem scenario**

A client sends a payment request.

```
POST /api/payments
```

The server processes the payment successfully, but the response gets lost due to a network issue.

The client assumes the request failed and retries.

Without protection, the payment could be processed twice.

### **Solution: Idempotency**

Idempotency means performing the same operation multiple times with the same request identity produces the same intended business result as performing it once.

### **Step 1: Client sends an idempotency key**

```
POST /api/payments
Idempotency-Key: payment-12345
```

### **Step 2: Server checks whether the key already exists**

A database table might contain:

|idempotency_key|status|response|
|---|---|---|
|payment-12345|SUCCESS|Payment completed|

If the key already exists, return the stored result instead of creating another payment.

### **Step 3: Process and save atomically**

Conceptual Java example:

```
@Transactional
public PaymentResponse createPayment(
        String idempotencyKey,
        PaymentRequest request) {

    Optional<Payment> existing =
            paymentRepository.findByIdempotencyKey(
                    idempotencyKey
            );

    if (existing.isPresent()) {
        return toResponse(existing.get());
    }

    Payment payment = new Payment();
    payment.setIdempotencyKey(idempotencyKey);
    payment.setStatus("SUCCESS");

    paymentRepository.save(payment);

    return toResponse(payment);
}
```

This is an illustrative example. A production implementation needs stronger concurrency handling.

### **Important: What if two identical requests arrive simultaneously?**

Both requests might check the database before either has inserted a record.

A robust implementation should use:

1. A unique database constraint on the idempotency key.
    
2. A transaction to persist the request identity and business state.
    
3. Correct handling of duplicate-key conflicts.
    
4. A stored response or processing status.
    
5. A request-payload hash to reject reuse of the same key for a different operation.
    

For external payment providers, use their idempotency mechanism where available.

**Interview answer:**

"I would use an idempotency key generated by the client for each logical request. The server stores that key with the transaction and enforces uniqueness at the database level. If the same request is retried, the server returns the existing result instead of processing it again. I would also handle concurrent requests and use the payment provider's idempotency support when available."

## **Q15. An API becomes slow in production. How would you debug it?**

This is a common production troubleshooting question.

Suppose an API previously responded in 200 milliseconds but now takes 5 seconds.

I would investigate systematically.

### **Step 1: Confirm the problem**

Check:

- Which API is slow?
    
- When did the slowdown start?
    
- Is it affecting all users or specific users?
    
- Is it continuous or intermittent?
    
- What are p50, p95 and p99 response times?
    

### **Step 2: Check application monitoring**

Look at:

- CPU usage.
    
- Memory usage.
    
- Garbage collection.
    
- Thread count.
    
- Request throughput.
    
- Error rate.
    
- Database connection pool.
    

### **Step 3: Check database performance**

Investigate:

- Slow SQL queries.
    
- Missing indexes.
    
- Full table scans.
    
- N+1 queries.
    
- Lock waits.
    
- Connection pool exhaustion.
    
- Long-running transactions.
    

### **Step 4: Check external dependencies**

The application may be waiting for:

- Third-party REST APIs.
    
- Payment services.
    
- Other microservices.
    
- Message brokers.
    

Check downstream latency, timeouts, and retries.

### **Step 5: Use distributed tracing**

Tools such as OpenTelemetry-compatible tracing systems can help identify which service or operation is consuming the most time.

### **Example**

Suppose the trace shows:

|Operation|Time|
|---|---|
|API Gateway|20 ms|
|Employee Service|50 ms|
|MySQL query|100 ms|
|External API|4,500 ms|
|Response processing|30 ms|

The external API is the main bottleneck.

Possible actions:

- Configure appropriate timeouts.
    
- Add a circuit breaker.
    
- Cache suitable data.
    
- Use asynchronous processing if the business flow permits.
    
- Improve the downstream integration.
    

**Interview answer:**

"First, I would confirm the slowdown using application metrics and response-time percentiles. Then I would use distributed tracing and logs to identify where time is being spent. I would check database queries, connection pools, CPU, memory, GC, thread usage, and external API latency. After identifying the bottleneck, I would apply a targeted fix and compare performance metrics before and after."

## **Q16. How would you implement logging, monitoring, and exception handling in microservices?**

These are three different but related responsibilities.

### **A. Logging**

Logging records application events and errors.

In Spring Boot, use SLF4J with Logback.

```
@Service
public class EmployeeService {

    private static final Logger log =
            LoggerFactory.getLogger(EmployeeService.class);

    public void processEmployee(Long id) {

        log.info("Processing employee: {}", id);

        try {
            // Business logic
        } catch (Exception e) {
            log.error(
                "Failed to process employee: {}",
                id,
                e
            );
            throw e;
        }
    }
}
```

Common log levels:

|Level|Purpose|
|---|---|
|TRACE|Very detailed diagnostic information|
|DEBUG|Development and debugging|
|INFO|Normal application events|
|WARN|Potential problems|
|ERROR|Errors and failures|

Use structured logs and include correlation IDs or trace IDs so requests can be followed across services.

Never log passwords, JWTs, access tokens, or sensitive personal information.

### **B. Monitoring**

Monitoring helps us understand application health and performance.

Useful metrics include:

- CPU and memory.
    
- API response time.
    
- Request count.
    
- Error rate.
    
- Database connection pool usage.
    
- JVM heap and GC.
    
- Kafka consumer lag.
    

Common technologies:

|Tool|Purpose|
|---|---|
|Spring Boot Actuator|Application health and metrics endpoints|
|Micrometer|Metrics instrumentation|
|Prometheus|Metrics collection|
|Grafana|Dashboards|
|OpenTelemetry|Traces and telemetry|
|Jaeger / Tempo|Distributed trace visualization|
|ELK / OpenSearch|Centralized log search|

### **C. Global exception handling**

Use `@RestControllerAdvice` to handle exceptions consistently.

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

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGeneral(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Internal server error");
    }
}
```

For a production application, prefer a standard error response DTO containing fields such as:

- Timestamp.
    
- HTTP status.
    
- Error code.
    
- User-safe message.
    
- Request path.
    
- Trace ID.
    

Do not expose stack traces or internal database details to clients.

**Interview answer:**

"I would use SLF4J for application logging, Spring Boot Actuator and Micrometer for metrics, and distributed tracing through OpenTelemetry. For exception handling, I would use @RestControllerAdvice and @ExceptionHandler to return consistent error responses. I would also propagate correlation or trace IDs across microservices to simplify debugging."

# **4. Managerial / HR Questions**

These questions are especially important because the interviewer wants to understand your actual work, communication, ownership, and decision-making.

## **Q17. Explain your current project architecture.**

Based on the professional project details you've shared, your project is FACTS (Financial Accounting and Customer Management System), used in the travel and tourism finance domain.

You can explain it using a layered architecture.

### **Architecture overview**

**Client / Frontend**

Sends requests to backend APIs

**Controller Layer**

Handles HTTP requests and responses

**Service Layer**

Business logic and validations

**Repository / DAO Layer**

Database access using Hibernate / JDBC

**MySQL Database**

Stores application and financial data

**External CO₂ Emissions API**

Third-party integration for invoice workflows

### **Interview-ready answer**

My current project is FACTS, which stands for Financial Accounting and Customer Management System. It belongs to the travel and tourism finance domain.

The application follows a layered architecture with Controller, Service, and Repository/DAO layers.

The Controller layer handles incoming requests, the Service layer contains business logic, and the Repository or DAO layer interacts with the database using technologies such as Hibernate and JDBC. MySQL is used for data storage.

The application also has an integration with a third-party CO₂ emissions API as part of invoice workflows.

My work involves Java backend development, debugging, understanding existing code, implementing changes, and manual testing. The project has a relatively large Java codebase, so understanding existing functionality and avoiding regression issues are important.

**Be prepared for these follow-up questions:**

1. What exactly was your contribution?
    
2. Which modules did you work on?
    
3. How does a request flow from Controller to Database?
    
4. How did you integrate the CO₂ API?
    
5. How did you handle API failures?
    
6. How did you test your changes?
    
7. What challenges did you face in the existing codebase?
    

Only describe implementation details that you personally worked on or can confidently explain.

## **Q18. Describe a challenging production issue you resolved.**

The interviewer wants to evaluate:

- Problem-solving ability.
    
- Debugging skills.
    
- Ownership.
    
- Communication.
    
- How you prevent recurrence.
    

Use the STAR method:

|Step|Meaning|
|---|---|
|S – Situation|What was happening?|
|T – Task|What were you responsible for?|
|A – Action|What steps did you take?|
|R – Result|What was the outcome?|

### **How to prepare this answer**

You have mentioned your work involving the CO₂ emissions API integration in invoice workflows. This could be a suitable topic if you personally encountered and resolved a challenging issue during that work.

Use this structure:

**Situation:** In my project, we integrated a third-party CO₂ emissions API into the invoice workflow.

**Task:** My responsibility was to understand the integration flow and work on the backend functionality related to this integration.

**Action:** I investigated the relevant code, followed the request flow, checked the API integration behaviour, and worked on the issue using debugging and testing.

**Result:** Explain the actual issue you resolved, the specific change you made, and how you verified the result.

The experience helped me improve my understanding of third-party API integrations, debugging, and existing application workflows.

Important: This is a preparation structure, not a claim that a particular production failure happened. Fill in the actual issue, your actions, and the verified outcome. Do not invent downtime, customer impact, performance improvements, or metrics.

## **Q19. Why do you want to join EY?**

[How to Ace Your EY Interview: Insights & Tips for Success](https://images.openai.com/static-rsc-4/SHoxZjr1iPKfkXzM2qPm45Fu_ojl_bKY-7hhZdSpbcLdEWOiYwYqAJbPHDInZw1ihAlvUHVUWOlaXezYi8bKfRaVxiGhoGkI_9Qcb6SjwZM755XJSaTER_g6mzLCwF0wcodlbWPa3ca0f1GmoFpnz9cFO8W9ieE894sjKmQLQnQ?purpose=inline)

EY (Ernst & Young)

Your answer should connect three things:

1. Your Java backend experience.
    
2. Your interest in learning and solving business problems.
    
3. The opportunity to contribute and grow at EY.
    

### **Interview-ready answer**

I want to join EY because I see it as an opportunity to work on challenging technology projects and strengthen my backend development skills.

I have approximately two years of experience working with Java backend technologies, including Java, Spring Boot, REST APIs, Hibernate, and SQL.

I am particularly interested in improving my knowledge of backend architecture, enterprise application development, and scalable systems.

I believe EY would provide an environment where I can contribute using my existing skills, learn from experienced professionals, and grow as a Java Backend Developer.

I am looking for a role where I can take more technical responsibility and continuously improve my problem-solving abilities.

**Tip:** If the job description mentions specific technologies or a particular business domain, connect your answer to those requirements rather than relying entirely on generic company praise.

## **Q20. Tell me about a technical decision you made and its trade-offs.**

The interviewer wants to know whether you understand why a technical solution was selected rather than simply knowing how to write code.

A good example for a Java backend developer is choosing constructor injection instead of field injection.

### **Example: Constructor Injection vs Field Injection**

**Decision:** Prefer constructor injection for service dependencies.

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

**Benefits:**

- Dependencies are explicit.
    
- Supports final fields and immutability.
    
- Easier unit testing.
    
- Makes required dependencies clear.
    

**Trade-off:**

- Constructors can become lengthy when a class has too many dependencies.
    
- A class with many dependencies may indicate that it has too many responsibilities.
    

### **Interview-ready answer**

One technical decision I prefer in Spring Boot development is using constructor-based dependency injection instead of field injection.

I prefer constructor injection because dependencies are clearly defined, fields can be final, and unit testing becomes easier because dependencies can be passed directly.

One trade-off is that the constructor can become lengthy if a class has too many dependencies. In that situation, I would review the class responsibilities rather than simply hiding the dependencies.

I consider maintainability, testability, and code readability when choosing an implementation approach.

**Important:** Present this as a technical approach you understand and prefer. If asked for a decision you actually made in your professional project, give a real example from your work.

## **Q21. Explain the time and space complexity of your coding solutions.**

This question checks your DSA fundamentals.

### **What is Time Complexity?**

Time complexity describes how an algorithm's execution work grows as input size increases.

It is usually expressed using Big O notation.

### **Common time complexities**

|Complexity|Name|Example|
|---|---|---|
|O(1)|Constant|HashMap lookup, average case|
|O(log n)|Logarithmic|Binary search|
|O(n)|Linear|Single array traversal|
|O(n log n)|Linearithmic|Merge sort|
|O(n²)|Quadratic|Nested loops over an array|
|O(2ⁿ)|Exponential|Some recursive subset algorithms|

### **Example 1: Find maximum element**

```
public static int findMax(int[] arr) {

    int max = arr[0];

    for (int num : arr) {
        if (num > max) {
            max = num;
        }
    }

    return max;
}
```

- Time complexity: O(n), because we visit each element once.
    
- Auxiliary space complexity: O(1), because we use only one extra variable.
    

### **Example 2: Two Sum using HashMap**

```
public static int[] twoSum(int[] nums, int target) {

    Map<Integer, Integer> map = new HashMap<>();

    for (int i = 0; i < nums.length; i++) {

        int complement = target - nums[i];

        if (map.containsKey(complement)) {
            return new int[]{
                map.get(complement), i
            };
        }

        map.put(nums[i], i);
    }

    return new int[]{};
}
```

- Time complexity: O(n) average case.
    
- Space complexity: O(n), because the HashMap can store up to n elements.
    

### **Example 3: Sorting an array**

```
Arrays.sort(arr);
```

For Java's primitive array sorting, the implementation uses Dual-Pivot Quicksort. Its documented performance is O(n log n) for typical cases and O(n²) in the worst case.

For interview purposes, always identify the actual algorithm before stating its complexity.

### **How to explain complexity in an interview**

Use this format:

1. Explain how many times the algorithm traverses the input.
    
2. Explain the data structures used.
    
3. State time complexity.
    
4. State auxiliary space complexity.
    
5. Explain why you selected that approach.
    

**Interview answer:**

"Time complexity describes how the execution time grows with input size, while space complexity describes the additional memory required. For example, a single array traversal takes O(n) time and O(1) auxiliary space. If I use a HashMap to solve Two Sum, the average time complexity is O(n), and the additional space complexity is O(n)."