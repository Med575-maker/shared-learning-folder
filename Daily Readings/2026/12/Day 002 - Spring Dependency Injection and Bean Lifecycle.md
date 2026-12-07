---
tags: [daily-reading, spring, spring-boot, dependency-injection, ioc]
day: 2
difficulty: beginner-to-intermediate
reading-time: 15-min
---

# Day 002 — Spring Dependency Injection & Bean Lifecycle
<small>Spring & Spring Boot · Beginner → Intermediate · 15 minutes</small>

> [!abstract] Today's goal
> Understand how Spring creates objects, connects them, and manages their lifecycle.
>
> **One key idea:** You describe what your application needs. The Spring container creates and connects the objects.

## 🧭 The big picture

In a normal Java program, you often create objects yourself with `new`.

In Spring, the **IoC container** manages many of those objects for you.

~~~mermaid
flowchart TD
    APP["Your Spring Boot application"] --> CT["Spring IoC Container"]
    CT --> CREATE["Create beans"]
    CT --> INJECT["Connect dependencies"]
    CT --> READY["Ready application"]
    CREATE --> SERVICE["OrderService bean"]
    CREATE --> REPO["OrderRepository bean"]
    INJECT --> SERVICE
    REPO --> SERVICE
~~~

Think of Spring as an object manager.

- **IoC (Inversion of Control):** Spring takes control of creating and managing selected objects.
- **DI (Dependency Injection):** Spring gives an object the dependencies it needs.
- **Bean:** An object managed by the Spring container.

---

## 1. Without Spring vs with Spring

### Without dependency injection

~~~java
public class OrderService {
    private final OrderRepository repository =
            new OrderRepository();
}
~~~

The service creates its own repository.

Problems:
- The service is tightly connected to one implementation.
- Replacing the repository is harder.
- Testing can require real dependencies.

### With constructor injection

~~~java
@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
~~~

Spring creates the repository bean and passes it to the service.

~~~mermaid
flowchart LR
    R["OrderRepository bean"] -->|"injected into constructor"| S["OrderService bean"]
~~~

**The service does not create the repository. It receives it.**

---

## 2. How does Spring know what to create?

Spring finds beans through configuration.

Common ways:

| Annotation | Main purpose |
|---|---|
| `@Component` | General Spring-managed class |
| `@Service` | Service / business logic |
| `@Repository` | Data access component |
| `@Controller` | MVC controller |
| `@RestController` | REST controller |
| `@Configuration` | Configuration class |
| `@Bean` | Method that creates a bean |

The first five are specializations of `@Component` (or component-scanning stereotypes). They help describe the role of a class.

### Example

~~~java
@Repository
public class OrderRepository {
    public String findOrder() {
        return "Order #42";
    }
}

@Service
public class OrderService {
    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public String getOrder() {
        return repository.findOrder();
    }
}
~~~

When component scanning finds these classes, Spring registers them as beans.

> [!tip] One constructor
> If a Spring bean has only one constructor, you usually do not need `@Autowired` on it.

---

## 3. What happens during application startup?

A simplified startup flow:

~~~mermaid
flowchart TD
    A["Spring Boot starts"] --> B["Create ApplicationContext"]
    B --> C["Scan configuration and components"]
    C --> D["Register bean definitions"]
    D --> E["Create required singleton beans"]
    E --> F["Inject dependencies"]
    F --> G["Run initialization callbacks"]
    G --> H["Application is ready"]
~~~

The **ApplicationContext** is Spring's container. It stores bean definitions and manages bean instances.

For a simple application:

1. Spring discovers `OrderRepository`.
2. Spring discovers `OrderService`.
3. Spring sees that `OrderService` needs an `OrderRepository`.
4. Spring creates the repository.
5. Spring calls the service constructor with that repository.
6. The service is ready to use.

This is a simplified view. Real startup can include configuration classes, bean post-processors, proxies, and other steps.

---

## 4. Bean lifecycle — from creation to shutdown

A bean has a lifecycle. The exact path can vary depending on its scope and configuration.

~~~mermaid
flowchart TD
    A["Instantiate bean"] --> B["Inject dependencies"]
    B --> C["Aware callbacks (if used)"]
    C --> D["Before-initialization post-processors"]
    D --> E["Initialization callbacks"]
    E --> F["After-initialization post-processors"]
    F --> G["Bean ready for use"]
    G --> H["Application context closes"]
    H --> I["Destruction callbacks"]
~~~

You may see these initialization options:

**Option A — `@PostConstruct`**

~~~java
@Component
public class StartupCache {

