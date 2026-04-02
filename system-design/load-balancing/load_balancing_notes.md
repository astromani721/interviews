# Load Balancing Notes

This document consolidates the load balancing topics we covered:

- basic load balancing
- L4 vs L7 load balancers
- health checks, algorithms, and tradeoffs
- GeoDNS and edge load balancers
- where CDN fits
- Anycast and how it differs from GeoDNS
- BGP basics for global traffic steering
- service mesh and internal service level balancing
- edge LB vs ingress vs Kubernetes Service vs service mesh

## 1. Load Balancing

A **load balancer** sits in front of multiple service instances and spreads incoming traffic across them.

### Basic flow

```mermaid
flowchart LR
    C[Client] ==> LB[Load Balancer]
    LB ==> A1[App Server 1]
    LB ==> A2[App Server 2]
    LB ==> A3[App Server 3]
```

### Why we use it

- distribute traffic more evenly
- remove unhealthy instances from rotation
- scale horizontally by adding more instances
- improve availability and resilience
- enable safer deployments and maintenance

### Common algorithms

- **Round robin**: send requests in sequence across servers
- **Least connections**: prefer the server with fewer active connections
- **Weighted routing**: send more traffic to stronger servers
- **Hash based routing**: same key or user tends to hit the same backend

### Health checks

The load balancer should probe backends regularly, for example:

- TCP checks
- HTTP `/health` or `/ready`

If an instance fails health checks, the load balancer stops sending traffic to it.

### Horizontal scaling

When traffic grows, add more servers behind the balancer instead of only making one server bigger.

### Failover

If one backend dies, the load balancer routes around it.

## 2. L4 vs L7 Load Balancing

### L4 load balancer

Routes based on network information such as IP and port.

- simpler
- lower level
- good for TCP or UDP traffic

### L7 load balancer

Routes based on HTTP details such as host, path, headers, or cookies.

- path based routing
- host based routing
- TLS termination
- sticky sessions
- auth and rate limiting

### Comparison

| Type | Routes on | Best for | Tradeoff |
|---|---|---|---|
| L4 | IP and port | TCP, UDP, simple high performance distribution | Less application awareness |
| L7 | Host, path, headers, cookies | Web apps and APIs | More complexity and processing |

## 3. Benefits and Tradeoffs

### Benefits

- better throughput
- better availability
- easier horizontal scaling
- safer deployments
- easier maintenance

### Tradeoffs

- extra network hop
- load balancer can become a bottleneck if not redundant
- sticky sessions can hurt even distribution
- retries can amplify outages if configured badly
- TLS termination choices affect security and CPU usage

### Stateless services are easier

A common best practice is to keep app servers stateless and store session or shared state in Redis, a database, or another external system.

## 4. Global Traffic Steering: GeoDNS and Edge Load Balancer

A useful way to think about them:

- **GeoDNS** decides **which region or edge location** the user should go to first
- **Edge load balancer** decides **which backend inside that region** should handle the request

### Flow

```mermaid
flowchart LR
    U[User] ==> D[DNS Lookup]
    D ==> G[GeoDNS Chooses Region]
    G ==> E[Regional Edge Load Balancer]
    E ==> S1[Service Instance 1]
    E ==> S2[Service Instance 2]
    E ==> S3[Service Instance 3]
```

### What GeoDNS does

- coarse grained global routing
- lower latency by steering users toward a nearby healthy region
- region level failover

### What the edge load balancer does

- terminate TLS, sometimes
- inspect HTTP host, path, headers
- route to the correct service
- remove unhealthy local backends
- balance across healthy instances in that region

### Failure handling

- **GeoDNS** handles region level failover
- **edge LB** handles instance level failover inside the region

### GeoDNS limitations

- DNS caching can slow failover
- user location is approximate
- DNS cannot inspect URL path, headers, or cookies

## 5. Where CDN Fits

The CDN usually sits in front of the regional infrastructure, close to the user.

### High level view

```mermaid
flowchart LR
    U[User] ==> D[DNS or Global Routing]
    D ==> C[CDN Edge POP]
    C ==> LB[Regional Edge Load Balancer]
    LB ==> APP[App Services]
```

### Static content: cache hit

```mermaid
flowchart LR
    U[User] ==> C[CDN Edge POP]
    C ==> R[Response from Cache]
```

### Dynamic content: cache miss or non cacheable request

```mermaid
flowchart LR
    U[User] ==> C[CDN Edge POP]
    C ==> LB[Regional Edge Load Balancer]
    LB ==> APP[App Service]
```

### CDN responsibilities

- edge caching
- lower latency for static and cacheable content
- shielding origins from traffic spikes
- TLS termination, sometimes
- WAF, bot filtering, DDoS absorption, sometimes
- compression and header normalization

### Load balancer responsibilities behind the CDN

- route to the right backend service
- balance across healthy origin instances
- perform regional traffic distribution
- handle canary or blue green logic inside a region

### Practical model

- CDN is the **outer edge acceleration and caching layer**
- edge load balancer is the **regional traffic distribution layer**

## 6. How the CDN Knows Which Regional LB to Use

