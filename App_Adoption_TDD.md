# Technical Design Document – App Adoption (DIY Servicing Feature)

## Pre-TDD Extraction Summary

### From BRD:
- Project: App Adoption (DIY Servicing Feature)
- Functional Requirements: FR-01 Login, FR-02 Catalogue, FR-03 Submit Request, FR-04 Troubleshooting, FR-05 Tracking
- NFRs: <3 sec response, RBAC security, 2x scalability, 99.5% uptime
- Constraints: ₹1.15 Cr budget, 8-10 team, 4–5 sprints

### From FSD:
- Data Entities: User, Service, Request, Knowledge Base
- Integrations: Knowledge Base, Notification Service
- Auth: Not defined

### Technical Gaps Resolved:
- JWT Auth
- PostgreSQL DB
- Redis Cache
- REST API
- Email + Push Notifications

---

## Section 1 — Document Control

### Document Header
Version: 1.0
Date: 28 May 2026
Author: Solution Architect

---

## Section 2 — Architecture

### Architecture Style
Modular Monolith using NestJS

### Tech Stack
- Frontend: React (Web), React Native (Mobile)
- Backend: NestJS (Node.js)
- Database: PostgreSQL
- Cache: Redis
- Cloud: AWS

### System Flow
User -> UI -> API Gateway -> Services -> DB/Cache -> Response

---

## Section 3 — Components

### Request Service
Handles request creation and tracking

Flow:
1. Validate user
2. Create request
3. Save to DB
4. Trigger notification

---

## Section 4 — Data Design

### Tables

#### Users
- user_id (UUID)
- email
- created_at
- updated_at

#### Requests
- request_id (UUID)
- status
- timestamps

---

## Section 5 — APIs

Base Path: /api/v1

Endpoints:
- POST /auth/login
- GET /services
- POST /requests
- GET /requests/{id}
- GET /kb/articles

---

## Section 6 — Security

- JWT authentication
- RBAC roles: User, Agent, Admin
- HTTPS enforced

---

## Section 7 — NFR Design

- Performance: Redis caching
- Availability: Load balancer + failover

---

## Section 8 — Frontend

React-based SPA with API integration layer

---

## Section 9 — DevOps

CI/CD pipeline with automated testing and deployment

---

## Section 10 — Traceability

FR-01 -> Auth
FR-02 -> Catalogue
FR-03 -> Requests

---

## Technical Assumptions

1. Notifications via Email/Push
2. JWT-based auth
3. Cloud deployment on AWS