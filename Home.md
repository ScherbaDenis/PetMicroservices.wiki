# Cloud-Native Learning Platform with .NET C#

## 1. Project Overview
Build a simple prototype using C#/.NET that showcases microservices talking to each other, running in Docker containers on Azure, with full CI/CD and observability.

## 2. Core Technologies
1. Microservices
2. Azure
3. Docker
4. CI/CD
5. UnitTest

## 3. High-Level Architecture
<img width="468" height="509" alt="image" src="https://github.com/user-attachments/assets/ebcfa105-8ba7-442d-b281-f43b2d7668e0" />

## 4. Service Technologies

1. Messaging | RabbitMQ | Azure Service Bus
2. Distributed Cache | Redis | Azure Cache for Redis
3. Search & Analytics | Elasticsearch | Azure Cognitive Search
4. Log Aggregation | Kibana + Graylog | Azure Monitor Logs + Insights
5. Container Registry | – | Azure Container Registry (ACR)

## 5. CI/CD Pipeline
1. Source in GitHub.
2. Build & test with GitHub Actions or Azure DevOps Pipelines.
3. Dockerize each service; push images to ACR.
4. Deploy to AKS with Helm charts.
5. Automated integration tests against a “staging” namespace.
6. Approval gate → deploy to “production” namespace.

## 6. Protocols & Communication
### 6.1 REST API
Public endpoints for client-facing scenarios (user signup, catalog queries, order placement)
JSON payloads with validation using data annotations
OpenAPI (Swagger) for interactive docs and client-generator support

### 6.2 gRPC
High-performance, strongly-typed calls between internal microservices
Protobuf contracts for schema versioning and backward compatibility
Bi-directional streaming for real-time workflows (e.g., inventory updates)

### 6.3 Messaging
Asynchronous event-driven exchanges to decouple services
Brokers: RabbitMQ (on-prem or containerized) or Azure Service Bus
Messaging patterns:
Point-to-point (queues) for command handling
Publish-subscribe (topics) for integration events and fan-out
Payload formats: JSON for human readability or Avro/Protobuf for compact, schema-driven messages
Idempotency and dead-letter handling to ensure reliable delivery
