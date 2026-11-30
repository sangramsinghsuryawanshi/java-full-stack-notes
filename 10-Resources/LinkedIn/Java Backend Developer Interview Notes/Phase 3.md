## **Common Employee class**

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

Example employee data:

```
List<Employee> employees = Arrays.asList(
    new Employee(1, "Amit", "IT", 60000),
    new Employee(2, "Rahul", "HR", 40000),
    new Employee(3, "Priya", "IT", 80000),
    new Employee(4, "Sneha", "Finance", 50000),
    new Employee(5, "Vijay", "HR", 70000),
    new Employee(6, "Neha", "Finance", 90000)
);
```

## **Part 1: Coding questions**

### **1. Find the second-highest salary**

**Approach:** Get distinct salaries, sort them in descending order, skip the highest and retrieve the next value.

```
Optional<Double> secondHighest = employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst();

secondHighest.ifPresent(System.out::println);
```

**Output:** `80000.0`

Important: `distinct()` ensures employees with the same salary are not counted as separate salary ranks.

### **2. Find the highest salary in each department**

**Approach:** Group employees by department and find the maximum salary in each group.

```
Map<String, Optional<Employee>> result =
        employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment,
            Collectors.maxBy(
                Comparator.comparingDouble(Employee::getSalary)
            )
        ));

result.forEach((department, employee) ->
        System.out.println(department + " : " +
                employee.map(Employee::getSalary).orElse(0.0))
);
```

### **3. Find duplicate elements in a list**

```
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 2, 4, 5, 1, 6);

Set<Integer> seen = new HashSet<>();

Set<Integer> duplicates = numbers.stream()
        .filter(n -> !seen.add(n))
        .collect(Collectors.toSet());

System.out.println(duplicates);
```

**Output:** `[1, 2]` (set order is not guaranteed).

How it works:

- `seen.add(n)` returns `true` for a new element.
    
- It returns `false` when the element already exists.
    
- `filter()` keeps elements for which `add()` returns `false`.
    

### **4. Find the first non-repeated character in a string**

```
String input = "swiss";

Map<Character, Long> frequency =
        input.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
            Function.identity(),
            LinkedHashMap::new,
            Collectors.counting()
        ));

Optional<Character> result = frequency.entrySet()
        .stream()
        .filter(entry -> entry.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst();

System.out.println(result.orElse(null));
```

**Output:** `w`

Why `LinkedHashMap`? It preserves insertion order, allowing us to identify the first non-repeated character.

### **5. Find the frequency of each character**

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

System.out.println(result);
```

### **6. Find the frequency of each word in a sentence**

```
String sentence = "java is easy and java is powerful";

Map<String, Long> result =
        Arrays.stream(sentence.toLowerCase().split("\\s+"))
        .collect(Collectors.groupingBy(
            Function.identity(),
            LinkedHashMap::new,
            Collectors.counting()
        ));

System.out.println(result);
```

**Output:**

```
java=2
is=2
easy=1
and=1
powerful=1
```

### **7. Find the first repeated character in a string**

```
String input = "programming";

Set<Character> seen = new HashSet<>();

Optional<Character> result = input.chars()
        .mapToObj(c -> (char) c)
        .filter(ch -> !seen.add(ch))
        .findFirst();

System.out.println(result.orElse(null));
```

**Output:** `r`

### **8. Find employees whose salary is greater than average salary**

```
double averageSalary = employees.stream()
        .mapToDouble(Employee::getSalary)
        .average()
        .orElse(0.0);

List<Employee> result = employees.stream()
        .filter(e -> e.getSalary() > averageSalary)
        .collect(Collectors.toList());

result.forEach(System.out::println);
```

### **9. Group employees by department**

```
Map<String, List<Employee>> result =
        employees.stream()
        .collect(Collectors.groupingBy(
            Employee::getDepartment
        ));

result.forEach((department, employeeList) -> {
    System.out.println(department);
    employeeList.forEach(System.out::println);
});
```

### **10. Sort employees by salary using Streams**

**Ascending order:**

```
List<Employee> result = employees.stream()
        .sorted(Comparator.comparingDouble(Employee::getSalary))
        .collect(Collectors.toList());
