# Functional Specification Document (FSD)
## App Adoption – DIY Servicing Feature

---

## 1. Document Header

| Field | Value |
|------|------|
| Title | Functional Specification Document – App Adoption (DIY Servicing Feature) |
| Version | 1.0 |
| Date | 28 May 2026 |
| Author | Functional Architect |
| Status | Draft – For Client Review |

### Revision History

| Version | Date | Author | Description |
|--------|------|--------|-------------|
| 1.0 | 28 May 2026 | Functional Architect | Initial version for review |

---

## 2. Purpose and Scope

### Purpose
This document translates the Business Requirements into detailed functional specifications to enable development, testing, and design implementation.

### Scope
Includes:
- Login and access
- Service catalogue
- Request submission
- Guided troubleshooting
- Request tracking
- Notifications (high-level)

---

## 3. System Overview

### Architecture Context
- Frontend: Mobile (iOS/Android), Web
- Backend: API Layer + Service Management System
- Integration: Knowledge Base, Notification Service

### High-Level Flow
User → Application UI → API Layer → Backend System → Response → UI + Notifications

---

## 4. Actors and Roles

| Actor | Description |
|------|------------|
| End User | Performs DIY servicing actions |
| Support Agent | Handles escalations |
| Admin | Configures services and workflows |

---

## 5. Functional Specifications

(Refer full section in shared draft — unchanged content from final reviewed version)

---

## 6. Non-Functional Specifications

| Requirement | Specification |
|------------|--------------|
| Performance | Response time < 3 seconds |
| Security | HTTPS encryption + RBAC |
| Scalability | Supports 2x user load |
| Availability | 99.5% uptime |

---

## 7. Data Requirements

### Key Entities

| Entity | Fields |
|--------|--------|
| User | user_id, credentials |
| Service | service_id, category |
| Request | request_id, status, timestamps |
| Knowledge Base | article_id, steps |

---

## 8. Security and Compliance

- Role-based access control (RBAC)
- Secure communication (HTTPS)
- Session timeout handling
- Audit logging

---

## 9. Notification and Communication

### Trigger Events
- Request creation
- Status updates

### Channels
- To be confirmed (Email / Push / SMS)

---

## 10. Traceability Matrix

| FSD Section | BRD Reference | FR ID |
|-------------|--------------|------|
| 5.1 | Functional Requirements | FR-01 |
| 5.2 | Functional Requirements | FR-02 |
| 5.3 | Functional Requirements | FR-03 |
| 5.4 | Functional Requirements | FR-04 |
| 5.5 | Functional Requirements | FR-05 |

---

## 11. Open Issues and Assumptions

### Open Issues
- Priority services not defined
- Notification channels not confirmed
- Compliance requirements unspecified
- SLA expectations not defined
- Authentication mechanism not defined (OTP/SSO/password)

### Assumptions
- APIs will be available
- Users have access to application
- Knowledge base content exists

---

## 12. Glossary

| Term | Meaning |
|------|--------|
| DIY Servicing | Self-service by user |
| Ticket | Service request record |
| KB | Knowledge Base |
| CSAT | Customer satisfaction score |

---
