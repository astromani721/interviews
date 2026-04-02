# API Gateway Notes

## 1. What an API gateway is

An API gateway is the entry point in front of one or more backend services. It centralizes common edge concerns so every backend does not have to reinvent them.

Typical responsibilities:
- request routing
- authentication and authorization
- TLS termination
- throttling and quotas
- request and response transformation
- caching, in some products
- observability and logging
- protocol translation
- shielding internal services from direct Internet exposure

```mermaid
flowchart LR
    Client[Clients: web, mobile, partners] --> GW[API Gateway]
    GW --> S1[User Service]
    GW --> S2[Order Service]
    GW --> S3[Search Service]
```

## 2. Why API gateways exist

Without a gateway, clients often need to know too much about your backend topology.

Problems:
- clients call many services directly
- auth logic gets duplicated
- rate limiting and quotas are inconsistent
- internal services are exposed to the Internet
- backend changes break clients more easily

With a gateway:
- clients hit one front door
- the gateway handles cross-cutting concerns
- backends can evolve with less client churn
- security and observability are easier to standardize

## 3. What an API gateway is not

An API gateway is not automatically:
- a service mesh
- a full load balancer replacement
- a database proxy
- a magic cure for bad microservice boundaries

Think of it as the edge policy and routing layer for north-south traffic.

## 4. Common gateway responsibilities

### Routing
Examples:
- `/users/*` -> user service
- `/orders/*` -> order service
- `/search/*` -> search service

### AuthN and AuthZ
Examples:
- JWT validation
- OAuth scope checks
- IAM auth
- custom Lambda authorizer logic

### Throttling and quotas
Examples:
- 100 requests per second per API key
- lower limits for free tier, higher for paid tier

### Request shaping
Examples:
- add correlation IDs
- normalize headers
- reject malformed requests
- transform versions or payloads

### Aggregation
Examples:
- mobile client calls one endpoint
- gateway fans out to profile, settings, and recommendations services
- gateway returns a single aggregated response

### Observability
Examples:
- access logs
- request IDs
- latency metrics
- error rates per route

## 5. API gateway vs load balancer vs reverse proxy vs service mesh

### Load balancer
Distributes traffic across instances.
Usually lower-level and less application-aware than a full API gateway.

### Reverse proxy
Forwards traffic and may terminate TLS or do basic routing.
Can overlap with gateway functionality.

### API gateway
Focuses on API-specific concerns:
- auth
- throttling
- route management
- versioning
- developer access patterns
- API products and plans, in some systems

### Service mesh
Handles service-to-service traffic inside the platform.

```mermaid
flowchart LR
    Client --> LB[Edge LB]
    LB --> GW[API Gateway]
    GW --> SVC[Backend services]
    SVC --> MESH[Service mesh for east-west traffic]
```

## 6. Common API gateway patterns

### Pattern A: simple pass-through gateway
Gateway routes requests to the right backend and does auth plus throttling.

```mermaid
flowchart LR
    C[Client] --> G[Gateway]
    G --> U[User Service]
    G --> O[Order Service]
```

Good for:
- most microservice platforms
- clean edge centralization

### Pattern B: backend for frontend, BFF
A gateway or API layer shaped specifically for one client type.

Examples:
- mobile BFF
- web BFF
- partner BFF

```mermaid
flowchart LR
    M[Mobile app] --> MBFF[Mobile BFF Gateway]
    W[Web app] --> WBFF[Web BFF Gateway]
    MBFF --> Profile[Profile Service]
    MBFF --> Feed[Feed Service]
    WBFF --> Profile
    WBFF --> Feed
```

Good for:
- different payloads per client
- reducing over-fetch and under-fetch

### Pattern C: aggregation gateway
Gateway fans out to multiple services.

Example:
`GET /home`
- profile
- recommendation
- promotions
- order status

```mermaid
flowchart TD
    C[Client] --> G[Gateway]
    G --> P[Profile Service]
    G --> R[Recommendation Service]
    G --> O[Order Service]
    G --> PR[Promotion Service]
    P --> G
    R --> G
    O --> G
    PR --> G
```

Tradeoff:
- good for client simplicity
- bad if the gateway becomes a giant ball of business logic

### Pattern D: private integration gateway
API Gateway fronts services inside a VPC through a VPC link and a private load balancer.

```mermaid
flowchart LR
    Internet --> APIGW[API Gateway]
    APIGW --> VPCLINK[VPC Link]
    VPCLINK --> ALB[Internal ALB]
    ALB --> ECS[ECS or EC2 app]
    ECS --> DB[(Aurora / RDS)]
```

