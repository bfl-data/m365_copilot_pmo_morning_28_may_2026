# UI/UX Specification Document – App Adoption (DIY Servicing Feature)

## (Downloadable Version)

---

## 1. UX Goals & Design Principles

### UX Goals
- Drive self-service adoption
- Minimise friction in servicing flows
- Enable fast issue resolution
- Encourage digital-first behaviour
- Reduce effort/time to complete tasks

### Design Principles
- Simplicity First
- Progressive Disclosure
- Mobile-First Design
- Guided Resolution
- Transparency
- Performance-Driven

---

## 2. User Personas

### Digital-Savvy User
- Role: End User
- Goals: Resolve issues quickly
- Pain Points: Waiting for support
- Tech Comfort: High

### Assisted-to-Digital User
- Role: End User
- Goals: Learn digital servicing
- Pain Points: Confusing UI
- Tech Comfort: Medium

### Support Agent
- Role: Backend support
- Goals: Handle escalations

### Admin
- Role: Configurator
- Goals: Manage services

---

## 3. Information Architecture

Home
- Login
- Service Catalogue
- Submit Request
- Guided Troubleshooting
- Request Tracking
- Notifications

---

## 4. User Flows

### FR-01 Login
```mermaid
flowchart TD
A[Launch App] --> B[Enter Credentials]
B -->|Valid| C[Dashboard]
B -->|Invalid| D[Error]
```

### FR-02 Catalogue
```mermaid
flowchart TD
A --> B[Browse]
B --> C[Select]
```

### FR-03 Request
```mermaid
flowchart TD
A --> B[Fill Form]
B --> C[Submit]
```

### FR-04 Troubleshooting
```mermaid
flowchart TD
A --> B[Steps]
B --> C[Resolved / Escalate]
```

### FR-05 Tracking
```mermaid
flowchart TD
A --> B[List]
B --> C[Details]
```

---

## 5. Key Screens
- Login Screen
- Service Catalogue
- Submit Request
- Guided Troubleshooting
- Request Tracking

---

## 6. Component Specs
- Buttons
- Forms
- Cards
- Modals
- Loaders
- Notifications

---

## 7. Notifications
- Request creation
- Status updates

---

## 8. Accessibility
- WCAG 2.1 AA
- Touch targets ≥48px

---

## 9. Traceability
- Login → FR-01
- Catalogue → FR-02
- Request → FR-03
- Troubleshooting → FR-04
- Tracking → FR-05

---

## Notes
[DECISION NEEDED] Authentication method
[DECISION NEEDED] Notification channels
