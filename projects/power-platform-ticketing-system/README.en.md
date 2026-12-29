# Request tracking

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← Portfolio](../../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#ticket) · [📚 Complete documentation](./docs/README.en.md)

> A business application designed to prevent requests from getting lost between e-mails, documents, follow-ups and multiple teams.

<img src="./assets/apercu.gif" alt="The app in motion" width="100%">

*The screens shown below are in French.*

## ⚡ Understand in 30 seconds

**Problem:** requests are scattered, making it hard to know who owns what, where documents are and what the real status is.

**Solution:** one application to create, route, assign, process and close the request while keeping documents, comments, e-mails and history together.

**Result:** the requester can see request progress and the operational team can immediately see what needs attention.

```mermaid
flowchart LR
    A[Create] --> B[Route]
    B --> C[Assign]
    C --> D[Process]
    D --> E[Follow]
    E --> F[Close]
```

# Full image-by-image walkthrough

## 1. Home dashboard

<a href="./assets/01-home_4K.png"><img src="./assets/01-home_4K.png" alt="Home dashboard" width="100%"></a>

The home page is the entry point. Users see recent requests, shortcuts to personal tickets, service tickets and important actions without needing to understand the technical structure behind the app.

## 2. Profile, absence & delegation

<a href="./assets/02-profile_4K.png"><img src="./assets/02-profile_4K.png" alt="Profile, absence & delegation" width="100%"></a>

The profile brings together the user context and absence/delegation information. The goal is to prevent an absence from blocking work: delegation can be managed as temporary business data rather than a permanent role change.

```mermaid
flowchart LR
    A[User unavailable] --> B[Record absence / delegation]
    B --> C[Active period]
    C --> D[Context considered]
    D --> E[End date]
```

The documented **PA_ProfilAbsencesDelegations_V1** flow handles the automated profile/absence/delegation layer. The complete system — periods, scope, permission precedence, activation, expiry, audit and edge cases — is documented separately.

**[→ Open the complete delegation system](./docs/DELEGATION_SYSTEM.en.md)**
## 3. Operational statistics

<a href="./assets/03-statistics_4K.png"><img src="./assets/03-statistics_4K.png" alt="Operational statistics" width="100%"></a>

This view turns the ticket queue into readable indicators: open workload, unowned tickets, in-progress, waiting, urgent and backlog items. A manager can understand the situation without opening every request.

## 4. My tickets

<a href="./assets/04-my-tickets_4K.png"><img src="./assets/04-my-tickets_4K.png" alt="My tickets" width="100%"></a>

The personal workspace separates drafts from submitted tickets. A draft remains work in progress: it should not pollute the operational queue until the user confirms final submission.

Default values alone should not be treated as meaningful business changes.
## 5. Service tickets

<a href="./assets/05-service-tickets_4K.png"><img src="./assets/05-service-tickets_4K.png" alt="Service tickets" width="100%"></a>

This page is the operational team queue. It shows requests arriving in the service, highlights urgency, allows ownership, reassignment and status follow-up.

## 6. Request creation

<a href="./assets/06-create-ticket_4K.png"><img src="./assets/06-create-ticket_4K.png" alt="Request creation" width="100%"></a>

Creation guides the user instead of requiring knowledge of internal rules. The form adapts to the request type and collects only the useful information before final review.

Documented journeys cover **Part creation, PO creation, quotation/submission request, off-catalogue purchase, request follow-up and other request**.

```mermaid
flowchart LR
    A[Choose type] --> B[Adapted form]
    B --> C[Documents if needed]
    C --> D[Review]
    D --> E[Final submission]
```
## 7. Team management

<a href="./assets/07-team-management_4K.png"><img src="./assets/07-team-management_4K.png" alt="Team management" width="100%"></a>

This view centralises teams and their organisation. It structures who handles what and avoids keeping assignment rules only in users’ heads.

## 8. Settings & routing

<a href="./assets/08-settings_4K.png"><img src="./assets/08-settings_4K.png" alt="Settings & routing" width="100%"></a>

Settings let the system behaviour be managed without changing the interface for every rule. Routing sends requests to the correct scope and supports reminders, reassignment or escalation.

```mermaid
flowchart LR
    A[New request] --> B[Routing rules]
    B --> C[Target team]
    C --> D[Assignment / reminder]
    D --> E[Escalation if needed]
```
## 9. Access management

<a href="./assets/09-access-management_4K.png"><img src="./assets/09-access-management_4K.png" alt="Access management" width="100%"></a>

Access management separates user experience from real security. Hiding a button improves the interface, but sensitive actions must also be controlled at the data or flow layer.

## 10. Delegations

<a href="./assets/10-delegations_4K.png"><img src="./assets/10-delegations_4K.png" alt="Delegations" width="100%"></a>

This page gives an administrative view of temporary delegations. The principle is to keep a period, context and trace so replacement access is controlled and reversible.

```mermaid
flowchart LR
    A[Absence] --> B[Temporary delegation]
    B --> C[Scope / period]
    C --> D[Used during period]
    D --> E[Expiry / normal state]
    C --> F[History]
```
## 11. Administration journal

<a href="./assets/11-admin-journal_4K.png"><img src="./assets/11-admin-journal_4K.png" alt="Administration journal" width="100%"></a>

The administration journal keeps a trace of administrative actions and important changes. This traceability helps explain who changed what and makes inconsistencies easier to diagnose.

## 12. Ticket detail

<a href="./assets/12-ticket-detail_4K.png"><img src="./assets/12-ticket-detail_4K.png" alt="Ticket detail" width="100%"></a>

The ticket becomes the single reference point: status, urgency, team, owner, activity, comments, documents, linked e-mails and history are kept together.

```mermaid
flowchart TB
    T[Ticket] --> S[Status]
    T --> O[Owner]
    T --> C[Comments]
    T --> D[Documents]
    T --> M[Linked e-mails]
    T --> H[History]
```
## 13. Outlook conversation archiving

<a href="./assets/13-outlook-archive_4K.png"><img src="./assets/13-outlook-archive_4K.png" alt="Outlook conversation archiving" width="100%"></a>

The user can attach an Outlook conversation to the ticket. Messages and attachments are archived so business context remains readable from the ticket without relying only on the original mailbox.

```mermaid
flowchart LR
    A[Outlook conversation] --> B[Search / read]
    B --> C[Archive messages + attachments]
    C --> D[SharePoint]
    D --> E[Read from ticket]
```

---

# 🔄 Full request lifecycle

```mermaid
flowchart LR
    A[Local creation] --> B{Meaningful work?}
    B -->|Yes| C[Draft]
    B -->|No| A
    C --> D[Resume / complete]
    D --> E[Final submission]
    E --> F[Team routing]
    F --> G[Ownership]
    G --> H[Processing]
    H --> I[Waiting if needed]
    I --> H
    H --> J[Completed]
    J --> K[Closed + history]
```

A document can be added during preparation without automatically turning the draft into a submitted ticket.

# 🧩 Overall technical architecture

```mermaid
flowchart TB
    U[Requesters / teams / admins] --> APP[Power Apps Canvas]

    APP --> SP[(SharePoint<br/>tickets / configuration / history)]
    APP --> DOC[(SharePoint Documents)]
    APP --> FLOW[Power Automate]

    FLOW --> SP
    FLOW --> DOC
    FLOW --> OUT[Office 365 Outlook]
    FLOW --> USERS[Office 365 Users]

    SP --> KPI[KPIs / statistics]
    SP --> AUD[History / audit]

    DEL[Delegations / absences] --> PF[PA_ProfilAbsencesDelegations_V1]
    PF --> SP
    SP --> APP
```

**Power Apps** manages the user experience, navigation, forms and interactions.

**SharePoint** stores tickets, documents, settings, history and access-related business data.

**Power Automate** handles controlled processing: routing, ticket actions, documents, notifications, Outlook, delegations and scheduled work.

**Outlook / Office 365 Users** provide e-mail integration and user resolution.

# ⚙️ Automation landscape

```mermaid
flowchart TB
    F[27 documented flows] --> T[Ticket lifecycle]
    F --> D[Documents]
    F --> M[Outlook & notifications]
    F --> A[Administration / access]

    T --> T1[Drafts]
    T --> T2[Submission]
    T --> T3[Routing]
    T --> T4[Actions & KPI]

    D --> D1[Staging]
    D --> D2[Ticket documents]
    D --> D3[Maintenance]

    M --> M1[Outlook search]
    M --> M2[Conversation archive]
    M --> M3[Notifications]

    A --> A1[Teams]
    A --> A2[Access]
    A --> A3[Delegations]
    A --> A4[Settings]
```

# 🛡️ Security, reliability & performance

The interface is not treated as the security boundary: sensitive actions should be revalidated at the data or flow layer.

The design also documents reduced unnecessary Refresh calls, source-side filtering, fewer sequential network calls, explicit error handling, duplicate/idempotency controls and traceability.

```mermaid
flowchart LR
    A[User action] --> B[Validation]
    B --> C[Critical mutation]
    C --> D[Response to app]
    C --> E[Independent background work]
    E --> F[History / error]
```

# 📦 Documented scale

- **28** Canvas screens
- **27** Power Automate flows
- **29** environment variables
- Documented connectors: **SharePoint, Office 365 Outlook, Office 365 Users**

# 📚 Complete documentation

| Link | What you will find |
|---|---|
| **[Documentation index](./docs/README.en.md)** | all project documentation links |
| **[Detailed architecture](./docs/ARCHITECTURE.en.md)** | Power Apps, SharePoint, Automate, Outlook, lifecycle |
| **[User journeys](./docs/USER_JOURNEY.en.md)** | requester, team, administration, drafts |
| **[Full 27-flow catalogue](./docs/FLOW_CATALOG.en.md)** | flow by flow, dependencies, failure impact |
| **[Absence & delegation system](./docs/DELEGATION_SYSTEM.en.md)** | rules, period, scope, activation, expiry, audit |
| **[Security & governance](./docs/SECURITY_GOVERNANCE.en.md)** | permissions, approvals, reliability, deployment |

---

This public version is sanitised: production packages, tenant URLs, secrets, confidential data and full source exports are not published.
