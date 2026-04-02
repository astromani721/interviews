# Circuit Breaker Notes

## 1. What a circuit breaker is

A circuit breaker protects your system from repeatedly calling a dependency that is failing, timing out, or degrading badly.

Instead of letting every request keep hammering the broken dependency, the circuit breaker quickly stops new calls for a while and fails fast.

### Core goal

Prevent:
- cascading failures
- thread pool exhaustion
- connection pool exhaustion
- retry storms
- long tail latency explosion

### Mental model

It works a lot like an electrical circuit breaker.

- **Closed** means calls are allowed
- **Open** means calls are blocked immediately
- **Half Open** means allow a small number of trial calls to see if recovery happened

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure threshold exceeded
    Open --> HalfOpen: wait duration elapsed
    HalfOpen --> Closed: enough successful trial calls
    HalfOpen --> Open: trial call fails
```

---

## 2. Why use circuit breakers

Without a circuit breaker:
- service A calls service B
- service B gets slow or broken
- service A threads pile up waiting
- retries amplify traffic
- upstream services also degrade

With a circuit breaker:
- service A quickly stops calling unhealthy service B
- requests fail fast or use fallback
- service A preserves its own resources
- recovery becomes easier

```mermaid
flowchart LR
    User --> A[Service A]
    A --> CB{Circuit Breaker}
    CB -->|Closed| B[Dependency B]
    CB -->|Open| F[Fail fast or fallback]
```

---

## 3. The three states

## Closed
Normal operation.

Calls go through, and the breaker observes:
- failures
- timeouts
- slow calls
- success rate

## Open
The breaker has decided the dependency is unhealthy.

New calls are rejected immediately for a configured time window.

This is the key protection behavior.

## Half Open
After the open wait period, the breaker lets a limited number of requests through.

If they succeed, the breaker closes.
If they fail, it opens again.

---

## 4. What kinds of APIs should use circuit breakers

Circuit breakers belong around **remote calls** and **failure-prone integration points**.

Good candidates:
- HTTP calls to internal microservices
- gRPC calls to downstream services
- third party APIs
- payment gateways
- tax or shipping quote providers
- SMS or email providers
- feature flag services
- fraud scoring services
- geocoding APIs
- search clusters or vector search services, if remote
- Redis or remote cache, in some cases
- databases or external stores, especially optional reads or non-critical paths

Usually **not** good candidates:
- pure in-process functions
- local validation logic
- CPU-only code with no remote dependency
- trivial getters/setters
- code paths where fail-fast is not meaningful

### Important nuance for databases

You can use a circuit breaker around a database client, but do it carefully.

Good cases:
- optional reads from an analytics database
- non-critical search index lookups
- recommendation store calls
- reporting queries

Use more caution for:
- the primary OLTP database in your critical write path

For a primary database, timeouts, connection pool limits, backpressure, bulkheads, and query tuning are often the first tools. A circuit breaker can still help prevent meltdown, but opening the circuit means you are deliberately failing core traffic.

---

## 5. What to combine with a circuit breaker

A circuit breaker works best when paired with:
- **timeouts**, so slow calls count as failures
- **retries**, but only in a disciplined way
- **bulkheads**, to isolate resource pools
- **fallbacks**, where sensible
- **rate limiting**, if the dependency is expensive
- **observability**, so you can see state transitions and error rates

### Rule of thumb

**Timeout first, then retry if safe, then circuit breaker, plus bulkhead for isolation.**

---

## 6. Where it sits in the call path

```mermaid
flowchart LR
    U[User] --> A[Checkout Service]
    A --> CB{Circuit Breaker around Payment API}
    CB -->|Closed| P[Payment Provider]
    CB -->|Open| X[Return graceful error or queue for retry]
