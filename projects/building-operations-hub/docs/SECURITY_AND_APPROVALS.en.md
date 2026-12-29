# Security & approval: Building Operations Hub

[🇫🇷 Français](./SECURITY_AND_APPROVALS.md) · 🇬🇧 English

[← Documentation](./README.en.md)

> This page describes the **target design**.

## 1. Security

Interface roles shape the user experience, but sensitive data should also respect source permissions.

```mermaid
flowchart LR
    A[User] --> B[App context]
    B --> C[Source permission]
    C -->|Allowed| D[Read / action]
    C -->|Rejected| E[Clear message]
```

## 2. Publishing content

A technician can propose content, but only review roles can publish it.

## 3. Deletion

- confirmation required;
- logging recommended;
- prefer deactivation/archiving for critical reference data.

## 4. Documents

A link displayed in the app must not bypass library permissions.

## 5. Feedback

Feedback can be visible in aggregate to management while limiting exposure of individual comments according to business need.
