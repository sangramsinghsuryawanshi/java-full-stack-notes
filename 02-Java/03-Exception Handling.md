
# **PART 1 – Exception Handling Fundamentals**

## **1. What is Exception Handling in Java?**

An **exception** is an event that occurs during program execution and disrupts the normal flow of instructions.

Exception handling is a mechanism that allows us to detect and handle such exceptional situations so that an application can respond appropriately.

### **Example without exception handling**

```
public class Main {

    public static void main(String[] args) {

        int a = 10;
        int b = 0;

        int result = a / b;

        System.out.println(result);
        System.out.println("Program completed");
    }
}
```

Output:

```
Exception in thread "main"
java.lang.ArithmeticException: / by zero
```

The program terminates abnormally before printing `"Program completed"`.

### **Example with exception handling**

```
public class Main {

    public static void main(String[] args) {

        int a = 10;
        int b = 0;

        try {

            int result = a / b;
            System.out.println(result);

        } catch (ArithmeticException e) {

            System.out.println("Cannot divide by zero");

        }

        System.out.println("Program completed");
    }
}
```

Output:

```
Cannot divide by zero
Program completed
```

### **Important keywords**

|Keyword|Purpose|
|---|---|
|`try`|Contains code that may throw an exception|
|`catch`|Handles an exception|
|`finally`|Executes cleanup code after try/catch completion, subject to JVM termination|
|`throw`|Explicitly throws an exception|
|`throws`|Declares exceptions that a method may propagate|

### **How exception handling works**

**Try block**

Execute risky code

**No exception**

Continue normally

**Exception occurs**

Find matching catch

**Finally block (if present)**

Cleanup and finalization of control flow

### **Multiple catch blocks**

```
public class Main {

    public static void main(String[] args) {

        try {

            int[] numbers = {10, 20, 30};

            System.out.println(numbers[5]);

        } catch (ArithmeticException e) {

            System.out.println("Arithmetic problem");

        } catch (ArrayIndexOutOfBoundsException e) {

            System.out.println("Invalid array index");

        } catch (Exception e) {

            System.out.println("Something went wrong");
        }
    }
}
```

Important: Always place more specific exception types before their parent exception types.

This is incorrect:

```
try {

} catch (Exception e) {

} catch (ArithmeticException e) {

}
```

Because `ArithmeticException` is already covered by the preceding `Exception` catch block. This results in a compilation error.

### **Multi-catch**

Java supports catching multiple unrelated exception types in a single catch block.

```
try {

    // Risky operation

} catch (ArithmeticException | NullPointerException e) {

    System.out.println(e.getMessage());
}
```

The exception alternatives in a multi-catch cannot be in a subclass–superclass relationship.

### **Interview question: Why do we need exception handling?**

**Interview-ready answer:**

"Exception handling allows us to manage abnormal situations during program execution without unnecessarily terminating the entire application. It separates normal business logic from error-handling logic and helps applications respond gracefully to failures."

# **PART 2 – toString() Method**

## **2. What is the toString() method in Java?**

`toString()` is a method defined in the `Object` class.

It returns a string representation of an object.

Method signature:

```
public String toString()
```

Every Java class inherits this method from `Object`, unless it overrides it.

### **Example without overriding toString()**

```
class Employee {

    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee emp = new Employee(101, "Rahul");

        System.out.println(emp);
    }
}
```

Output resembles:

```
Employee@5acf9800
```

This is the default representation, generally consisting of the class name and hexadecimal hash code.

It is not a guaranteed unique object identifier.

### **Example after overriding toString()**

```
class Employee {

    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public String toString() {

        return "Employee{" +
                "id=" + id +
                ", name='" + name + '\'' +
                '}';
    }
}

public class Main {

    public static void main(String[] args) {

        Employee emp = new Employee(101, "Rahul");

        System.out.println(emp);
    }
}
```

Output:

```
Employee{id=101, name='Rahul'}
```

### **Why is toString() useful?**

- Debugging objects.
    
- Logging object information.
    
- Making object representations readable.
    
- Inspecting application data during development.
    

### **Important interview question**

**Q. What happens when we print an object directly?**

```
System.out.println(emp);
```

The `println(Object)` method converts the object into a string representation. This normally invokes its `toString()` method.

### **toString() vs hashCode()**

|toString()|hashCode()|
|---|---|
|Returns String|Returns int|
|Represents an object as text|Returns a hash value|
|Useful for debugging and logging|Used by hash-based collections|
|Can be overridden|Can be overridden|

### **Backend practical example**

For an employee object, a readable `toString()` can help during debugging:

```
log.info("Employee details: {}", employee);
```

However, avoid putting passwords, access tokens, personal information or other sensitive fields into `toString()`, because they may end up in application logs.

# **PART 3 – Exception Hierarchy**

## **3. Explain the Exception Hierarchy in Java**

Java's exception hierarchy starts with the `Throwable` class.

`Throwable` is the superclass of all objects that can be thrown and caught using Java's exception mechanism.

**Object**

**Throwable**

**Error**

Serious JVM/system problems

Examples:

- OutOfMemoryError
    
- StackOverflowError
    
- NoClassDefFoundError

**Exception**

Exceptional application conditions

**RuntimeException**

Unchecked exceptions

- NullPointerException
    
- ArithmeticException
    
- IllegalArgumentException
    
- IndexOutOfBoundsException

**Other Exception subclasses**

Usually checked exceptions

- IOException
    
- SQLException
    
- ClassNotFoundException

### **Main categories**

**1. Error**

Errors generally represent serious problems that applications are not normally expected to recover from.

Examples:

```
OutOfMemoryError
StackOverflowError
NoClassDefFoundError
```

Example:

```
public class Main {

    public static void main(String[] args) {

        recursiveMethod();
    }

    static void recursiveMethod() {
        recursiveMethod();
    }
}
```

This can eventually cause `StackOverflowError`.

**2. Exception**

Exceptions represent conditions that an application may be able to handle.

Examples:

```
IOException
SQLException
NullPointerException
ArithmeticException
```

### **Important distinction**

|Error|Exception|
|---|---|
|Generally serious JVM or environment problem|Application-level exceptional condition|
|Usually not handled for normal recovery|Can often be handled|
|Example: OutOfMemoryError|Example: IOException|

Don't say that all errors are impossible to catch. Technically, an `Error` can be caught because it extends `Throwable`. However, catching serious errors indiscriminately is generally not recommended.

### **Common exception examples**

|Exception|Reason|
|---|---|
|NullPointerException|Accessing a member through a null reference|
|ArithmeticException|Invalid arithmetic operation such as integer division by zero|
|ArrayIndexOutOfBoundsException|Accessing an invalid array index|
|NumberFormatException|Invalid numeric string conversion|
|ClassCastException|Invalid runtime type casting|
|IOException|Input/output failure|
|SQLException|Database access error|
|FileNotFoundException|Requested file cannot be found or opened|

### **Interview question**

**Q. Is NullPointerException checked or unchecked?**

It is an unchecked exception because it extends `RuntimeException`.

# **PART 4 – Stack Trace**

## **4. What is a Stack Trace in Java?**

A stack trace is a report of the method-call sequence that was active when an exception or error occurred.

It helps developers identify where a problem originated and how execution reached that point.

### **Example**

```
public class Main {

    public static void main(String[] args) {

        method1();
    }

    static void method1() {
        method2();
    }

    static void method2() {

        int result = 10 / 0;

        System.out.println(result);
    }
}
```

Output resembles:

```
Exception in thread "main"
java.lang.ArithmeticException: / by zero

    at Main.method2(Main.java:17)
    at Main.method1(Main.java:10)
    at Main.main(Main.java:6)
```

### **How to read the stack trace**

```
java.lang.ArithmeticException: / by zero
```

This is the exception type and message.

```
at Main.method2(Main.java:17)
```

This indicates where the exception occurred.

```
at Main.method1(Main.java:10)
```

This indicates that `method1()` called `method2()`.

```
at Main.main(Main.java:6)
```

This shows the call originated from `main()`.

The first stack frame is usually the most relevant location where the exception was thrown.

### **Important methods**

```
e.printStackTrace();
```

Prints the stack trace to the standard error stream.

```
e.getMessage();
```

Returns the exception message.

```
e.toString();
```

Returns a string containing the exception class name and message.

```
e.getCause();
```

Returns the underlying cause, if available.

```
e.getStackTrace();
```

Returns the stack trace elements.

### **Practical backend example**

Suppose your Spring Boot API returns an HTTP 500 error.

Your application log might contain:

```
java.lang.NullPointerException:
Cannot invoke "String.length()" because "name" is null

at com.example.service.EmployeeService.getEmployee(...)
at com.example.controller.EmployeeController.getEmployee(...)
```

You can use this information to investigate:

1. Which operation failed?
    
2. In which service method?
    
3. Which controller called it?
    
4. Was an unexpected null value passed?
    
5. Is there a missing validation or database value?
    

### **Important logging practice**

Prefer:

```
log.error("Employee processing failed", e);
```

over:

```
log.error("Employee processing failed: {}", e.getMessage());
```

The first form normally includes the stack trace through SLF4J logging.

Avoid exposing complete stack traces to API clients. They belong in controlled application logs, not public error responses.

# **PART 5 – Checked and Unchecked Exceptions**

## **5. What is the difference between Checked and Unchecked Exceptions?**

This is one of the most important Core Java interview questions.

### **Checked exceptions**

