# **1. Core Java**

## **1. What are Lambda Expressions?**

A **Lambda Expression** is a concise way to implement a functional interface without creating a separate implementation class.

Lambda expressions were introduced in Java 8.

**Syntax:**

```
(parameters) -> expression
```

Or:

```
(parameters) -> {
    // statements
}
```

### **Without lambda**

```
interface Greeting {
    void sayHello();
}

public class Main {
    public static void main(String[] args) {

        Greeting greeting = new Greeting() {
            @Override
            public void sayHello() {
                System.out.println("Hello Java");
            }
        };

        greeting.sayHello();
    }
}
```

### **With lambda**

```
public class Main {
    public static void main(String[] args) {

        Greeting greeting =
                () -> System.out.println("Hello Java");

        greeting.sayHello();
    }
}
```

### **Lambda with parameters**

```
interface Calculator {
    int add(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Calculator calculator = (a, b) -> a + b;

        System.out.println(calculator.add(10, 20));
    }
}
```

Output:

```
30
```

### **Lambda with Collections**

```
List<String> names =
        List.of("Amit", "Rahul", "Priya");

names.forEach(name ->
        System.out.println(name)
);
```

### **Advantages**

- Less boilerplate code.
    
- Makes functional programming easier.
    
- Works with functional interfaces.
    
- Commonly used with Streams and Collections.
    
- Makes callbacks and asynchronous operations easier to express.
    

**Interview-ready answer:**

"Lambda expressions were introduced in Java 8. They provide a concise way to implement functional interfaces. They reduce boilerplate code and are commonly used with Streams, Collections and asynchronous programming."

## **2. What is the Stream API?**

The **Stream API** was introduced in Java 8 to process collections and other data sources using functional-style operations.

A Stream:

- Does not store data itself.
    
- Processes elements from a source.
    
- Supports filtering, mapping, sorting and aggregation.
    
- Supports sequential and parallel execution.
    
- Uses lazy evaluation for intermediate operations.
    

### **Example**

```
List<Integer> numbers =
        List.of(10, 15, 20, 25, 30);

List<Integer> result = numbers.stream()
        .filter(n -> n > 15)
        .map(n -> n * 2)
        .toList();

System.out.println(result);
```

Output:

```
[40, 50, 60]
```

### **Important Stream methods**

|Method|Purpose|Example|
|---|---|---|
|`filter()`|Select matching elements|`n -> n > 10`|
|`map()`|Transform elements|`n -> n * 2`|
|`sorted()`|Sort elements|`sorted()`|
|`distinct()`|Remove duplicates|`distinct()`|
|`forEach()`|Process each element|`System.out::println`|
|`count()`|Count elements|`count()`|
|`reduce()`|Combine elements|`Integer::sum`|
|`collect()`|Collect into a result|`Collectors.toList()`|
|`toList()`|Return an unmodifiable list|`toList()`|

### **Real-world example: Find employee names with salary greater than 50,000**

```
class Employee {

    private String name;
    private double salary;

    public Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }

    public String getName() {
        return name;
    }

    public double getSalary() {
        return salary;
    }
}
```

```
List<Employee> employees = List.of(
        new Employee("Amit", 40000),
        new Employee("Rahul", 60000),
        new Employee("Priya", 75000)
);

List<String> names = employees.stream()
        .filter(e -> e.getSalary() > 50000)
        .map(Employee::getName)
        .toList();

System.out.println(names);
```

Output:

```
[Rahul, Priya]
```

### **Intermediate vs Terminal operations**

|Intermediate|Terminal|
|---|---|
|`filter()`|`collect()`|
|`map()`|`toList()`|
|`sorted()`|`count()`|
|`distinct()`|`reduce()`|
|`limit()`|`forEach()`|

Intermediate operations return another Stream and are generally lazy. A terminal operation triggers processing.

**Interview-ready answer:**

"Stream API was introduced in Java 8 to process collections in a functional style. It provides methods such as filter, map, sorted, reduce and collect. It makes data processing more readable and supports parallel processing when appropriate."

## **3. Difference between transient and volatile**

This is an important Core Java question because both are keywords, but they solve completely different problems.

|Feature|transient|volatile|
|---|---|---|
|Purpose|Controls Java serialization|Provides visibility and memory-ordering guarantees between threads|
|Related to|Serialization|Multithreading|
|Prevents|Field from being serialized by default Java serialization|Stale reads under the Java Memory Model|
|Used with|Instance fields|Variables accessed across threads|
|Atomicity|Not applicable|Does not make compound operations atomic|

