# API Gateway Interview Cheat Sheet

## What it is

API Gateway is the front door to backend services.

It commonly handles:
- routing
- auth
- throttling
- request validation
- custom domains
- logs and metrics
- hiding internal topology

## When to use it

Use it when:
- many clients call many services
- you want one public entry point
- you need centralized auth and rate limits
- backends should stay private
- you want cleaner edge observability and policy

Avoid overusing it when:
- one simple service is enough behind a load balancer
- it would just be an extra hop with no clear value

## API Gateway vs other layers

- Load balancer: distributes traffic across instances
- Reverse proxy: forwards traffic, basic routing
- API Gateway: API-specific edge controls
- Service mesh: internal service-to-service traffic

## AWS default choices

### HTTP API
Default for:
- lower-cost new HTTP APIs
- JWT authorizers
- Lambda integrations
- VPC link private integrations

### REST API
Use when:
- you need REST-API-specific features
- you need private REST APIs with interface VPC endpoints

### WebSocket API
Use for:
- chat
- push updates
- real-time bidirectional apps

## Common patterns

### Public API to Lambda
Client -> API Gateway -> Lambda -> DynamoDB

Key security points:
- Lambda execution role for DynamoDB and logs
- Lambda resource policy allows API Gateway invoke
- no API Gateway SG in the normal public Lambda path

### Public API to private ECS service
Client -> API Gateway -> VPC Link -> internal ALB -> ECS -> Aurora

Key security points:
- VPC link has SG
- ALB SG allows from VPC link SG
- ECS SG allows from ALB SG
- DB SG allows from ECS SG

### Internal-only private API
App in VPC -> interface VPC endpoint -> private REST API

Key security points:
- endpoint SG controls HTTPS from callers
- resource policy restricts `aws:SourceVpce` or `aws:SourceVpc`
- endpoint policy can add another restriction layer

## Auth choices

### IAM auth
Good for AWS-native machine callers

### JWT authorizer
Good for end-user APIs with OAuth or OIDC

### Lambda authorizer
Good for custom auth rules

### Resource policy
Good for source account, IP, VPC, or VPC endpoint restrictions

## SQL and NoSQL backend examples

### SQL
API Gateway -> ECS -> Aurora/Postgres
Use for:
- transactions
- relational queries
- business workflows

### NoSQL
API Gateway -> Lambda -> DynamoDB
Use for:
- key-based APIs
- elastic serverless workloads
- event-driven services

### Search
API Gateway -> Lambda/ECS -> OpenSearch
Use for:
- search and filtering
- support tools

## Public industry examples

- Uber has public engineering posts on Edge Gateway and the architecture of its API gateway
- Netflix has public engineering posts showing auth and identity handling moved to the edge
- I would mention Airbnb carefully unless I have a direct first-party gateway-architecture reference on hand

## Common mistakes

- putting business logic in the gateway
- using gateway for east-west traffic
- assuming private integrations do not need careful SG rules
- assuming API Gateway always has an SG
- forgetting Lambda resource policy for invoke permission

## Strong interview answer

> I use an API gateway as the managed edge layer for north-south traffic. It centralizes routing, auth, throttling, request validation, and observability, and it lets me keep backend services private. On AWS, I default to HTTP API for new lightweight HTTP services, Lambda integrations for serverless backends, and VPC links for private ECS or EC2 services. For internal-only APIs, I use a private REST API plus an interface VPC endpoint and resource policy restrictions.

## One-line memory trick

Gateway at the edge, mesh inside the platform.