Checked exceptions are checked by the compiler.

A method must either:

1. Handle the exception using `try-catch`, or
    
2. Declare it using `throws`.
    

Example:

```
import java.io.FileReader;
import java.io.IOException;

public class Main {

    public static void main(String[] args) {

        try {

            FileReader reader =
                    new FileReader("data.txt");

            reader.close();

        } catch (IOException e) {

            System.out.println("File operation failed");
        }
    }
}
```

If you don't handle or declare the checked exception, the code won't compile.

Examples:

- IOException.
    
- SQLException.
    
- ClassNotFoundException.
    
- FileNotFoundException.
    

### **Unchecked exceptions**

Unchecked exceptions are not checked by the compiler.

They usually extend `RuntimeException`.

Example:

```
public class Main {

    public static void main(String[] args) {

        int a = 10;
        int b = 0;

        int result = a / b;
    }
}
```

This compiles but throws `ArithmeticException` at runtime.

Examples:

- NullPointerException.
    
- ArithmeticException.
    
- NumberFormatException.
    
- IllegalArgumentException.
    
- IndexOutOfBoundsException.
    

### **Checked vs Unchecked**

|Feature|Checked|Unchecked|
|---|---|---|
|Checked by compiler|Yes|No|
|Handling mandatory at compile time|Yes|No|
|Parent hierarchy|Exception subclasses other than RuntimeException|RuntimeException subclasses|
|Typical examples|IOException, SQLException|NullPointerException, ArithmeticException|
|Typical cause|Recoverable external or operational condition|Programming error or invalid application state/input|

### **Practical backend example**

Suppose your application reads an uploaded file.

A file operation can throw an `IOException`, which is checked.

Suppose a client submits an invalid employee ID or a required object is unexpectedly null. You may use `IllegalArgumentException` or a custom unchecked exception.

### **Which should you use?**

A useful guideline:

- Checked exception: When the caller can reasonably recover and is expected to handle the condition.
    
- Unchecked exception: When the condition represents invalid application state, invalid usage or a business/application failure that should propagate to an appropriate handling layer.
    

There is no universal rule that every database exception must be checked or every business exception must be unchecked. Design should reflect your application's needs.

**Interview-ready answer:**

"Checked exceptions are verified by the compiler, so they must be handled or declared using throws. Unchecked exceptions extend RuntimeException and don't require mandatory compile-time handling. IOException is a checked exception, whereas NullPointerException is unchecked."

# **PART 6 – throws Keyword**

## **6. What is the throws keyword in Java?**

`throws` is used in a method declaration to indicate that the method may propagate one or more exceptions to its caller.

It does not itself throw an exception.

### **Example**

```
import java.io.IOException;

public class Main {

    static void readFile() throws IOException {

        throw new IOException("File reading failed");
    }

    public static void main(String[] args) {

        try {

            readFile();

        } catch (IOException e) {

            System.out.println(e.getMessage());
        }
    }
}
```

Here:

- `readFile()` declares `throws IOException`.
    
- The caller handles the exception using `try-catch`.
    

### **Multiple exceptions using throws**

```
public void processFile()
        throws IOException, SQLException {

    // File and database operations
}
```

### **Important rules**

1. `throws` is written in the method signature.
    
2. It declares exceptions that may propagate from the method.
    
3. It is especially important for checked exceptions.
    
4. A caller must handle or further declare checked exceptions.
    
5. It does not mean an exception will definitely occur.
    

### **Example of exception propagation**

```
import java.io.IOException;

class FileService {

    void read() throws IOException {
        throw new IOException("File not found");
    }
}

class EmployeeService {

    void process() throws IOException {
        FileService service = new FileService();
        service.read();
    }
}

public class Main {

    public static void main(String[] args) {

        try {

            EmployeeService service = new EmployeeService();
            service.process();

        } catch (IOException e) {

            System.out.println(e.getMessage());
        }
    }
}
```

The exception propagates through the call chain until a suitable handler catches it.

### **Interview question**

**Q. Can we use throws with unchecked exceptions?**

Yes.

```
public void validate() throws NullPointerException {
    // Validation
}
```

However, declaring an unchecked exception is generally optional and often unnecessary.

# **PART 7 – throw Keyword**

## **7. What is the throw keyword in Java?**

`throw` is used to explicitly throw an exception object.

It is written inside a method, constructor or block.

### **Example**

```
public class Main {

    static void validateAge(int age) {

        if (age < 18) {

            throw new IllegalArgumentException(
                    "Age must be at least 18"
            );
        }

        System.out.println("Valid age");
    }

    public static void main(String[] args) {

        validateAge(15);
    }
}
```

Output:

```
Exception in thread "main"
java.lang.IllegalArgumentException:
Age must be at least 18
```

### **throw vs throws**

|throw|throws|
|---|---|
|Used to explicitly throw an exception|Declares exceptions a method may propagate|
|Used inside method/block/constructor|Used in method or constructor declaration|
|Followed by an exception object|Followed by exception type names|
|Throws a particular exception at that point|Does not itself throw an exception|

Example:

```
public void withdraw(int amount) {

    if (amount <= 0) {
        throw new IllegalArgumentException(
                "Amount must be positive"
        );
    }
}
```

### **Can we throw checked exceptions?**

Yes.

```
public void readFile() throws IOException {

    throw new IOException("Unable to read file");
}
```

### **Can we throw multiple exceptions using throw?**

One `throw` statement throws one exception object at a time.

You can have multiple throw statements in different branches.

# **PART 8 – finally Keyword**

## **8. What is finally in Java?**

The `finally` block is used for cleanup operations.

It normally executes after the associated `try`/`catch` control flow completes, whether an exception occurs or not.

### **Example**

```
public class Main {

    public static void main(String[] args) {

        try {

            int result = 10 / 0;

        } catch (ArithmeticException e) {

            System.out.println("Exception handled");

        } finally {

            System.out.println("Finally executed");
        }
    }
}
```

Output:

```
Exception handled
Finally executed
```

### **Example without exception**

```
try {

    System.out.println("Try block");

} finally {

    System.out.println("Finally block");
}
```

Output:

```
Try block
Finally block
```

### **What happens when there is a return statement?**

```
public class Main {

    public static int test() {

        try {

            return 10;

        } finally {

            System.out.println("Finally executed");
        }
    }

    public static void main(String[] args) {

        System.out.println(test());
    }
}
```

Output:

```
Finally executed
10
```

The return value is determined before the finally block completes.

### **Important warning: return inside finally**

```
public static int test() {

    try {
        return 10;

    } finally {
        return 20;
    }
}
```

Result:

```
20
```

The return in `finally` overrides the earlier return and can also suppress an exception.

**Never use return statements in finally blocks.**

### **When might finally not execute?**

For example:

```
try {

    System.out.println("Inside try");

    System.exit(0);

} finally {

    System.out.println("Finally");
}
```

The JVM is requested to terminate, so the finally block is not guaranteed to execute.

Other abnormal JVM termination situations can also prevent execution.

### **finally vs final vs finalize()**

|Keyword/method|Purpose|
|---|---|
|`final`|Prevents reassignment, overriding or inheritance depending on usage|
|`finally`|Cleanup block used with try/catch|
|`finalize()`|Legacy garbage-collection-related method, deprecated for removal|

`finalize()` should not be used for resource cleanup. Prefer try-with-resources.

# **PART 9 – Try-with-Resources**

## **9. What is try-with-resources?**

Try-with-resources was introduced in Java 7.

It automatically closes resources after the try block completes.

Resources must implement `AutoCloseable` (or `Closeable`, which extends it).

Examples:

- FileInputStream.
    
- FileReader.
    
- BufferedReader.
    
- Connection.
    
- PreparedStatement.
    
- ResultSet.
    

### **Traditional approach**

```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {

    public static void main(String[] args) {

        BufferedReader reader = null;

        try {

            reader = new BufferedReader(
                    new FileReader("data.txt")
            );

            System.out.println(reader.readLine());

        } catch (IOException e) {

            System.out.println(e.getMessage());

        } finally {

            try {

                if (reader != null) {
                    reader.close();
                }

            } catch (IOException e) {

                System.out.println("Closing failed");
            }
        }
    }
}
```

This requires manual cleanup and additional exception handling.

### **Using try-with-resources**

```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {

    public static void main(String[] args) {

        try (BufferedReader reader =
                     new BufferedReader(
                         new FileReader("data.txt")
                     )) {

            System.out.println(reader.readLine());

        } catch (IOException e) {

            System.out.println(e.getMessage());
        }
    }
}
```

The resource is closed automatically.

### **How does it work internally?**

Conceptually, Java generates cleanup logic similar to a `finally` block.

When the try block completes, the resource's `close()` method is called.

The cleanup happens even if an exception occurs during the try block, subject to JVM termination.

### **Multiple resources**

```
try (
    FileReader reader = new FileReader("input.txt");
    BufferedReader br = new BufferedReader(reader)
) {

    System.out.println(br.readLine());

} catch (IOException e) {

    e.printStackTrace();
}
```

Resources are closed in reverse order of declaration.

In this example:

1. `br` closes first.
    
2. `reader` closes next.
    

Closing the buffered reader also closes its underlying reader, so explicitly declaring both resources here is unnecessary in many cases. This example illustrates reverse-order resource closing.

### **What is a suppressed exception?**

Suppose:

- An exception occurs inside the try block.
    
- The resource's `close()` method also throws an exception.
    