### **transient example**

`transient` prevents a field from being serialized by Java's default serialization mechanism.

```
import java.io.Serializable;

class User implements Serializable {

    private String username;

    private transient String password;
}
```

If we serialize this object using standard Java serialization, the `password` field is not included in the serialized form.

After deserialization, it receives its default value (`null` for String).

**Use case:** A field that should not be included in a serialized object, such as a temporary in-memory value.

Important: `transient` does not automatically protect secrets in JSON APIs, database persistence or every other serialization framework. Those need their own configuration.

### **volatile example**

`volatile` ensures that changes made by one thread are visible to other threads reading the variable.

```
class SharedData {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Continue work
        }
    }
}
```

When one thread calls `stop()`, another thread reading `running` observes the updated value under the Java Memory Model.

### **Important interview follow-up**

Does volatile make `count++` thread-safe?

```
volatile int count = 0;

count++;
```

No. Increment is a read-modify-write operation, not atomic.

Use:

```
AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
```

**Interview-ready answer:**

"`transient` is used in serialization to exclude a field from default Java serialization. `volatile` is used in multithreading to guarantee visibility of variable updates between threads. They serve completely different purposes."

# **2. Spring Boot**

## **4. What are commonly used Spring Boot annotations?**

Spring Boot uses annotations to configure components, dependency injection, REST APIs, database operations, validation and application behavior.

### **Important annotations**

|Annotation|Purpose|
|---|---|
|`@SpringBootApplication`|Main application annotation|
|`@RestController`|Creates REST API controllers|
|`@Controller`|Handles MVC requests and views|
|`@RequestMapping`|Maps HTTP requests|
|`@GetMapping`|Handles GET requests|
|`@PostMapping`|Handles POST requests|
|`@PutMapping`|Handles PUT requests|
|`@PatchMapping`|Handles PATCH requests|
|`@DeleteMapping`|Handles DELETE requests|
|`@PathVariable`|Reads a value from the URL path|
|`@RequestParam`|Reads query parameters|
|`@RequestBody`|Reads request body|
|`@ResponseStatus`|Sets HTTP response status|
|`@Component`|Registers a Spring bean|
|`@Service`|Marks service-layer logic|
|`@Repository`|Marks persistence-layer component|
|`@Autowired`|Requests dependency injection|
|`@Configuration`|Declares configuration class|
|`@Bean`|Declares a bean from a method|
|`@Value`|Injects a property value|
|`@ConfigurationProperties`|Binds grouped configuration properties|
|`@Profile`|Activates beans for selected profiles|
|`@Transactional`|Defines transaction boundaries|
|`@ExceptionHandler`|Handles selected exceptions|
|`@RestControllerAdvice`|Provides global REST controller advice|
|`@Valid`|Triggers bean validation|
|`@Entity`|Defines a JPA entity|
|`@Id`|Marks the primary key|
|`@GeneratedValue`|Configures ID generation|
|`@OneToMany`|Defines one-to-many relationship|
|`@ManyToOne`|Defines many-to-one relationship|

### **Example: REST Controller**

```
@RestController
@RequestMapping("/api/v1/employees")
public class EmployeeController {

    private final EmployeeService employeeService;

    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }

    @GetMapping("/{id}")
    public EmployeeDto getEmployee(@PathVariable Long id) {
        return employeeService.getEmployee(id);
    }

    @PostMapping
    public EmployeeDto createEmployee(
            @Valid @RequestBody CreateEmployeeRequest request) {

        return employeeService.createEmployee(request);
    }
}
```

### **Example: Configuration**

```
@Configuration
public class AppConfig {

    @Bean
    public ModelMapper modelMapper() {
        return new ModelMapper();
    }
}
```

**Interview-ready answer:**

"Spring Boot annotations simplify application configuration and development. I commonly use `@SpringBootApplication`, `@RestController`, request mapping annotations, `@Service`, `@Repository`, `@Transactional`, `@RestControllerAdvice` and JPA annotations."

## **5. How do you handle transactions in Spring Boot?**

A transaction is a group of database operations that should succeed or fail as one logical unit.

Spring Boot commonly uses Spring's transaction management with `@Transactional`.

It helps maintain ACID properties for operations managed by the same transactional resource, such as a relational database transaction.

### **Example: Bank transfer**

Suppose we transfer ₹1,000 from Account A to Account B.

Two operations are required:

1. Deduct ₹1,000 from Account A.
    
2. Add ₹1,000 to Account B.
    

