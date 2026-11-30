# **1. Core Concepts & Architecture**

## **1. Self-introduction, tech stack, and projects worked on**

This is usually the first question in a Java interview. Keep your introduction around 60–90 seconds.

### **Sample self-introduction**

**Interview-ready answer:**

"Hello, I have approximately 1 year and 11 months of experience in Java backend development.

My primary technical skills include Java, Spring Boot, Spring Framework, REST APIs, Hibernate, JPA, MySQL, SQL, Git, and Maven.

Currently, I am working on an enterprise application called FACTS, which is a financial accounting and customer management system in the travel and tourism domain.

My responsibilities include backend application development and maintenance, debugging existing functionality, working with database queries, and integrating third-party APIs.

One of my contributions involved integrating a third-party CO₂ emissions API into the invoice workflow.

I have experience working with the Spring Boot application structure, including Controller, Service, and Repository layers, along with JPA/Hibernate for database operations.

I am currently looking for an opportunity where I can improve my backend development skills and contribute to scalable Java applications."

### **Be prepared for these follow-up questions**

|Question|What you should explain|
|---|---|
|Explain your project architecture.|Controller → Service → Repository → Database|
|What was your contribution?|Actual features, debugging, API integration|
|How did you integrate the CO₂ API?|Request, response, validation, error handling|
|How did you handle exceptions?|Try-catch and/or Spring exception handling used in your project|
|How did you test your changes?|Manual testing and API testing, according to your actual experience|
|Which technologies did you use?|Java, Spring Boot, JPA/Hibernate, MySQL, REST APIs|

**Important:** Don't claim that you implemented Kafka, Kubernetes, Docker, or microservices in your professional project unless you actually did.

## **2. What are REST principles?**

REST stands for **Representational State Transfer**.

It is an architectural style used to design network-based applications, especially APIs.

REST is based on six architectural constraints.

|Principle|Explanation|
|---|---|
|Client-Server|Client and server work independently|
|Statelessness|Server does not store client session state between requests|
|Cacheability|Responses should indicate whether they can be cached|
|Uniform Interface|Consistent way of accessing resources|
|Layered System|Client doesn't need to know the internal server architecture|
|Code on Demand|Server can optionally send executable code to the client|

### **Example**

Consider an employee management REST API.

```
GET    /api/employees
GET    /api/employees/101
POST   /api/employees
PUT    /api/employees/101
PATCH  /api/employees/101
DELETE /api/employees/101
```

Each URL identifies a resource, and HTTP methods describe the operation.

**Interview-ready answer:**

"REST is an architectural style for designing APIs. It uses resources, standard HTTP methods, stateless communication, a uniform interface, and appropriate HTTP status codes to enable communication between clients and servers."

## **3. What does statelessness mean in REST APIs?**

Statelessness means that the server does not maintain client-specific session state between independent requests.

Every request must contain the information required to process it, such as authentication credentials and request parameters.

### **Example**

Suppose a user logs in and receives a JWT token.

First request:

```
GET /api/profile
Authorization: Bearer eyJhbGciOi...
```

Second request:

```
GET /api/orders
Authorization: Bearer eyJhbGciOi...
```

The client sends the token with each request.

The server validates the token rather than depending on an HTTP session containing the user's login state.

### **Benefits**

- Easier horizontal scaling.
    
- No requirement for session affinity.
    
- Better separation between client and server.
    
- Easier load balancing.
    

**Important:** Statelessness does not mean the server cannot store application data in a database. It means the server does not depend on stored client session state to understand each request.

## **4. Monolithic vs Microservices architecture**