The exception from the try block remains the primary exception.

The exception from `close()` is recorded as a suppressed exception.

You can inspect suppressed exceptions using:

```
e.getSuppressed();
```

### **Backend example: Database resources**

JDBC example:

```
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class EmployeeDao {

    public void findEmployee(int id) {

        String sql =
                "SELECT id, name FROM employee WHERE id = ?";

        try (
            Connection connection =
                DriverManager.getConnection(
                    "jdbc:mysql://localhost:3306/company",
                    "root",
                    "password"
                );

            PreparedStatement statement =
                connection.prepareStatement(sql)
        ) {

            statement.setInt(1, id);

            try (ResultSet rs = statement.executeQuery()) {

                while (rs.next()) {

                    System.out.println(
                            rs.getInt("id")
                    );

                    System.out.println(
                            rs.getString("name")
                    );
                }
            }

        } catch (SQLException e) {

            e.printStackTrace();
        }
    }
}
```

This is an illustrative JDBC example. In a Spring Boot application, database connections and statements are usually managed by Spring and the underlying connection pool when using Spring Data JPA or Spring JDBC.

### **Interview answer**

"Try-with-resources automatically closes resources implementing AutoCloseable after the try block finishes. It reduces boilerplate and prevents resource leaks. Resources are closed in reverse order of declaration, and exceptions thrown during closing can be recorded as suppressed exceptions."

# **PART 10 – Custom Exceptions**

## **10. What are Custom Exceptions in Java?**

Custom exceptions are user-defined exception classes created to represent specific application or business errors.

For example:

- Employee not found.
    
- Insufficient account balance.
    
- Invalid invoice status.
    
- Duplicate transaction.
    
- Invalid e-invoice submission.
    

Instead of throwing generic exceptions everywhere, we can define meaningful exception types.

### **1. Create a custom unchecked exception**

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

### **2. Throw the custom exception**

```
public class EmployeeService {

    public void getEmployee(int id) {

        if (id <= 0) {

            throw new EmployeeNotFoundException(
                    "Employee not found with ID: " + id
            );
        }

        System.out.println("Employee found");
    }
}
```

### **3. Handle the exception**

```
public class Main {

    public static void main(String[] args) {

        EmployeeService service = new EmployeeService();

        try {

            service.getEmployee(-1);

        } catch (EmployeeNotFoundException e) {

            System.out.println(e.getMessage());
        }
    }
}
```

Output:

```
Employee not found with ID: -1
```

### **Custom checked exception**

To create a checked custom exception, extend `Exception` instead of `RuntimeException`.

```
public class InvalidFileException extends Exception {

    public InvalidFileException(String message) {
        super(message);
    }
}
```

Usage:

```
public class FileService {

    public void validateFile(String fileName)
            throws InvalidFileException {

        if (fileName == null || fileName.isBlank()) {

            throw new InvalidFileException(
                    "File name is required"
            );
        }
    }
}
```

### **Checked vs unchecked custom exceptions**

|Checked custom exception|Unchecked custom exception|
|---|---|
|Extends Exception|Extends RuntimeException|
|Caller must handle or declare|Caller isn't forced to handle|
|Suitable when callers are expected to recover|Suitable for many application and business failures|
|More compile-time handling|More flexible propagation|

# **PART 11 – Custom Exceptions in Spring Boot**

This is particularly important for your Java Backend Developer interviews.

Suppose you have an Employee REST API.

You want to return a proper HTTP 404 response if an employee does not exist.

### **1. Custom exception**

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

### **2. Service layer**

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public Employee getEmployeeById(Long id) {

        return repository.findById(id)
                .orElseThrow(() ->
                    new EmployeeNotFoundException(
                        "Employee not found with ID: " + id
                    )
                );
    }
}
```

### **3. Global exception handler**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<String> handleEmployeeNotFound(
            EmployeeNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

### **4. Controller**

```
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    private final EmployeeService service;

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Employee> getEmployee(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                service.getEmployeeById(id)
        );
    }
}
```

### **Expected API response**

Request:

```
GET /employees/100
```

If employee 100 does not exist:

```
HTTP/1.1 404 Not Found
```

Response body:

```
Employee not found with ID: 100
```

### **Better production approach: Standardized error response**

Instead of returning a plain string, define a consistent response structure.

```
public record ApiError(
        int status,
        String error,
        String message
) {}
```

Then:

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            EmployeeNotFoundException ex) {

        ApiError error = new ApiError(
                404,
                "NOT_FOUND",
                ex.getMessage()
        );

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(error);
    }
}
```

This is a Java 17+ record example.

### **Common HTTP status codes for backend exceptions**

|Status|Meaning|Example|
|---|---|---|
|400|Bad Request|Invalid request input|
|401|Unauthorized|Missing or invalid authentication|
|403|Forbidden|User lacks permission|
|404|Not Found|Employee not found|
|409|Conflict|Duplicate request or conflicting state|
|500|Internal Server Error|Unexpected server-side failure|
|503|Service Unavailable|Temporary service unavailability|

Don't return HTTP 200 for every exception. Use appropriate status codes.

# **PART 12 – Important Interview Comparisons**

## **42. throw vs throws vs try-catch**

|Feature|throw|throws|try-catch|
|---|---|---|---|
|Purpose|Explicitly throws exception|Declares possible propagation|Handles exception|
|Location|Inside method/block|Method declaration|Method/block|
|Followed by|Exception object|Exception class names|Exception handling logic|
|Example|`throw new IOException()`|`throws IOException`|`catch(IOException e)`|

## **43. Exception vs Error**

|Exception|Error|
|---|---|
|Represents exceptional application conditions|Represents serious JVM or environment conditions|
|Can often be handled|Generally not suitable for ordinary recovery|
|Example: SQLException|Example: OutOfMemoryError|
|May be checked or unchecked|Unchecked|

## **44. finally vs try-with-resources**

|finally|try-with-resources|
|---|---|
|Cleanup logic written manually|Automatic resource cleanup|
|Can become lengthy|More concise|
|Developer must manage closing|Uses AutoCloseable|
|Can handle general cleanup logic|Specifically designed for resource management|

## **45. getMessage() vs toString() vs printStackTrace()**

|Method|Result|
|---|---|
|`getMessage()`|Exception message|
|`toString()`|Exception class name and message|
|`printStackTrace()`|Prints exception and stack trace details|

# **PART 13 – Practical Interview Scenarios**

These scenarios help connect Core Java exception handling to actual backend development.

## **Scenario 1: Database operation fails**

**Question:** Your application tries to save an employee, but the database connection fails. How do you handle it?

Suggested approach:

1. Identify the database exception.
    
2. Allow the persistence layer or transaction manager to handle database-specific failure appropriately.
    
3. Log the exception with relevant context.
    
4. Propagate a meaningful application-level exception if needed.
    
5. Return an appropriate HTTP response.
    
6. Avoid exposing database credentials, SQL details or internal stack traces to the client.
    

## **Scenario 2: External API fails**

**Question:** Your application calls a third-party API, but the API returns an error.

Suggested approach:

1. Handle connection and response exceptions.
    
2. Configure appropriate connection and response timeouts.
    
3. Log request correlation information.
    
4. Distinguish transient errors from permanent business failures.
    
5. Retry only when appropriate, with limits and backoff.
    
6. Use a meaningful application exception or error response.
    

For your invoice and middleware integration learning, this is a useful scenario to practise. The example below is a general illustration, not an assertion about additional implementation details in your project.

## **Scenario 3: Employee does not exist**

Use a custom `EmployeeNotFoundException` and map it to HTTP 404 through `@RestControllerAdvice`.

## **Scenario 4: Duplicate invoice submission**

A duplicate request may be a business conflict.

You could define:

```
public class DuplicateInvoiceException
        extends RuntimeException {

    public DuplicateInvoiceException(String message) {
        super(message);
    }
}
```

Then map it to HTTP 409 Conflict if that accurately reflects your API contract.

For real duplicate protection, exception handling alone is insufficient. Use database constraints, transaction-safe validation and idempotency where appropriate.

## **Scenario 5: NullPointerException in production**

A practical debugging process:

1. Check the stack trace.
    
2. Identify the failing class and line.
    
3. Find the null reference.
    
4. Check where that value originated.
    
5. Determine whether validation or a missing database value caused it.
    
6. Fix the underlying issue.
    
7. Add a regression test.
    

Do not simply catch `NullPointerException` and continue with a default value without understanding the cause.

# **Batch 1 – Basic Core Java (Questions 1–10)**

## **1. What is exception handling in Java?**

**Answer:**

Exception handling is a mechanism in Java that allows us to handle runtime problems and maintain the normal flow of an application.

An exception occurs when an unexpected condition interrupts the normal execution of a program.

Java provides five main keywords:

|Keyword|Purpose|
|---|---|
|`try`|Contains code that may throw an exception|
|`catch`|Handles an exception|
|`finally`|Executes cleanup logic|
|`throw`|Explicitly throws an exception|
|`throws`|Declares exceptions that a method may propagate|

**Example:**

```
public class ExceptionDemo {

    public static void main(String[] args) {

        try {
            int result = 10 / 0;
            System.out.println(result);

        } catch (ArithmeticException e) {

            System.out.println("Cannot divide by zero");

        } finally {

            System.out.println("Execution completed");
        }
    }
}
```

Output:

```
Cannot divide by zero
Execution completed
```

**How it works internally:**