Both should succeed, or neither should be committed.

```
@Service
public class AccountService {

    private final AccountRepository accountRepository;

    public AccountService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Transactional
    public void transfer(Long fromId, Long toId, double amount) {

        Account from = accountRepository.findById(fromId)
                .orElseThrow();

        Account to = accountRepository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance() - amount);

        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

### **How does @Transactional work?**

In a typical Spring proxy-based setup:

1. The caller invokes the Spring-managed service bean.
    
2. The transaction interceptor starts or joins a transaction.
    
3. The service method executes.
    
4. If it completes successfully, the transaction commits.
    
5. If a rollback-triggering exception occurs, the transaction rolls back.
    

### **Important rollback rules**

By default, Spring rolls back for:

- RuntimeException and its subclasses.
    
- Error and its subclasses.
    

It does not automatically roll back for every checked exception.

For a checked exception:

```
@Transactional(rollbackFor = Exception.class)
public void processOrder() throws Exception {
    // Database operations
}
```

### **Important interview points**

- Default propagation is `REQUIRED`.
    
- Default isolation uses the database's default isolation level.
    
- Self-invocation can bypass proxy-based transaction interception.
    
- Avoid long-running external API calls inside database transactions.
    
- A transaction on one database does not automatically provide atomicity across multiple microservices.
    

**Interview-ready answer:**

"In Spring Boot, I use `@Transactional` at the service layer to manage related database operations as a single transaction. Spring commits when the method completes successfully and rolls back for unchecked exceptions by default. For checked exceptions, I can configure `rollbackFor`."

## **6. How do you handle exceptions in Spring Boot?**

Spring Boot REST APIs commonly use centralized exception handling with `@RestControllerAdvice` and `@ExceptionHandler`.

This avoids writing repetitive try-catch blocks in every controller.

### **Step 1: Create a custom exception**

```
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(String message) {
        super(message);
    }
}
```

### **Step 2: Create a global exception handler**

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
    public ResponseEntity<String> handleGeneralException(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("An unexpected error occurred");
    }
}
```

### **Step 3: Throw exception from service**

```
@Service
public class EmployeeService {

    public Employee getEmployee(Long id) {

        return employeeRepository.findById(id)
                .orElseThrow(() ->
                    new EmployeeNotFoundException(
                        "Employee not found: " + id
                    )
                );
    }
}
```

### **Common HTTP status codes**

|Status|Meaning|
|---|---|
|200|OK|
|201|Created|
|204|No Content|
|400|Bad Request|
|401|Unauthorized|
|403|Forbidden|
|404|Not Found|
|409|Conflict|
|422|Unprocessable Content|
|500|Internal Server Error|
|503|Service Unavailable|

### **Production best practices**

- Return a consistent error response DTO.
    
- Handle validation errors separately.
    
- Log the exception with a correlation ID.
    
- Never expose stack traces, SQL details or sensitive information to API clients.
    
- Use appropriate status codes.
    
- Avoid catching and silently ignoring exceptions.
    

**Interview-ready answer:**

"I handle exceptions centrally using `@RestControllerAdvice` and `@ExceptionHandler`. I create custom exceptions for business cases, return meaningful HTTP status codes and a consistent error response, and log technical details without exposing them to clients."

## **7. How does Spring Security work?**

Spring Security is a framework that provides authentication, authorization and protection against common security attacks.

### **Authentication vs Authorization**

|Authentication|Authorization|
|---|---|
|Verifies who the user is|Determines what the user can access|
|Login and identity verification|Roles and permissions|
|Example: Validating username and password|Example: Only ADMIN can delete users|

### **How Spring Security works**

**Client sends HTTP request**

**Spring Security Filter Chain**

Security filters process the request

**Authentication**

Verify credentials or token

**Authorization**

Check roles and permissions

**Controller / API**

If access is allowed

### **Important Spring Security components**

|Component|Purpose|
|---|---|
|`SecurityFilterChain`|Defines web security filters and rules|
|`Authentication`|Represents authenticated identity and authorities|
|`AuthenticationManager`|Coordinates authentication|
|`AuthenticationProvider`|Performs a particular authentication method|
|`UserDetailsService`|Loads user details|
|`PasswordEncoder`|Hashes and verifies passwords|
|`SecurityContextHolder`|Holds the current security context|
|`AuthorizationManager`|Evaluates authorization decisions|

### **Example configuration**

