---
tags: [daily-reading, system-design, backend, scalability, caching]
day: 3
difficulty: beginner-to-intermediate
reading-time: 15-min
---

# Day 003 — System Design: Build a URL Shortener
<small>System Design · Beginner → Intermediate · 15 minutes</small>

> [!abstract] Today's goal
> Design a small service like Bitly.
>
> **One key idea:** a URL shortener is a write-light, read-heavy system. Creating a link happens once. Redirecting can happen thousands of times.

## 🧭 1. Understand the problem

A user submits a long URL:

`https://example.com/products/category/item?id=12345`

The service returns a short URL:

`https://sho.rt/aB91xQ2`

When someone opens the short URL, the service redirects them to the original page.

### Functional requirements

- Create a short link from a long URL.
- Redirect a short code to its original URL.
- Reject invalid URLs.
- Optionally support expiration and custom aliases.

### Non-functional requirements

- Redirects should be fast.
- Links should not point to the wrong destination.
- The service should handle traffic spikes.
- The system should be observable and secure.

**Start simple.** Do not add microservices, Kafka, or multiple databases before you have a reason.

## 🏗️ 2. The basic architecture

~~~mermaid
flowchart LR
    U[User / Browser] --> API[URL Shortener API]
    API --> DB[(Database)]
    U -->|GET /aB91xQ2| API
    API -->|Find code| DB
    DB -->|Original URL| API
    API -->|302 Redirect| U
~~~

There are two main operations:

| Operation | What happens | Traffic |
|---|---|---|
| Create | Save long URL and generate code | Lower |
| Redirect | Find code and return destination | Much higher |

A useful starting assumption is that redirects happen about 100 times more often than link creation. This is only an example; real traffic must be measured.

## 🔑 3. How do we generate the short code?

We need a unique code such as `aB91xQ2`.

One simple approach:

1. Generate a unique numeric ID.
2. Convert it to Base62.
3. Use the result as the short code.

Base62 uses:

- 0–9 (10 characters)
- a–z (26 characters)
- A–Z (26 characters)

That gives 62 possible characters per position.

For a 7-character code:

`62^7 = 3,521,614,606,208`

That is about **3.5 trillion possible codes**.

### Java example: Base62 conversion

~~~java
public final class Base62 {

    private static final String ALPHABET =
            "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";

    private Base62() {}

    public static String encode(long value) {
        if (value < 0) {
            throw new IllegalArgumentException("ID must be positive");
        }

        if (value == 0) {
            return "0";
        }

        StringBuilder result = new StringBuilder();

        while (value > 0) {
            int remainder = (int) (value % 62);
            result.append(ALPHABET.charAt(remainder));
            value /= 62;
        }

        return result.reverse().toString();
    }
}
~~~

Example:

~~~java
String code = Base62.encode(125);
System.out.println(code);
~~~

The exact output depends on the alphabet order above.

**Important:** Base62 conversion does not generate unique IDs. Your ID generator must already guarantee uniqueness.

For one application instance, an atomic counter can work for a demo. In a distributed system, use a database sequence, a range-allocation service, or a distributed ID strategy. Add a unique database constraint as the final protection.

## 🗄️ 4. Design the database

A simple relational table is enough to start.

~~~sql
CREATE TABLE short_links (
    id BIGINT PRIMARY KEY,
    short_code VARCHAR(12) NOT NULL UNIQUE,
    original_url TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP NULL
);
~~~

The most important index is the unique index on `short_code`.

Why?

Every redirect performs a lookup like:

~~~sql
SELECT original_url, expires_at
FROM short_links
WHERE short_code = ?;
~~~

The database can find the row quickly using the index.

### Data flow

~~~mermaid
flowchart TD
    A[POST /api/links] --> B[Validate URL]
    B --> C[Generate unique ID]
    C --> D[Encode ID as Base62]
    D --> E[Insert row]
    E --> F[Return short URL]
~~~

For a redirect:

~~~mermaid
flowchart TD
    A[GET /{code}] --> B[Find code]
    B --> C{Found and not expired?}
    C -->|No| D[Return 404 or 410]
    C -->|Yes| E[Return 302 with Location header]
~~~

## ☕ 5. A small Spring Boot design

Keep the responsibilities separate:

- **Controller:** handles HTTP requests and responses.
- **Service:** applies business rules.
- **Repository:** reads and writes data.

~~~java
@RestController
@RequestMapping("/api/links")
public class LinkController {

    private final LinkService linkService;

    public LinkController(LinkService linkService) {
        this.linkService = linkService;
    }

    @PostMapping
    public CreateLinkResponse create(
            @RequestBody CreateLinkRequest request) {
        return linkService.create(request);
    }
}
~~~

A service could look like this:

~~~java
@Service
public class LinkService {

    private final LinkRepository repository;
    private final IdGenerator idGenerator;

