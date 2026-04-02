# Service Discovery Notes

## 1. What service discovery is

Service discovery is the mechanism that lets one service find another service's current network location without hardcoding IP addresses or hostnames in application code.

Instead of:
- `payment-service = 10.0.14.23:8080`
- `inventory-service = 10.0.8.41:9090`

you do something like:
- `payment.service.local`
- `inventory.service.local`

and some discovery system resolves those names to healthy instances.

```mermaid
flowchart LR
    A[Order Service] --> D[Service Discovery]
    D --> P1[Payment instance 1]
    D --> P2[Payment instance 2]
    D --> P3[Payment instance 3]
```

## 2. Why service discovery exists

In distributed systems, instances come and go constantly:
- auto scaling adds and removes instances
- containers restart
- pods reschedule
- IPs change
- blue-green or canary deployments shift traffic

Hardcoding endpoints breaks quickly.

Service discovery solves this by making the lookup dynamic.

### Main benefits
- decouples callers from instance IPs
- works with autoscaling and container churn
- supports failover
- helps load balancing
- simplifies operations

## 3. Two core models

## Client-side discovery

The client asks the discovery system for instances, then chooses one itself.

```mermaid
sequenceDiagram
    participant Client
    participant Registry
    participant Service

    Client->>Registry: Where is payment-service?
    Registry-->>Client: instance A, B, C
    Client->>Service: Call instance B
```

### Good for
- rich client libraries
- internal service-to-service calls
- custom retry and load balancing logic

### Common examples
- Netflix Eureka client pattern
- some gRPC and custom service mesh setups
- apps calling AWS Cloud Map DiscoverInstances

## Server-side discovery

The client sends traffic to a proxy or load balancer, and that layer uses discovery to choose a backend.

```mermaid
sequenceDiagram
    participant Client
    participant LB
    participant Registry
    participant Service

    Client->>LB: Call payment-service
    LB->>Registry: Resolve healthy backends
    Registry-->>LB: instance A, B, C
    LB->>Service: Forward to instance C
```

### Good for
- simpler clients
- centralized policy
- platform-managed routing

### Common examples
- Kubernetes Service plus kube-proxy plus CoreDNS
- service mesh sidecars
- internal load balancers using discovery

## 4. DNS-based vs API-based discovery

## DNS-based discovery

Caller resolves a service name via DNS.

Examples:
- `payment.default.svc.cluster.local` in Kubernetes
- `orders.internal.example.local` in Route 53 private hosted zone
- `api.service.namespace` in AWS Cloud Map private DNS namespace

### Pros
- simple mental model
- standard mechanism
- works with many languages and libraries

### Cons
- DNS caching can make updates slower
- health and metadata support are limited compared with a richer API
- harder to do advanced filtering

## API-based discovery

Caller asks a registry or API directly.

Examples:
- Eureka registry API
- AWS Cloud Map `DiscoverInstances`
- xDS control plane patterns in service mesh ecosystems

### Pros
- richer metadata
- health and attributes
- zone-aware or version-aware filtering
- more control for smart clients

### Cons
- tighter client coupling
- more app logic or SDK dependence

## 5. Registration models

## Self-registration

The service instance registers itself when it starts.

```mermaid
flowchart TD
    A[Service instance starts] --> B[Register with registry]
    B --> C[Heartbeat / renew]
    C --> D[Receive traffic]
```

### Pros
- fast and direct
- common in app-led ecosystems

### Cons
- service code or sidecar needs registry awareness
- registration bugs hurt availability

### Example
Netflix Eureka client libraries

## Third-party registration

A platform component registers the instance.

Examples:
- ECS integrates with AWS Cloud Map
- Kubernetes endpoints are managed by the control plane
- load balancer target registration

### Pros
- less app code
- more standardized

### Cons
- platform integration complexity
- sometimes less custom control

## 6. Health checks matter

A registry that only tracks what started is not enough. It needs to know what is healthy.

