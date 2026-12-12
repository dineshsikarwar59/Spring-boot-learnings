# Spring-boot-interview questions

### Table of Contents

<details open>
<summary>
Hide/Show table of contents
</summary>

| No. | Questions                                                                                                                                                                                                                         |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     | **Basic Questions**                                                                                                                                                                                                               |
| 1   | [What is Spring Boot?](#what-is-spring-boot)                                                                                                                                                                                       |
| 2   | [What are the advantages of Spring Boot?](#what-are-the-advantages-of-spring-boot)  

</details>



1. ### What is Spring Boot?

**Answer:**
Spring Boot is an extension of the Spring Framework that simplifies application development by providing:

- **Auto Configuration** – Automatically configures the application based on the dependencies present.
- **Embedded Servers (Tomcat, Jetty, Undertow)** – Run applications without deploying to an external server.
- **Starter Dependencies** – Simplify dependency management using starter packages.
- **Production-ready Features (Actuator)** – Provides monitoring, health checks, metrics, and application management endpoints.
- **Minimal Configuration** – Reduces boilerplate configuration and enables rapid application development.

It helps developers build standalone, production-ready applications quickly.

**[⬆ Back to Top](#table-of-contents)**

2. ### What are the advantages of Spring Boot?

**Answer:**
- Less configuration
- Faster development
- Embedded web server
- Auto configuration
- Starter POMs
- Actuator monitoring
- Easy Microservices development
- Externalized configuration
- Production-ready applications

**[⬆ Back to Top](#table-of-contents)**

### 3. How does Spring Boot works?

**Answers:**

Spring Boot automatically configures your application based on the dependencies you have added to the project by using annotation. The entry point of the spring boot application is the class that contains **@SpringBootApplication** annotation and the main method.
Spring Boot automatically scans all the components included in the project by using **@ComponentScan** annotation.

### 3.What does the @SpringBootApplication annotation do internally?

**Answers:**

The **@SpringBootApplication** annotation is equivalent to using **@Configuration**, **@EnableAutoConfiguration**, and **@ComponentScan** with their default attributes. Spring Boot enables the developer to use a single annotation instead of using multiple. But, as we know, Spring provided loosely coupled features that we can use for each annotation as per our project needs.

### 5.What is the purpose of using @ComponentScan in the class files

**Answers**

Spring Boot application scans all the beans and package declarations when the application initializes. You need to add the **@ComponentScan** annotation for your class file to scan your components added to your project.

### 4. Explain Spring Boot Auto Configuration.

**Answer:**

**Spring Boot Auto Configuration** is a feature that automatically configures Spring beans based on:
- The dependencies available in the classpath
- Existing beans in the application context
- Configuration in application.properties or application.yml

It reduces the need for manual configuration and provides sensible default settings, which can be customized if needed.

**Example:**

If you add the spring-boot-starter-data-jpa dependency, Spring Boot automatically configures:
- DataSource
- EntityManagerFactory
- TransactionManager
- Hibernate

using default settings. You only need to provide required properties such as the database URL, username, and password, or override the defaults if you want custom behavior.

**Interview Answer (Short):**
Spring Boot Auto Configuration automatically configures the required Spring beans based on the dependencies present in pom.xml or available in classpath.

## 4. Difference between @Component, @Service, @Repository, and @Controller?

**Answer:**
All four are stereotype annotations in Spring. They mark a class as a Spring-managed bean, but each has a different purpose.

1. **@Component** – A generic annotation used when a class does not belong to a specific layer.
2. **@Service** – Used for classes that contain business logic.
3. **@Repository** – Used for the persistence (data access) layer. It also provides automatic exception translation for database-related exceptions.
4. **@Controller** – Used in Spring MVC applications to handle HTTP requests and return view names.

**Interview Answer (Short)**

- **@Component** – Generic Spring bean.
- **@Service** – Used for the business logic layer.
- **@Repository** – Used for the data access layer and provides exception translation.
- **@Controller** – Used in the web layer to handle HTTP requests and return views.

**Note:** For REST APIs, use @RestController instead of @Controller. @RestController is equivalent to @Controller + @ResponseBody, so it returns data (such as JSON) directly in the HTTP response.

## 5. Difference between @Controller and @RestController?

**Answer:**  **@Controller** and **@RestController** both are used to handle HTTP request and return response.

- **@Controller** = Used to return views (HTML/JSP/Thymeleaf).
- **@RestController** = Used to return REST API responses (JSON/XML/Text).

@RestController = @Controller + @ResponseBody

```java
@Controller
public class UserController {

    @GetMapping("/user")
    @ResponseBody
    public User getUser() {
        return new User(1, "John");
    }
}
```
**Spring Boot automatically converts the Java object into JSON using an HTTP message converter (typically Jackson).**

```java
@RestController
public class UserController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```
**This works exactly like using @Controller with @ResponseBody on every method.**

**Interview Answer (Short):**

@Controller is used for Spring MVC applications that return view pages. @RestController is a combination of @Controller and @ResponseBody, so all methods return data directly in the HTTP response, making it ideal for RESTful APIs.

## 7. Explain Dependency Injection.
**Answer:** Dependency Injection means objects are created by Spring IoC Container instead of manually using new.

Types:
1. Constructor Injection (Preferred)
2. Setter Injection
3. Field Injection (Not recommended)

**Interview Answer (Short):**

**Dependency Injection (DI)** is a design pattern in which Spring IOC container create and provides the required objects or dependencies.

## 8. What Spring IOC Container?
**Answers:** **Spring IoC (Inversion of Control) container** is a framework component that creates, configures, wires dependencies, and manages the lifecycle of objects instead of letting your application code do it manually.

**Core Responsibilities**

- • **Object creation:** Instantiates objects (often called beans in Java/Spring) using configuration metadata from XML, annotations, or code.
- • **Dependency injection:** Automatically supplies required dependencies via constructors, setters, or fields.
- • **Lifecycle and scope management:** Controls when objects are created, reused (such as singleton vs. prototype scopes), and destroyed.

**Interview Answer (Short):** 

**Spring IoC Container** is a framework component that creates, configures, wires dependencies, and manages the lifecycle of objects

## 9. What is Bean Scope in Spring?

**Answer:** Bean Scope in Spring, defines the lifecycle and visibility of a Spring bean inside the application context. It determines how many instances of a bean are created and how long they live.

Spring provides different bean scopes to control the lifecycle of beans:

- **Singleton (Default)** – Only one instance of the bean is created per Spring container.
- **Prototype** – A new instance is created each time the bean is requested.
- **Request** – A new bean instance is created for each HTTP request (used in web applications).
- **Session** – A new bean instance is created for each HTTP session.
- **Application** – A single bean instance is created for the entire ServletContext (application-wide scope).

## 13. Difference between PUT and PATCH?

**Answer:** Both PUT and PATCH are HTTP methods used for updating resources in REST APIs, but they differ in how much data they update.

**PUT:**
- Updates entire object
- Idempotent

**PATCH:**
- Partial update
- Only modified fields

**Interview Answer (Short)**

PUT is used to fully update a resource and replaces the entire object, while PATCH is used for partial updates where only specific fields are modified. PUT requires the full request body, whereas PATCH only needs the fields that need to be updated.

## 14. How does Spring Boot support asynchronous processing?

**Answers:**

Spring Boot supports asynchronous processing using the **@Async** annotation. To enable it, you need to add **@EnableAsync** in a configuration class. Methods annotated with @Async run in a separate thread pool. The **@Async** annotation in Spring Boot is used to execute methods asynchronously, meaning the caller does not wait for the method to finish and the task runs in a separate thread. We can define @EnableAsync on configuration class or spring boot main class.

## 14. What is @Transactional?

**Answer:** @Transactional is a Spring annotation used to define transaction management at the method or class level. It ensures that a set of database operations are executed within a single transaction, providing ACID properties (Atomicity, Consistency, Isolation, Durability).

**How it works:** When a method is marked with @Transactional:
1. Spring starts a transaction before method execution
2. All database operations inside the method are part of that transaction
3. If the method completes successfully → transaction is committed
4. If an exception occurs → transaction is rolled back

**Key Features**
- Ensures data consistency
- Supports rollback on runtime exceptions
- Can be applied at method or class level
- Integrates with Spring AOP (Aspect-Oriented Programming)

**Important Attributes**

```java
     @Transactional(propagation = Propagation.REQUIRED, isolation = Isolation.READ_COMMITTED, rollbackFor = Exception.class)
     public void saveEmployee(Employee emp) {
        employeeRepository.save(emp);
        salaryRepository.save(emp.getSalary());
     }
```

- Propagation → How transactions behave across methods
- Isolation → Controls visibility of data changes
- Rollback rules → Defines when rollback should occur

**Interview Answer (Short)**

**@Transactional** is a Spring annotation used to define transaction management at the method or class level. It ensures that a set of database operations are executed within a single transaction, either all succeed (commit) or all fail (rollback). It helps maintain data consistency and supports ACID(Atomicity, Consistency, Isolation, Durability) properties.

## 15.Propagation levels in Transaction?
**Answer:** Transaction propagation defines how a transaction behaves when a transactional method calls another transactional method.

- **REQUIRED** – Joins the existing transaction if one exists; otherwise, creates a new transaction. *(Default)*
- **REQUIRES_NEW** – Always creates a new transaction and suspends any existing transaction.
- **SUPPORTS** – Joins an existing transaction if available; otherwise, executes without a transaction.
- **MANDATORY** – Must run within an existing transaction; otherwise, an exception is thrown.
- **NEVER** – Executes without a transaction and throws an exception if a transaction already exists.
- **NESTED** – Executes within a nested transaction if a transaction exists; otherwise, behaves like `REQUIRED`.

**Most Commonly Used**
- **REQUIRED** – Default and most commonly used.
- **REQUIRES_NEW** – Used when a method must run in its own independent transaction (for example, writing audit logs).
- **SUPPORTS** – Used for methods that can run with or without a transaction, such as read-only operations.

**Interview Answer (Short)**
Transaction propagation defines how Spring manages transactions when one transactional method calls another. The default propagation is REQUIRED.

## 16. What are Isolation Levels in Spring Transactions?
**Answer:**
Isolation levels define how transactions are isolated from each other when multiple transactions execute concurrently. They control the visibility of changes made by one transaction to another and help prevent data inconsistency.

**Common Isolation Levels**

- **READ_UNCOMMITTED** – Allows reading uncommitted changes made by other transactions (dirty reads are possible).
- **READ_COMMITTED** – Only allows reading committed data, preventing dirty reads.
- **REPEATABLE_READ** – Ensures that repeated reads within the same transaction return the same data, preventing dirty and non-repeatable reads.
- **SERIALIZABLE** – The highest isolation level. Transactions are executed sequentially, preventing dirty reads, non-repeatable reads, and phantom reads, but with reduced concurrency.

**Interview Answer (Short):**

**Isolation** levels define how transactions are isolated from each other when multiple transactions execute concurrently. It help prevent data inconsistency.

## 18. What is Lazy Loading and Eager Loading?

1. **Lazy Loading:** The related entity is not loaded until it is actually accessed.

```java
       @OneToMany(fetch = FetchType.LAZY)
       private List<Employee> employees;
```

   **Example**

```java
       Department dept = departmentRepository.findById(1L).get();
       // Employees are loaded only when this is called
       dept.getEmployees();
```

1. **Eager Loading:** The related entity is loaded immediately along with the parent entity.

```java
       @OneToMany(fetch = FetchType.EAGER)
       private List<Employee> employees;
       Department dept = departmentRepository.findById(1L).get();
```

   The Department and its employees are fetched together in the same operation.

   **When to Use**

**Lazy Loading**
- Better for large collections.
- Improves performance by loading data only when needed.
- Commonly used for @OneToMany and @ManyToMany relationships.
  
**Eager Loading**
- Suitable when related data is always required.
- Avoid using it for large collections, as it may impact performance.

**Interview Answer (Short)**

**Lazy Loading** loads related entities only when they are accessed, improving performance by avoiding unnecessary database queries. **Eager Loading** loads related entities immediately along with the parent entity. **Lazy loading** is generally preferred for better performance, while **eager loading** is useful when related data is always needed.

## 19. What is the N+1 Query Problem?

**Answer:**
The N+1 Query Problem is a performance issue in JPA/Hibernate where one query is executed to fetch the parent entities, followed by N additional queries to fetch the related entities for each parent record.
This results in N+1 database queries, which can significantly degrade performance.

**Suppose you have:**
- Department
- Employee (@OneToMany relationship)

```java
   List<Department> departments = departmentRepository.findAll();
```

 - Hibernate executes:

 ```sql
       SELECT * FROM department;       -- 1 query
```

- When you access employees:

 ```java 
      for (Department dept : departments) {
           dept.getEmployees();
      }
```
- Hibernate executes:

```sql
       SELECT * FROM employee WHERE department_id = 1;
       SELECT * FROM employee WHERE department_id = 2;
       SELECT * FROM employee WHERE department_id = 3;
```

  If there are 10 departments, Hibernate executes:

- 1 query to fetch departments
- 10 queries to fetch employees
Total = 11 queries (N+1 Problem).

**How to Solve It**

- Use JOIN FETCH in JPQL

```java
      @Query("SELECT d FROM Department d JOIN FETCH d.employees")
       List<Department> findAllDepartments();
```

- Use @EntityGraph to fetch related entities efficiently.
- Use DTO projections when only specific fields are needed.

**Why is it a Problem?**
- Increases the number of database queries.
- Slows down application performance.
- Creates unnecessary database load.

## 20. How do you improve Spring Boot performance?

**Answer:**

- **Connection Pool (HikariCP)** – Reuse database connections to reduce connection overhead and improve performance.
- **Caching** – Cache frequently accessed data to reduce database queries.
- **Pagination** – Retrieve data in smaller chunks instead of loading large datasets at once.
- **Async Processing** – Execute long-running tasks asynchronously using `@Async`.
- **Lazy Loading** – Load related entities only when needed to reduce unnecessary database access.
- **Query Optimization** – Write efficient SQL/JPQL queries and avoid unnecessary joins or N+1 query issues.
- **Batch Updates** – Perform bulk inserts and updates to reduce database round trips.
- **Proper Indexes** – Create indexes on frequently queried columns to speed up database operations.
- **Reduce Object Creation** – Minimize unnecessary object creation to reduce memory usage and garbage collection.
- **JVM Tuning** – Optimize heap size, garbage collection, and JVM parameters based on application requirements.

## 21. Explain Spring Boot Profiles?

**Answer:** Spring Boot Profiles allow you to use different configurations for different environments such as development, testing, and production.
Each profile can have its own configuration file, and Spring Boot loads the appropriate configuration based on the active profile.

**Profile Configuration Files**

```text
     application.properties          // Common configuration
     application-dev.properties      // Development
     application-test.properties     // Testing
     application-prod.properties     // Production
```

**Activate a Profile**
In application.properties:

```properties
     spring.profiles.active=dev
```

## 23.What is the purpose of @EnableScheduling in Spring Boot?

**Answers:**

The **@EnableScheduling** annotation is used in Spring Boot to enable support for scheduled tasks. It allows methods to be executed at fixed intervals or with custom schedules by using the **@Scheduled** annotation on methods.


## 23. What is Spring Security?

**Answer:** 
**Spring Security** is a powerful framework that provides authentication, authorization, and protection against common security threats for Spring applications.

**Features**

- **Authentication** – Verifies the identity of a user.
- **Authorization** – Controls access to resources based on user roles and permissions.
- **Password Encoding** – Securely stores passwords using hashing algorithms such as BCrypt.
- **JWT (JSON Web Token)** – Supports stateless authentication using tokens.
- **OAuth2** – Enables secure authentication and authorization with third-party providers (e.g., Google, GitHub).
- **CSRF Protection** – Protects applications against Cross-Site Request Forgery (CSRF) attacks.

**Interview Answer (Short)**

Spring Security is a powerful authentication and authorization framework for Spring applications. It helps secure applications by protecting resources and controlling user access.

## 25. Difference between Authentication and Authorization?

**Authentication:** - Who are you?

**Authorization** - What can you access?

**Interview Answer (Short):** 

Authentication is the process of verifying a user's identity using credentials such as a username and password. Authorization is the process of determining what an authenticated user can access

## 26. What is CORS?

**Answer:** Cross-Origin Resource Sharing allows requests from different domains.

```java
         @CrossOrigin(origins="http://localhost:3000")
```

## 27. What is HikariCP?

**Answer**
HikariCP is a high-performance JDBC connection pool used to manage database connections efficiently. It is the default connection pool in Spring Boot (from Spring Boot 2.x onward).

Instead of creating a new database connection for every request, HikariCP maintains a pool of reusable connections, improving performance and reducing database overhead.

**Why Use HikariCP?**

- High performance and low latency
- Fast database connection management
- Reduces the overhead of creating new connections
- Better throughput and lower memory usage
- Default connection pool in Spring Boot

```properties
          spring.datasource.hikari.maximum-pool-size=10
          spring.datasource.hikari.minimum-idle=5
          spring.datasource.hikari.connection-timeout=30000
          spring.datasource.hikari.idle-timeout=600000
```
**Advantages**
- Faster than many other connection pools
- Efficient resource utilization
- Reduces database connection overhead
- Improves application scalability and performance

## 28. Explain Microservices Architecture.

**Answer**

**Microservices Architecture** is a software design approach where an application is divided into small, independent services. Each service focuses on a specific business capability and can be developed, deployed, and scaled independently.

**Features**

- **Independent Deployment** – Each microservice can be deployed without affecting other services.
- **Database per Service** – Each microservice manages its own database, ensuring loose coupling.
- **API Communication** – Services communicate with each other using APIs such as REST, gRPC, or messaging systems.
- **Scalability** – Individual services can be scaled independently based on demand.
- **Fault Isolation** – Failure in one service does not necessarily affect the entire application, improving system reliability.

## 29. How do Microservices communicate?

**Answer:** 
Microservices communicate with each other using synchronous or asynchronous communication mechanisms.

**Communication Methods**
- **REST APIs** – Synchronous communication over HTTP using RESTful endpoints.
- **gRPC** – High-performance RPC framework that uses Protocol Buffers for efficient communication.
- **Kafka** – Distributed event streaming platform for asynchronous, event-driven communication.
- **RabbitMQ** – Message broker used for reliable asynchronous messaging between services.
- **Event-Driven Messaging** – Services communicate by publishing and subscribing to events, enabling loose coupling and scalability.

## 30. What is API Gateway?

**Answer:** An **API Gateway** is a server that acts as a **single entry point** for all client requests in a microservices architecture. It routes requests to the appropriate microservices.

**Responsibilities**

- **Routing** – Directs incoming requests to the appropriate microservice.
- **Authentication** – Verifies user identity before allowing access to services.
- **Rate Limiting** – Controls the number of requests from a client to prevent abuse and ensure system stability.
- **Logging** – Records requests and responses for monitoring, debugging, and auditing.
- **Load Balancing** – Distributes incoming traffic across multiple service instances to improve performance and availability.

## 31. What is Circuit Breaker?

**Answer:** A **Circuit Breaker** is a design pattern used in microservices to prevent repeated failures when a service is unavailable. It stops calling a failing service and allows it time to recover, improving system stability.

**Popular Implementation**

- Resilience4j

**States**

- **Closed** – Requests are allowed normally. If failures exceed a threshold, the circuit trips.
- **Open** – Requests are blocked and immediately fail to prevent further load on the failing service.
- **Half-Open** – A limited number of test requests are allowed to check if the service has recovered. If successful, the circuit closes again.

## 32. What is Spring Cloud Config?

**Answer:** **Spring Cloud Config** provides centralized configuration management for distributed systems and microservices. It allows externalizing configuration so that multiple services can share and manage settings from a single location.

**Benefits**
- **Common Configuration** – Central place to manage shared configuration for all microservices.
- **Dynamic Refresh** – Updates configuration without restarting services (using refresh endpoints).
- **Environment-Specific Properties** – Supports different configurations for dev, test, and production environments.

## 33. What is Service Discovery?

**Answer:** **Service Discovery** is a mechanism in microservices architecture where services automatically register themselves with a central registry and can discover other services without hardcoding their network locations.

**Examples**
- **Eureka** – A service registry developed by Netflix, commonly used in Spring Cloud for service discovery.
- **Consul** – A service mesh and discovery tool that provides service registration, health checking, and key-value storage.


## 34. What is Spring Boot’s WebClient, and how does it differ from RestTemplate?**

- **RestTemplate:** RestTemplate is blocking and synchronous, which means the calling thread waits for the HTTP response before moving on.
RestTemplate is more straightforward for simpler, traditional applications that don't require reactive features.

- **WebClient:** WebClient is non-blocking, meaning it allows asynchronous, non-blocking calls, and is more suitable for high-performance, scalable applications. 
WebClient is ideal for reactive applications and environments where performance is crucial, particularly when making multiple concurrent HTTP requests


## Frequently Asked Scenario-Based Questions (Spring Boot / Microservices)

### 1. A REST API suddenly becomes slow. How would you investigate it?

- Check application logs for errors or slow queries.
- Use APM tools (e.g., Spring Boot Actuator, Prometheus, Grafana, New Relic).
- Identify database bottlenecks (slow queries, missing indexes).
- Analyze thread dumps for blocking or thread pool exhaustion.
- Check external service latency (downstream APIs).
- Review caching effectiveness and hit ratio.

---

### 2. How would you optimize a Spring Boot application handling millions of requests?

- Use caching (Redis, in-memory cache).
- Implement connection pooling (HikariCP).
- Use pagination and avoid loading large datasets.
- Optimize database queries and indexing.
- Use asynchronous processing (`@Async`, messaging queues).
- Scale horizontally using load balancers.
- Tune JVM (heap size, GC tuning).

---

### 3. How do you manage transactions across multiple microservices?

- Avoid distributed transactions where possible.
- Use **Saga Pattern** (choreography or orchestration).
- Use event-driven architecture (Kafka/RabbitMQ).
- Implement compensating transactions for rollback scenarios.

---

### 4. How do you prevent duplicate requests from creating duplicate records?

- Use **idempotency keys** for API requests.
- Enforce unique constraints at the database level.
- Deduplicate messages in message queues.
- Implement request caching or token-based tracking.

---

### 5. How would you implement distributed locking?

- Use **Redis (Redisson)** for distributed locks.
- Use **ZooKeeper** or **etcd** for coordination.
- Use database-based locking (less scalable option).
- Ensure lock timeout to avoid deadlocks.

---

### 6. How do you version REST APIs?

- URI versioning: `/api/v1/users`
- Header versioning: `Accept: application/vnd.api.v1+json`
- Query parameter versioning: `?version=1`
- Maintain backward compatibility when possible.

---

### 7. How do you secure communication between microservices?

- Use HTTPS/TLS encryption.
- Use OAuth2 / JWT for authentication.
- Implement API Gateway security.
- Use mutual TLS (mTLS) for service-to-service authentication.
- Restrict network access using firewalls/service mesh.

---

### 8. How do you implement retry logic for external service failures?

- Use **Spring Retry** (`@Retryable`).
- Implement exponential backoff strategy.
- Use Resilience4j Retry module.
- Combine with Circuit Breaker to avoid cascading failures.

---

### 9. How would you debug a memory leak in a Spring Boot application?

- Analyze heap dumps using tools like VisualVM or Eclipse MAT.
- Monitor memory usage via Actuator metrics.
- Check for unclosed resources (connections, streams).
- Look for static collections growing indefinitely.
- Review caching policies (unbounded caches).

---

### 10. How do you achieve zero-downtime deployments?

- Use rolling deployments (Kubernetes, Load balancers).
- Use blue-green deployment strategy.
- Use canary releases for gradual rollout.
- Ensure backward-compatible database changes.
- Use health checks before routing traffic to new instances.