```

The breaker typically lives in the client code of the calling service.

---

## 7. When a circuit breaker helps most

A circuit breaker is especially useful when the dependency is:
- remote
- slower than your service
- outside your control
- prone to outages or brownouts
- rate limited or expensive
- capable of causing thread or connection exhaustion

---

## 8. Real examples

## Example A, payment gateway

Checkout service calls Stripe, Adyen, or another gateway.

Symptoms during incident:
- increased latency
- rising timeout rate
- retries pile up
- checkout threads saturate

Circuit breaker behavior:
- after enough failures or slow calls, open the circuit
- fail fast with a user-friendly message
- optionally route to a backup provider or place the order in pending state

Good fallback options:
- mark order as `PAYMENT_PENDING`
- show "Payment temporarily unavailable, please try again"
- send to a durable queue for later retry, if business rules allow

Bad fallback:
- silently accept an unpaid order as paid

---

## Example B, product page with recommendation API

Product page needs:
- product details
- inventory status
- recommendations

Recommendations are nice to have, not mission critical.

Good design:
- no breaker around core product DB read if that is the main source of truth, or use very cautious settings
- breaker around recommendation service
- if breaker opens, still render the page without recommendations

```mermaid
flowchart TD
    A[Product Page Request] --> B[Load product details]
    A --> C{Circuit Breaker for Recommendations}
    C -->|Closed| D[Recommendation API]
    C -->|Open| E[Render page without recommendations]
```

This is one of the best circuit breaker examples because the fallback is obvious and safe.

---

## Example C, login flow with SMS provider

Login flow sends OTP through SMS provider.

If SMS provider starts timing out:
- opening the breaker protects your auth service from waiting on every request
- fallback could be email OTP, voice OTP, or a graceful retry-later message

Do not let an unreliable provider consume all login capacity.

---

## Example D, shipping rates API

At checkout, your service calls a carrier or shipping aggregator for live rates.

If that API is flaky:
- breaker opens after threshold
- fallback uses cached rates or a "shipping estimate unavailable" message

This is a good fit because stale or missing rates are often less dangerous than taking down checkout entirely.

---

## Example E, tax calculation API

If tax calculation is outsourced to a provider:
- breaker can protect your order service
- fallback might be to save cart and ask the user to retry later
- in some businesses, fallback could use a cached last-known rule set, but only if compliance allows it

---

## Example F, search service

Your main site calls Elasticsearch, OpenSearch, or a vector search service.

If search is degraded:
- breaker opens
- serve cached popular results
- return a partial experience
- degrade to keyword-only search

This is often a good breaker candidate because search is latency sensitive and can become expensive under failure.

---

## Example G, profile page calling social graph service

Profile page needs:
- user profile
- follower count
- follow relationship

Put the breaker around the social graph service call.

Fallbacks:
- hide the follow button temporarily
- display stale follower count from cache
- load the core profile without graph extras

---

## Example H, fraud scoring

Checkout calls a fraud scoring service.

This is a strong candidate for circuit breakers, but the fallback must be chosen carefully.

Possible fallbacks:
- mark transaction for manual review
- route to a stricter fraud rule set
- fail closed for high-risk scenarios

This example shows that **fallback behavior is a business decision**, not just a technical one.

---

## 9. Bad places to use a circuit breaker

Avoid adding circuit breakers everywhere just because the pattern exists.

Bad targets:
- local helper methods
- simple calculations
- JSON serialization
- input validation
- code that cannot actually degrade independently

Also be careful on very low latency in-memory operations where the breaker adds complexity but little protection value.

---

## 10. Failure classification matters

Not every error should count toward opening the circuit.

Often you want to count:
- timeouts
- connection refused
- 5xx responses
- transport errors
- dependency overload errors

Often you may not want to count:
- caller validation errors
- 4xx responses caused by your own bad request, depending on API semantics
- user cancellations

### Example

For a payment provider:
- `500`, `502`, `503`, timeout, connection reset, should usually count
- `400 invalid card`, should usually **not** count against dependency health

---

## 11. Typical configuration knobs

Common settings:
- failure rate threshold
- slow call rate threshold
- slow call duration threshold
- sliding window size
- minimum number of calls before evaluation
- wait duration while open
- permitted trial calls in half-open state
- exceptions to record
- exceptions to ignore

### Example starting point for an HTTP dependency

This is not universal, but a decent interview-level baseline:
- timeout: 300 ms to 1000 ms, depends on the API
- minimum calls before tripping: 20 to 50
- failure threshold: 50 percent
- open wait: 10 to 30 seconds
- half-open trial calls: 3 to 10

The real numbers depend on SLOs and traffic shape.

---

## 12. Retry and circuit breaker interaction

Retries can help with brief blips, but careless retries can make failures worse.

### Good pattern
- short timeout
- 1 or 2 retries only for idempotent calls
- exponential backoff with jitter
- circuit breaker opens if failures persist

### Bad pattern
- 5 retries per request
- no timeout
- no jitter
- all callers retry at once

```mermaid
flowchart LR
    A[Request] --> B[Timeout protected call]
    B --> C{Retry policy}
    C -->|small, safe retry| D{Circuit Breaker}
    D -->|Closed| E[Dependency]
    D -->|Open| F[Fallback]
