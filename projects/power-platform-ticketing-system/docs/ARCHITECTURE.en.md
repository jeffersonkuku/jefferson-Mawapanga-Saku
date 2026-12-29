# Architecture: request tracking

[🇫🇷 Français](./ARCHITECTURE.md) · 🇬🇧 English

[← Project](../README.en.md) · [📚 Index](./README.en.md) · [Delegation](./DELEGATION_SYSTEM.en.md) · [Flows](./FLOW_CATALOG.en.md)

## 🧩 Simple view

```mermaid
flowchart TB
    U[Users] --> APP[Power Apps]
    APP --> SP[(SharePoint<br/>tickets / config / history)]
    APP --> DOC[(Documents)]
    APP --> FLOW[Power Automate]
    FLOW --> SP
    FLOW --> DOC
    FLOW --> OUT[Outlook]
    FLOW --> USERS[Office 365 Users]
    SP --> KPI[KPI / Audit]
```

**Power Apps** provides the interface, forms, navigation and user context.

**SharePoint** stores tickets, documents, settings, history and data needed for operations.

**Power Automate** executes controlled actions: routing, documents, notifications, Outlook, delegations and scheduled processing.

## 🔄 Lifecycle

```mermaid
flowchart LR
    A[Creation] --> B[Draft]
    B --> C[Submission]
    C --> D[Assignment]
    D --> E[In progress]
    E --> F[Waiting]
    F --> E
    E --> G[Completed]
    G --> H[Closed]
```

Adding a document during preparation does not automatically submit the ticket.

## ✉️ Outlook archive

```mermaid
flowchart LR
    A[Outlook conversation] --> B[Search / read]
    B --> C[Archive messages + attachments]
    C --> D[SharePoint]
    D --> E[Ticket view]
```

## ⚡ Performance

Documented principles: source-side filtering, fewer unnecessary Refresh calls, reduced sequential network calls, and parallelism only for independent work.

## 📦 Scale

- 28 Canvas screen definitions.
- 27 Power Automate flows.
- 29 environment-variable definitions.