```

**Descending order:**

```
List<Employee> result = employees.stream()
        .sorted(Comparator.comparingDouble(Employee::getSalary)
                .reversed())
        .collect(Collectors.toList());
```

### **11. Find the maximum and minimum element from a list**

```
List<Integer> numbers = Arrays.asList(10, 20, 5, 40, 15);

Optional<Integer> max = numbers.stream()
        .max(Integer::compareTo);

Optional<Integer> min = numbers.stream()
        .min(Integer::compareTo);

System.out.println("Max: " + max.orElse(null));
System.out.println("Min: " + min.orElse(null));
```

### **12. Find the top 3 highest salaries**

```
List<Double> result = employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .limit(3)
        .collect(Collectors.toList());

System.out.println(result);
```

### **13. Find the Nth highest salary**

```
int n = 3;

Optional<Double> result = employees.stream()
        .map(Employee::getSalary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(n - 1)
        .findFirst();

System.out.println(result.orElse(null));
```

For the third-highest distinct salary, `n = 3`.

### **14. Partition numbers into even and odd**

```
List<Integer> numbers =
        Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8);

Map<Boolean, List<Integer>> result =
        numbers.stream()
        .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println("Even: " + result.get(true));
System.out.println("Odd: " + result.get(false));
```

`true` represents even numbers and `false` represents odd numbers.

### **15. Find the sum and average of salaries**

```
double sum = employees.stream()
        .mapToDouble(Employee::getSalary)
        .sum();

double average = employees.stream()
        .mapToDouble(Employee::getSalary)
        .average()
        .orElse(0.0);

System.out.println("Sum: " + sum);
System.out.println("Average: " + average);
```

### **Question 16. Convert** `List<Employee>` **into** `Map<Id, Employee>`

**Task:** Convert a list of employees into a Map where:

- Key = Employee ID
    
- Value = Employee object
    

**Follow-up:** What happens if two employees have the same ID?

### **Question 17. Find employees whose names start with a particular character**

**Task:** Find all employees whose names start with `'A'` using Streams.

**Follow-up:** How would you make the comparison case-insensitive?

### **Question 18. Find the longest string in a list**

**Input:**

```
List<String> names = Arrays.asList(
    "Java", "SpringBoot", "Microservices", "SQL"
);
```

**Expected output:**

```
Microservices
```

**Follow-up:** How would you handle an empty list?

### **Question 19. Remove duplicates from a list using Streams**

**Input:**

```
List<Integer> numbers =
    Arrays.asList(1, 2, 3, 2, 4, 1, 5);
```

**Expected output:**

```
[1, 2, 3, 4, 5]
```

**Follow-up:** How does `distinct()` identify duplicate objects?

### **Question 20. Find common elements between two lists**

**Input:**

```
List<Integer> list1 = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> list2 = Arrays.asList(3, 4, 5, 6, 7);
```

**Expected output:**

```
[3, 4, 5]
```

## **21. Stream vs Collection — what's the difference?**

|Collection|Stream|
|---|---|
|Stores data|Processes data|
|Can be traversed multiple times|Can be consumed only once|
|Supports adding and removing elements, depending on implementation|Does not provide operations to add or remove source elements|
|Data is generally available eagerly|Intermediate processing is lazy|
|Examples: List, Set, Map|Examples: `stream()`, `parallelStream()`|

**Example:**

```
List<Integer> numbers = Arrays.asList(10, 20, 30, 40);

// Collection
System.out.println(numbers);

// Stream
numbers.stream()
       .filter(n -> n > 20)
       .forEach(System.out::println);
