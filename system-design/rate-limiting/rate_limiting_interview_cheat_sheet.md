# Rate Limiting Interview Cheat Sheet

## What rate limiting is

Controls how many requests a client can make in a time window.

## Why use it

- protect backend systems
- prevent abuse
- enforce fairness
- control cost
- isolate noisy clients

## What to limit by

- user ID
- API key
- IP address
- tenant ID
- endpoint
- account plus IP for auth flows

## Common algorithms

### Fixed window

Simple counter per time bucket.

Good:
- easy
- cheap

Bad:
- boundary bursts

### Sliding log

Track exact timestamps in rolling window.

Good:
- accurate

Bad:
- more memory and cost

### Sliding window counter

Approximate rolling window with counters.

Good:
- smoother than fixed window

Bad:
- approximate

### Token bucket

Tokens refill over time. Requests consume tokens.

Good:
- allows bursts
- great for APIs

### Leaky bucket

Drain requests at fixed rate.

Good:
- smooths traffic
- protects downstream systems

## Default interview choice

Use **token bucket** for general APIs.
Use tighter and more accurate rules for login, password reset, and abuse sensitive flows.

## Example rules

### Login
- 5 failed attempts per 15 minutes per account plus IP

### Password reset
- 3 reset emails per hour per user
- 20 per hour per IP

### Public API
- 100 requests per minute per API key
- burst up to 20 immediately

### Checkout
- 5 submissions per minute per user

### Search
- 30 requests per second per API key with token bucket

## Local vs distributed

### Local limiter
- fast
- simple
- inconsistent across instances

### Distributed limiter
- consistent across servers
- usually uses Redis
- extra network hop

## Where to enforce it

- CDN or edge
- API gateway or ingress
- application service
- before downstream vendor calls

## What to do on exceed

- return HTTP 429
- include retry after info
- maybe slow down or require CAPTCHA for abuse sensitive flows

## Important edge cases

- limiter store outage: fail open or fail closed based on endpoint risk
- hot keys in Redis
- multi region consistency
- atomic increments to avoid race conditions

## What to say in an interview

> I choose the rate limiting strategy based on the endpoint and abuse model. For general APIs I usually prefer token bucket because it supports bursts while controlling average rate. For login and reset flows I use stricter limits keyed by both account and IP. In distributed systems I keep counters in Redis or a limiter service using atomic operations, and I define clear behavior for over limit responses and limiter store failures.

## One line memory trick

**Use stricter limits for risky actions, burst tolerant limits for normal APIs.**
