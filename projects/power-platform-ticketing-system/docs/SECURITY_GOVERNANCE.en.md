# Security & Governance

[🇫🇷 Français](./SECURITY_GOVERNANCE.md) · 🇬🇧 English

[← Project](../README.en.md) · [📚 Index](./README.en.md) · [Delegation](./DELEGATION_SYSTEM.en.md)

## 🛡️ Main principle

> Hiding a button is not security.

```mermaid
flowchart LR
    A[User action] --> B[Check identity / rule]
    B -->|Allowed| C[Execute]
    B -->|Denied| D[Reject]
    C --> E[Audit]
```

Sensitive actions should be revalidated at the SharePoint and/or Power Automate layer.

## 🔁 Reliability

- Explicit error paths and useful history.
- Duplicate/idempotency controls where needed.
- Concurrency limited to independent tasks.

## 🚀 Deployment

```mermaid
flowchart LR
    A[DEV] --> B[TEST / UAT]
    B --> C[PROD]
```

Environment variables and connection references avoid hard-coding environment-specific values.

## 🔁 Delegation security

Delegation does not replace permanent permissions: it temporarily extends a specific scope and should be revalidated for sensitive actions.

**[→ Full documentation](./DELEGATION_SYSTEM.en.md)**
