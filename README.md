# 📋 Enterprise Insurance Policy Management Platform

> Full-stack microservices platform · 10,000+ enterprise users · Azure AKS · 300% deployment frequency improvement

[![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=spring&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular_15+-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.io)
[![Azure](https://img.shields.io/badge/Azure_AKS-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/en-us/products/kubernetes-service)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)](https://rabbitmq.com)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## 📌 Overview

A comprehensive enterprise insurance management system covering **policy management, claims processing, underwriting, and billing** for 10,000+ users. Originally a legacy monolith refactored into cloud-ready microservices on **Azure AKS**, achieving dramatic improvements in velocity and reliability.

**Key business outcomes:**
- Serving **10,000+ enterprise users** across policy, claims, and billing domains
- Improved deployment frequency by **300%** — from weeks to hours
- Reduced database load by **25%** through schema optimization and indexing
- Increased code coverage from **60% → 82%** via CI-enforced testing

---

## 🏗️ Architecture

```
                    ┌────────────────────┐
                    │   Angular 15+ SPA  │
                    │  (NgRx State Mgmt) │
                    └─────────┬──────────┘
                              │  REST / GraphQL
                    ┌─────────▼──────────┐
                    │    API Gateway     │
                    │  (Azure APIM)      │
                    └─────────┬──────────┘
                              │
    ┌─────────────────────────┼─────────────────────────┐
    ▼                         ▼                         ▼
┌──────────┐           ┌──────────┐             ┌──────────┐
│  Policy  │           │  Claims  │             │  Billing │
│ Service  │           │ Service  │             │ Service  │
└────┬─────┘           └────┬─────┘             └────┬─────┘
     │                      │                        │
     └──────────────────────▼────────────────────────┘
                     ┌──────────────┐
                     │  RabbitMQ    │  (Async events)
                     └──────┬───────┘
                            │
           ┌────────────────┼───────────────┐
           ▼                ▼               ▼
   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
   │ Notification │  │  Underwriting│  │  Audit/      │
   │  Service     │  │  Engine      │  │  Compliance  │
   └──────────────┘  └──────────────┘  └──────────────┘
           │
   ┌───────▼───────────────────────────────────┐
   │  PostgreSQL  │  MongoDB  │  Redis Cache   │
   └───────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Java 17, Spring Boot 3, Spring Cloud, Hibernate/JPA |
| **Frontend** | Angular 15+, NgRx, TypeScript, Reactive Forms |
| **Messaging** | RabbitMQ (async event patterns, scheduled batch jobs) |
| **Auth** | OAuth 2.0, JWT, Spring Security |
| **Databases** | PostgreSQL, MySQL, MongoDB (semi-structured policy data) |
| **Cloud** | Azure AKS, Azure Functions, Azure Service Bus |
| **DevOps** | GitLab CI, Docker, Helm charts |
| **Observability** | ELK Stack (Elasticsearch, Logstash, Kibana), AI-powered diagnostics |
| **Testing** | JUnit 5, Mockito, Cypress, SonarQube |

---

## ✨ Key Features

- **Policy Lifecycle Management** — Create, modify, renew, and cancel policies with full audit trail
- **Claims Processing Engine** — End-to-end claims workflow from first notice of loss to settlement
- **Underwriting Rules Engine** — Configurable risk assessment and premium calculation
- **Automated Billing** — Recurring payment scheduling, invoicing, and reconciliation
- **Third-Party Integrations** — REST API + RabbitMQ integration with external vendor systems
- **ELK Stack Observability** — AI-powered log aggregation for root-cause analysis, MTTR reduced by 40%
- **Reusable Framework** — Shared OAuth, logging, validation, and JPA libraries used by 5+ downstream teams

---

## 🚀 Getting Started

### Prerequisites
```bash
Java 17+
Docker & Docker Compose
PostgreSQL 15+
MongoDB 6+
RabbitMQ 3.12+
Node.js 18+ (frontend)
```

### Clone & Run
```bash
git clone https://github.com/nikhil-goud04/insurance-platform.git
cd insurance-platform

# Start infrastructure
docker-compose up -d postgres mongo rabbitmq redis

# Build backend services
./mvnw clean install -DskipTests

# Run services
./mvnw spring-boot:run -pl policy-service
./mvnw spring-boot:run -pl claims-service
./mvnw spring-boot:run -pl billing-service

# Run frontend
cd frontend
npm install
npm start
```

### API Endpoints (Policy Service)
```
POST   /api/v1/policies          # Create new policy
GET    /api/v1/policies/{id}     # Get policy details
PUT    /api/v1/policies/{id}     # Update policy
DELETE /api/v1/policies/{id}     # Cancel policy
GET    /api/v1/policies/user/{userId}  # List user policies
```

---

## 📁 Project Structure

```
insurance-platform/
├── policy-service/          # Policy CRUD & lifecycle management
├── claims-service/          # Claims intake, processing, settlement
├── billing-service/         # Invoicing, payments, reconciliation
├── underwriting-service/    # Risk assessment & premium calculation
├── notification-service/    # Email/SMS via RabbitMQ consumers
├── shared-lib/              # Common auth, logging, validation
├── frontend/                # Angular 15+ SPA
│   ├── src/app/
│   │   ├── policy/          # Policy management module
│   │   ├── claims/          # Claims module
│   │   ├── billing/         # Billing module
│   │   └── shared/          # NgRx store, guards, interceptors
├── k8s/                     # Kubernetes / Helm charts for AKS
│   ├── charts/
│   └── values/
├── .gitlab-ci.yml           # GitLab CI pipeline
└── docker-compose.yml
```

---

## 📊 Performance Results

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Deployment Frequency | 1/month | 12+/month | **300%** |
| DB Query Time (avg) | 420ms | 315ms | **25% faster** |
| Unit Test Coverage | 60% | 82% | **+22pp** |
| Feature Time-to-Market | weeks | days | **~5x faster** |

---

## 📄 License

MIT © [Nikhil Goud](https://github.com/nikhil-goud04)