```
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

This is an illustrative form-login configuration. A JWT-based REST API uses a different authentication setup.

**Interview-ready answer:**

"Spring Security works through a filter chain. It authenticates incoming requests, stores the authentication in the SecurityContext and checks whether the authenticated user has permission to access the requested resource. It supports form login, HTTP Basic, JWT-based authentication and role-based authorization."

## **8. How do you implement JWT authentication?**

JWT stands for **JSON Web Token**. It is a compact, signed token format commonly used to transmit claims between a client and server.

JWT authentication is commonly used in stateless REST APIs.

### **JWT structure**

A JWT has three parts:

```
Header.Payload.Signature
```

Example of the conceptual payload:

```
{
  "sub": "user123",
  "role": "USER",
  "iat": 1796000000,
  "exp": 1796003600
}
```

The signature protects token integrity. The payload is encoded, not encrypted by default, so do not put passwords or sensitive personal information inside it.

### **JWT authentication flow**

**1. User sends username and password**

**2. Server authenticates credentials**

**3. Server generates signed JWT**

**4. Client stores token securely**

**5. Client sends token with API request**

Authorization: Bearer <token>

**6. Server validates token and authorizes request**

### **Main implementation steps**

**Step 1: Add dependencies**

For a Spring Boot application, commonly use:

- Spring Boot Starter Security.
    
- Spring Boot Starter Web.
    
- Spring Boot Starter Data JPA if users are stored in a database.
    
- A maintained JWT library, such as Spring Security's JOSE support or a compatible JWT library.
    

**Step 2: Configure password encoding**

```
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Passwords should be stored as strong adaptive hashes, never as plain text.

**Step 3: Authenticate the user**

Use `AuthenticationManager` to authenticate supplied credentials.

```
Authentication authentication =
        authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                username,
                password
            )
        );
```

If authentication fails, Spring Security rejects it.

**Step 4: Generate JWT**

After successful authentication, generate a signed token containing appropriate claims, including subject and expiry.

Illustrative pseudocode:

```
String token = jwtService.generateToken(authentication);
```

**Step 5: Validate the token on subsequent requests**

A JWT authentication filter or Spring Security resource-server support extracts the bearer token, validates its signature and claims, and establishes the authenticated principal.

**Step 6: Configure authorization**

For example:

```
.requestMatchers("/api/admin/**").hasRole("ADMIN")
.requestMatchers("/api/user/**").hasAnyRole("USER", "ADMIN")
.anyRequest().authenticated()
```

### **Important JWT security considerations**

- Use HTTPS.
    
- Keep signing keys secret and manage rotation.
    
- Validate signature, issuer, audience and expiration as appropriate.
    
- Use short-lived access tokens.
    
- Plan refresh-token rotation and revocation.
    
- Avoid storing long-lived tokens in insecure browser storage.
    
- Protect cookies against CSRF when using cookie-based authentication.
    
- For production applications, consider Spring Security OAuth2 Resource Server rather than implementing token validation from scratch.
    

### **Interview-ready answer**

"JWT authentication is commonly used for stateless REST APIs. The user first authenticates with credentials. After successful authentication, the server issues a signed JWT. The client sends it in the Authorization Bearer header with subsequent requests. Spring Security validates the token, establishes the authenticated user and checks authorization rules."

# **3. React.js**

## **9. What are React Hooks?**

React Hooks are functions that allow functional components to use React features such as state, lifecycle-related behavior, context and references.

Hooks were introduced in React 16.8.

### **Common React Hooks**

|Hook|Purpose|
|---|---|
|`useState()`|Manages component state|
|`useEffect()`|Synchronizes with external systems|
|`useContext()`|Reads context values|
|`useRef()`|Stores a mutable reference|
|`useMemo()`|Caches a calculated value|
|`useCallback()`|Caches a function definition|
|`useReducer()`|Manages state using a reducer|
|`useId()`|Generates IDs suitable for accessibility relationships|

### **useState example**

```
import { useState } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>{count}</h2>

            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}

export default Counter;
```

### **useEffect example**

```
import { useEffect, useState } from "react";

function Users() {

    const [users, setUsers] = useState([]);

    useEffect(() => {

        fetch("/api/users")
            .then(response => response.json())
            .then(data => setUsers(data));

    }, []);

    return <div>{users.length} users</div>;
}
```

Here, the empty dependency array means the Effect runs after the initial mount in normal production behavior. Development Strict Mode may run an extra setup/cleanup cycle to help detect bugs.

**Interview-ready answer:**

"React Hooks allow functional components to use state and other React features without writing class components. Common Hooks include useState, useEffect, useContext, useRef, useMemo and useCallback."