[Software Architecture Patterns - ByteByteGo Newsletter](https://images.openai.com/static-rsc-4/9hxCBRhJGc-_tprNiQt-RsXE-b21Ia_yR6jBS4Sy7brkTvMchaFDF23qx-s_SxGpYOjYD23GC7kqjzWrI10BuGzrI8v2ZjtaPkeYaRCk4lhmfOZCIqXKnlzvsBoJva9lMPMi7m3Fi9yUHaAo2nrDj-lCKevOWKfkCXSfd-qe0Sc?purpose=inline)

**Monolithic architecture**

One deployable application containing multiple modules.

[Monolithic vs. Microservices: The Great Architecture Debate | Last9](https://images.openai.com/static-rsc-4/bwoihYOyVxra575pj6OPgPYZYYGDf6K_MmJNWSxlXUwnbjcnU3xIOa5xRx5q1-DuWa7YGbtyaZRjrhgrypQrfVkWIErOj8-ABR6ThLOjCiL2v6-nQSur1YamlApHWPfaIi_LolY4JKSxER0zikizJtehYc7K3x_RG2bpf-2e4PU?purpose=inline)

**Microservices architecture**

Multiple independently deployable services.

|Feature|Monolithic|Microservices|
|---|---|---|
|Structure|Single application|Multiple services|
|Deployment|Usually together|Independently|
|Scaling|Often entire application|Individual services|
|Database|Often shared|Preferably service-owned|
|Communication|In-process calls|HTTP, messaging|
|Complexity|Lower initially|Higher|
|Fault isolation|More difficult|Better when designed properly|
|Technology|Often shared stack|Can vary by service|

### **Example**

Suppose we develop an e-commerce application.

A monolithic application may contain:

- User module
    
- Product module
    
- Order module
    
- Payment module
    
- Notification module
    

In microservices, these can become separate services:

- User Service
    
- Product Service
    
- Order Service
    
- Payment Service
    
- Notification Service
    

Each service can be deployed and scaled independently.

**Interview-ready answer:**

"Microservices are useful when an application has independently scalable business capabilities, multiple development teams, and a need for independent deployments. However, microservices introduce distributed-system complexity, so I wouldn't automatically choose them over a monolith."

## **5. What are the disadvantages of Microservices?**

1. **Distributed communication:** Services communicate over networks, which introduces latency and failures.
    
2. **Data consistency:** Maintaining transactions across multiple databases becomes complicated.
    
3. **Deployment complexity:** Multiple services need independent deployment and monitoring.
    
4. **Debugging difficulty:** One request may travel through multiple services.
    
5. **Infrastructure cost:** More services require more resources and infrastructure.
    
6. **Network failures:** A downstream service can become unavailable.
    
7. **Security complexity:** Service-to-service authentication and authorization are required.
    
8. **Testing complexity:** Integration and end-to-end testing become more difficult.
    

**Interview-ready answer:**

"The main disadvantages are operational complexity, network latency, distributed transactions, service discovery, monitoring, and debugging. Therefore, microservices should be selected when the business and scaling requirements justify their complexity."

## **6. How would you migrate a Monolith application to Microservices?**

I would avoid splitting the entire application immediately.

Instead, I would follow an incremental migration strategy.

### **Migration steps**

1. Understand the existing monolithic application.
    
2. Identify business domains and module boundaries.
    
3. Identify tightly coupled components.
    
4. Select one independent business capability.
    
5. Create a separate microservice.
    
6. Define its REST APIs or messaging contracts.
    
7. Give the service ownership of its data.
    
8. Gradually redirect traffic to the new service.
    
9. Monitor the new service.
    
10. Repeat for other business capabilities.
    

### **Example**

Suppose an e-commerce monolith contains:

- Customer
    
- Order
    
- Payment
    
- Notification
    

We might extract Notification first because it is relatively independent.

[From Monolith to Microservices: Key Transition Patterns](https://images.openai.com/static-rsc-4/5_PZtntef4uF3wkKwUlpafniVrAo6W8CLeHzmUXXTzKGvvZIc7O83-6Br08r1LTwbNppncH3AK5mialSHfMIbW82PA_OQaLTE0Nktv0oavrxwJqmnIICGpXWwhQEYG5Zt0kXfvN42g422IjAgb6C2C5D8_gIzsmNeHqbOeWli2c?purpose=inline)

[blog.bytebytego.com](https://blog.bytebytego.com/p/from-monolith-to-microservices-key?utm_source=chatgpt.com)

### **What is the Strangler Fig Pattern?**

The Strangler Fig Pattern is an incremental migration approach.

Instead of replacing the entire monolith, we gradually move functionality into new services.

An API Gateway or routing layer directs requests:

- Old functionality → Monolith
    
- Migrated functionality → New microservice
    

Eventually, the monolith becomes smaller and can potentially be retired.

**Interview-ready answer:**

"I would use the Strangler Fig Pattern. I would identify independent business modules, extract them one by one, route their traffic to the new services, monitor them, and gradually reduce the responsibilities of the monolith. This reduces migration risk compared with a complete rewrite."

# **2. Spring & Spring Boot**

## **7. Spring Framework vs Spring Boot**

|Spring Framework|Spring Boot|
|---|---|
|Provides core application framework|Built on top of Spring|
|Requires more configuration|Provides auto-configuration|
|Dependency setup is more manual|Starter dependencies simplify setup|
|Embedded server is not provided by Spring Core itself|Supports embedded servers|
|More configuration effort|Faster application setup|

### **Example: Spring Boot application**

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

Spring Boot simplifies application development by providing sensible defaults and reducing configuration.

**Interview-ready answer:**

"Spring Framework provides core features such as Dependency Injection, AOP, and transaction management. Spring Boot builds on Spring and simplifies configuration through auto-configuration, starter dependencies, and embedded servers."

## **8. How do you exclude auto-configuration for a specific class?**

Spring Boot allows us to exclude unwanted auto-configuration classes.

### **Method 1: Using** `exclude`

```
@SpringBootApplication(
    exclude = {
        DataSourceAutoConfiguration.class
    }
)
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(
            Application.class,
            args
        );
    }
}
```

### **Method 2: Using** `excludeName`

```
@SpringBootApplication(
    excludeName = {
        "org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration"
    }
)
public class Application {
}
```

### **Method 3: Using application.properties**

```
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

**When would you use it?**

For example, if Spring Boot tries to configure a DataSource automatically but your application doesn't require database connectivity, you may exclude the relevant configuration.

## **9. How does Spring Boot start internally?**

This is an important interview question.

The main entry point is:

```
SpringApplication.run(Application.class, args);
```

### **Startup flow**

[I Stepped Into SpringApplication.run(). Here’s What I Found | by Telugu Coding School | Medium](https://images.openai.com/static-rsc-4/tNVHfEbccXMDRatX-CbrZBSl5_7m0GmxAM3gNhOfm-HQ-avwxCDTWn4pknB2a5H-oi7f6XifmryhZcJYPdtPt_P5DnH7z1IP7xKnm_0tOA5arhpQicCp7QR0fFNG3ksN4knVMDr3i0d1NJCL4xuLX1TvKeG5xfyeoTUXrrKq7Vk?purpose=inline)

[medium.com](https://medium.com/%40telugucodingschool/i-stepped-into-springapplication-run-heres-what-i-found-3ecaa21cd1e7?utm_source=chatgpt.com)

1. `SpringApplication` is created.
    
2. Spring determines the application type.
    
3. Environment and configuration properties are prepared.
    
4. ApplicationContext is created.
    
5. Application listeners and initializers are executed at the appropriate lifecycle stages.
    
6. Component scanning identifies Spring components.
    
7. Auto-configuration classes are evaluated.
    
8. Spring creates and wires beans.
    
9. Embedded web server starts for a web application.
    
10. Application runners execute.
    
11. Application becomes ready to receive requests.
    

### **What does** `@SpringBootApplication` **contain?**

It combines three annotations:

```
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

|Annotation|Purpose|
|---|---|
|`@SpringBootConfiguration`|Marks the class as a configuration class|
|`@EnableAutoConfiguration`|Enables Boot auto-configuration|
|`@ComponentScan`|Scans components in the package hierarchy|

## **10. Can a class with a private constructor be used to create a Spring Bean?**

**Yes, in certain circumstances.**

The normal constructor-based bean instantiation approach requires an accessible constructor.

However, Spring can use other instantiation mechanisms, such as:

- A static factory method.
    
- An instance factory method.
    
- A registered singleton instance.
    

### **Example: Static factory method**

```
public class PaymentService {

    private PaymentService() {
    }

    public static PaymentService create() {
        return new PaymentService();
    }
}
```

Register it using:

```
@Configuration
public class AppConfig {

    @Bean
    public PaymentService paymentService() {
        return PaymentService.create();
    }
}
```

Spring invokes the factory method and registers its returned object as a bean.

**Interview-ready answer:**

"Yes. A private constructor prevents normal external construction, but Spring can still register the object through a factory method, such as a method annotated with `@Bean`, that creates and returns the instance."

## **11. What is the Front Controller Design Pattern?**

The Front Controller Pattern provides a single entry point for handling incoming requests.

In Spring MVC, `DispatcherServlet` implements the Front Controller pattern.

Instead of each controller handling incoming HTTP requests directly from the web server, requests first pass through the DispatcherServlet.

**Benefits:**

- Centralized request handling.
    
- Common exception handling.
    
- Interceptors.
    
- Consistent routing.
    
- Easier request processing.
    

## **12. How does DispatcherServlet work internally?**

[[Spring] Spring MVC Framework: MVC 패턴의 구조, 동작 과정 — Bible, Lee, Data](https://images.openai.com/static-rsc-4/AsRESos9D0i63tpk3v-4mo9c4hxQnR4pX4Gxf1oAJO2wESuslGpQUpBCSwd3eUlJ7-eqmafsTCnsOhCoMleGurjf1_Y_F8IyutFwDJY7HdpgghTQHaOy53arN1Qiu4mMCeNYL0DSdwRUSFThjlJ0Jl0B_WCWbnXQLeiacV3acUk?purpose=inline)

[isaac-christian.tistory.com](https://isaac-christian.tistory.com/entry/Spring-Spring-MVC-Framework-MVC-%ED%8C%A8%ED%84%B4%EC%9D%98-%EA%B5%AC%EC%A1%B0-%EB%8F%99%EC%9E%91-%EA%B3%BC%EC%A0%95?utm_source=chatgpt.com)

### **Request flow**

1. Client sends an HTTP request.
    
2. Embedded Tomcat receives the request.
    
3. Request reaches `DispatcherServlet`.
    
4. `DispatcherServlet` asks `HandlerMapping` to identify the matching handler.
    
5. `HandlerAdapter` invokes the controller.
    
6. Controller calls the Service layer.
    
7. Service calls the Repository layer.
    
8. Controller returns a response or model/view.
    
9. For REST APIs, message converters commonly serialize the response into JSON.
    
10. Response is returned to the client.
    

### **Example**

```
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @GetMapping("/{id}")
    public String getEmployee(
            @PathVariable Long id) {

        return "Employee ID: " + id;
    }
}
```

For a REST controller, the returned value is written into the HTTP response body rather than being treated as a view name.

# **3. REST APIs & Client Communication**

## **13. PUT vs PATCH**

|PUT|PATCH|
|---|---|
|Usually replaces the complete resource representation|Partially updates a resource|
|Generally idempotent|Not inherently idempotent|
|Client usually sends the complete representation|Client sends only the changes|

### **PUT example**

```
PUT /api/employees/101
```

```
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "department": "IT"
}
```

### **PATCH example**

```
PATCH /api/employees/101
```

```
{
  "department": "Finance"
}
```

PATCH behavior depends on the patch format and API implementation.

## **14. Can PUT be used instead of DELETE?**

Technically, a PUT request could be designed to change a resource's state to something like inactive.

However, PUT should not normally be used as a substitute for DELETE.

For example:

```
DELETE /api/employees/101
```

This requests deletion of the resource.

A soft-delete operation may instead be designed as:

```
PATCH /api/employees/101
```

```
{
  "active": false
}
```

**Interview answer:** Use HTTP methods according to their intended semantics. DELETE is the appropriate method for requesting resource deletion.

## **15. @PathVariable vs @RequestParam**

|@PathVariable|@RequestParam|
|---|---|
|Reads a value from the URL path|Reads a query parameter|
|Usually identifies a resource|Usually filters or modifies a query|

### **PathVariable**

```
@GetMapping("/employees/{id}")
public String getEmployee(
        @PathVariable Long id) {

    return "Employee: " + id;
}
```

Request:

```
GET /employees/101
```

### **RequestParam**

```
@GetMapping("/employees")
public String getEmployees(
        @RequestParam String department) {

    return "Department: " + department;
}
```

Request:

```
GET /employees?department=IT
```

## **16. RestTemplate vs FeignClient vs WebClient**

|Feature|RestTemplate|FeignClient|WebClient|
|---|---|---|---|
|Style|Imperative|Declarative|Reactive / fluent|
|Communication|Synchronous|Commonly synchronous by default|Supports synchronous and asynchronous/reactive|
|Code|More boilerplate|Less boilerplate|Flexible API|
|Best use|Existing synchronous applications|Service-to-service REST calls|Non-blocking I/O and reactive systems|

### **RestTemplate**

```
RestTemplate restTemplate =
        new RestTemplate();

String response =
        restTemplate.getForObject(
            "http://localhost:8081/users/1",
            String.class
        );
```

It is commonly encountered in existing Spring applications. For new synchronous code, Spring generally recommends considering newer HTTP client options.

### **FeignClient**

```
@FeignClient(name = "user-service")
public interface UserClient {

    @GetMapping("/users/{id}")
    User getUser(@PathVariable Long id);
}
```

Enable Feign clients in the application:

```
@EnableFeignClients
@SpringBootApplication
public class OrderApplication {
}
```

Feign provides a declarative way to define HTTP clients. In a Spring Cloud application, it can integrate with service discovery and load balancing when configured.

### **WebClient**

```
WebClient client =
        WebClient.create(
            "http://localhost:8081"
        );

Mono<String> response =
        client.get()
              .uri("/users/1")
              .retrieve()
              .bodyToMono(String.class);
```

WebClient is useful when you need non-blocking I/O or reactive composition.

**Interview-ready answer:**

"I would use FeignClient when I want a declarative REST client for communication between microservices. WebClient is useful for asynchronous and non-blocking communication. RestTemplate is commonly found in existing synchronous applications."

## **17. What is the role of an API Gateway in Microservices?**

An API Gateway is a single entry point through which external clients access multiple backend services.

[50 System Design Patterns Every Engineer Should Know in 90 Minutes [2026 Edition]](https://images.openai.com/static-rsc-4/rEG676APFMOewY576UO7MKYIqhx4xob0EYY_qUVwPaHDDcYk6Sz2tVlHiAg-95Lhxqe4l2kHJQ3K3hkosfntEAuFpM3O5jtQLeM9XeI7wi7qJaw0XwoLCgi5vhAlw6B9YWmcYXTcvFcgddMBhixFSzJLdQ0CSignjD18KsYijTw?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/50-system-design-patterns-every-engineer?utm_source=chatgpt.com)

### **Responsibilities**

1. Request routing.
    
2. Authentication and authorization.
    
3. Rate limiting.
    
4. Load balancing integration.
    
5. Request/response transformation.
    
6. Logging and monitoring.
    
7. SSL/TLS termination.
    
8. Cross-cutting request policies.
    

### **Example**

Client requests:

```
GET /api/orders/101
```

The gateway routes the request to Order Service.

```
Client
  |
  v
API Gateway
  |
  +----> Order Service
  |
  +----> Payment Service
  |
  +----> User Service
```

**Interview-ready answer:**

"An API Gateway provides a centralized entry point for microservices. It handles routing and common cross-cutting concerns such as authentication, rate limiting, and monitoring, so clients don't need to communicate directly with every service."

# **4. Performance, Deployment & Build**

## **18. Your API works correctly but takes more time than expected. How would you improve its performance?**

I would first identify the bottleneck instead of immediately changing code.

### **Step 1: Identify the slow component**

Check:

- API response time.
    
- Database query execution time.
    
- External API response time.
    
- CPU and memory usage.
    
- Thread pool utilization.
    
- Connection pool utilization.
    
- Network latency.
    

### **Step 2: Optimize database operations**

- Add suitable indexes.
    
- Avoid unnecessary joins.
    
- Avoid `SELECT *`.
    
- Use pagination.
    
- Optimize slow SQL queries.
    
- Avoid the N+1 query problem.
    
- Use DTO projections when appropriate.
    

### **Step 3: Optimize Java code**

- Avoid unnecessary object creation.
    
- Avoid repeated calculations.
    
- Use efficient collections.
    
- Avoid unnecessary loops.
    
- Use suitable algorithms.
    

### **Step 4: Implement caching**

For frequently accessed data:

```
@Cacheable(
    value = "employees",
    key = "#id"
)
public Employee getEmployee(Long id) {
    return employeeRepository
            .findById(id)
            .orElseThrow();
}
```

### **Step 5: Asynchronous processing**

Move non-critical, time-consuming work to background processing when appropriate.

For example, sending an email or generating a report should not necessarily delay the main API response.

### **Step 6: Monitor results**

Measure before and after optimization.

Important metrics:

- Average response time.
    
- p95 and p99 latency.
    
- Requests per second.
    
- Error rate.
    
- Database query time.
    
- CPU and memory utilization.
    

**Interview-ready answer:**

"I would first identify whether the bottleneck is in Java code, database queries, external API calls, or infrastructure. Then I would optimize the relevant component using indexing, query optimization, caching, pagination, or asynchronous processing. Finally, I would compare performance metrics before and after the changes."

## **19. How do you identify and analyze performance issues?**

Use a systematic approach.

|Area|What to check|
|---|---|
|Application|API response time, logs, exceptions|
|CPU|CPU utilization, expensive processing|
|Memory|Heap usage, GC pauses, memory leaks|
|Database|Slow queries, indexes, locks|
|Threads|Blocked threads, thread pool exhaustion|
|Connection pool|Active, idle, pending connections|
|External APIs|Timeout and response time|
|Network|Latency and connectivity|

### **Useful tools**

|Tool|Purpose|
|---|---|
|Spring Boot Actuator|Application health and metrics|
|Micrometer|Metrics instrumentation|
|JFR|JVM profiling and diagnostics|
|JDK Mission Control|Analyze JFR recordings|
|VisualVM|JVM monitoring|
|Eclipse MAT|Heap dump analysis|
|JConsole|JVM monitoring|
|`jcmd`|JVM diagnostic commands|

### **Useful commands**

View thread dump:

```
jcmd <PID> Thread.print
```

Check heap information:

```
jcmd <PID> GC.heap_info
```

Generate heap dump:

```
jcmd <PID> GC.heap_dump heapdump.hprof
```

Check garbage collection statistics:

```
jstat -gcutil <PID> 1000
```

**Interview-ready answer:**

"I would use Actuator and application metrics to identify slow endpoints, inspect logs and distributed traces to locate the bottleneck, and use JVM tools such as JFR, jcmd, and heap dump analyzers when investigating memory or thread-related problems."

## **20. Have you worked with Docker and Kubernetes?**

This question needs an honest answer based on your actual experience.

You have previously clarified that you do not have hands-on professional Docker or Kubernetes experience.

### **Suggested answer**

"I understand the basic concepts of Docker and Kubernetes, but I haven't worked with them hands-on in a professional production environment.

I understand that Docker is used to package an application and its dependencies into containers, making it easier to run consistently across environments.

Kubernetes is a container orchestration platform used to manage containerized applications, including deployment, scaling, service discovery, and self-healing.

I am currently improving my practical understanding of these technologies."

### **Docker example**

A simple Dockerfile for a Spring Boot application:

```
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/application.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build:

```
docker build -t employee-app .
```

Run:

```
docker run -p 8080:8080 employee-app
```

### **Kubernetes basic concepts**

|Component|Purpose|
|---|---|
|Pod|Smallest deployable unit|
|Deployment|Manages application replicas and rollout|
|Service|Provides stable network access to Pods|
|ConfigMap|Stores non-sensitive configuration|
|Secret|Stores sensitive configuration|
|Ingress|Manages external HTTP/HTTPS access|
|HPA|Automatically scales replicas based on metrics|

## **21. How do you deploy an application to production?**

A typical Spring Boot production deployment pipeline looks like this:

[How to Implement CI/CD Efficiently](https://images.openai.com/static-rsc-4/QTIWnW9xVqL408bxLfwkFJ2bVubUMFJgK9U97TcpZzI9Not3Ay5U5bLdBivAq6GCG0sQeQwW3H8IYgu6V0pKVv3h3hR-N99UhaLdygcYYahYWh6Ktz5pkmp0EdBj8BKzewmnXNvwzQ9KAg2opisjAwqYUdB268MSUnVDfo6Mf2k?purpose=inline)

[harness.io](https://www.harness.io/blog/implement-ci-cd-efficiently?utm_source=chatgpt.com)

1. Developer pushes code to Git.
    
2. CI pipeline starts.
    
3. Maven builds the application.
    
4. Unit tests execute.
    
5. Integration tests execute.
    
6. Code quality and security checks run.
    
7. Application artifact or Docker image is created.
    
8. Artifact is stored in a repository or image registry.
    
9. Deployment pipeline deploys to the target environment.
    
10. Health checks and smoke tests verify the deployment.
    
11. Logs and metrics are monitored.
    
12. Rollback is available if deployment fails.
    

### **Maven build command**

```
mvn clean package
```

### **Run Spring Boot JAR**

```
java -jar target/application.jar
```

### **Environment-specific configuration**

```
spring.profiles.active=prod
```

In a real production environment, secrets should be supplied through an appropriate secret-management mechanism, not committed to source control.

**Interview-ready answer:**

"Generally, the deployment process involves committing code to Git, building it using Maven, executing tests, packaging the application, and deploying the artifact through a CI/CD pipeline. After deployment, we verify health checks and monitor application logs and metrics."

If you have not personally deployed your current project to production, describe this as your understanding of the standard process, not as your actual experience.

## **22. How do you add a third-party library to your project?**

In Maven-based Spring Boot projects, we add libraries through `pom.xml`.

### **Example: Adding Apache Commons Lang**

```
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.18.0</version>
</dependency>
```

Then run:

```
mvn clean install
```

Maven downloads the dependency and its required transitive dependencies.

### **Important considerations**

- Check library compatibility with your Java version.
    
- Check Spring Boot compatibility.
    
- Check the library's maintenance and security status.
    
- Avoid unnecessary dependencies.
    
- Check for dependency conflicts.
    
- Prefer Spring Boot dependency management where applicable instead of manually specifying versions for managed dependencies.
    

**Interview-ready answer:**

"I add third-party libraries through Maven dependencies in the pom.xml file. Maven downloads the required JARs and transitive dependencies. I also check compatibility, security vulnerabilities, and dependency conflicts."

# **5. Important Key Areas to Prepare**

These are deeper versions of topics already covered above. Interviewers may ask follow-up questions.

## **23. SpringApplication.run()**

This method starts a Spring Boot application.

```
SpringApplication.run(
    Application.class,
    args
);
```

It creates and refreshes the Spring ApplicationContext, loads configuration, processes beans and auto-configuration, and starts the embedded web server for a web application.

**Follow-up:** What happens if a bean fails to initialize?

The application context refresh typically fails, and Spring Boot generally fails application startup rather than serving requests with an incomplete required bean graph.

## **24. API performance optimization**

Remember these important optimization techniques:

|Technique|Benefit|
|---|---|
|Database indexing|Faster lookups|
|Pagination|Smaller responses and less DB work|
|Redis caching|Reduces repeated DB queries|
|DTO projection|Fetches only required fields|
|Connection pooling|Reuses database connections|
|Async processing|Moves non-critical work out of request path|
|Compression|Reduces response payload size|
|Load balancing|Distributes incoming requests|
|Rate limiting|Protects services from excessive traffic|
|Circuit breaker|Prevents repeated calls to failing dependencies|

### **What is caching?**

Caching stores frequently accessed data in a faster storage layer so that repeated requests do not need to perform the same expensive operation.

Example:

```
Client
  |
  v
Application
  |
  v
Redis Cache
  |
  +---- Cache Hit ----> Return Data
  |
  +---- Cache Miss ---> Database
```

### **What is database indexing?**

An index is a data structure that helps the database find records faster without scanning every row.

Example:

```
CREATE INDEX idx_employee_email
ON employees(email);
```

The index can improve queries such as:

```
SELECT *
FROM employees
WHERE email = 'abc@gmail.com';
```

Indexes also consume storage and add overhead to INSERT, UPDATE, and DELETE operations, so they should be designed based on actual query patterns.

## **25. What is asynchronous processing?**

Asynchronous processing allows a task to execute without making the calling thread wait for the entire task to finish.

### **Example**

Suppose an order is placed.

The main operation should save the order and return a response. Sending a confirmation email may happen asynchronously.

```
Client
  |
  v
Order Service
  |
  +----> Save Order
  |
  +----> Return Response
  |
  +----> Send Email Asynchronously
```

### **Spring Boot example**

```
@Configuration
@EnableAsync
public class AsyncConfig {
}
```

```
@Service
public class EmailService {

    @Async
    public void sendEmail(String email) {
        System.out.println(
            "Sending email to " + email
        );
    }
}
```

Call:

```
emailService.sendEmail("abc@gmail.com");
```

**Important:** For reliable business-critical background work, consider a durable message queue such as Kafka or RabbitMQ rather than relying only on an in-memory asynchronous task.

## **26. What is the Strangler Fig Pattern?**

The Strangler Fig Pattern is a gradual migration strategy used to replace legacy systems.

Example:

```
                 Client
                   |
                   v
              API Gateway
                   |
             Routing Layer
              /        \
             /          \
        Monolith     New Services
          |             |
       Old APIs      New APIs
```

Initially, most requests go to the monolith.

As new services are developed, their corresponding requests are routed to those services.

Eventually, the monolith can be retired.

**Main advantage:** It reduces the risk of replacing a complete system in one deployment.

# **6. Quick Interview Revision**

|Question|Short answer|
|---|---|
|Spring vs Spring Boot?|Spring provides the framework; Boot simplifies configuration and setup.|
|What is DispatcherServlet?|Front Controller of Spring MVC.|
|What is REST statelessness?|Each request contains the information needed to process it.|
|PUT vs PATCH?|PUT generally replaces a resource; PATCH partially updates it.|
|What is API Gateway?|Single entry point for microservices.|
|What is FeignClient?|Declarative HTTP client for service communication.|
|What is WebClient?|HTTP client supporting non-blocking and reactive communication.|
|What is caching?|Storing frequently used data for faster access.|
|What is indexing?|Data structure that improves database lookup performance.|
|What is async processing?|Executing work without blocking the caller until completion.|
|What is Docker?|Platform for building and running containers.|
|What is Kubernetes?|Platform for orchestrating containerized applications.|
|What is CI/CD?|Automated build, test, and deployment pipeline.|
|What is Strangler Fig?|Incremental migration from monolith to services.|