Good for:
- exposing private services safely
- keeping backend subnets private

## 7. When to use an API gateway

Use it when:
- many clients call many services
- you need centralized auth and rate limiting
- you want one public entry point
- you need private backends behind a public edge
- you need request validation and standardized observability
- you want to hide internal service topology

Great fits:
- microservice platforms
- partner APIs
- mobile backends
- serverless APIs
- public APIs with auth and quotas

## 8. When it is overkill

Avoid or limit it when:
- you have one small service
- no real cross-cutting edge policy exists
- clients and service boundaries are simple
- the gateway would just become another unnecessary hop

A small app behind a basic load balancer might be enough.

## 9. Core tradeoffs

### Benefits
- centralized edge controls
- simplified clients
- easier auth and throttling
- fewer public backends
- better observability

### Costs
- extra hop and some latency
- more operational complexity
- blast radius if misconfigured
- risk of putting too much business logic in the gateway

## 10. Security, auth, and policy options

### IAM authorization
Clients sign requests with SigV4 or SigV4a.
Good for:
- AWS-to-AWS callers
- private or internal APIs
- machine clients using IAM credentials

### JWT authorizer
Good for:
- end-user APIs
- OAuth or OpenID Connect flows
- Cognito or another OIDC identity provider

### Lambda authorizer
Good for:
- custom auth logic
- custom token formats
- policy decisions based on headers, paths, claims, or external checks

### Resource policies
Good for:
- restricting who can invoke the API
- restricting source VPC, VPC endpoint, account, or source IP

### VPC endpoint policies
Good for:
- private APIs invoked through interface VPC endpoints
- adding another access control layer at the endpoint

```mermaid
flowchart TD
    Client --> G[API Gateway]
    G --> A1[IAM auth]
    G --> A2[JWT authorizer]
    G --> A3[Lambda authorizer]
    G --> A4[Resource policy]
```

## 11. AWS API Gateway product choices

### HTTP API
Usually the default for:
- lower cost
- simpler proxy-style APIs
- JWT authorizers
- Lambda integrations
- VPC link private integrations
- fast path REST-like APIs

### REST API
Use when:
- you need mature API Gateway REST features
- private REST APIs with interface VPC endpoints
- certain advanced management patterns
- older feature set not present in HTTP APIs

### WebSocket API
Use for:
- bidirectional real-time connections
- notifications
- chat
- presence systems

Interview rule:
- default to HTTP API for new lightweight HTTP workloads
- choose REST API when you need features specific to REST APIs
- choose WebSocket API only for persistent real-time bidirectional use cases

## 12. Detailed AWS setup example 1: public HTTP API to Lambda to DynamoDB

This is a common serverless pattern.

### Architecture

```mermaid
flowchart LR
    Client --> WAF[Optional AWS WAF]
    WAF --> APIGW[API Gateway HTTP API]
    APIGW --> AUTH[JWT or Lambda authorizer]
    APIGW --> L[Lambda]
    L --> DDB[(DynamoDB)]
    L --> CW[CloudWatch Logs]
```

### Typical use case
A mobile app needs:
- `GET /users/{id}`
- `POST /orders`
- `GET /orders/{id}`

### Step-by-step setup
1. Create an HTTP API.
2. Define routes such as:
   - `GET /users/{id}`
   - `POST /orders`
3. Integrate each route with a Lambda function.
4. Add a JWT or Lambda authorizer if needed.
5. Configure route throttling and logging.
6. Give the Lambda execution role permission to access DynamoDB and CloudWatch Logs.
7. Ensure Lambda's resource-based policy allows API Gateway to invoke it.
8. Deploy a stage such as `prod`.

### IAM details
#### Lambda execution role
This role is assumed by the Lambda function.
Typical permissions:
- `logs:CreateLogGroup`
- `logs:CreateLogStream`
- `logs:PutLogEvents`
- `dynamodb:GetItem`
- `dynamodb:PutItem`
- `dynamodb:UpdateItem`
- `dynamodb:Query`

#### API Gateway invoke permission on Lambda
API Gateway does not use your Lambda execution role to call the function.
Instead, Lambda needs a resource-based permission allowing `apigateway.amazonaws.com` to invoke it.

### Security groups
Important nuance:
- API Gateway itself does not sit in your VPC for a normal public Lambda integration
- therefore there is no API Gateway security group in this pattern
- if Lambda is not in a VPC, there are no SGs here
- if Lambda is in a VPC, then Lambda ENIs use your chosen SGs, and those SGs govern Lambda's access to private resources