## **10. What is React Router?**

React Router is a library used to handle client-side routing in React applications.

It allows users to navigate between pages without performing a full browser reload for each route.

Example application:

```
/              -> Home
/login         -> Login
/register      -> Register
/dashboard     -> Dashboard
/employees     -> Employees
```

### **Example**

```
import {
    BrowserRouter,
    Routes,
    Route
} from "react-router-dom";

import Home from "./Home";
import Login from "./Login";
import Dashboard from "./Dashboard";

function App() {

    return (
        <BrowserRouter>

            <Routes>

                <Route path="/" element={<Home />} />

                <Route path="/login" element={<Login />} />

                <Route
                    path="/dashboard"
                    element={<Dashboard />}
                />

            </Routes>

        </BrowserRouter>
    );
}

export default App;
```

### **Benefits**

- Client-side navigation.
    
- URL-based routing.
    
- Nested routes.
    
- Route parameters.
    
- Navigation between pages.
    
- Protected route patterns.
    

**Interview-ready answer:**

"React Router manages navigation in a React single-page application. It maps URLs to components and supports nested routes, route parameters and programmatic navigation."

## **11. What is Redux and why is it used?**

Redux is a predictable state-management library used to manage shared application state.

Suppose an application has:

- Login component.
    
- Dashboard component.
    
- Profile component.
    
- Navbar component.
    

All these components may need access to the logged-in user's information.

Instead of passing the same state through many component levels, Redux can maintain shared state in a central store.

### **Redux architecture**

**React Component**

User interaction

**Action / Dispatch**

Describe what happened

**Reducer**

Calculates the next state

**Redux Store**

Holds application state

Updated state is made available to subscribed components

### **Redux Toolkit example**

Modern Redux applications are generally encouraged to use Redux Toolkit.

```
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
    name: "counter",

    initialState: {
        value: 0
    },

    reducers: {
        increment: state => {
            state.value += 1;
        },

        decrement: state => {
            state.value -= 1;
        }
    }
});

export const { increment, decrement } =
    counterSlice.actions;

export default counterSlice.reducer;
```

The apparent mutation syntax is supported by Redux Toolkit's Immer integration, which produces immutable state updates.

### **When should we use Redux?**

- Shared state across many components.
    
- Complex application state.
    
- Predictable state transitions.
    
- Centralized state updates.
    
- Easier debugging with Redux DevTools.
    

For simple applications, `useState` and `useContext` may be enough. Redux is not mandatory for every React application.

**Interview-ready answer:**

"Redux is a state-management library that maintains shared application state in a central store. Components dispatch actions, reducers calculate updated state and subscribed components receive those updates. It is useful when application state is shared across many components or becomes complex."

## **12. Explain useRef(), useCallback() and useMemo(). Why are they used?**

These three Hooks solve different problems.

|Hook|What it stores|Main purpose|
|---|---|---|
|`useRef()`|A mutable reference object|Store a value without triggering a re-render or access a DOM element|
|`useCallback()`|A function definition|Cache a function between renders|
|`useMemo()`|A calculated value|Cache a calculation result between renders|

### **A. useRef()**

`useRef()` returns an object with a mutable `.current` property.

Changing `.current` does not trigger a component re-render.

**Example: Access an input element**

```
import { useRef } from "react";

function Login() {

    const inputRef = useRef(null);

    const focusInput = () => {
        inputRef.current.focus();
    };

    return (
        <div>
            <input ref={inputRef} />

            <button onClick={focusInput}>
                Focus Input
            </button>
        </div>
    );
}
```

Other uses:

- Store timer IDs.
    
- Store previous values.
    
- Maintain references to DOM elements.
    
- Hold mutable values that do not need to render the UI.
    

### **B. useCallback()**

`useCallback()` caches a function definition between renders until its dependencies change.

```
import { useCallback, useState } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    const increment = useCallback(() => {
        setCount(previous => previous + 1);
    }, []);

    return (
        <button onClick={increment}>
            {count}
        </button>
    );
}
```

It is especially useful when passing callbacks to memoized child components or when a stable function identity matters to another Hook.

### **C. useMemo()**

`useMemo()` caches the result of a calculation.

```
import { useMemo, useState } from "react";

function Products() {

    const [search, setSearch] = useState("");

    const products = [
        "Laptop",
        "Mobile",
        "Keyboard",
        "Mouse"
    ];

    const filteredProducts = useMemo(() => {

        return products.filter(product =>
            product.toLowerCase().includes(
                search.toLowerCase()
            )
        );

    }, [search]);

    return (
        <div>
            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
            />

            {filteredProducts.map(product => (
                <p key={product}>{product}</p>
            ))}
        </div>
    );
}
```