```

**Real-world example:** In a Spring Boot application, an employee repository returns a List of employees. We can use Streams to filter employees based on department or salary.

**Interview answer:**

A Collection is used to store and manage data, whereas a Stream is used to process data in a functional and declarative way. A Stream doesn't store elements and supports operations such as filtering, mapping, sorting and collecting.

## **22. What are intermediate and terminal operations?**

Stream operations are divided into two main categories.

**Intermediate operations**

- Return another Stream.
    
- Are generally lazy.
    
- Can be chained together.
    

Examples:

`filter()`, `map()`, `flatMap()`, `sorted()`, `distinct()`, `limit()`, `skip()`.

**Terminal operations**

- Produce a final result or side effect.
    
- Trigger stream pipeline execution.
    
- Consume the Stream.
    

Examples:

`collect()`, `forEach()`, `count()`, `reduce()`, `findFirst()`, `anyMatch()`.

```
List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);

List<Integer> result = numbers.stream()
        .filter(n -> n > 20)             // Intermediate
        .map(n -> n * 2)                 // Intermediate
        .collect(Collectors.toList());   // Terminal

System.out.println(result);
```

**Output:**

```
[60, 80, 100]
```

**Interview answer:** Intermediate operations return another Stream and are lazy, whereas terminal operations produce a result and trigger the execution of the pipeline.

## **23. What is the difference between map() and flatMap()?**

**map():** Transforms each input element into one output element.

**flatMap():** Transforms each input element into a Stream and flattens the resulting Streams into one Stream.

**map()**

`["Java", "Spring"]`

`[4, 6]`

**flatMap()**

`[[1, 2], [3, 4]]`

`[1, 2, 3, 4]`

**map() example:**

```
List<String> names = Arrays.asList("Java", "Spring");

List<Integer> result = names.stream()
        .map(String::length)
        .collect(Collectors.toList());

System.out.println(result);
```

**Output:** `[4, 6]`

**flatMap() example:**

```
List<List<Integer>> numbers = Arrays.asList(
        Arrays.asList(1, 2),
        Arrays.asList(3, 4)
);

List<Integer> result = numbers.stream()
        .flatMap(List::stream)
        .collect(Collectors.toList());

System.out.println(result);
```

**Output:** `[1, 2, 3, 4]`

**Real-world use:** An employee can have multiple skills. `flatMap()` can convert a list of employees with nested skill lists into one stream of all skills.

## **24. What is the difference between filter() and map()?**

|filter()|map()|
|---|---|
|Filters elements|Transforms elements|
|Accepts Predicate|Accepts Function|
|Predicate returns boolean|Function returns transformed value|
|Can reduce the number of elements|Normally preserves the number of elements|

**filter() example:**

```
List<Integer> even = numbers.stream()
        .filter(n -> n % 2 == 0)
        .collect(Collectors.toList());
```

**map() example:**

```
List<Integer> doubled = numbers.stream()
        .map(n -> n * 2)
        .collect(Collectors.toList());
```

**Interview answer:** I use `filter()` when I want to select elements based on a condition and `map()` when I want to transform elements into another value.

## **25. What is the difference between map() and peek()?**

|map()|peek()|
|---|---|
|Transforms elements|Observes elements|
|Accepts Function|Accepts Consumer|
|Returns transformed values|Returns the same elements|
|Used for data transformation|Mainly used for debugging|

**map() example:**

```
List<Integer> result = numbers.stream()
        .map(n -> n * 2)
        .collect(Collectors.toList());
```

**peek() example:**

```
List<Integer> result = numbers.stream()
        .peek(n -> System.out.println("Before: " + n))
        .map(n -> n * 2)
        .peek(n -> System.out.println("After: " + n))
        .collect(Collectors.toList());
```

**Important interview point:** `peek()` is not intended for important business logic. Its action may not execute if the pipeline is optimized or elements are not traversed.

## **26. What is the difference between findFirst() and findAny()?**

|findFirst()|findAny()|
|---|---|
|Returns the first element in encounter order|Returns any matching element|
|Respects encounter order|Does not guarantee encounter order|
|Useful when order matters|Useful when any match is sufficient|
|Returns Optional|Returns Optional|

**Example:**

```
Optional<Integer> first = numbers.stream()
        .filter(n -> n > 20)
        .findFirst();

Optional<Integer> any = numbers.parallelStream()
        .filter(n -> n > 20)
        .findAny();