```

---

## 13. Bulkhead and circuit breaker are different

A circuit breaker decides **whether to call** a dependency.

A bulkhead decides **how much resource** a dependency can consume.

Use both for stronger protection.

### Example

If the email provider gets slow:
- bulkhead limits email calls to a small thread pool or semaphore
- circuit breaker opens if the provider remains unhealthy

This protects the rest of your service from being drained.

---

## 14. Fallback patterns

Common fallback choices:
- return cached data
- return partial response
- route to a backup dependency
- enqueue asynchronous work
- serve default value
- degrade the feature gracefully
- fail fast with a clear error

### Good fallback examples
- recommendations: empty list
- profile extras: stale cached data
- shipping quote: cached estimate
- email delivery: queue for later retry

### Dangerous fallback examples
- payment authorization: automatically treat failure as success
- compliance decision: use random guess
- inventory reservation: pretend stock exists when it may not

---

## 15. Monitoring and observability

Track:
- breaker state, closed, open, half-open
- state transitions
- failure rate
- slow call rate
- blocked calls count
- fallback count
- timeout count
- downstream latency
- downstream 5xx rate

You want alerts on:
- breaker opens suddenly for key dependencies
- breaker stays open too long
- fallbacks spike sharply

---

## 16. How to talk about it in interviews

Say:

> I would put a circuit breaker around remote calls that can fail in a way that threatens the caller, especially slow or unreliable downstream APIs such as payment, recommendation, search, OTP, or third-party integrations. The breaker should fail fast after sustained errors or slow calls, and the fallback should reflect business semantics. I would not put circuit breakers around local in-process logic because there is no independent dependency to isolate.

---

## 17. Common interview mistakes

- saying "add a circuit breaker" without saying where
- using it around everything
- forgetting timeouts
- ignoring fallback semantics
- counting the wrong errors toward tripping
- forgetting half-open recovery
- not mentioning observability

---

## 18. Popular open-source tools by ecosystem

These are **common open-source choices**, not the only ones.

## Java and Spring

### Resilience4j
Probably the most common modern Java choice.

Why people use it:
- circuit breaker
- retry
- bulkhead
- rate limiter
- time limiter
- Spring Boot integration
- Micrometer integration

Typical Spring Boot usage:
- annotations like `@CircuitBreaker`
- config in `application.yml`
- actuator metrics

### Spring Cloud Circuit Breaker
This is an abstraction layer in Spring Cloud. It provides a common API and can use implementations such as Resilience4j, Sentinel, and Spring Retry.

Use it when:
- you want Spring Cloud integration and abstraction
- you may swap implementations

### Alibaba Sentinel
Common in some Java and cloud-native ecosystems, especially where Sentinel is already used for traffic protection and resilience.

Features include:
- circuit breaking
- flow control
- traffic shaping
- adaptive protection

### Hystrix
Historically very important, now mostly legacy.

Still useful to recognize in interviews, but for new Spring apps Resilience4j is usually the modern answer.

---

## Python

### PyBreaker
A well-known Python circuit breaker library for synchronous code.

Good fit for:
- Flask
- Django
- requests/httpx client wrappers
- internal integration code

### aiobreaker
Good fit for asyncio-based applications.

Use for:
- aiohttp
- async service clients
- async background jobs

### fabfuel/circuitbreaker
Simple decorator-based library that supports sync and async usage.

Good fit when:
- you want lightweight decorator-style protection
- you want a small amount of code and a straightforward model

---

## Go

### sony/gobreaker
A very common Go choice for a lightweight circuit breaker.

Good fit for:
- wrapping HTTP client calls
- gRPC client wrappers
- service-to-service clients

### Sentinel Go
Useful when you also want traffic shaping and broader resilience controls in Go.

### hystrix-go
Mostly a legacy or historical reference now, but still worth recognizing because older codebases may use it.

---

## 19. Framework selection tips

### If you are on Spring Boot
Default answer:
- **Resilience4j**, often with Spring Boot or Spring Cloud Circuit Breaker abstraction

### If you are on plain Python web apps
Default answer:
- **PyBreaker** for sync code
- **aiobreaker** for asyncio

### If you are on Go
Default answer:
- **sony/gobreaker** for a lightweight library
- Sentinel Go if you need broader traffic protection features

---

## 20. Small code examples

## Java and Spring, Resilience4j style

```java
@CircuitBreaker(name = "paymentGateway", fallbackMethod = "paymentFallback")
public PaymentResult charge(PaymentRequest req) {
    return paymentClient.charge(req);
}