    public LinkService(
            LinkRepository repository,
            IdGenerator idGenerator) {
        this.repository = repository;
        this.idGenerator = idGenerator;
    }

    public CreateLinkResponse create(CreateLinkRequest request) {
        URI destination = validateHttpUrl(request.url());

        long id = idGenerator.nextId();
        String code = Base62.encode(id);

        ShortLink link = new ShortLink(
                id, code, destination.toString());

        repository.save(link);

        return new CreateLinkResponse(code);
    }

    private URI validateHttpUrl(String value) {
        URI uri = URI.create(value);

        if (!("http".equalsIgnoreCase(uri.getScheme())
                || "https".equalsIgnoreCase(uri.getScheme()))
                || uri.getHost() == null) {
            throw new IllegalArgumentException("Invalid URL");
        }

        return uri;
    }
}
~~~

This is a learning example. The DTOs, entity, repository, ID generator, error handling and redirect endpoint still need to be implemented. Production URL validation must also consider abuse and unsafe destinations.

## ⚡ 6. Make redirects faster with caching

Imagine a popular link gets 10,000 clicks in a short time.

If every click queries the database, the database becomes a bottleneck.

Add Redis between the API and the database.

~~~mermaid
flowchart LR
    U[Browser] --> API[Redirect API]
    API --> C[(Redis Cache)]
    C -->|Cache hit| R[302 Redirect]
    C -->|Cache miss| DB[(Database)]
    DB --> C
    C --> R
~~~

This is called **cache-aside**:

1. Check Redis using the short code.
2. If found, return the destination.
3. If missing, read from the database.
4. Store the result in Redis with a suitable TTL.
5. Return the redirect.

Cache popular links. Do not assume every link needs to stay in memory.

## 📈 7. What happens when the system grows?

Start with one Spring Boot application and one database.

Add components only when measurements show a bottleneck.

| Problem | Possible solution |
|---|---|
| Too many repeated database reads | Redis cache |
| Database read pressure | Read replicas |
| Viral link overload | Edge caching and hot-key protection |
| Too many create requests | Rate limiting |
| Slow analytics | Process click events asynchronously |
| One server is not enough | Multiple stateless API instances |

### Keep analytics away from the redirect path

The user should not wait for analytics processing.

~~~mermaid
flowchart LR
    A[Redirect request] --> B[Lookup destination]
    B --> C[Return redirect]
    B -. event .-> Q[Event queue]
    Q --> W[Analytics worker]
    W --> D[(Analytics storage)]
~~~

This makes redirects faster, but asynchronous events can be delayed or lost unless you design for durable delivery.

## ⚖️ 8. Important trade-offs and common mistakes

### 302 vs 301

| Redirect | Meaning | Trade-off |
|---|---|---|
| 302 | Temporary redirect | Usually better when you need to observe repeat clicks |
| 301 | Permanent redirect | Browsers and intermediaries may cache it, reducing requests to your service |

Choose based on product behavior. A 301 can make analytics less complete because some visits may never reach your service.

### Other mistakes

- **Using a random code without collision handling:** two users could receive the same code. Enforce uniqueness in the database.
- **Using a hash without thinking about collisions:** hashes can collide. Decide how to detect and resolve them.
- **Trusting every submitted URL:** malicious links can harm users. Validate, rate-limit and provide abuse reporting.
- **Making analytics synchronous:** it can slow down redirects.
- **Adding Kafka too early:** a queue is useful when there is a real asynchronous workload.
- **Treating an unguessable code as authorization:** private links still need access control.

## 🌍 9. Real-world engineering thinking

Before choosing technology, ask:

1. How many links are created each day?
2. How many redirects happen per second?
3. What is the target redirect latency?
4. Can a link be edited or deleted?
5. Do links expire?
6. Must every click be counted?
7. What happens if Redis is unavailable?

These questions shape the architecture more than choosing a fashionable tool.

## 🧠 One-minute recap

~~~text
CREATE   = validate → generate ID → Base62 → save
REDIRECT = code → lookup → 302
DATABASE = source of truth
REDIS    = faster repeated lookups
QUEUE    = analytics outside the redirect path
SCALE    = add complexity when measurements require it
~~~

> **Remember:** design for the actual traffic pattern. A URL shortener is usually read-heavy, so the redirect path deserves special attention.

## 🎯 Knowledge check

Try answering before opening the answers.

1. Why is a URL shortener read-heavy?
2. Does Base62 guarantee unique codes?
3. Why do we add a unique constraint to `short_code`?
4. What happens during a Redis cache miss?
5. Why might we choose 302 instead of 301?
6. Why should analytics run outside the redirect response path?

<details>
<summary>Show answers</summary>