### Common health mechanisms
- heartbeats from instances
- HTTP health checks
- TCP health checks
- container readiness probes
- orchestrator lifecycle hooks

### Interview point
Discovery without health awareness can route traffic to dead or not-ready instances.

## 7. Service discovery is often paired with load balancing

Discovery answers:

> What instances exist?

Load balancing answers:

> Which one should I send this request to?

These often work together.

```mermaid
flowchart LR
    A[Caller] --> B[Discovery]
    B --> C[Healthy instances]
    C --> D[Client-side LB or proxy-side LB]
    D --> E[Chosen backend]
```

## 8. Common patterns by platform

### Traditional VM world
- Consul
- Eureka
- ZooKeeper based systems
- private DNS plus automation
- HAProxy plus registration frameworks like SmartStack

### Kubernetes world
- CoreDNS
- Services
- EndpointSlices
- service mesh control planes

### AWS native world
- Route 53 private hosted zones
- AWS Cloud Map
- Amazon ECS service discovery
- ECS Service Connect
- API Gateway private integrations with private DNS paths

## 9. Detailed examples

## Example 1: microservices on VMs

Suppose:
- order-service runs on 6 EC2 instances
- payment-service runs on 4 EC2 instances
- inventory-service runs on 8 EC2 instances

If order-service hardcodes payment IPs, autoscaling or instance replacement breaks calls.

A registry solves this:
- payment instances register themselves
- order-service resolves `payment-service`
- calls one healthy instance

### Good interview point
This is why service discovery and autoscaling go together naturally.

## Example 2: Kubernetes

A pod wants to call payment-service.

It can call:
- `http://payment.default.svc.cluster.local`

CoreDNS resolves the service name, and Kubernetes networking forwards traffic to a healthy endpoint behind the Service abstraction.

```mermaid
flowchart LR
    A[Order Pod] --> B[CoreDNS]
    B --> C[payment.default.svc.cluster.local]
    C --> D[Kubernetes Service]
    D --> E[Payment Pod 1]
    D --> F[Payment Pod 2]
```

### Why this is good
- pods can restart and get new IPs
- callers keep using the same name
- discovery and load balancing are platform-managed

## Example 3: AWS ECS + Cloud Map

ECS service discovery uses AWS Cloud Map to manage DNS namespaces and service instances.

A service can resolve another using a Cloud Map private DNS name.

```mermaid
flowchart LR
    A[orders ECS task] --> B[Cloud Map private DNS namespace]
    B --> C[payment.service.internal]
    C --> D[Payment task 1]
    C --> E[Payment task 2]
```

### Why this is useful
- tasks get replaced frequently
- DNS names stay stable
- AWS manages registration changes

## Example 4: AWS ECS Service Connect

Service Connect creates endpoints for ECS services and configures ECS services to connect to those endpoints.

This is useful when you want:
- service naming
- discovery
- simpler inter-service connectivity
- less custom DNS plumbing

## Example 5: support search and read model systems

Write-side services may emit events, and projection services might need to discover:
- search-indexer
- projection-worker
- notification-worker

Service discovery matters even when there is no public traffic. Internal workers still need stable names.

## 10. Industry examples, publicly documented

## Netflix: Eureka

Netflix’s open-source Eureka repo says Eureka is a REST-based service used primarily in AWS for discovery, load balancing, and failover of middle-tier servers, and that it plays a critical role in Netflix mid-tier infrastructure.

### How Netflix uses it, high level
- service instances register with Eureka
- callers discover available instances
- client-side load balancing can choose targets
- instance churn in cloud environments becomes manageable

This is the classic client-side discovery example.

## Uber: Hyperbahn and routing mesh

Uber’s engineering post on its tech stack says service discovery and routing are crucial in its SOA, and that Uber used a combination of HAProxy and Hyperbahn to solve this problem. Another Uber engineering post says producers and consumers register with the routing mesh and consumers access producers by name instead of knowing hosts or ports.