### **Interview comparison**

- `useRef`: Store mutable values without causing re-render.
    
- `useCallback`: Cache a function.
    
- `useMemo`: Cache a calculated value.
    

**Important:** These Hooks are optimization tools, not mandatory additions to every component. Use them when there is a measurable or meaningful need.

## **13. Explain BrowserRouter and useNavigate().**

### **BrowserRouter**

`BrowserRouter` is a React Router component that enables client-side routing using the browser's History API.

It allows application URLs such as:

```
http://localhost:3000/login
http://localhost:3000/dashboard
```

The URL can change without a full page reload during client-side navigation.

Example:

```
import { BrowserRouter } from "react-router-dom";

function App() {

    return (
        <BrowserRouter>
            <MainRoutes />
        </BrowserRouter>
    );
}
```

### **useNavigate()**

`useNavigate()` is a React Router Hook used for programmatic navigation.

Example:

```
import { useNavigate } from "react-router-dom";

function Login() {

    const navigate = useNavigate();

    const handleLogin = () => {

        // After successful authentication
        navigate("/dashboard");
    };

    return (
        <button onClick={handleLogin}>
            Login
        </button>
    );
}
```

### **Navigation with state**

```
navigate("/dashboard", {
    state: {
        username: "Amit"
    }
});
```

The destination component can access the state through `useLocation()`.

### **Replace current history entry**

```
navigate("/dashboard", {
    replace: true
});
```

This replaces the current history entry instead of adding another one.

### **Go back**

```
navigate(-1);
```

**Interview-ready answer:**

"BrowserRouter enables routing using the browser's History API. `useNavigate()` allows programmatic navigation from a component, such as redirecting a user to the dashboard after successful login."

# **4. JavaScript**

## **14. What are Closures in JavaScript?**

A **Closure** is created when an inner function remembers and can access variables from its outer function's lexical scope, even after the outer function has finished executing.

### **Example**

```
function outerFunction() {

    let count = 0;

    function innerFunction() {
        count++;
        console.log(count);
    }

    return innerFunction;
}

const counter = outerFunction();

counter(); // 1
counter(); // 2
counter(); // 3
```

### **How does it work?**

1. `outerFunction()` creates the variable `count`.
    
2. It returns `innerFunction`.
    
3. `outerFunction()` finishes execution.
    
4. The returned function still remembers the lexical environment containing `count`.
    
5. Each call updates the same `count` variable.
    

### **Real-world use case: Data privacy**

```
function createBankAccount(initialBalance) {

    let balance = initialBalance;

    return {

        deposit(amount) {
            balance += amount;
        },

        getBalance() {
            return balance;
        }
    };
}

const account = createBankAccount(1000);

account.deposit(500);

console.log(account.getBalance()); // 1500
```

The `balance` variable cannot be accessed directly from outside the closure.

**Interview-ready answer:**

"A closure is a function that retains access to variables from its outer lexical scope even after the outer function has completed execution. It is useful for data privacy, callbacks, function factories and maintaining state."

## **15. What is Hoisting in JavaScript?**

Hoisting is JavaScript's behavior of processing declarations before executing code within their scope.

However, different declaration types behave differently.

### **1. var hoisting**

```
console.log(a); // undefined

var a = 10;
```

Conceptually, the declaration is processed before execution, but the assignment remains at its original position.

### **2. let and const hoisting**

```
console.log(a);

let a = 10;
```

This throws a `ReferenceError`.

`let` and `const` are hoisted, but they remain inaccessible in the Temporal Dead Zone (TDZ) until their declaration is initialized.

### **3. Function declaration hoisting**

```
greet();

function greet() {
    console.log("Hello");
}
```

Output:

```
Hello
```

A function declaration can be called before its textual declaration.

### **Comparison**

|Declaration|Hoisted?|Can access before declaration?|
|---|---|---|
|`var`|Yes|Yes, returns `undefined`|
|`let`|Yes|No, ReferenceError|
|`const`|Yes|No, ReferenceError|
|Function declaration|Yes|Yes, generally callable|

### **Interview-ready answer**

"Hoisting is JavaScript's behavior of processing declarations before code execution. Variables declared using var are initialized with undefined, whereas let and const remain in the Temporal Dead Zone until initialization. Function declarations can generally be called before their declaration."