```

**Real-world example:** If you need the first employee in a sorted list, use `findFirst()`. If you only need any employee satisfying a condition, `findAny()` may be appropriate.

## **27. What is the difference between reduce() and collect()?**

**reduce():** Combines Stream elements into a single result.

```
List<Integer> numbers = Arrays.asList(10, 20, 30, 40);

int sum = numbers.stream()
        .reduce(0, Integer::sum);

System.out.println(sum);
```

Output: `100`

**collect():** Accumulates Stream elements into a collection or another result container.

```
List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .collect(Collectors.toList());

System.out.println(result);
```

Output: `[30, 40]`

|reduce()|collect()|
|---|---|
|Combines values|Accumulates values|
|Often produces one value|Often produces a collection or Map|
|Uses reduction operations|Uses Collector|
|Example: sum, product|Example: grouping, list, map|

**Interview answer:** `reduce()` is used when I need to combine elements into a single value, whereas `collect()` is used when I need to accumulate elements into a collection or grouped result.

## **28. What is the difference between groupingBy() and partitioningBy()?**

**groupingBy():** Groups elements based on a classification function. It can create multiple groups.

```
Map<String, List<Employee>> result =
        employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment
        ));
```

Possible groups: IT, HR, Finance.

**partitioningBy():** Divides elements into two groups based on a boolean condition.

```
Map<Boolean, List<Integer>> result =
        numbers.stream()
        .collect(Collectors.partitioningBy(
                n -> n % 2 == 0
        ));
```

- `true` = Even numbers.
    
- `false` = Odd numbers.
    

|groupingBy()|partitioningBy()|
|---|---|
|Groups based on a classifier|Divides based on a Predicate|
|Can produce multiple groups|Produces two boolean groups|
|Returns Map with classifier keys|Returns Map|

**Interview answer:** I use `groupingBy()` when I want to group employees by department, and `partitioningBy()` when I want to divide employees based on a condition, such as salary greater than 50,000.

## **29. What is lazy evaluation in Streams?**

Lazy evaluation means intermediate operations are not executed immediately when they are declared.

They execute when a terminal operation is called.

```
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

Stream<Integer> stream = numbers.stream()
        .filter(n -> {
            System.out.println("Filtering: " + n);
            return n > 2;
        });

System.out.println("Stream created");

stream.forEach(System.out::println);
```

**Output:**

```
Stream created
Filtering: 1
Filtering: 2
Filtering: 3
3
Filtering: 4
4
Filtering: 5
5
```

**Benefits:**

1. Avoids unnecessary processing.
    
2. Improves efficiency through pipeline optimization.
    
3. Supports short-circuit operations such as `findFirst()` and `limit()`.
    

**Interview answer:** Lazy evaluation means intermediate Stream operations are not executed immediately. They execute when a terminal operation triggers the pipeline.

## **30. Can we reuse a Stream after a terminal operation?**

**No. A Stream cannot be reused after a terminal operation.**

```
Stream<Integer> stream = numbers.stream();

stream.forEach(System.out::println);

// This causes IllegalStateException
stream.count();
```

**Exception:**

```
IllegalStateException: stream has already been operated upon or closed
```

**Solution:** Create a new Stream from the original collection.

```
long count = numbers.stream().count();

List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .collect(Collectors.toList());
```

**Interview answer:** A Stream can be consumed only once. After a terminal operation, we must create a new Stream to perform another operation.

## **31. Sequential Stream vs Parallel Stream**

**Sequential Stream**

- Processes elements sequentially.
    
- Usually executes in the calling thread.
    
- Has less coordination overhead.
    

```
numbers.stream()
        .forEach(System.out::println);
```

**Parallel Stream**

- Splits work into tasks.
    
- Processes tasks concurrently using multiple threads.
    
- Commonly uses the ForkJoin common pool.
    

```
numbers.parallelStream()
        .forEach(System.out::println);