### How Uber used it, high level
- services register with a routing mesh
- other services resolve by logical name
- routing mesh handles discovery and resiliency concerns

This is closer to server-side or mesh-style discovery.

## Airbnb: SmartStack

Airbnb’s SmartStack post describes SmartStack as an automated service discovery and registration framework that handles creation, deletion, failure, and maintenance work for the machines running code.

### How Airbnb used it, high level
- services register automatically
- HAProxy plus service registration provide discovery and routing
- operational complexity of changing hosts is hidden from callers

This is a classic VM-era discovery stack.

## Lyft: Envoy mesh

Lyft’s engineering posts describe Envoy as handling communication between many services and providing common utilities such as service discovery and load balancing.

### How Lyft uses it, high level
- service-to-service traffic goes through Envoy
- discovery data flows into the mesh or control plane
- clients are simpler because the platform handles more routing behavior

This is an example of discovery integrated with a service mesh.

## Interview-safe summary of industry examples
- Netflix: Eureka, client-side style registry
- Uber: routing mesh and Hyperbahn
- Airbnb: SmartStack registration and HAProxy-based routing
- Lyft: Envoy-based service mesh style discovery

## 11. AWS service discovery options

## Option A: Route 53 private hosted zone

Create a private hosted zone and manage DNS records yourself.

Good for:
- EC2 or static-ish internal services
- simple internal DNS
- lower abstraction

### Pros
- simple DNS model
- useful for internal service names

### Cons
- you must manage registration lifecycle yourself unless automated
- less rich than Cloud Map

## Option B: AWS Cloud Map

AWS Cloud Map is a fully managed service for mapping logical names to backend resources and supports discovery via SDK, API, REST, or DNS.

### Pros
- DNS and API-based discovery
- namespaces and services
- attributes and health options
- integrates well with ECS and some mesh tooling

### Cons
- more moving parts than plain DNS
- apps may need API integration if using richer discovery mode

## Option C: ECS service discovery

ECS can configure services with Cloud Map so tasks register into a namespace and become discoverable.

### Pros
- platform-managed registration
- great fit for ECS
- stable names for changing tasks

### Cons
- mostly focused on ECS workflows
- understand namespace and record type choices

## Option D: ECS Service Connect

### Pros
- easier service-to-service connectivity on ECS
- standard DNS names and endpoints
- reduces custom discovery plumbing

### Cons
- specific to ECS feature set
- still need to understand app ports and namespace choices

## Option E: EKS / Kubernetes discovery

Kubernetes gives you:
- Service names
- Cluster DNS via CoreDNS
- EndpointSlices
- optional mesh overlays

### Pros
- very standard in Kubernetes
- platform-managed
- service names stay stable while pods churn

### Cons
- learn cluster DNS behavior
- headless services and pod DNS require more nuance

## 12. Detailed AWS setup example 1: ECS Fargate + Cloud Map private DNS

### Goal
Allow `orders` service to call `payment` service by name inside a VPC.

### Architecture

```mermaid
flowchart LR
    O[orders ECS service] --> D[payment.service.internal]
    D --> CM[AWS Cloud Map private DNS namespace]
    CM --> P1[payment task 1]
    CM --> P2[payment task 2]
```

### Step-by-step
1. Create a VPC with at least two private subnets.
2. Create a Cloud Map private DNS namespace, for example `service.internal`.
3. Create an ECS cluster.
4. Create the `payment` ECS service with service discovery enabled.
5. Associate the ECS service with a Cloud Map service under the namespace.
6. Expose the container port in the task definition, for example `8080`.
7. Deploy `orders` ECS service in the same VPC.
8. From `orders`, call `http://payment.service.internal:8080`.

### IAM roles
#### ECS service-linked role
Amazon ECS uses a service-linked role with permissions it needs to call other AWS services on your behalf.

This matters because ECS uses Cloud Map API actions during service discovery registration.