### DynamoDB note
If Lambda is in a VPC and you want private access to DynamoDB without NAT, use a VPC endpoint for DynamoDB.

### Good interview point
Say clearly:
- API Gateway handles auth, routing, and throttling
- Lambda holds business logic
- Lambda execution role is for downstream access
- Lambda resource policy allows API Gateway invocation

## 13. Detailed AWS setup example 2: public API Gateway to private ECS service through VPC link

This is the most important AWS networking example for interviews.

### Architecture

```mermaid
flowchart LR
    Client --> WAF[Optional WAF]
    WAF --> APIGW[API Gateway HTTP API]
    APIGW --> VPCLINK[VPC Link]
    VPCLINK --> ALB[Internal ALB]
    ALB --> ECS[ECS/Fargate service]
    ECS --> AURORA[(Aurora / RDS)]
```

### Typical use case
Expose `/checkout` or `/inventory` publicly while keeping the application service private inside the VPC.

### Components
- API Gateway HTTP API
- VPC link
- private ALB or NLB
- ECS or EC2 targets
- private database

### Step-by-step setup
1. Create private subnets across at least two AZs.
2. Deploy the ECS service in private subnets.
3. Put an internal ALB in front of the service.
4. Create a VPC link in API Gateway using selected subnets and security groups.
5. Create an HTTP proxy private integration from API Gateway to the ALB or NLB ARN.
6. Add routes, for example:
   - `POST /checkout`
   - `GET /inventory/{sku}`
7. Add auth, throttling, access logs, and custom domain if needed.
8. Deploy the API.

### Security group design
#### VPC link security group
Attach a dedicated SG to the VPC link ENIs.
Suggested rules:
- outbound allow TCP 443 or 80 to the ALB security group

#### ALB security group
Suggested rules:
- inbound allow TCP 443 or 80 from the VPC link SG
- outbound allow to ECS task SG on app port

#### ECS task security group
Suggested rules:
- inbound allow app port, for example 8080, from the ALB SG
- outbound allow to DB SG on DB port

#### Database security group
Suggested rules:
- inbound allow DB port, for example 5432 or 3306, from the ECS task SG
- outbound default stateful return traffic

### Important SG rule of thumb
Prefer SG-to-SG references, not broad CIDR ranges, for internal hops.

### IAM details
#### Who needs IAM permissions here
- your human or CI role that creates the VPC link needs EC2 permissions that API Gateway uses to manage ENIs and VPC link resources
- the ECS task role needs downstream permissions, for example Secrets Manager, S3, or X-Ray
- API Gateway does not need a per-request execution role just to forward over a VPC link to an ALB or NLB

### Secret handling
For ECS to connect to Aurora:
- store DB credentials in Secrets Manager
- task role gets permission to read only the specific secret
- avoid plaintext secrets in task definitions

### Good interview point
You can say:
- API Gateway exposes a managed public edge
- VPC link reaches private backends
- ALB and task security groups tightly constrain traffic
- database is never exposed publicly

## 14. Detailed AWS setup example 3: private REST API for internal callers only

### Architecture

```mermaid
flowchart LR
    App[EC2/ECS/Lambda inside VPC] --> VPCE[Interface VPC endpoint for execute-api]
    VPCE --> PRIVAPI[Private REST API]
    PRIVAPI --> L[Lambda or private integration]
```

### Typical use case
An internal platform API should only be callable from inside approved VPCs.

### Step-by-step setup
1. Create an interface VPC endpoint for `execute-api`.
2. Create a private REST API.
3. Attach a resource policy that restricts calls to:
   - a specific VPC endpoint via `aws:SourceVpce`
   - or a specific VPC via `aws:SourceVpc`
4. Optionally attach a VPC endpoint policy for additional control.
5. Associate the endpoint with the private API if desired for simplified invocation.
6. Deploy the API and test it from inside the VPC.

### Security group design
#### VPC endpoint SG
Because the interface endpoint creates ENIs in your subnets, attach an SG that:
- allows inbound HTTPS 443 from the calling app SG or approved CIDRs
- allows outbound return traffic

#### Caller SG
The calling app SG needs outbound HTTPS 443 to the interface endpoint.

### IAM and policy details
- resource policy controls which principals, VPCs, or VPC endpoints can invoke the API
- endpoint policy controls which principals can use that endpoint to access which APIs
- IAM auth can still be layered on top if needed