1. Each created link can be opened many times.
2. No. It only converts a number into another representation. The ID must be unique.
3. It prevents two records from using the same code.
4. The service reads from the database, then can populate Redis.
5. A 302 is less likely to be permanently cached by clients, so later clicks can reach the service for analytics.
6. Analytics work should not make users wait for the redirect.
</details>

## 🧪 Small practical exercise

Build the first version of a URL shortener.

**Part 1 — Core logic**
- Implement `Base62.encode(long)`.
- Write tests for 0, 1, 61, 62 and a large number.
- Check that different IDs produce different codes.

**Part 2 — Spring Boot**
- Create `POST /api/links`.
- Validate the URL.
- Generate an ID and code.
- Save the mapping in a database.

**Part 3 — Redirect**
- Create `GET /{code}`.
- Return 404 for an unknown code.
- Return 410 for an expired code.
- Return 302 with the `Location` header for a valid code.

<details>
<summary>Optional challenge</summary>

Add Redis cache-aside to the redirect endpoint.

Test these cases:
- First request: cache miss.
- Second request: cache hit.
- Expired link: no redirect.
- Redis unavailable: database fallback.

</details>

## 💬 Interview practice

**Question:** “Design a URL shortener that can handle a large number of redirects.”

Structure your answer:

1. Requirements and traffic assumptions.
2. API endpoints.
3. Short-code generation.
4. Database schema and indexes.
5. Cache and redirect flow.
6. Scaling, reliability and abuse prevention.

---

## 📰 Tech News & Things to Know
<small>Edition: 8 December 2026 · Short developer newspaper</small>

### ☕ Spring & AI

**1. Spring AI Agent gets a major introduction**
- **Date:** 8 December 2026
- Spring's weekly roundup covers the new Spring AI Agent module, with typed agent contracts, composition, graph-based orchestration, durable execution and session memory.
- **Why it matters:** Java developers can explore more structured ways to build AI workflows. The project is new, so check its maturity and compatibility before production use.
- Source: [This Week in Spring — 8 December 2026](https://spring.io/blog/2026/12/08/this-week-in-spring-december-8th-2026/)

**2. Spring Stream-Source explores streaming with virtual threads**
- **Date:** 8 December 2026
- The same roundup introduces Stream-Source 0.8.0, a pull-based library for streaming use cases such as server-sent events and AI token streams.
- **Why it matters:** It shows how Java teams are exploring simpler streaming APIs alongside reactive programming and virtual threads. It is still pre-1.0.
- Source: [Spring roundup](https://spring.io/blog/2026/12/08/this-week-in-spring-december-8th-2026/)

### ☕ Java & JVM

**3. ZGC gets an adaptive heap-sizing option in JDK 28**
- **Date:** 7 December 2026
- JEP 546 adds opt-in adaptive heap sizing for ZGC.
- **Why it matters:** Garbage collector configuration can affect memory use and application behavior. Learn what your collector does before tuning production JVMs.
- Source: [InfoQ — JEP 546](https://www.infoq.com/java/news/)

**4. The Java ecosystem is moving through another release cycle**
- **Date:** 7 December 2026
- The latest Java roundup reports JDK 28 in Rampdown Phase 1 and the formation of the JDK 29 expert group, alongside updates across Java frameworks and tools.
- **Why it matters:** Keep an eye on LTS versions, library compatibility and runtime support when planning upgrades.
- Source: [InfoQ — Java News Roundup](https://www.infoq.com/java/news/)

### 🧰 Developer tools & industry

**5. AI coding agents are becoming more workflow-oriented**
- **Date:** 8 December 2026
- A developer news digest reports GitHub Copilot Fusion becoming generally available, with routing across models and workflows for coding tasks.
- **Why it matters:** The useful skill is not only prompting. Developers still need to review changes, test code, understand architecture and protect secrets.
- Source: [DEV Community — Developer News Digest](https://dev.to/magnus_ferm/dev-news-digest-8-dec-2026-0600-4703)

### ⚡ 60-second recap

| Area | What to remember |
|---|---|
| Spring AI Agent | New building blocks for agent workflows |
| Stream-Source | Early exploration of streaming with virtual threads |
| JDK 28 | ZGC adaptive heap sizing is being introduced |
| Java ecosystem | Track JDK and framework release compatibility |
| AI coding tools | Human review and testing still matter |

<details>
<summary>Quick news check</summary>

1. Why should you be careful before adopting a new Spring AI module?
2. What is the goal of adaptive heap sizing?
3. Why does AI-generated code still need tests and review?

**Answers**
1. It may still be new or changing, and compatibility or production support may be limited.
2. To let the garbage collector adjust heap sizing based on runtime needs.
3. Generated code can contain bugs, security problems or incorrect assumptions.

</details>

<small>News checked on 8 December 2026. Follow the original sources for release details and verify version status before changing production systems.</small>

---

<small>End of Day 003 · Next: Software Architecture — Layered Architecture vs Clean Architecture.</small>