#### Task execution role
Used by ECS agent or Fargate to:
- pull images from ECR
- write logs to CloudWatch
- fetch secrets, if configured

#### Task role
Only needed if the application code inside the task calls AWS APIs directly, such as:
- `servicediscovery:DiscoverInstances`
- `dynamodb:GetItem`
- `secretsmanager:GetSecretValue`

If the app is only doing plain DNS lookup, it usually does not need Cloud Map API permissions.

### Security groups
A very important nuance:
- DNS resolution itself is handled through the VPC resolver, not by opening app SGs to a DNS service
- your real SG concern is service-to-service traffic on the app port

Suggested SG design:

#### orders task SG
- outbound allow TCP 8080 to payment task SG

#### payment task SG
- inbound allow TCP 8080 from orders task SG

If both services talk both ways, add corresponding reverse rules as needed.

### Route 53 / DNS choices
Typical internal service choice:
- private DNS namespace
- A or SRV records
- multivalue answer routing in many simple cases

### Good interview point
Say:
- ECS registers and deregisters tasks automatically
- callers use stable DNS names
- SGs control the actual app port connectivity
- task role is only needed for API-based discovery, not for ordinary DNS resolution

## 13. Detailed AWS setup example 2: ECS Service Connect

### Goal
Simplify service-to-service connectivity for ECS services.

### Architecture

```mermaid
flowchart LR
    O[orders task] --> SC[Service Connect endpoint]
    SC --> P[payment service]
```

### Step-by-step
1. Create an ECS cluster.
2. Define port names in the task definition that match the application ports.
3. Create or select a namespace.
4. Enable Service Connect on the ECS service.
5. Assign the service port and optional DNS name.
6. Deploy the service.
7. Call the service by the configured Service Connect endpoint name.

### IAM
- ECS service-linked role still matters for the platform
- task role is only needed if your app calls AWS APIs
- execution role still handles image pull and logs

### Security groups
Still apply at the network layer:
- source task SG outbound to destination task SG on the app port
- destination task SG inbound from source SG

### Interview point
Service Connect is often the easier modern ECS-native answer when you want discovery plus cleaner service-to-service connectivity.

## 14. Detailed AWS setup example 3: EC2-based discovery with Route 53 private hosted zone

### Goal
Have internal services on EC2 resolve each other by stable names.

### Architecture

```mermaid
flowchart LR
    App1[orders EC2] --> DNS[payment.internal.example]
    DNS --> R53[Route 53 private hosted zone]
    R53 --> App2[payment EC2 1]
    R53 --> App3[payment EC2 2]
```

### Step-by-step
1. Create a VPC.
2. Create a Route 53 private hosted zone, for example `internal.example`.
3. Associate it with the VPC.
4. Create records such as:
   - `payment.internal.example`
   - `inventory.internal.example`
5. Point them to:
   - fixed private IPs, or
   - an internal load balancer, or
   - automation-managed records

### IAM
If you automate registration using EC2 instances or a controller:
- the instance profile or automation role needs Route 53 change permissions such as `route53:ChangeResourceRecordSets`
- if using Cloud Map API instead, use `servicediscovery:RegisterInstance` and related actions as needed

### Security groups
Example:

#### orders EC2 SG
- outbound allow TCP 8080 to payment SG

#### payment EC2 SG
- inbound allow TCP 8080 from orders SG

### Good interview point
Plain Route 53 private DNS is simple and solid, but lifecycle automation becomes your job.

## 15. Detailed AWS setup example 4: EKS / Kubernetes service discovery

### Goal
Let pods call each other by service name.

### Architecture

```mermaid
flowchart LR
    A[orders pod] --> B[CoreDNS]
    B --> C[payment.default.svc.cluster.local]
    C --> D[Kubernetes Service]
    D --> E[payment pod 1]
    D --> F[payment pod 2]
```