public PaymentResult paymentFallback(PaymentRequest req, Throwable t) {
    return PaymentResult.pending("Payment temporarily unavailable");
}
```

## Python, PyBreaker style

```python
import pybreaker

breaker = pybreaker.CircuitBreaker(fail_max=5, reset_timeout=30)

@breaker

def fetch_shipping_quote(order_id: str):
    return shipping_client.quote(order_id)
```

## Python, aiobreaker style

```python
from aiobreaker import CircuitBreaker

breaker = CircuitBreaker(fail_max=5, timeout_duration=30)

@breaker
async def fetch_recommendations(user_id: str):
    return await rec_client.get(user_id)
```

## Go, sony/gobreaker style

```go
cb := gobreaker.NewCircuitBreaker[[]byte](gobreaker.Settings{
    Name:        "search-api",
    MaxRequests: 5,
    Timeout:     30 * time.Second,
})

body, err := cb.Execute(func() ([]byte, error) {
    return callSearchAPI(ctx, q)
})
```

---

## 21. Decision table

| Dependency | Use circuit breaker? | Why | Fallback |
|---|---|---|---|
| Payment provider | Yes | Remote, flaky, expensive failures | pending payment or clear error |
| Recommendation API | Yes | Optional feature, remote dependency | empty list |
| OTP SMS provider | Yes | Third-party dependency can block login | alternate channel or retry later |
| Search cluster | Usually yes | Latency-sensitive remote dependency | cached results or degraded search |
| Local validation function | No | Not an independent failure domain | none |
| Pure CPU calculation | No | Circuit breaker adds no value | none |
| Primary OLTP DB write path | Maybe, use care | May protect caller, but fail-fast affects core traffic | business-specific |
| Analytics DB or optional read store | Yes, often | Good isolation target | omit optional data |

---

## 22. Cheat phrases for interviews

- "I would place the breaker on the client side of the remote dependency."
- "I would fail fast after sustained timeouts or 5xx responses."
- "Fallback should be business-safe, not just technically convenient."
- "I would pair the breaker with timeouts, limited retries, and bulkheads."
- "I would use it for remote dependencies, not local logic."

---

## 23. One-line takeaway

**Circuit breakers are for remote dependencies that can fail badly enough to take the caller down with them.**
