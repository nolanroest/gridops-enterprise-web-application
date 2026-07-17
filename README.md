<div align="center">

<img src="docs/assets/gridops-enterprise-hero.svg" alt="GridOps Enterprise Web Application — cloud-connected operational workflow banner" width="100%" />

# GridOps Enterprise Web Application

**A sanitized engineering case study in turning field operations into a dependable, cloud-connected enterprise workflow.**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud_Architecture-0EA5E9?style=for-the-badge)

![Status](https://img.shields.io/badge/status-sanitized_case_study-22C55E?style=flat-square)
![Focus](https://img.shields.io/badge/focus-operational_workflows-8B5CF6?style=flat-square)
![Security](https://img.shields.io/badge/security-enterprise_identity-0F172A?style=flat-square)
![Source](https://img.shields.io/badge/source-private_by_design-F59E0B?style=flat-square)

</div>

## Overview

GridOps documents the architecture and delivery thinking behind an enterprise web application for operational field workflows. The project required more than building screens: business processes had to become explicit application states, invalid data had to be stopped before it reached downstream systems, and failures had to remain understandable and recoverable for operators.

This public repository is deliberately documentation-only. It contains no employer source code, customer data, production configuration, internal URLs, proprietary screenshots, or copied company material.

## System context

```mermaid
flowchart LR
    Operator[Field operator] --> Web[React + TypeScript application]
    Web --> Identity[Enterprise identity]
    Web --> API[Cloud API boundary]
    API --> Services[Application services]
    Services --> Data[(Managed data store)]
    Services --> Files[(Object / workbook storage)]
    Services --> Integration[Controlled enterprise integration]
    Integration --> Systems[Downstream systems]
```

The central architectural rule is separation: the client owns the user experience, the API boundary owns validation and authorization, and integration services isolate downstream systems from operator-facing concerns.

## Engineering responsibilities

| Area | What the work required |
| --- | --- |
| Workflow modelling | translate operational language into states, transitions, validation rules, and recovery paths |
| Application delivery | build maintainable React and TypeScript interfaces around real field tasks |
| Cloud boundaries | separate identity, API, data, function, and file-storage responsibilities |
| Enterprise integration | protect downstream contracts behind controlled service interfaces |
| Reliability | make partial failure visible, actionable, and safe to retry |
| Technical consulting | explain trade-offs and delivery risk to technical and non-technical stakeholders |

## Request lifecycle

```mermaid
sequenceDiagram
    participant O as Operator
    participant W as Web client
    participant I as Identity
    participant A as Cloud API
    participant S as Application service
    participant E as Enterprise system
    O->>W: complete operational workflow
    W->>W: validate immediate input
    W->>I: obtain authenticated session
    W->>A: submit authorized request
    A->>S: validate business rules
    S->>E: invoke controlled integration
    E-->>S: result or recoverable failure
    S-->>W: explicit outcome and next action
    W-->>O: confirmation or recovery guidance
```

## Key design decisions

### Treat workflow state as a product concern

Operational software needs more than success and error screens. In-progress work, validation failures, unavailable dependencies, retries, and completed submissions each need a deliberate state and a clear next action.

### Keep infrastructure behind service boundaries

Authentication, storage, APIs, and enterprise integration are system capabilities—not details that presentation components should coordinate. Isolating them reduces coupling and makes contract changes easier to manage.

### Validate before crossing boundaries

Fast client feedback improves usability, while authoritative service validation protects shared rules and downstream systems. Both layers have a role; neither replaces the other.

### Design recovery alongside the happy path

Field connectivity and enterprise dependencies are not perfectly reliable. Useful failure messages, idempotent operations, retry decisions, and retained user input are part of the workflow design.

## Delivery principles

- make the operator's next action obvious;
- give every integration a narrow, testable contract;
- keep identity and authorization decisions at trusted boundaries;
- avoid leaking infrastructure details into the user experience;
- log enough context to diagnose failures without exposing sensitive data;
- document architectural trade-offs in language stakeholders can evaluate.

## Public scope and confidentiality

| Included here | Intentionally excluded |
| --- | --- |
| generic architecture and request flows | employer or customer source code |
| engineering decisions and trade-offs | production URLs, credentials, and configuration |
| non-proprietary technology themes | internal process names and customer data |
| reliability and delivery lessons | screenshots or metrics without publication approval |

This boundary is part of the engineering story: professional portfolio evidence should communicate judgment without treating confidential work as personal open source.

## Related case study

The [GridOps SwiftUI Migration](https://github.com/nolanroest/gridops-swiftui-migration) examines the same class of operational workflow from a native-mobile modernization perspective: behaviour parity, lifecycle recovery, service-contract preservation, device integration, and controlled cutover.

## Documentation roadmap

- [ ] Add a generic C4 container view
- [ ] Publish sanitized architecture decision records
- [ ] Add an operational failure-mode catalogue
- [ ] Document a representative CI/CD quality gate
- [ ] Expand the reliability review with observability signals

<div align="center">

**Operational clarity at the edge. Controlled integration at the core.**

[Explore Nolan's portfolio](https://github.com/nolanroest)

</div>
