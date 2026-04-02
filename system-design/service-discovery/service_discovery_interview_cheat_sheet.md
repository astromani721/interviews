# Service Discovery Interview Cheat Sheet

## What it is

Service discovery lets services find each other dynamically without hardcoding IPs.

Examples:
- `payment.default.svc.cluster.local`
- `payment.service.internal`

## Why use it

Use it when:
- instances autoscale
- pods or tasks restart often
- IPs change
- you want stable service names
- you need health-aware routing

## Main choices

### DNS-based discovery
Examples:
- Kubernetes Service DNS
- Route 53 private hosted zones
- Cloud Map private DNS

Good:
- simple
- standard

Tradeoff:
- DNS caching
- less metadata richness

### API-based discovery
Examples:
- Eureka
- Cloud Map `DiscoverInstances`

Good:
- richer metadata
- filtering by attributes

Tradeoff:
- more client complexity

## Client-side vs server-side

### Client-side
Client queries registry and chooses backend

Classic example:
- Netflix Eureka

### Server-side
Proxy or LB queries registry and chooses backend

Classic examples:
- service mesh
- load balancer plus registry
- Kubernetes Service abstraction

## Platform defaults

### Kubernetes / EKS
- CoreDNS
- Services
- EndpointSlices

### ECS
- Cloud Map
- Service Connect

### EC2 / VM
- Route 53 private hosted zones
- Cloud Map
- Consul or Eureka or SmartStack style systems

## AWS setup patterns

### ECS + Cloud Map
- create private DNS namespace
- attach service discovery to ECS service
- call `payment.service.internal`
- ECS service-linked role handles platform-side integration
- task role only needed if app calls Cloud Map API directly
- SGs still control app port access between tasks

### ECS + Service Connect
- define named ports
- enable Service Connect
- use service endpoints
- simpler modern ECS-native answer

### EC2 + Route 53 private hosted zone
- create private zone
- automate DNS record registration
- use SG-to-SG rules for app ports

### EKS
- use Kubernetes Service DNS
- CoreDNS resolves names
- network policy and CNI still matter for reachability

## Public industry examples

- Netflix: Eureka, client-side service registry
- Uber: Hyperbahn and routing mesh
- Airbnb: SmartStack plus HAProxy
- Lyft: Envoy mesh style discovery

## Common mistakes

- treating service discovery as only DNS
- forgetting health checks
- forgetting SGs or network policy
- skipping load balancing discussion
- overengineering tiny systems

## Strong interview answer

> Service discovery lets services locate healthy instances dynamically instead of hardcoding IPs. The key design choices are DNS-based versus API-based discovery, and client-side versus server-side discovery. In Kubernetes I’d use Service names and CoreDNS. In ECS I’d use Cloud Map or Service Connect. For EC2 I’d use Route 53 private hosted zones or Cloud Map depending on whether I need simple DNS or richer API-based discovery. I’d also mention health checks, security groups, and load balancing because discovery alone does not guarantee a healthy or reachable backend.

## One-line memory trick

Discovery finds instances, load balancing picks one.
