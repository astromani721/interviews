# Load Balancing Interview Cheat Sheet

## 1. What load balancing is
A load balancer sits in front of multiple backends and spreads traffic across them.

**Goal:** improve scalability, availability, and resilience.

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer]
    LB --> A1[App Server 1]
    LB --> A2[App Server 2]
    LB --> A3[App Server 3]
```

### What to say in an interview
- Distributes traffic across healthy instances
- Removes unhealthy nodes with health checks
- Supports horizontal scaling
- Helps with rolling deployments and failover

---

## 2. Core algorithms
- **Round robin**: rotate requests across instances
- **Least connections**: send traffic to the least busy instance
- **Weighted routing**: stronger instances get more traffic
- **Hash based routing**: same key or user tends to hit the same backend

### Health checks
- TCP check
- HTTP `/health` or `/ready`

---

## 3. L4 vs L7

| Type | Routes based on | Best for | Notes |
|---|---|---|---|
| L4 | IP and port | TCP and UDP traffic | Faster, simpler |
| L7 | Host, path, headers, cookies | Web apps and APIs | More flexible |

### Good soundbite
> Use L4 when I need simpler transport level balancing. Use L7 when I need HTTP aware routing like path based rules, TLS termination, sticky sessions, auth, or rate limiting.

---

## 4. North-south vs east-west traffic
- **North-south**: traffic entering or leaving the platform
- **East-west**: traffic between internal services

```mermaid
flowchart LR
    U[User] --> ELB[Edge Load Balancer]
    ELB --> API[API Service]
    API --> PAY[Payment Service]
    API --> INV[Inventory Service]
```

### Interview tip
- External traffic usually hits an **edge LB / API gateway / ingress**
- Internal service to service traffic is often handled by **service discovery, Kubernetes Services, or a service mesh**

---

## 5. GeoDNS + edge load balancer
**GeoDNS** decides which region or edge location a user should enter.

**Edge LB** decides which healthy backend in that region should handle the request.

```mermaid
flowchart LR
    U[User] --> DNS[GeoDNS]
    DNS --> EU[EU Edge LB]
    DNS --> US[US Edge LB]
    EU --> EUAPP[EU App Instances]
    US --> USAPP[US App Instances]
```

### Simple phrasing
- GeoDNS answers: **Where in the world should this request go?**
- Edge LB answers: **Which service or instance in that place should handle it?**

### Limitation of GeoDNS
- DNS caching can slow failover
- It is coarse grained routing
- It cannot inspect path, headers, or cookies

---

## 6. Where CDN fits
A CDN usually sits in front of the regional load balancer.

- On a cache hit, the CDN serves content directly
- On a cache miss or dynamic request, it forwards to the origin or regional LB

```mermaid
flowchart LR
    U[User] --> CDN[CDN Edge POP]
    CDN -->|Cache hit| RESP[Response]
    CDN -->|Cache miss or dynamic| RLB[Regional LB]
    RLB --> APP[App Service]
```

### Quick explanation
- CDN is the outer performance and caching layer
- Edge LB is the regional traffic distribution layer behind it

---

## 7. GeoDNS vs Anycast

| Topic | GeoDNS | Anycast |
|---|---|---|
| Layer | DNS | IP routing |
| Client sees | Different answers by geography | One shared global IP in many locations |
| Common use | Region steering | CDN edge, global accelerators |
| Weakness | DNS caching | Routing is topological, not guaranteed geographic |

### One-line memory trick
**GeoDNS picks an address. Anycast lets many sites share one address.**

---

## 8. Anycast and BGP
In Anycast, multiple POPs advertise the same IP prefix. Internet routers use **BGP** to choose the best path.

### BGP in plain English
BGP is the routing protocol the Internet uses between large networks, called autonomous systems.

### Important idea
“Nearest” usually means **best reachable according to routing policy**, not necessarily physically closest.

```mermaid
flowchart TD
    ISP[User ISP] --> P[Paris POP]
    ISP --> F[Frankfurt POP]
    ISP --> N[New York POP]
    P --> IP1[Same Anycast IP]
    F --> IP1
    N --> IP1
```

### What to say in an interview
> With Anycast, multiple locations advertise the same IP via BGP. Routers pick the best path based on routing policy, so traffic lands at the best reachable edge POP.

---

## 9. Service mesh
A service mesh manages **service to service communication** inside a distributed system.

Typical features:
- service discovery
- internal load balancing
- retries
- timeouts
- circuit breaking
- mTLS
- observability
- traffic splitting

```mermaid
flowchart LR
    API[API Pod] --> S1[Sidecar Proxy]
    S1 --> S2[Payment Sidecar]
    S2 --> PAY[Payment Pod]