1. JVM executes the try block.
    
2. An exception occurs during division.
    
3. JVM creates an exception object.
    
4. Normal execution of the try block stops.
    
5. JVM searches for a matching catch handler.
    
6. The catch block handles the exception.
    
7. The finally block executes, if present.
    

**Backend example:**

Suppose a Spring Boot API fetches an employee from the database. If the employee doesn't exist, the application can throw a custom `EmployeeNotFoundException` and return an appropriate HTTP 404 response.

**Interview-ready answer:**

"Exception handling is a mechanism used to handle abnormal situations during program execution. Java provides try, catch, finally, throw and throws to manage exceptions. It helps separate error-handling logic from normal business logic and makes applications more reliable."

## **2. Explain the Java exception hierarchy.**

**Answer:**

Java exception handling is based on the `Throwable` class, which extends `Object`.

The hierarchy is:

**Object**

**Throwable**

**Error**

- OutOfMemoryError
    
- StackOverflowError
    
- NoClassDefFoundError

**Exception**

**RuntimeException**

- NullPointerException
    
- ArithmeticException
    
- IllegalArgumentException
    
- NumberFormatException

**Other Exception subclasses**

- IOException
    
- SQLException
    
- ClassNotFoundException

There are two major branches:

1. `Error`: Serious JVM or environment problems.
    
2. `Exception`: Conditions applications may be able to handle.
    

Exceptions are further divided into:

- Checked exceptions.
    
- Unchecked exceptions.
    

**Code example:**

```
try {

    int result = 10 / 0;

} catch (ArithmeticException e) {

    System.out.println(e.getMessage());
}
```

**Interview-ready answer:**

"The root of Java's exception hierarchy is Throwable, which extends Object. Throwable has two main subclasses: Error and Exception. Exception is further divided into checked exceptions and unchecked exceptions, with RuntimeException representing the unchecked category."

## **3. Difference between Error and Exception?**

**Answer:**

Both Error and Exception extend Throwable, but they represent different types of problems.

|Feature|Error|Exception|
|---|---|---|
|Meaning|Serious JVM or environment issue|Exceptional application condition|
|Recovery|Generally not suitable for ordinary recovery|Often recoverable|
|Handling|Usually not handled indiscriminately|Can be handled|
|Examples|OutOfMemoryError, StackOverflowError|IOException, SQLException|
|Parent|Throwable|Throwable|

**Error example:**

```
public class Demo {

    public static void main(String[] args) {
        recursiveMethod();
    }

    static void recursiveMethod() {
        recursiveMethod();
    }
}
```

This can produce `StackOverflowError`.

**Exception example:**

```
public class Demo {

    public static void main(String[] args) {

        try {

            int result = 10 / 0;

        } catch (ArithmeticException e) {

            System.out.println("Invalid arithmetic operation");
        }
    }
}
```

**Important point:** Technically, we can catch an Error because it extends Throwable. However, catching serious JVM errors and attempting to continue normally is generally unsafe.

**Interview-ready answer:**

"Error represents serious JVM or environment-level problems, whereas Exception represents conditions that an application may handle. For example, OutOfMemoryError is an Error, while IOException is an Exception. We generally don't catch Error for normal application recovery."

## **4. Checked vs unchecked exceptions?**

**Answer:**

Checked exceptions are verified by the compiler, whereas unchecked exceptions are not required to be handled at compile time.

### **Checked exception**

The method must either handle the exception or declare it using `throws`.

Example:

```
import java.io.FileReader;
import java.io.IOException;

public class Demo {

    public static void main(String[] args) {

        try {

            FileReader reader = new FileReader("data.txt");
            reader.close();

        } catch (IOException e) {

            System.out.println("File operation failed");
        }
    }
}
```

Examples:

- IOException
    
- SQLException
    
- ClassNotFoundException
    
- FileNotFoundException
    

### **Unchecked exception**

Unchecked exceptions generally extend RuntimeException.

Example:

```
public class Demo {

    public static void main(String[] args) {

        String name = null;

        System.out.println(name.length());
    }
}
```

This compiles but throws `NullPointerException` at runtime.

Examples:

- NullPointerException
    
- ArithmeticException
    
- IllegalArgumentException
    
- NumberFormatException
    
- IndexOutOfBoundsException
    

### **Comparison**

|Feature|Checked|Unchecked|
|---|---|---|
|Compiler checks|Yes|No|
|Mandatory handling/declaration|Yes|No|
|Parent category|Exception subclasses other than RuntimeException|RuntimeException subclasses|
|Example|IOException|NullPointerException|

**When should we use them?**

- Checked exceptions are useful when callers are expected to handle a recoverable condition.
    
- Unchecked exceptions are commonly used for programming errors, invalid application states and business/application failures that should propagate to an appropriate handler.
    

**Interview-ready answer:**

"Checked exceptions are checked at compile time and must be handled or declared. Unchecked exceptions extend RuntimeException and don't require mandatory handling. IOException is checked, whereas NullPointerException is unchecked."

## **5. Difference between throw and throws?**

**Answer:**

`throw` explicitly throws an exception object, whereas `throws` declares exceptions that a method may propagate to its caller.

### **throw example**

```
public class Demo {

    static void validateAge(int age) {

        if (age < 18) {

            throw new IllegalArgumentException(
                "Age must be at least 18"
            );
        }
    }
}
```

Here, we explicitly throw an exception.

### **throws example**

```
import java.io.IOException;

public class Demo {

    static void readFile() throws IOException {

        throw new IOException("File reading failed");
    }
}
```

Here, the method declares that it may propagate IOException.

### **Comparison**

|Feature|throw|throws|
|---|---|---|
|Purpose|Throws an exception|Declares possible exception propagation|
|Location|Inside method/block/constructor|Method or constructor declaration|
|Followed by|Exception object|Exception class names|
|Number|One exception object per statement|Multiple exception types can be declared|
|Example|`throw new IOException()`|`throws IOException`|

**Interview-ready answer:**

"throw is used to explicitly throw an exception object, whereas throws is used in a method declaration to specify exceptions that may propagate to the caller. throw is followed by an object, while throws is followed by exception class names."

## **6. Difference between final, finally and finalize()?**

**Answer:**

These three terms look similar but have completely different purposes.

|Feature|final|finally|finalize()|
|---|---|---|---|
|Type|Keyword|Keyword|Method|
|Purpose|Restricts modification/inheritance/overriding|Cleanup block|Legacy object finalization mechanism|
|Used with|Variables, methods, classes|try/catch|Object lifecycle|
|Current recommendation|Commonly used|Useful for cleanup|Avoid|

### **final variable**

```
final int age = 25;

// age = 30; // Compilation error
```

A final variable cannot be reassigned.

### **final method**

```
class Parent {

    final void display() {
        System.out.println("Parent method");
    }
}
```

A subclass cannot override this method.

### **final class**

```
final class Employee {
}
```

A final class cannot be extended.

### **finally**

```
try {

    System.out.println("Try block");

} finally {

    System.out.println("Finally block");
}
```

The finally block normally executes after try/catch control flow.

### **finalize()**

`finalize()` was a legacy method associated with garbage collection.

It is deprecated for removal and should not be used for resource cleanup. Its execution is not guaranteed.

Use try-with-resources and AutoCloseable instead.

**Interview-ready answer:**

"final is a keyword used to restrict reassignment, method overriding or class inheritance. finally is a block used for cleanup after try/catch execution. finalize() is a legacy Object method associated with garbage collection, deprecated for removal and not recommended."

## **7. Can we write multiple catch blocks?**

**Answer:**

Yes. Java allows multiple catch blocks to handle different exception types separately.

Example:

```
public class Demo {

    public static void main(String[] args) {

        try {

            int[] numbers = {10, 20, 30};

            System.out.println(numbers[5]);

        } catch (ArithmeticException e) {

            System.out.println("Arithmetic exception");

        } catch (ArrayIndexOutOfBoundsException e) {

            System.out.println("Invalid array index");

        } catch (Exception e) {

            System.out.println("General exception");
        }
    }
}
```

Output:

```
Invalid array index
```

### **Important rule**

Always place child exceptions before parent exceptions.

Incorrect:

```
try {

} catch (Exception e) {

} catch (ArithmeticException e) {

}
```

This causes a compilation error because the second catch is unreachable.

### **Multi-catch**

Java also supports multiple unrelated exception types in one catch block.

```
try {

    // Code

} catch (ArithmeticException | NullPointerException e) {

    System.out.println(e.getMessage());
}
```

**Interview-ready answer:**

"Yes, Java supports multiple catch blocks to handle different exception types separately. We must arrange them from more specific to more general exceptions. Java also supports multi-catch using the pipe operator for unrelated exception types."

## **8. Does finally always execute?**

**Answer:**

No. The finally block normally executes after the try/catch control flow, but there are situations where execution is not guaranteed.

### **Example 1: Normal execution**

```
try {

    System.out.println("Try");

} finally {

    System.out.println("Finally");
}
```

Both statements execute.

### **Example 2: Exception occurs**

```
try {

    int result = 10 / 0;

} catch (ArithmeticException e) {

    System.out.println("Caught");

} finally {

    System.out.println("Finally");
}
```

Both catch and finally execute.

### **Example 3: System.exit()**

```
try {

    System.out.println("Try");

    System.exit(0);

} finally {

    System.out.println("Finally");
}
```

The finally block is not executed because the JVM is requested to terminate.