The CDN does not guess. It follows configured **origin pools** and routing policies.

### Typical decision inputs

- hostname
- path
- origin pool configuration
- origin health
- geography
- latency
- failover rules
- weights or business policies

### Example

For `api.example.com`, the CDN may have an origin pool with:

- `eu-lb.example.net`
- `us-lb.example.net`

Policy could be:

- European POPs prefer EU if healthy
- fail over to US if EU is unhealthy

### Flow

```mermaid
flowchart LR
    P[Paris CDN POP] ==> O{Origin Policy}
    O ==> EU[EU Regional LB]
    O ==> US[US Regional LB]
```

## 7. Full Request Path Example

Assume:

- user is in Paris
- domain is `api.example.com`
- CDN origin pool contains EU and US regional load balancers
- EU is healthy

### End to end request flow

```mermaid
flowchart LR
    B[Browser in Paris] ==> DNS[DNS Resolves Hostname to CDN]
    DNS ==> POP[CDN POP in Paris]
    POP ==> POLICY[CDN Origin Selection]
    POLICY ==> EULB[EU Regional Load Balancer]
    EULB ==> ORDER[Order Service]
    ORDER ==> CACHE[Redis Cache]
    ORDER ==> DB[Postgres]
    DB ==> ORDER
    CACHE ==> ORDER
    ORDER ==> EULB
    EULB ==> POP
    POP ==> B
```

### Static asset version

```mermaid
flowchart LR
    B[Browser] ==> DNS[DNS to CDN]
    DNS ==> POP[CDN POP]
    POP ==> IMG[Serve Static Asset from Cache]
```

## 8. GeoDNS vs Anycast

Both help global traffic steering, but they work at different layers.

### GeoDNS

- works at the DNS layer
- returns different answers depending on geography or policy
- can be slowed by DNS caching

### Anycast

- works at the IP routing layer
- multiple locations advertise the same IP prefix
- Internet routing sends traffic to the topologically best reachable edge
- common for CDNs and global accelerators

### Comparison

| Topic | GeoDNS | Anycast |
|---|---|---|
| Decision layer | DNS | IP routing |
| What client gets | Region specific DNS answer | Usually one global IP |
| Failover speed | Can be slowed by DNS caching | Often faster at routing layer |
| Common use | Region steering | CDN edge, global entry point |

### Anycast request path

```mermaid
flowchart LR
    U[User] ==> IP[One Global Anycast IP]
    IP ==> POP[Nearest or Best Reachable Edge POP]
    POP ==> LB[Regional LB or Origin]
```

## 9. What BGP Is

**BGP**, or Border Gateway Protocol, is the routing protocol used between autonomous systems on the Internet.

### Plain English version

- DNS tells a client **what address to use**
- BGP helps the Internet decide **how to reach that address**

### BGP mental model

Networks advertise reachable prefixes and routers pick a best path based on routing policy.

### High level picture

```mermaid
flowchart LR
    A[Network A] ==> ISP[ISP or Transit Network]
    ISP ==> DEST[Destination Network]
    DEST ==> P[Prefix Owned by Destination]
```

## 10. Why Anycast Works Even With the Same IP Everywhere

With Anycast, multiple POPs advertise the same IP prefix. Routers do not choose by looking at a map. They choose by BGP best path selection.

### Simplified idea

- same destination IP or prefix
- multiple BGP advertisements from different sites
- routers compare available paths
- routers install one best path
- traffic goes to that site

### Illustration

```mermaid
flowchart LR
    ISP[User ISP] ==> P[Paris POP Announces Same Prefix]
    ISP ==> F[Frankfurt POP Announces Same Prefix]
    ISP ==> N[New York POP Announces Same Prefix]
    ISP ==> BEST[Router Picks Best BGP Path]
```

### Important nuance

“Nearest” usually means **topologically best reachable**, not always geographically closest.

## 11. BGP Basics That Matter for Global Load Balancing

### eBGP vs iBGP

- **eBGP**: between different autonomous systems
- **iBGP**: within the same autonomous system

### local preference, AS path, and MED

- **local preference**: what *my* AS prefers internally
- **AS path**: how many AS hops a route has traversed
- **MED**: a hint to a neighbor about which ingress link into my AS it should prefer

### Good memory trick

- local preference = my outbound choice inside my AS
- MED = my hint for your inbound choice into my AS

## 12. Service Mesh

A **service mesh** is an infrastructure layer that manages service to service communication inside a distributed system, especially microservices.

### Typical capabilities

- service discovery
- internal load balancing
- retries
- timeouts
- mTLS
- observability
- traffic splitting
- circuit breaking

### Mental model

- **edge load balancer** gets traffic into the system
- **service mesh** manages traffic once it is already inside the system

### Example

```mermaid
flowchart LR
    CL[Client] ==> ELB[Edge Load Balancer]
    ELB ==> API[API Service]
    API ==> AProxy[Sidecar Proxy]
    AProxy ==> PProxy[Payment Sidecar]
    PProxy ==> PAY[Payment Service]
    PAY ==> IProxy[Inventory Sidecar]
    IProxy ==> INV[Inventory Service]
```

