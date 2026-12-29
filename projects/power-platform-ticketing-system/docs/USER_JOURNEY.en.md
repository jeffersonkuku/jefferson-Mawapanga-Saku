# User Journeys

[🇫🇷 Français](./USER_JOURNEY.md) · 🇬🇧 English

[← Project](../README.en.md) · [📚 Index](./README.en.md) · [Delegation](./DELEGATION_SYSTEM.en.md)

## 👤 Requester

```mermaid
flowchart LR
    A[Create] --> B[Fill]
    B --> C[Documents]
    C --> D[Review]
    D --> E[Submit]
    E --> F[Follow]
```

The requester follows a guided journey without needing to understand internal organisation.

## 🧑‍🔧 Operational team

```mermaid
flowchart LR
    A[Service queue] --> B[Review]
    B --> C[Own]
    C --> D[Process]
    D --> E[Commentaires / docs / mails]
    E --> F[Status]
    F --> G[Close]
```

## 🛠️ Administration

Administrators manage teams, access, delegations, routing, notification settings and administration history.

## 📝 Drafts

A draft is unfinished work and stays out of the operational queue until final submission.

## 🔁 Absence & delegation

When a user is unavailable, delegation adds **temporary context** without replacing permanent roles.

```mermaid
flowchart LR
    A[Absence] --> B[Temporary delegation]
    B --> C[Period + scope]
    C --> D[Effective context]
    D --> E[Actions / visibility]
    E --> F[Expiry]
```

**[→ See all delegation rules](./DELEGATION_SYSTEM.en.md)**