Other abnormal JVM termination situations can also prevent it.

### **Important interview follow-up**

**Q. Does finally execute when return is present in try?**

Yes, normally.

```
static int test() {

    try {
        return 10;

    } finally {
        System.out.println("Finally");
    }
}
```

The finally block executes before the method returns.

**Q. What if finally also contains return?**

The finally return overrides the earlier return or can suppress an exception.

Avoid returning from finally blocks.

**Interview-ready answer:**

"Finally normally executes whether an exception occurs or not, including when a return statement is present in try or catch. However, it is not guaranteed during JVM termination, such as System.exit(), or abnormal process termination. Therefore, finally should not be treated as an absolute guarantee."

## **9. What happens when an exception is not handled?**

**Answer:**

When an exception is not handled in the current method, JVM exception propagation searches the calling methods for a matching handler.

If no matching handler is found, the exception reaches the thread's uncaught exception handler.

For an ordinary uncaught exception, the JVM generally prints the exception and stack trace, and that thread terminates.

### **Example**

```
public class Demo {

    public static void main(String[] args) {

        method1();

    }

    static void method1() {
        method2();
    }

    static void method2() {

        int result = 10 / 0;

    }
}
```

Output resembles:

```
Exception in thread "main"
java.lang.ArithmeticException: / by zero

at Demo.method2(Demo.java:...)
at Demo.method1(Demo.java:...)
at Demo.main(Demo.java:...)
```

### **What happens?**

1. Exception occurs in method2().
    
2. JVM searches for a matching handler in method2().
    
3. No matching handler is found.
    
4. The exception propagates to method1().
    
5. JVM searches for a handler in method1().
    
6. No matching handler is found.
    
7. The exception propagates to main().
    
8. If main() doesn't handle it, it reaches the uncaught exception handler.
    
9. The main thread terminates.
    

**Important:** An uncaught exception in one thread does not automatically terminate every other thread in the JVM. The process continues while other non-daemon threads remain alive.

**Interview-ready answer:**

"If an exception is not handled in the current method, it propagates up the call stack to its caller. If no matching handler is found, it reaches the thread's uncaught exception handler, which generally reports the exception and the affected thread terminates."

## **10. Can we use try without catch?**

**Answer:**

Yes. Java allows try without catch in two situations:

1. try with finally.
    
2. try-with-resources, with or without catch/finally.
    

### **Example: try-finally**

```
public class Demo {

    public static void main(String[] args) {

        try {

            System.out.println("Try block");

        } finally {

            System.out.println("Finally block");
        }
    }
}
```

### **Example: try-with-resources**

```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Demo {

    public static void main(String[] args) throws IOException {

        try (BufferedReader reader =
                new BufferedReader(new FileReader("data.txt"))) {

            System.out.println(reader.readLine());
        }
    }
}
```

Here, IOException is propagated using `throws`.

### **Is this valid?**

```
try {
    // Code
}
```

No. A normal try block must be followed by at least one catch or a finally block. A try-with-resources statement has its own syntax and can omit both catch and finally.

**Interview-ready answer:**

"Yes, try can be used without catch when it is followed by finally or when using try-with-resources. A normal try block cannot exist independently without catch or finally."

# **Batch 2 – Intermediate Java Internals (Questions 11–20)**

## **11. Explain exception propagation.**

**Answer:**

Exception propagation is the process by which an exception moves up the method-call stack until a suitable handler is found.

If the current method does not handle an exception, it propagates to the caller.

### **Example**

```
public class Demo {

    public static void main(String[] args) {

        try {

            method1();

        } catch (ArithmeticException e) {

            System.out.println("Handled in main");
        }
    }

    static void method1() {
        method2();
    }

    static void method2() {
        method3();
    }

    static void method3() {

        int result = 10 / 0;
    }
}
```

Output:

```
Handled in main
```

### **Propagation flow**

```
main()
  |
  v
method1()
  |
  v
method2()
  |
  v
method3()
  |
  v
ArithmeticException
  |
  v
method2() - No handler
  |
  v
method1() - No handler
  |
  v
main() - Handler found
```

### **Important points**

- Checked exceptions must be handled or declared.
    
- Unchecked exceptions can propagate without declaration.
    
- Propagation stops when a matching handler is found.
    
- If no handler is found, the thread's uncaught exception handler receives it.
    

**Backend example:**

A repository operation throws a persistence exception. The exception propagates through the service layer to Spring's exception handling infrastructure, where it can be translated into a suitable HTTP response.

**Interview-ready answer:**

"Exception propagation is the movement of an exception from the method where it occurs to its calling methods until a matching catch block is found. If no handler is found, the exception reaches the thread's uncaught exception handler."

## **12. What is exception chaining?**

**Answer:**

Exception chaining is a technique where one exception is wrapped inside another exception while preserving the original cause.

It helps maintain the original error information while presenting a more meaningful exception to higher application layers.

### **Example**

```
public class EmployeeService {

    public void processEmployee() {

        try {

            int result = 10 / 0;

        } catch (ArithmeticException e) {

            throw new IllegalStateException(
                "Employee processing failed",
                e
            );
        }
    }
}
```

Here:

- Original exception: ArithmeticException.
    
- New exception: IllegalStateException.
    
- Original cause is preserved.
    

### **How to retrieve the original cause?**

```
try {

    new EmployeeService().processEmployee();

} catch (IllegalStateException e) {

    System.out.println(e.getMessage());

    System.out.println(e.getCause());
}
```

Output resembles:

```
Employee processing failed
java.lang.ArithmeticException: / by zero
```

### **Why is exception chaining useful?**

Imagine your application communicates with an external API.

The low-level client throws a technical exception. Your service can wrap it in a domain-specific exception:

```
throw new ExternalServiceException(
    "Unable to retrieve invoice details",
    originalException
);
```

This provides meaningful context without losing the original cause.

### **Important constructors**

Many exception classes provide constructors such as:

```
Exception(String message)
Exception(String message, Throwable cause)
Exception(Throwable cause)
```

**Interview-ready answer:**

"Exception chaining means wrapping an original exception inside another exception while preserving its cause. It helps add meaningful application-level context without losing the original technical error."

## **13. What are suppressed exceptions?**

**Answer:**

Suppressed exceptions are exceptions that occur while another exception is already being propagated.

They are particularly important in try-with-resources.

### **Example**

```
class MyResource implements AutoCloseable {

    public void process() {

        throw new RuntimeException("Processing failed");
    }

    @Override
    public void close() {

        throw new RuntimeException("Closing failed");
    }
}
```

Usage:

```
public class Demo {

    public static void main(String[] args) {

        try (MyResource resource = new MyResource()) {

            resource.process();

        } catch (Exception e) {

            System.out.println("Primary: " + e.getMessage());

            for (Throwable t : e.getSuppressed()) {

                System.out.println(
                    "Suppressed: " + t.getMessage()
                );
            }
        }
    }
}
```

Output:

```
Primary: Processing failed
Suppressed: Closing failed
```

### **How does it work?**

1. Resource is opened.
    
2. Processing starts.
    
3. Processing throws an exception.
    
4. Java attempts to close the resource.
    
5. Closing also throws an exception.
    
6. The processing exception remains primary.
    
7. The closing exception is attached as a suppressed exception.
    

### **Important methods**

```
e.getSuppressed();
```

Returns suppressed exceptions.

```
e.addSuppressed(otherException);
```

Manually adds a suppressed exception.

**Interview-ready answer:**

"A suppressed exception is an additional exception that occurs while another exception is already being propagated. In try-with-resources, if the try block throws an exception and close() also throws an exception, the original exception remains primary and the closing exception is recorded as suppressed."

## **14. How does try-with-resources work internally?**

**Answer:**

Try-with-resources automatically closes resources that implement `AutoCloseable`.

It was introduced in Java 7.

Example:

```
try (BufferedReader reader =
        new BufferedReader(new FileReader("data.txt"))) {

    System.out.println(reader.readLine());
}
```

### **Internal working**

Conceptually, the compiler transforms try-with-resources into logic similar to:

```
BufferedReader reader =
        new BufferedReader(new FileReader("data.txt"));

Throwable primaryException = null;

try {

    System.out.println(reader.readLine());

} catch (Throwable t) {

    primaryException = t;
    throw t;

} finally {

    if (reader != null) {

        if (primaryException != null) {

            try {
                reader.close();

            } catch (Throwable closeException) {

                primaryException.addSuppressed(closeException);
            }

        } else {

            reader.close();
        }
    }
}
```

This is illustrative pseudocode, not the exact compiler-generated bytecode.

### **Important rules**

1. Resource must implement AutoCloseable.
    
2. Resource is automatically closed.
    
3. Multiple resources close in reverse declaration order.
    
4. Closing occurs even if an exception is thrown in the try block.
    
5. Closing exceptions can become suppressed exceptions.
    

### **Java 9 improvement**

Java 9 allows an effectively final variable to be used as a resource.

```
BufferedReader reader =
        new BufferedReader(new FileReader("data.txt"));

try (reader) {

    System.out.println(reader.readLine());
}
```

### **Interview-ready answer**

"Try-with-resources is implemented by compiler-generated cleanup logic that invokes close() on AutoCloseable resources. Resources are closed in reverse order of declaration, and exceptions from closing can be recorded as suppressed exceptions."

## **15. Can we throw an exception from a constructor?**

**Answer:**

Yes. A constructor can throw both checked and unchecked exceptions.

### **Example with unchecked exception**