### Good interview point
This is a strong internal-only pattern because the traffic stays on AWS private networking and you can stack:
- VPC endpoint policy
- API resource policy
- IAM auth
- Lambda authorizer, if needed

## 15. Example backends: SQL and NoSQL behind API Gateway

This is where SQL and NoSQL connect naturally.

### Example A: API Gateway to Lambda to DynamoDB
Good for:
- user profiles
- idempotent lightweight APIs
- event-driven backends
- predictable key-based reads and writes

Pros:
- no connection pool headaches
- elastic
- simple IAM permission model

Tradeoffs:
- DynamoDB modeling constraints
- hot partition risk
- query flexibility differs from SQL

### Example B: API Gateway to ECS to Aurora PostgreSQL
Good for:
- transactional business workflows
- joins and relational constraints
- reporting-friendly operational model

Pros:
- strong SQL semantics
- transactions
- relational integrity

Tradeoffs:
- connection pooling matters
- scaling writes is harder than reads
- app and DB network config is more involved

### Example C: API Gateway to ECS to MongoDB
Good for:
- document-centric APIs
- flexible schemas
- product content or metadata services

Pros:
- document shape fits many API payloads well
- easy nested document retrieval

Tradeoffs:
- data modeling and consistency tradeoffs differ from SQL
- secondary reads may be stale, depending on read preference

### Example D: API Gateway to Lambda or ECS to OpenSearch
Good for:
- search APIs
- faceted search
- support dashboards

Pros:
- very fast filtering and search

Tradeoffs:
- not source of truth
- eventual consistency if fed from another store

## 16. Industry examples, publicly documented

### Uber
Uber published engineering posts on Edge Gateway and the architecture of Uber's API gateway. These posts explicitly describe the API gateway as a single entry point for apps and discuss responsibilities such as request routing and API lifecycle concerns.

### Netflix
Netflix published an engineering post on moving complex authentication and identity propagation logic to the edge, which is exactly the kind of responsibility often handled at or near an API gateway layer.

### Airbnb
I did not find a clean first-party Airbnb post centered specifically on “our API gateway architecture” that I would feel comfortable presenting as a canonical API gateway case study. Airbnb has strong public posts on service-oriented architecture and resilience standards, which are adjacent, but not a crisp “here is our gateway architecture” equivalent.

### Kong as ecosystem evidence
Kong is one of the best-known open-source API gateways and is widely used in industry, though that is ecosystem context rather than a single company case study.

### Interview-safe framing
If asked for public examples, the safest well-documented examples are:
- Uber for explicit gateway architecture
- Netflix for edge auth and identity propagation
- Kong as major open-source gateway tooling

## 17. Common API Gateway features interviewers expect you to mention

- auth and authorization
- rate limiting and quotas
- request validation
- custom domains
- WAF integration
- caching, if supported by product choice
- access logging and metrics
- canary or stage-based rollout
- transformation and protocol bridging
- private integrations into VPCs

## 18. Common mistakes

### Mistake 1
Putting too much business logic in the gateway.

Better:
- keep the gateway focused on edge concerns
- let domain services own business rules

### Mistake 2
Using the gateway for east-west traffic.

Better:
- use service mesh or internal service discovery for service-to-service calls

### Mistake 3
Ignoring auth layers for private APIs.

Better:
- combine private endpoint, resource policy, and IAM if needed

### Mistake 4
Forgetting read-after-write and DB semantics.

Better:
- connect the API pattern to whether the backend is SQL or NoSQL and what consistency is required

### Mistake 5
Assuming API Gateway always has security groups.

Better:
- only VPC-connected components such as VPC links or interface endpoints have SGs
- plain public API Gateway to Lambda does not have an SG hop of its own

## 19. Interview answer

> I use an API gateway as the managed edge layer for north-south traffic. It gives me centralized routing, auth, throttling, request validation, observability, and a cleaner security perimeter in front of backend services. On AWS, my default for a new public API is usually HTTP API unless I need REST-API-specific features. For Lambda backends, I use Lambda resource policies plus the Lambda execution role for downstream access. For private VPC backends, I use a VPC link to an internal ALB or NLB and lock the path down with SG-to-SG rules. For internal-only APIs, I use a private REST API with an interface VPC endpoint, resource policy, and optionally endpoint policy and IAM auth.

## 20. One-line summary

API Gateway is the front door for APIs: it centralizes routing, auth, throttling, and edge policy while keeping backend services simpler and less exposed.