    @PostConstruct
    void load() {
        System.out.println("Loading initial data...");
    }
}
~~~

**Option B — `@PreDestroy`**

~~~java
@Component
public class ConnectionManager {

    @PreDestroy
    void close() {
        System.out.println("Cleaning up...");
    }
}
~~~

Use initialization and destruction callbacks for setup and cleanup that belong to the bean.

**Important:** Spring does not manage destruction callbacks for every scope in the same way. For example, prototype beans are created by Spring, but their full destruction lifecycle is generally the caller's responsibility.

---

## 5. Bean scopes — how many instances?

Scope answers this question:

**How many instances of this bean should Spring create and share?**

| Scope | Meaning |
|---|---|
| `singleton` | One shared instance per bean definition in the container (default) |
| `prototype` | A new instance each time the bean is requested from the container |
| `request` | One instance per HTTP request |
| `session` | One instance per HTTP session |

### Singleton example

~~~java
@Service
public class PricingService {
}
~~~

By default, Spring creates one shared `PricingService` instance for that bean definition.

~~~mermaid
flowchart TD
    C["Spring container"] --> P["One PricingService bean"]
    A["Controller A"] --> P
    B["Controller B"] --> P
    D["Controller C"] --> P
~~~

### ⚠️ A common mistake

Do not store request-specific data in fields of a singleton service.

~~~java
@Service
public class BadOrderService {
    private String currentUser; // Dangerous shared state!

    public void process(String user) {
        currentUser = user;
        // Another request can change this field at the same time.
    }
}
~~~

Many requests can use the same singleton bean at the same time.

Keep request-specific values in method variables or pass them as method arguments.

---

## 6. Why constructor injection is usually best

Constructor injection makes dependencies visible and required.

~~~java
@Service
public class PaymentService {
    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
~~~

Benefits:
- Required dependencies cannot be forgotten when constructing the object.
- Fields can be `final`.
- Unit tests can pass a fake dependency directly.
- The class is easier to understand.

### Testing becomes easier

~~~java
class PaymentServiceTest {

    @Test
    void shouldUseGateway() {
        PaymentGateway fakeGateway = new FakePaymentGateway();
        PaymentService service = new PaymentService(fakeGateway);

        // Call service and verify the expected result.
    }
}
~~~

You can test the service without starting the whole Spring application.

---

## 7. When should you use `@Bean`?

Sometimes you need to register a class that you do not own, or create an object using custom setup.

Use a configuration class:

~~~java
@Configuration
public class AppConfig {

    @Bean
    public Clock applicationClock() {
        return Clock.systemUTC();
    }
}
~~~

Now Spring manages the returned `Clock` object as a bean.

**Simple rule:**
- Use `@Service`, `@Repository`, or `@Component` on classes you control.
- Use `@Bean` when you need explicit creation logic, often for third-party classes.

---

## 8. Real-world backend example

Imagine an order API:

~~~mermaid
flowchart TD
    HTTP["OrderController"] --> SERVICE["OrderService"]
    SERVICE --> REPO["OrderRepository"]
    SERVICE --> PAYMENT["PaymentGateway"]
    REPO --> DB[("Database")]
    PAYMENT --> PROVIDER["External payment provider"]
~~~

Each part has one responsibility:

- Controller: receives the HTTP request.
- Service: applies business rules.
- Repository: reads and writes data.
- Payment gateway: talks to the payment provider.

Spring connects these parts through dependency injection.

This makes it easier to replace a database adapter, test business logic, or provide a fake payment gateway in tests.

---

## ⚖️ Trade-offs & common mistakes

| Mistake | Better approach |
|---|---|
| Using field injection everywhere | Prefer constructor injection |
| Creating dependencies with `new` inside services | Inject dependencies |
| Putting user data in singleton fields | Keep request data local |
| Making every class a Spring bean | Register only objects that need container management |
| Ignoring bean ambiguity | Use clear configuration, `@Qualifier`, or `@Primary` |
| Assuming prototype means Spring cleans it up later | Manage prototype cleanup yourself when needed |

### What if two beans implement the same interface?

Spring may not know which one to inject.

~~~java
public interface NotificationSender {
    void send(String message);
}

@Component
class EmailSender implements NotificationSender {
    public void send(String message) {}
}

@Component
class SmsSender implements NotificationSender {
    public void send(String message) {}
}
~~~

You can choose one with `@Qualifier`:

~~~java
@Service
class AlertService {
    private final NotificationSender sender;