```
class Employee {

    private int age;

    Employee(int age) {

        if (age < 18) {

            throw new IllegalArgumentException(
                "Age must be at least 18"
            );
        }

        this.age = age;
    }
}
```

### **Example with checked exception**

```
import java.io.IOException;

class Employee {

    Employee() throws IOException {

        throw new IOException(
            "Unable to initialize employee"
        );
    }
}
```

The caller must handle or declare the checked exception.

```
public class Main {

    public static void main(String[] args) {

        try {

            Employee employee = new Employee();

        } catch (IOException e) {

            System.out.println(e.getMessage());
        }
    }
}
```

### **Important point**

If a constructor throws an exception before completing successfully, the caller does not receive a successfully constructed instance through that constructor invocation.

**Interview-ready answer:**

"Yes, constructors can throw checked and unchecked exceptions. This is useful when object creation depends on validation, file access or resource initialization. Checked exceptions must be handled or declared by the caller."

## **16. Can we override a method and declare a broader checked exception?**

**Answer:**

No. An overriding method cannot declare a broader checked exception than the overridden method.

However, it can declare:

- The same checked exception.
    
- A narrower checked exception.
    
- No checked exception.
    
- Unchecked exceptions.
    

### **Example**

Parent class:

```
import java.io.IOException;

class Parent {

    void read() throws IOException {

        System.out.println("Parent read");
    }
}
```

Valid child class:

```
import java.io.FileNotFoundException;

class Child extends Parent {

    @Override
    void read() throws FileNotFoundException {

        System.out.println("Child read");
    }
}
```

This is valid because `FileNotFoundException` is a subclass of `IOException`.

### **Invalid example**

```
import java.io.IOException;
import java.sql.SQLException;

class Parent {

    void read() throws IOException {
    }
}

class Child extends Parent {

    @Override
    void read() throws Exception {
    }
}
```

This produces a compilation error because `Exception` is broader than `IOException`.

### **Why does Java enforce this rule?**

Consider:

```
Parent obj = new Child();
obj.read();
```

The caller is written against the Parent contract.

If Child could suddenly throw a broader checked exception, the caller's existing exception handling would no longer be sufficient.

This rule supports substitutability and the Liskov Substitution Principle.

**Interview-ready answer:**

"An overriding method cannot declare broader checked exceptions than the parent method. It can declare the same or narrower checked exceptions, or no checked exception. Unchecked exceptions are not restricted by this checked-exception rule."

## **17. What happens when both try and finally throw exceptions?**

**Answer:**

If an exception is thrown in the try block and another exception is thrown from a traditional finally block, the exception thrown by finally generally replaces the original exception during normal stack unwinding.

The original exception can be lost unless it is preserved explicitly.

### **Example**

```
public class Demo {

    public static void main(String[] args) {

        try {

            throw new RuntimeException("Try exception");

        } finally {

            throw new RuntimeException("Finally exception");
        }
    }
}
```

The exception observed by the caller is:

```
Finally exception
```

The original try exception is suppressed from normal propagation, not automatically attached as a suppressed exception in this traditional pattern.

### **Why is this dangerous?**

The original exception might contain the real root cause.

If finally throws another exception, debugging becomes difficult.

### **Better approach**

Use try-with-resources for resource cleanup, because it automatically preserves the primary exception and records close failures as suppressed exceptions.

For other cleanup operations, avoid throwing new exceptions from finally unless you deliberately preserve the original failure.

**Interview-ready answer:**

"When both try and finally throw exceptions, the exception from finally generally overrides the exception from try in ordinary Java try-finally. This can hide the original failure, so we should avoid throwing from finally. Try-with-resources handles resource-closing failures using suppressed exceptions."

## **18. Difference between getMessage(), toString() and printStackTrace()?**

**Answer:**

All three methods provide information about an exception, but in different formats.

Example:

```
public class Demo {

    public static void main(String[] args) {

        try {

            int result = 10 / 0;

        } catch (ArithmeticException e) {

            System.out.println(e.getMessage());

            System.out.println(e.toString());

            e.printStackTrace();
        }
    }
}
```

### **Comparison**

|Method|Purpose|Example|
|---|---|---|
|`getMessage()`|Returns exception message|`/ by zero`|
|`toString()`|Returns exception class and message|`java.lang.ArithmeticException: / by zero`|
|`printStackTrace()`|Prints exception and call stack|Exception details and method locations|

### **Practical backend logging**

Recommended:

```
log.error("Employee processing failed", e);
```

This allows the logging framework to record the stack trace.

Avoid:

```
log.error(e.getMessage());
```

This loses valuable stack-trace information.

**Interview-ready answer:**

"getMessage() returns the exception message, toString() returns the exception class name with its message, and printStackTrace() prints the exception details along with the method call sequence where the exception occurred."

## **19. Why should we not catch Throwable?**

**Answer:**

Throwable is the parent class of both Exception and Error.

Catching Throwable means catching ordinary exceptions as well as serious JVM errors.

Example of what to avoid:

```
try {

    // Application logic

} catch (Throwable t) {

    System.out.println("Something went wrong");
}
```

### **Why is it dangerous?**

1. It can catch serious errors such as OutOfMemoryError.
    
2. The application might continue in an unsafe state.
    
3. It can hide serious JVM or infrastructure failures.
    
4. It can make debugging difficult.
    
5. It may interfere with expected error handling and thread termination behaviour.
    

### **What should we catch instead?**

Catch the most specific expected exception.

```
try {

    // File operation

} catch (IOException e) {

    log.error("File processing failed", e);
}
```

For an application-level catch-all boundary, catching `Exception` may be appropriate if you log and handle it carefully.

For thread-level uncaught failure reporting, use `Thread.UncaughtExceptionHandler` when appropriate.

**Interview-ready answer:**

"We should generally avoid catching Throwable because it includes both Exception and Error. Catching serious JVM errors such as OutOfMemoryError and continuing may leave the application in an unsafe state. We should catch specific expected exceptions and handle them appropriately."

## **20. When should we create a custom checked vs unchecked exception?**

**Answer:**

We create custom exceptions when existing exception types do not clearly represent our application-specific failure.

### **Custom checked exception**

Extend `Exception`.

```
public class InvalidFileException extends Exception {

    public InvalidFileException(String message) {
        super(message);
    }
}
```

Use when the caller is expected to handle or recover from the condition and compile-time handling is useful.

Example: A file-import API where the caller can request another valid file.

### **Custom unchecked exception**

Extend `RuntimeException`.

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

Use when the failure should propagate to a centralized handler rather than forcing every method to declare or catch it.

Example: Employee not found in a Spring Boot REST API.

### **Comparison**

|Checked custom exception|Unchecked custom exception|
|---|---|
|Extends Exception|Extends RuntimeException|
|Compile-time handling required|Handling not mandatory|
|Caller expected to handle condition|Often propagated to central handler|
|More explicit propagation contract|Less method-signature boilerplate|

### **Spring Boot recommendation**

In modern Spring Boot applications, unchecked application-specific exceptions are common because they integrate naturally with centralized `@RestControllerAdvice` handling.

However, the choice should be based on the caller's recovery responsibilities, not just framework preference.

**Interview-ready answer:**

"I create a custom exception when I need to represent a meaningful business or application failure. I use a checked exception when callers are expected to handle a recoverable condition, and an unchecked exception when the failure should propagate to a central handler or represents invalid application state."

# **Batch 3 – Advanced Spring Boot Backend (Questions 21–30)**

## **21. How do you implement global exception handling?**

**Answer:**

In Spring Boot, global exception handling can be implemented using `@RestControllerAdvice` and `@ExceptionHandler`.

It allows us to handle exceptions centrally instead of writing try-catch blocks in every controller method.

### **Step 1: Create a custom exception**

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

### **Step 2: Throw the exception from service layer**

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    public Employee getEmployee(Long id) {

        return repository.findById(id)
                .orElseThrow(() ->
                    new EmployeeNotFoundException(
                        "Employee not found: " + id
                    )
                );
    }
}
```

### **Step 3: Create a global exception handler**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            EmployeeNotFoundException ex) {

        ApiError error = new ApiError(
                404,
                "NOT_FOUND",
                ex.getMessage()
        );

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleGeneralException(
            Exception ex) {

        log.error("Unexpected application error", ex);

        ApiError error = new ApiError(
                500,
                "INTERNAL_SERVER_ERROR",
                "An unexpected error occurred"
        );

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(error);
    }
}
```

### **Step 4: Define response DTO**

```
public record ApiError(
        int status,
        String error,
        String message
) {}
```

### **Step 5: Controller**

```
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    private final EmployeeService service;

    public EmployeeController(EmployeeService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Employee> getEmployee(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                service.getEmployee(id)
        );
    }
}
```

### **Execution flow**

```
Client Request
      |
      v
Controller
      |
      v
Service Layer
      |
      v
Employee Repository
      |
      v
Exception Occurs
      |
      v
@RestControllerAdvice
      |
      v
@ExceptionHandler
      |
      v
Standardized HTTP Error Response
```

### **Benefits**

- Centralized error handling.
    
- Cleaner controller code.
    
- Consistent API responses.
    
- Easier maintenance.
    
- Proper HTTP status mapping.
    

**Interview-ready answer:**

"I implement global exception handling using @RestControllerAdvice and @ExceptionHandler. I create custom exceptions in the service layer and handle them centrally to return standardized error responses with appropriate HTTP status codes."

