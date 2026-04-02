# Circuit Breaker Interview Cheat Sheet

## What it is

A circuit breaker stops repeated calls to a failing dependency so the caller can fail fast, protect its own resources, and avoid cascading failure.

## States

- **Closed**: calls flow normally
- **Open**: block calls immediately
- **Half Open**: allow a few trial calls to test recovery

## Put it around these APIs

Good targets:
- downstream HTTP and gRPC services
- payment APIs
- SMS and email providers
- search services
- recommendation APIs
- shipping and tax APIs
- fraud scoring APIs
- feature flag services
- optional database or cache reads

Usually not worth it:
- pure local functions
- validation logic
- CPU-only code
- trivial in-process helpers

## Best combo

Use with:
- timeouts
- very limited retries
- bulkheads
- fallback
- metrics and alerts

## Good examples

### Product page
- breaker around recommendation service
- fallback is empty recommendations

### Checkout
- breaker around payment provider
- fallback is pending payment or clear user error

### Login
- breaker around SMS OTP provider
- fallback is email OTP or retry later

### Search
- breaker around search cluster
- fallback is cached or degraded search

## Dangerous fallback examples

Never use unsafe fallbacks like:
- treating payment failure as payment success
- pretending inventory exists
- inventing compliance decisions

## Typical knobs

- failure rate threshold
- slow call threshold
- sliding window size
- minimum calls
- wait duration while open
- half-open permitted calls
- exceptions to record or ignore

## How to talk about it

> I would use a circuit breaker around remote dependencies whose failure could cascade into the caller, especially slow or unreliable APIs. I would pair it with timeouts, limited retries, and a business-safe fallback.

## Common tools

### Java and Spring
- Resilience4j
- Spring Cloud Circuit Breaker
- Sentinel
- Hystrix, mostly legacy

### Python
- PyBreaker
- aiobreaker
- fabfuel/circuitbreaker

### Go
- sony/gobreaker
- Sentinel Go
- hystrix-go, mostly legacy

## Fast framework picks

- Spring Boot: Resilience4j
- Python sync: PyBreaker
- Python async: aiobreaker
- Go: sony/gobreaker

## One-line memory trick

**Use circuit breakers on remote calls that can fail in a way that threatens the caller.**