# **5. SQL – Joins and Practical Queries**

## **16. What are the different types of SQL joins?**

A JOIN combines rows from two or more tables using a related column or join condition.

Suppose we have these tables:

**Employee**

|emp_id|emp_name|dept_id|salary|
|---|---|---|---|
|1|Amit|101|50000|
|2|Rahul|102|60000|
|3|Priya|101|70000|
|4|Sneha|NULL|45000|

**Department**

|dept_id|dept_name|
|---|---|
|101|IT|
|102|HR|
|103|Finance|

### **1. INNER JOIN**

Returns only matching rows from both tables.

```
SELECT
    e.emp_name,
    d.dept_name
FROM Employee e
INNER JOIN Department d
    ON e.dept_id = d.dept_id;
```

Result:

|emp_name|dept_name|
|---|---|
|Amit|IT|
|Rahul|HR|
|Priya|IT|

Sneha is excluded because she has no matching department.

### **2. LEFT JOIN / LEFT OUTER JOIN**

Returns all rows from the left table and matching rows from the right table.

If there is no match, right-side columns contain NULL.

```
SELECT
    e.emp_name,
    d.dept_name
FROM Employee e
LEFT JOIN Department d
    ON e.dept_id = d.dept_id;
```

Result includes Sneha with `NULL` department.

### **3. RIGHT JOIN / RIGHT OUTER JOIN**

Returns all rows from the right table and matching rows from the left table.

```
SELECT
    e.emp_name,
    d.dept_name
FROM Employee e
RIGHT JOIN Department d
    ON e.dept_id = d.dept_id;
```

Result includes Finance even though no employee belongs to it.

### **4. FULL OUTER JOIN**

Returns all matching and non-matching rows from both tables.

```
SELECT
    e.emp_name,
    d.dept_name
FROM Employee e
FULL OUTER JOIN Department d
    ON e.dept_id = d.dept_id;
```

This includes:

- Employees with matching departments.
    
- Employees without departments.
    
- Departments without employees.
    

**PostgreSQL supports FULL OUTER JOIN.** MySQL does not support the syntax directly; it can be emulated using a combination of LEFT JOIN, RIGHT JOIN and `UNION`.

### **5. CROSS JOIN**

Returns the Cartesian product of both tables.

```
SELECT
    e.emp_name,
    d.dept_name
FROM Employee e
CROSS JOIN Department d;
```

If Employee has 4 rows and Department has 3 rows, the result contains 12 combinations.

### **6. SELF JOIN**

Joins a table with itself.

Example: Employee and manager relationship.

**Employee table**

|emp_id|emp_name|manager_id|
|---|---|---|
|1|Amit|NULL|
|2|Rahul|1|
|3|Priya|1|
|4|Sneha|2|

Query:

```
SELECT
    e.emp_name AS employee,
    m.emp_name AS manager
FROM Employee e
LEFT JOIN Employee m
    ON e.manager_id = m.emp_id;
```

Result:

|employee|manager|
|---|---|
|Amit|NULL|
|Rahul|Amit|
|Priya|Amit|
|Sneha|Rahul|

### **JOIN comparison**

|JOIN|Result|
|---|---|
|INNER JOIN|Only matching records|
|LEFT JOIN|All left records + matching right records|
|RIGHT JOIN|All right records + matching left records|
|FULL OUTER JOIN|All records from both sides|
|CROSS JOIN|Every possible combination|
|SELF JOIN|A table joined with itself|

**Interview-ready answer:**

"SQL joins are used to retrieve related data from multiple tables. INNER JOIN returns matching records, LEFT JOIN returns all records from the left table, RIGHT JOIN returns all records from the right table, FULL OUTER JOIN returns all records from both sides, CROSS JOIN returns combinations, and SELF JOIN joins a table with itself."

## **17. Practical SQL interview questions**

Use the following sample tables for practice.

**Employee**

|emp_id|emp_name|department_id|salary|city|
|---|---|---|---|---|
|1|Amit|101|50000|Pune|
|2|Rahul|102|60000|Mumbai|
|3|Priya|101|70000|Pune|
|4|Sneha|103|45000|Nashik|
|5|Kiran|102|80000|Pune|
|6|Neha|101|55000|Mumbai|

**Department**

|department_id|department_name|
|---|---|
|101|IT|
|102|HR|
|103|Finance|
|104|Sales|

### **Q1. Find all employees.**

```
SELECT *
FROM Employee;
```

### **Q2. Find employees whose salary is greater than 50,000.**