## **22. Difference between @ControllerAdvice and @RestControllerAdvice?**

**Answer:**

Both annotations provide centralized exception-handling and controller advice functionality.

The main difference is that `@RestControllerAdvice` combines `@ControllerAdvice` and `@ResponseBody`.

### **@ControllerAdvice**

Used for global controller advice.

```
@ControllerAdvice
public class GlobalHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    @ResponseBody
    public String handle(EmployeeNotFoundException e) {

        return e.getMessage();
    }
}
```

`@ResponseBody` tells Spring to write the return value into the HTTP response body.

Without it, normal MVC view resolution may apply.

### **@RestControllerAdvice**

```
@RestControllerAdvice
public class GlobalHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<String> handle(
            EmployeeNotFoundException e) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(e.getMessage());
    }
}
```

### **Comparison**

|Feature|@ControllerAdvice|@RestControllerAdvice|
|---|---|---|
|Purpose|Global controller advice|Global REST controller advice|
|Response body|Not implied|Implied|
|Equivalent|@ControllerAdvice|@ControllerAdvice + @ResponseBody|
|Common usage|MVC applications|REST APIs|

**Interview-ready answer:**

"@ControllerAdvice provides centralized controller advice. @RestControllerAdvice is a convenience annotation combining @ControllerAdvice and @ResponseBody, so returned values are written directly to the HTTP response body. For REST APIs, I generally prefer @RestControllerAdvice."

## **23. Difference between @ExceptionHandler and @ResponseStatus?**

**Answer:**

Both annotations help define HTTP error responses, but they serve different purposes.

### **@ExceptionHandler**

Used to define a method that handles a particular exception.

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<String> handle(
            EmployeeNotFoundException e) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(e.getMessage());
    }
}
```

This provides control over:

- HTTP status.
    
- Response body.
    
- Headers.
    
- Error formatting.
    

### **@ResponseStatus**

Used to associate an HTTP status with an exception class or a handler method.

```
@ResponseStatus(HttpStatus.NOT_FOUND)
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

When this exception is resolved through Spring's standard exception handling, it results in HTTP 404.

### **Comparison**

|Feature|@ExceptionHandler|@ResponseStatus|
|---|---|---|
|Purpose|Handles exceptions|Declares HTTP status|
|Response body control|Flexible|More limited by itself|
|Centralized handling|Yes|Can be used on exception classes or handler methods|
|Best use|Standardized error responses|Simple status mapping|

**Important:** A matching `@ExceptionHandler` generally takes precedence in exception resolution over the default handling of `@ResponseStatus` on the exception class.

**Interview-ready answer:**

"@ExceptionHandler defines a method to handle an exception and gives control over the response body, status and headers. @ResponseStatus associates an HTTP status with an exception class or handler method. For complex REST error responses, I prefer @ExceptionHandler."

## **24. How do you handle validation errors?**

**Answer:**

Spring Boot supports validation using Jakarta Bean Validation annotations and Spring's validation integration.

Common annotations:

|Annotation|Purpose|
|---|---|
|`@NotNull`|Value cannot be null|
|`@NotBlank`|String cannot be null or blank|
|`@NotEmpty`|Value cannot be empty|
|`@Size`|Restricts length or collection size|
|`@Min`|Minimum numeric value|
|`@Max`|Maximum numeric value|
|`@Email`|Validates email format|
|`@Pattern`|Validates against regular expression|

### **Step 1: Create DTO**

```
import jakarta.validation.constraints.*;

public record EmployeeRequest(

    @NotBlank(message = "Name is required")
    String name,

    @Email(message = "Invalid email address")
    String email,

    @Min(value = 18, message = "Minimum age is 18")
    Integer age

) {}
```

### **Step 2: Controller**

```
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @PostMapping
    public ResponseEntity<String> createEmployee(
            @Valid @RequestBody EmployeeRequest request) {

        return ResponseEntity.ok("Employee created");
    }
}
```

Make sure your project includes the Spring Boot validation starter.

### **Step 3: Handle validation errors globally**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex) {

        Map<String, String> errors = new HashMap<>();

        ex.getBindingResult()
          .getFieldErrors()
          .forEach(error ->
              errors.put(
                  error.getField(),
                  error.getDefaultMessage()
              )
          );

        return ResponseEntity
                .badRequest()
                .body(errors);
    }
}
```

### **Example request**

```
{
  "name": "",
  "email": "invalid-email",
  "age": 15
}
```

Possible response:

```
{
  "name": "Name is required",
  "email": "Invalid email address",
  "age": "Minimum age is 18"
}
```

### **Important follow-up: What about validation of path variables or query parameters?**

For method parameter validation, Spring MVC supports validation mechanisms including `@Validated` and Bean Validation constraints.

Depending on the Spring Framework version and validation configuration, the resulting exception may be `ConstraintViolationException` or `HandlerMethodValidationException`. Handle the relevant exception types for your application version.

**Interview-ready answer:**

"I use Jakarta Bean Validation annotations on request DTOs and @Valid in controller methods. I handle MethodArgumentNotValidException through @RestControllerAdvice and return a structured response containing the invalid field names and messages."

## **25. What is Spring's ProblemDetail?**

**Answer:**

`ProblemDetail` is a Spring Framework type for representing standardized HTTP API error responses based on RFC 9457, which obsoletes RFC 7807.

It provides a common structure for describing API errors.

### **Standard properties**

|Property|Meaning|
|---|---|
|`type`|URI identifying the problem type|
|`title`|Short summary of the problem|
|`status`|HTTP status code|
|`detail`|Human-readable explanation|
|`instance`|URI identifying the specific occurrence|

It also supports extension properties.

### **Example**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ProblemDetail handleNotFound(
            EmployeeNotFoundException ex) {

        ProblemDetail problem =
                ProblemDetail.forStatusAndDetail(
                    HttpStatus.NOT_FOUND,
                    ex.getMessage()
                );

        problem.setTitle("Employee Not Found");

        problem.setProperty(
                "errorCode",
                "EMPLOYEE_NOT_FOUND"
        );

        return problem;
    }
}
```

Spring MVC can serialize this into a standardized problem response.

### **Example response**

```
{
  "type": "about:blank",
  "title": "Employee Not Found",
  "status": 404,
  "detail": "Employee not found with ID 100",
  "errorCode": "EMPLOYEE_NOT_FOUND"
}
```

The `type` and `instance` fields can be customized according to your API design.

### **Why use ProblemDetail?**

- Standardized API error format.
    
- Consistent error information.
    
- Better interoperability between services.
    
- Support for additional custom properties.
    
- Less need to invent a completely custom error schema.
    

**Interview-ready answer:**

"ProblemDetail is Spring's representation of standardized HTTP problem details based on RFC 9457. It contains properties such as type, title, status, detail and instance. We can also add custom properties like errorCode to provide consistent REST API error responses."

## **26. How do exceptions affect @Transactional?**

**Answer:**

Spring's `@Transactional` manages database transaction boundaries.

By default, Spring rolls back a transaction when an unchecked exception or Error escapes the transactional method.

By default, checked exceptions do not trigger rollback.

### **Example**

```
@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void createEmployee(Employee employee) {

        repository.save(employee);

        throw new RuntimeException("Something failed");
    }
}
```

Here, the transaction normally rolls back because RuntimeException is unchecked.

### **What about checked exceptions?**

```
@Transactional
public void createEmployee(Employee employee)
        throws IOException {

    repository.save(employee);

    throw new IOException("File processing failed");
}
```

By default, this checked exception does not cause Spring to roll back the transaction.

### **How to roll back for a checked exception?**

```
@Transactional(rollbackFor = IOException.class)
public void createEmployee(Employee employee)
        throws IOException {

    repository.save(employee);

    throw new IOException("File processing failed");
}
```

### **Important comparison**

|Exception type|Default Spring rollback|
|---|---|
|RuntimeException|Yes|
|Error|Yes|
|Checked Exception|No|
|Checked exception with matching `rollbackFor`|Yes|

### **Important interview follow-ups**

**Q. Does @Transactional work on private methods by default?**

In Spring's default proxy-based transaction mode, private methods are not intercepted as transactional entry points.

**Q. What is self-invocation?**

When a method in a Spring bean calls another method in the same object using `this` or an implicit self-call, the call bypasses the Spring proxy. The inner method's transactional annotation settings may not be applied independently.

**Q. Does @Transactional work across multiple microservices?**

No. A local Spring transaction normally controls resources managed by its transaction manager. It does not automatically create one atomic transaction across separate microservice databases. Distributed workflows commonly use Saga and transactional outbox patterns.

**Interview-ready answer:**

"By default, Spring's @Transactional rolls back for RuntimeException and Error, but not checked exceptions. We can configure rollbackFor to include checked exceptions. Spring typically uses proxy-based AOP, so self-invocation can bypass the transaction proxy."

## **27. How do you handle database constraint violations?**

**Answer:**

Database constraint violations occur when an operation breaks database rules.

Common examples:

- Unique constraint violation.
    
- Foreign key constraint violation.
    
- NOT NULL constraint violation.
    
- Check constraint violation.
    

### **Example database table**

```
CREATE TABLE employee (
    id BIGINT PRIMARY KEY,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INT CHECK (age >= 18)
);
```

Trying to insert a duplicate email can violate the unique constraint.

### **In Spring Boot**

Spring Data JPA and Spring's persistence exception translation can expose exceptions such as:

- `DataIntegrityViolationException`
    
- `DataAccessException`
    
- `ConstraintViolationException` from the persistence provider
    

These types are not interchangeable: a Bean Validation `ConstraintViolationException` and a database-provider constraint exception can have different origins.

### **Global handling example**

```
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiError> handleConstraintViolation(
            DataIntegrityViolationException ex) {

        ApiError error = new ApiError(
                409,
                "DATA_CONFLICT",
                "The operation conflicts with existing data"
        );

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(error);
    }
}
```

### **Why use HTTP 409?**

HTTP 409 Conflict is appropriate when the request conflicts with the current resource state, such as a duplicate email address.

Not every database failure should return 409. A database outage or connection failure is different from a uniqueness conflict.

### **Important production considerations**

1. Use database constraints as the final integrity protection.
    
2. Validate input before database operations where practical.
    
3. Handle race conditions because pre-checks alone are insufficient.
    
4. Avoid exposing raw SQL errors or database internals.
    
5. Log enough information to investigate the failure.
    
6. Map known business conflicts to meaningful HTTP responses.
    

**Interview-ready answer:**

"I handle database constraint violations using Spring's data-access exception hierarchy, commonly DataIntegrityViolationException. I map known conflicts such as duplicate records to HTTP 409 and return a safe, meaningful error response. I also rely on database constraints to protect data integrity under concurrent requests."

## **28. How do you handle external API timeouts?**

**Answer:**

External API calls can fail because of:

- Connection timeout.
    
- Response timeout.
    
- Network failure.
    
- Downstream service unavailability.
    
- HTTP 4xx or 5xx responses.
    

A robust implementation should use appropriate timeouts, controlled retries, logging and exception handling.

### **Example using RestClient**

Spring Framework 6.1+ provides `RestClient`.

```
@Service
public class ExternalApiService {

    private final RestClient restClient;

    public ExternalApiService(RestClient restClient) {
        this.restClient = restClient;
    }

    public String getData() {

        try {

            return restClient.get()
                    .uri("/external/data")
                    .retrieve()
                    .body(String.class);

        } catch (ResourceAccessException e) {

            throw new ExternalServiceException(
                    "External API communication failed",
                    e
            );
        }
    }
}
```

The client should be configured with suitable connection and response timeouts using its underlying HTTP request factory.

### **Custom exception**

```
public class ExternalServiceException
        extends RuntimeException {

    public ExternalServiceException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

### **Global handler**

```
@ExceptionHandler(ExternalServiceException.class)
public ResponseEntity<ApiError> handleExternalApi(
        ExternalServiceException ex) {

    ApiError error = new ApiError(
            503,
            "EXTERNAL_SERVICE_UNAVAILABLE",
            "The external service is temporarily unavailable"
    );

    return ResponseEntity
            .status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(error);
}
```

### **Production best practices**

|Technique|Purpose|
|---|---|
|Connection timeout|Limits time spent establishing a connection|
|Response/read timeout|Limits waiting for a response|
|Retry with backoff|Retries selected transient failures|
|Circuit breaker|Prevents repeated calls to an unhealthy service|
|Bulkhead|Limits resource consumption by a failing dependency|
|Logging/tracing|Helps identify downstream failures|
|Idempotency|Prevents duplicate business operations|

### **Important: Don't blindly retry POST requests**

Suppose you submit an invoice to an external system. The request times out, but the external system may already have processed it.

Blindly retrying can create duplicate submissions.

Instead:

- Use an idempotency key if the external system supports it.
    
- Check the request's processing status where possible.
    
- Track pending or unknown outcomes.
    
- Reconcile before resubmitting when necessary.
    

**Interview-ready answer:**

"I configure connection and response timeouts for external APIs, catch communication exceptions, and translate them into meaningful application exceptions. For transient failures, I use bounded retries with exponential backoff and circuit breakers. For non-idempotent operations, I ensure retries cannot create duplicate business transactions."

## **29. How do you handle exceptions from CompletableFuture?**

**Answer:**

`CompletableFuture` provides several methods for handling exceptions during asynchronous processing.

The most important are:

|Method|Purpose|
|---|---|
|`exceptionally()`|Provides a fallback result after failure|
|`handle()`|Handles both success and failure|
|`whenComplete()`|Observes completion without replacing the result in normal use|

### **Example 1: exceptionally()**

```
import java.util.concurrent.CompletableFuture;

public class Demo {

    public static void main(String[] args) {

        CompletableFuture<String> future =
                CompletableFuture.supplyAsync(() -> {

                    throw new RuntimeException(
                            "Processing failed"
                    );
                });

        CompletableFuture<String> result =
                future.exceptionally(ex -> {

                    System.out.println(ex.getMessage());

                    return "Default Result";
                });

        System.out.println(result.join());
    }
}
```

Output:

```
Processing failed
Default Result
```

### **Example 2: handle()**

```
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            return "Employee Data";

        }).handle((result, exception) -> {

            if (exception != null) {
                return "Fallback Result";
            }

            return result.toUpperCase();
        });
```

`handle()` runs whether the previous stage completed normally or exceptionally.

### **Example 3: whenComplete()**

```
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Employee Data")
                .whenComplete((result, exception) -> {

                    if (exception != null) {
                        System.out.println("Failed");
                    } else {
                        System.out.println("Completed");
                    }
                });
```

`whenComplete()` is primarily intended for observation, such as logging and metrics. It generally preserves the original outcome unless the callback itself throws.

### **exceptionally vs handle vs whenComplete**

|Feature|exceptionally|handle|whenComplete|
|---|---|---|---|
|Runs on failure|Yes|Yes|Yes|
|Runs on success|No|Yes|Yes|
|Can transform result|Yes, fallback|Yes|Not intended to|
|Typical use|Fallback|Success/failure transformation|Logging/metrics|

### **Important: join() vs get()**

|`join()`|`get()`|
|---|---|
|Throws unchecked CompletionException|Throws checked ExecutionException|
|Does not require catch/throws for that wrapper|Requires handling or declaring InterruptedException and ExecutionException|
|Common in CompletableFuture chains|Common with Future|

### **Practical backend example**

Suppose you fetch employee information and department information asynchronously.

If the department service fails, you might provide a fallback department label, provided that this is acceptable to the business requirement.

Do not silently replace critical financial or transactional results with fake defaults.

**Interview-ready answer:**

"CompletableFuture provides exceptionally(), handle() and whenComplete() for asynchronous exception handling. exceptionally() provides a fallback for failure, handle() processes both successful and failed outcomes, and whenComplete() is useful for logging or observing completion."

## **30. How would you design error responses consistently across microservices?**

**Answer:**

In a microservices architecture, every service should follow a consistent error-response contract so that clients and other services can understand failures in the same way.

### **Recommended error-response structure**

```
{
  "timestamp": "2026-12-30T10:30:00Z",
  "status": 404,
  "errorCode": "EMPLOYEE_NOT_FOUND",
  "message": "Employee does not exist",
  "path": "/employees/100",
  "traceId": "abc123xyz"
}
```

### **Explanation**

|Field|Purpose|
|---|---|
|timestamp|When the error occurred|
|status|HTTP status code|
|errorCode|Stable application-specific error identifier|
|message|Safe, human-readable explanation|
|path|Request endpoint|
|traceId|Helps trace the request across services|

### **Step 1: Define a shared error contract**

All services should use the same field names and semantics.

For example:

- Employee Service.
    
- Invoice Service.
    
- Payment Service.
    
- Notification Service.
    

### **Step 2: Use global exception handling**

Each service implements its own `@RestControllerAdvice` to translate local exceptions into the shared contract.

### **Step 3: Use consistent HTTP status codes**

|Status|Use|
|---|---|
|400|Invalid request|
|401|Authentication required or invalid|
|403|Permission denied|
|404|Resource not found|
|409|Business conflict|
|422|Semantically invalid request, if adopted by the API contract|
|500|Unexpected internal failure|
|503|Service temporarily unavailable|

### **Step 4: Use correlation IDs and distributed tracing**

When Service A calls Service B, the trace context should be propagated.

```
Client
  |
  v
API Gateway
  |
  v
Employee Service
  |
  v
Invoice Service
  |
  v
Payment Service
```

If the payment service fails, the trace ID helps identify the complete request flow.

Use standards such as W3C Trace Context and observability tools such as OpenTelemetry.

### **Step 5: Never expose internal technical details**

Avoid exposing:

- Database credentials.
    
- SQL statements.
    
- Full stack traces.
    
- Internal server paths.
    
- Access tokens.
    
- Sensitive personal information.
    

Log the detailed exception securely on the server, while returning a safe error response to the client.

### **Step 6: Handle downstream error responses**

Suppose Invoice Service calls Payment Service.

Payment Service returns:

```
{
  "status": 503,
  "errorCode": "PAYMENT_PROVIDER_UNAVAILABLE",
  "message": "Payment service temporarily unavailable"
}
```

Invoice Service should:

- Preserve useful error context.
    
- Decide whether to propagate, translate or retry.
    
- Avoid incorrectly converting every downstream failure into HTTP 500.
    
- Maintain the original trace context.
    

### **Interview-ready answer**

"I would define a common error-response contract across all microservices with fields such as timestamp, HTTP status, errorCode, message, path and traceId. Each service would use centralized exception handling to map its internal exceptions to this contract. I would also propagate distributed trace IDs, use consistent HTTP status codes and avoid exposing internal technical details."