```

|Sequential|Parallel|
|---|---|
|Sequential processing|Concurrent processing|
|Usually calling thread|Multiple worker threads|
|Lower coordination overhead|Higher coordination overhead|
|Often suitable for smaller workloads|Can benefit suitable large workloads|

**Important:** Parallel Stream does not guarantee the order of `forEach()`. Use `forEachOrdered()` if encounter order must be preserved.

## **32. When should we NOT use parallelStream()?**

Avoid `parallelStream()` in the following situations:

1. Small datasets where splitting overhead exceeds benefits.
    
2. I/O-heavy operations such as external API calls.
    
3. Shared mutable state.
    
4. Applications already under heavy thread-pool load.
    
5. When strict ordering is important.
    
6. When processing requires controlled concurrency.
    
7. When tasks are not suitable for parallel splitting.
    

**Spring Boot backend example:**

Suppose an API processes customer records and calls an external payment service.

Using `parallelStream()` could introduce uncontrolled concurrency and common-pool contention.

A configured executor with concurrency limits and timeouts is generally more appropriate.

**Interview answer:** I don't use parallel streams by default. I first measure performance and check dataset size, CPU usage, thread contention, ordering and whether the operation is CPU-bound or I/O-bound.

## **33. How does distinct() work internally?**

`distinct()` removes duplicate elements from a Stream.

```
List<Integer> numbers =
        Arrays.asList(1, 2, 2, 3, 3, 4);

List<Integer> result = numbers.stream()
        .distinct()
        .collect(Collectors.toList());

System.out.println(result);
```

Output:

```
[1, 2, 3, 4]
```

**Internal working:**

1. It identifies duplicate elements using equality.
    
2. For ordinary objects, it relies on `equals()` and `hashCode()`.
    
3. For ordered Streams, it preserves the first encountered occurrence.
    
4. For unordered Streams, encounter order is not guaranteed.
    

**Employee example:** If we want to remove duplicate employees based on employee ID, we should implement `equals()` and `hashCode()` based on ID, or deduplicate using a Map keyed by ID.

## **34. How does sorted() work internally?**

`sorted()` sorts Stream elements based on natural ordering or a Comparator.

**Ascending order:**

```
List<Integer> result = numbers.stream()
        .sorted()
        .collect(Collectors.toList());
```

**Descending order:**

```
List<Integer> result = numbers.stream()
        .sorted(Comparator.reverseOrder())
        .collect(Collectors.toList());
```

**Employee salary sorting:**

```
List<Employee> result = employees.stream()
        .sorted(Comparator.comparingDouble(
                Employee::getSalary
        ))
        .collect(Collectors.toList());
```

**Internal working:**

1. `sorted()` is a stateful intermediate operation.
    
2. It generally needs to buffer the input elements.
    
3. It sorts the elements according to natural ordering or a Comparator.
    
4. It then provides the sorted result downstream.
    

**Time complexity:** Generally \(O(n \log n)\) for comparison-based sorting.

**Interview answer:** `sorted()` is a stateful intermediate operation. Unlike `filter()` and `map()`, it generally needs to examine and buffer all input elements before it can produce the complete sorted result.

## **35. What happens when a Stream operation throws an exception?**

When an exception occurs during Stream execution:

1. The exception propagates to the caller.
    
2. The current pipeline execution stops.
    
3. Remaining elements are generally not processed.
    
4. We can handle the exception using try-catch.
    

**Example:**

```
List<String> values =
        Arrays.asList("10", "20", "abc", "30");

try {
    List<Integer> result = values.stream()
            .map(Integer::parseInt)
            .collect(Collectors.toList());

    System.out.println(result);

} catch (NumberFormatException e) {
    System.out.println("Invalid number: " + e.getMessage());
}
```

When the Stream processes `"abc"`, `Integer.parseInt()` throws `NumberFormatException`.

**Alternative: Handle invalid input inside the pipeline**

```
List<Integer> result = values.stream()
        .map(value -> {
            try {
                return Integer.parseInt(value);
            } catch (NumberFormatException e) {
                return null;
            }
        })
        .filter(Objects::nonNull)
        .collect(Collectors.toList());
```

Output:

```
[10, 20, 30]
```

For production code, prefer explicit validation and meaningful error handling rather than silently returning `null`.