```
SELECT *
FROM Employee
WHERE salary > 50000;
```

### **Q3. Find employees working in Pune.**

```
SELECT *
FROM Employee
WHERE city = 'Pune';
```

### **Q4. Find the second-highest distinct salary.**

```
SELECT MAX(salary) AS second_highest_salary
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

Alternative using PostgreSQL:

```
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
OFFSET 1
LIMIT 1;
```

### **Q5. Find the highest-paid employee.**

```
SELECT *
FROM Employee
WHERE salary = (
    SELECT MAX(salary)
    FROM Employee
);
```

### **Q6. Find the total number of employees in each department.**

```
SELECT
    department_id,
    COUNT(*) AS total_employees
FROM Employee
GROUP BY department_id;
```

### **Q7. Find departments having more than one employee.**

```
SELECT
    department_id,
    COUNT(*) AS total_employees
FROM Employee
GROUP BY department_id
HAVING COUNT(*) > 1;
```

### **Q8. Find the average salary in each department.**

```
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM Employee
GROUP BY department_id;
```

### **Q9. Find employees whose salary is greater than the average salary.**

```
SELECT *
FROM Employee
WHERE salary > (
    SELECT AVG(salary)
    FROM Employee
);
```

### **Q10. Find the department name of each employee.**

```
SELECT
    e.emp_name,
    d.department_name
FROM Employee e
INNER JOIN Department d
    ON e.department_id = d.department_id;
```

### **Q11. Find departments having no employees.**

```
SELECT
    d.department_id,
    d.department_name
FROM Department d
LEFT JOIN Employee e
    ON d.department_id = e.department_id
WHERE e.emp_id IS NULL;
```

### **Q12. Find the third-highest distinct salary.**

```
SELECT DISTINCT salary
FROM Employee
ORDER BY salary DESC
OFFSET 2
LIMIT 1;
```

### **Q13. Find duplicate employee names.**

```
SELECT
    emp_name,
    COUNT(*) AS total
FROM Employee
GROUP BY emp_name
HAVING COUNT(*) > 1;
```

### **Q14. Find the highest salary in each department.**

```
SELECT
    department_id,
    MAX(salary) AS highest_salary
FROM Employee
GROUP BY department_id;
```

### **Q15. Find employees whose names start with A.**

```
SELECT *
FROM Employee
WHERE emp_name LIKE 'A%';
```

### **Q16. Increase salary by 10% for IT department employees.**

```
UPDATE Employee
SET salary = salary * 1.10
WHERE department_id = 101;
```

Always check the target rows with a SELECT before running an UPDATE in a real database.

### **Q17. Delete employees whose salary is below 45,000.**

```
DELETE FROM Employee
WHERE salary < 45000;
```

Again, verify the affected rows before executing a destructive statement.

### **Q18. Find the top three highest-paid employees.**

```
SELECT *
FROM Employee
ORDER BY salary DESC
LIMIT 3;
```

### **Q19. Find the number of employees in each city.**

```
SELECT
    city,
    COUNT(*) AS total_employees
FROM Employee
GROUP BY city
ORDER BY total_employees DESC;
```

### **Q20. Find departments with average salary greater than 55,000.**

```
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM Employee
GROUP BY department_id
HAVING AVG(salary) > 55000;
```

# **6. Important SQL concepts to revise**

|Concept|Explanation|
|---|---|
|WHERE|Filters rows before grouping|
|GROUP BY|Groups rows based on one or more columns|
|HAVING|Filters grouped results|
|ORDER BY|Sorts results|
|DISTINCT|Removes duplicate result rows|
|COUNT()|Counts rows or non-NULL values|
|SUM()|Calculates sum|
|AVG()|Calculates average|
|MAX()|Finds maximum|
|MIN()|Finds minimum|
|LIMIT|Restricts returned rows in PostgreSQL/MySQL|
|OFFSET|Skips rows|
|Subquery|Query inside another query|
|Index|Helps speed up suitable database lookups|
|Primary Key|Uniquely identifies a row|
|Foreign Key|Represents a relationship to another table|

### **SQL execution order**

A simplified logical processing order is:

```
FROM / JOIN
     ↓
WHERE
     ↓
GROUP BY
     ↓
HAVING
     ↓
SELECT
     ↓
DISTINCT
     ↓
ORDER BY
     ↓
LIMIT / OFFSET
```

This explains why an aggregate function such as `COUNT()` cannot normally be used in `WHERE`, but can be used in `HAVING`.