## 13. Do You Need a Load Balancer in Front of Each Service?

**Yes logically, not always physically.**

Each service usually needs traffic distribution across its replicas, but that does not always mean a dedicated standalone load balancer per service.

### Common ways internal service balancing is done

- service discovery plus client side load balancing
- Kubernetes Service
- service mesh sidecars
- internal DNS plus proxy
- internal L4 or L7 load balancer, in some architectures

### Common microservice pattern

```mermaid
flowchart LR
    C[Client] ==> ELB[Edge LB or Ingress]
    ELB ==> API[API Service]
    API ==> PSVC[payment-service]
    PSVC ==> P1[Payment Pod 1]
    PSVC ==> P2[Payment Pod 2]
    API ==> ISVC[inventory-service]
    ISVC ==> I1[Inventory Pod 1]
    ISVC ==> I2[Inventory Pod 2]
```

### Key point

Payment and Inventory are still load balanced across replicas, but the platform often provides that balancing rather than a separate public LB for each service.

## 14. Kubernetes Service, Ingress, and Service Mesh

### External traffic path

```mermaid
flowchart LR
    U[User] ==> ELB[Edge LB]
    ELB ==> ING[Ingress or API Gateway]
    ING ==> SVC[Kubernetes Service]
    SVC ==> POD[Pod]
```

### Internal traffic path

```mermaid
flowchart LR
    POD1[Source Pod] ==> M1[Mesh Sidecar]
    M1 ==> SVC[Kubernetes Service]
    SVC ==> M2[Destination Sidecar]
    M2 ==> POD2[Destination Pod]
```

### Roles

| Layer | Main job | Scope |
|---|---|---|
| Edge LB | Public entry point | Internet to platform |
| Ingress | Route external HTTP traffic to the right service | Cluster entry |
| Kubernetes Service | Stable name and balancing across pods | Inside cluster |
| Service Mesh | Rich service to service control and policy | East west traffic |

## 15. One Combined Layered Diagram

```mermaid
flowchart TB
    USER[Internet User] ==> ELB[Edge LB or Public LB]
    ELB ==> ING[Ingress or API Gateway]

    ING ==> APISVC[api-service]
    ING ==> WEBSVC[web-service]

    APISVC ==> APIPOD1[API Pod 1]
    APISVC ==> APIPOD2[API Pod 2]
    WEBSVC ==> WEBPOD1[Web Pod 1]

    APIPOD1 ==> APIMESH[API Sidecar]
    APIMESH ==> PAYSVC[payment-service]
    PAYSVC ==> PAYMESH1[Payment Sidecar 1]
    PAYSVC ==> PAYMESH2[Payment Sidecar 2]
    PAYMESH1 ==> PAYPOD1[Payment Pod 1]
    PAYMESH2 ==> PAYPOD2[Payment Pod 2]

    PAYPOD1 ==> PAYTOINV[Payment Sidecar]
    PAYTOINV ==> INVSVC[inventory-service]
    INVSVC ==> INVMESH1[Inventory Sidecar 1]
    INVSVC ==> INVMESH2[Inventory Sidecar 2]
    INVMESH1 ==> INVPOD1[Inventory Pod 1]
    INVMESH2 ==> INVPOD2[Inventory Pod 2]
```

## 16. Interview Soundbites

### Load balancing

> I would place a load balancer in front of the app tier to distribute traffic across multiple stateless instances, remove unhealthy nodes with health checks, and improve availability and scalability.

### GeoDNS and edge LB

> GeoDNS handles global region selection and failover, while the edge load balancer handles local routing and health based balancing inside the selected region.

### CDN placement

> I would typically place the CDN in front of the regional edge load balancer. Cacheable content is served from the edge, while dynamic requests are forwarded to the edge load balancer and backend services.

### Anycast

> GeoDNS chooses an address in the DNS answer, while Anycast lets multiple locations share one IP and uses Internet routing to carry users to the best reachable edge.

### Service mesh

> A service mesh is for east west traffic inside the platform. It adds internal load balancing, retries, timeouts, mTLS, observability, and traffic shaping between services.

## 17. Best Practices Checklist

- keep service instances stateless where possible
- add health checks
- avoid a single load balancer as a single point of failure
- use CDN for static and cacheable content
- use GeoDNS or Anycast for global traffic steering
- use platform level internal service balancing for microservices
- adopt service mesh only when the operational complexity is justified
- separate external traffic concerns from internal service to service concerns

## 18. Quick Memory Aids

- **edge LB** gets traffic into the system
- **ingress** routes external HTTP traffic to the right service
- **Kubernetes Service** picks a healthy pod behind a service name
- **service mesh** controls how services talk to each other
- **GeoDNS** picks a region in the DNS answer
- **Anycast** lets many locations share one IP
- **CDN** is the outer edge caching and acceleration layer
- **BGP** helps the Internet decide how to reach an IP

## 19. Mermaid Notes

Mermaid is a good fit here because:

- the diagrams are mostly flow and topology diagrams
- the markdown stays readable in plain text
- many tools render Mermaid directly

If a renderer does not support Mermaid, the surrounding explanation should still make the flow clear.