```

### Good soundbite
> An edge load balancer gets traffic into the system. A service mesh helps services talk to each other reliably once the traffic is already inside.

---

## 10. Do I need a load balancer in front of each service?
**Logically yes, physically not always.**

Each service usually needs traffic distribution across its replicas, but that is often handled by:
- Kubernetes Service
- service discovery
- client side load balancing
- service mesh
- internal DNS or proxy

### Default pattern
- One or a few public edge LBs for external traffic
- Internal service level balancing for microservices

### Short answer
> Payment and Inventory should be balanced across their replicas, but that usually does not require a separate classic load balancer per service.

---

## 11. Edge LB vs Ingress vs Kubernetes Service vs Service Mesh

```mermaid
flowchart TD
    U[Internet User] --> ELB[Edge LB]
    ELB --> ING[Ingress]
    ING --> APISVC[api-service Kubernetes Service]
    APISVC --> API1[API Pod]
    APISVC --> API2[API Pod]
    API1 --> M1[Mesh Sidecar]
    M1 --> PAYSVC[payment-service Kubernetes Service]
    PAYSVC --> PAY1[Payment Pod]
    PAYSVC --> PAY2[Payment Pod]
```

| Layer | Main job |
|---|---|
| Edge LB | Public entry point |
| Ingress | Route external HTTP traffic to the right service |
| Kubernetes Service | Stable endpoint and pod level balancing |
| Service Mesh | Advanced service to service traffic policy |

### Memory trick
- **Edge LB** gets traffic in
- **Ingress** picks the app
- **Kubernetes Service** picks the pod
- **Service Mesh** controls how services talk

---

## 12. BGP quick concepts for load balancing discussions

### eBGP vs iBGP
- **eBGP**: between different autonomous systems
- **iBGP**: inside the same autonomous system

### local-pref vs AS_PATH vs MED
- **local-pref**: what my AS prefers internally
- **AS_PATH**: how many ASes a route crossed
- **MED**: hint to a neighbor about which ingress link to use

### One-liner
> DNS tells you what address to use. BGP helps the Internet decide how to reach it.

---

## 13. Next hop, hot potato routing, route reflectors

### Next hop
The router address BGP tells you to aim for. Your router then resolves how to reach it.

### Hot potato routing
Exit your AS as quickly as possible through the closest egress, unless stronger policy overrides it.

### Route reflector
A scaling mechanism for iBGP that avoids full mesh peering.

### Important tradeoff
A route reflector can accidentally make clients follow the reflector's preferred exit rather than their own closest exit.

---

## 14. Common tradeoffs and pitfalls

### Benefits of load balancing
- better scalability
- better availability
- easier failover
- safer deployments

### Tradeoffs
- added hop and latency
- more operational complexity
- sticky sessions can hurt distribution
- retries can amplify outages
- extra security and TLS decisions

### Common mistakes in interviews
- saying only “it improves performance”
- forgetting health checks
- ignoring statefulness
- forgetting redundancy for the LB itself

---

## 15. Best interview soundbites

### Basic load balancer
> I would place a load balancer in front of the app tier to distribute traffic across multiple stateless instances, remove unhealthy nodes with health checks, and support horizontal scaling and failover.

### GeoDNS + edge LB
> GeoDNS handles coarse grained global steering, while the regional edge load balancer handles service aware routing and health based distribution inside the chosen region.

### CDN
> The CDN sits in front of the regional load balancer, serving cacheable content directly from edge POPs and forwarding dynamic requests to the origin path.

### Service mesh
> I would use a service mesh for east-west traffic inside a microservices platform, especially when I need retries, mTLS, observability, and advanced traffic policies.

---

## 16. Fast decision rules

### Use an edge load balancer when
- users or clients are entering the system
- you need public ingress
- you need TLS termination or L7 routing

### Use a CDN when
- you have static or cacheable content
- users are globally distributed
- you want lower latency and origin shielding

### Use GeoDNS when
- you need coarse global region steering
- multi-region failover matters

### Use Anycast when
- you want one global IP and nearest edge entry
- you are talking about CDN edge or global accelerators

### Use a service mesh when
- you have many internal services
- you need mTLS, retries, tracing, or traffic splitting

---

## 17. Final memory map

```mermaid
flowchart LR
    U[User] --> DNS[DNS or Anycast entry]
    DNS --> CDN[CDN Edge]
    CDN --> ELB[Regional Edge LB]
    ELB --> ING[Ingress or Gateway]
    ING --> SVC[Kubernetes Service]
    SVC --> POD[Pod]
    POD --> MESH[Service Mesh for east-west calls]
```

### One sentence summary
**Users enter through DNS or Anycast, the CDN accelerates and caches, the edge LB routes traffic into the platform, ingress and services direct it internally, and the service mesh manages service to service communication.**
