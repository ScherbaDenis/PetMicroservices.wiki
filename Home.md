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

Messaging | RabbitMQ | Azure Service Bus
Distributed Cache | Redis | Azure Cache for Redis
Search & Analytics | Elasticsearch | Azure Cognitive Search
Log Aggregation | Kibana + Graylog | Azure Monitor Logs + Insights
Container Registry | – | Azure Container Registry (ACR)

## 5. CI/CD Pipeline
1. Source in GitHub.
2. Build & test with GitHub Actions or Azure DevOps Pipelines.
3. Dockerize each service; push images to ACR.
4. Deploy to AKS with Helm charts.
5. Automated integration tests against a “staging” namespace.
6. Approval gate → deploy to “production” namespace.

## 6. Protocols & Communication
### REST API

Public endpoints (e.g., user signup, catalog queries)

JSON payloads and OpenAPI spec

### gRPC

High-performance, tightly-typed calls between microservices

Protobuf contracts for versioning