### Step-by-step
1. Create the EKS cluster.
2. Ensure CoreDNS add-on is installed and healthy.
3. Create a Deployment for `payment`.
4. Create a Service named `payment`.
5. Create a Deployment for `orders`.
6. From orders pods, call `http://payment` or the full service name.

### IAM
Service discovery inside the cluster usually does not require pod IAM permissions by itself.

However:
- if pods call AWS Cloud Map APIs directly, use IRSA and grant `servicediscovery:DiscoverInstances`
- if they just use Kubernetes DNS, no AWS discovery IAM permission is needed

### Security groups
This depends on cluster networking mode, but at interview level:
- allow pod-to-pod or node-to-node app traffic according to your CNI and node SG design
- Kubernetes NetworkPolicies can further restrict which pods may call which services
- if using AWS VPC CNI with security groups for pods, SGs can become more granular

### Good interview point
In EKS, the platform gives you service discovery by default through DNS, and the main extra concern is how network policy and CNI configuration affect allowed traffic.

## 16. AWS Cloud Map API-based discovery example

Sometimes you want richer metadata than DNS gives.

### Example
A client wants only:
- healthy endpoints
- in one AZ
- version=v2

### Pattern
- register instances with attributes
- client calls `DiscoverInstances`
- client filters or receives filtered results
- client chooses an endpoint

```mermaid
flowchart LR
    A[Client] --> B[Cloud Map DiscoverInstances API]
    B --> C[healthy, zone-aware, version-tagged instances]
    C --> D[Chosen backend]
```

### IAM
The caller needs:
- `servicediscovery:DiscoverInstances`

This is where task roles, pod roles, or EC2 instance profiles matter.

### Interview point
Use API-based discovery when metadata-driven selection matters more than raw DNS simplicity.

## 17. Common interview tradeoffs

## DNS discovery
### Pros
- simple
- standard
- language agnostic

### Cons
- caching issues
- less metadata richness
- coarse control

## Registry API discovery
### Pros
- richer metadata
- better filtering
- more explicit control

### Cons
- tighter coupling
- more client complexity

## Client-side discovery
### Pros
- more control per caller
- smart retries, zone awareness

### Cons
- client libraries get more complex

## Server-side discovery
### Pros
- simpler clients
- centralized policy

### Cons
- another proxy hop
- platform dependency

## 18. Common mistakes

### Mistake 1
Thinking service discovery is only DNS.

Correct:
- DNS is common, but API-based registries are also important.

### Mistake 2
Ignoring health checks.

Correct:
- discovery should ideally return healthy instances only.

### Mistake 3
Forgetting SGs and network policy.

Correct:
- name resolution does not automatically imply network reachability.

### Mistake 4
Overcomplicating small systems.

Correct:
- a small app may only need an internal load balancer or a few stable DNS names.

### Mistake 5
Using service discovery language without load balancing details.

Correct:
- discovery and load balancing usually work together.

## 19. When to use service discovery

Use it when:
- instance IPs change often
- you have microservices
- you use autoscaling
- you have containers or pods
- you want internal callers to use stable names
- you need flexible instance registration and health-aware routing

Avoid heavyweight discovery systems when:
- you have one or two static services
- an internal ALB or NLB or simple private DNS record is enough
- the operational complexity would outweigh the benefit

## 20. Strong interview answer

> Service discovery lets services find each other dynamically without hardcoded IPs. The main design choices are DNS-based versus API-based discovery, and client-side versus server-side discovery. In Kubernetes I usually rely on Service names and CoreDNS. In AWS ECS I would use Cloud Map or Service Connect for dynamic task discovery. For EC2 I might use Route 53 private hosted zones or Cloud Map, depending on whether I need plain DNS or richer metadata. I would also call out that health checks, security groups, and load balancing are tightly connected to discovery, because resolving a name is only useful if the endpoint is healthy and reachable.

## 21. One-line summary

Service discovery turns changing infrastructure into stable service names and healthy endpoint lists.