    AlertService(@Qualifier("emailSender") NotificationSender sender) {
        this.sender = sender;
    }
}
~~~

---

## 🧠 One-minute recap

~~~text
IoC     = Spring controls object creation and management
DI      = dependencies are provided to an object
BEAN    = object managed by Spring
CONTEXT = container that manages beans
SCOPE   = how bean instances are created/shared
~~~

If you remember only one thing:

> **A Spring service should ask for the objects it needs, not create all of them itself.**

## 🎯 Knowledge check

Try these before opening the answers.

1. What is the difference between IoC and DI?
2. What is a Spring bean?
3. What is the default bean scope?
4. Why is constructor injection useful?
5. Why is storing the current user's ID in a singleton service field dangerous?
6. When would you use `@Bean` instead of `@Component`?

<details>
<summary>Show answers</summary>

1. IoC is the broader idea of handing control to the framework. DI is one way Spring provides dependencies.
2. An object managed by the Spring container.
3. Singleton: one shared instance per bean definition in the container.
4. Dependencies are explicit, required, and easy to replace in tests.
5. Multiple requests may use the same singleton at the same time, causing shared-state bugs.
6. When you need explicit creation logic, especially for a class you do not own.

</details>

## 🧪 Small practical exercise

Build a tiny notification flow.

**Create these three classes:**

1. `NotificationSender` — an interface with `send(String message)`.
2. `ConsoleNotificationSender` — implements the interface and prints the message. Register it as a Spring bean.
3. `NotificationService` — receives `NotificationSender` through its constructor and calls `send()`.

Then call the service from a small `CommandLineRunner` or a test.

**Expected output:**

~~~text
Sending: Welcome to Spring!
~~~

<details>
<summary>Extra challenge (optional)</summary>

Create a second implementation called `FileNotificationSender`.

Try to start the application. What happens when Spring finds two implementations?

Fix it with `@Qualifier` or `@Primary`.

</details>

## 💬 Interview practice

**“Explain how Spring manages beans and injects dependencies.”**

Try to cover:
- IoC container and ApplicationContext.
- Component scanning and bean registration.
- Constructor injection.
- Singleton scope and thread-safety.

---

## 📰 Tech News & Things to Know
<small>Edition: 7 December 2026 · Spring & backend briefing</small>

### 🍃 Spring ecosystem

**1. Spring Boot 4.2.0 is available**
- **Date:** 19 November 2026
- The release adds AMQP 1.0 support, observability improvements, shared build caches, and faster startup for executable jars.
- It also deprecates Spring Boot support for `RestTemplate` and `TestRestTemplate` in favor of `RestClient` and `RestTestClient`.
- **Why it matters:** When starting a new Spring project, learn the newer HTTP client APIs. For existing systems, read the migration notes before upgrading.
- Source: [Spring Boot 4.2.0 release announcement](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/)

**2. Spring AI 2.1.0 GA**
- **Date:** 20 November 2026
- Spring AI 2.1.0 reached general availability.
- **Why it matters:** AI features such as model integration, tools, and retrieval can now be explored through a stable Spring AI release line. Check compatibility before adding it to an existing application.
- Source: [Spring blog — latest releases](https://spring.io/blog/)

**3. Spring Batch 6.1 is GA**
- **Date:** 19 November 2026
- Spring Batch 6.1 became generally available.
- **Why it matters:** Batch processing is useful for scheduled imports, large data transformations, billing jobs, and other background workloads.
- Source: [Spring blog — latest releases](https://spring.io/blog/)

### 🧠 One concept worth knowing

**RestClient vs RestTemplate**
- `RestTemplate` is the older synchronous HTTP client.
- `RestClient` offers a newer fluent API for synchronous HTTP calls.
- **Why it matters:** You will meet both in real codebases. Understand the older API, but learn the newer one for modern Spring applications.
- Further reading: [Spring Framework REST clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)

### ⚡ 60-second recap

| Update | Remember |
|---|---|
| Spring Boot 4.2.0 | AMQP 1.0, observability, faster executable jars |
| RestTemplate | Deprecated in Spring Boot support; learn RestClient |
| Spring AI 2.1.0 | General availability |
| Spring Batch 6.1 | General availability for batch workloads |

<details>
<summary>Quick news check</summary>

1. Which client is preferred for new synchronous Spring HTTP code?
2. What kind of work is Spring Batch designed to help with?

**Answers**
1. `RestClient`.
2. Large or repeatable background jobs such as imports and scheduled processing.

</details>

<small>News checked on 7 December 2026. Release details can change; open the official links and check compatibility before upgrading production applications.</small>

---

<small>End of Day 002 · Next: System Design — how to design a URL shortener.</small>
