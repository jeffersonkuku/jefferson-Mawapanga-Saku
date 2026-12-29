# User journeys: Building Operations Hub

[🇫🇷 Français](./USER_JOURNEY.md) · 🇬🇧 English

[← Documentation](./README.en.md)

## Technician

```mermaid
flowchart LR
    A[Home] --> B[Site]
    B --> C[Building]
    C --> D[Zone]
    D --> E[Equipment]
    E --> F[Action]
    F --> G[Procedure / lesson / contact]
    G --> H[Intervention]
    H --> I[Feedback / proposal]
```

## Technical lead

```mermaid
flowchart LR
    A[Proposal received]
    --> B[Review content]
    --> C{Approve?}
    C -->|Yes| D[Publish]
    C -->|No| E[Reject + comment]
```

## Manager

Managers review feedback, trends and contextual information without editing operational procedures.

## Administrator

Administrators maintain the reference data: sites, buildings, zones, equipment, contacts and app settings.

## Navigation principle

Users never “search SharePoint”. They simply answer field questions: where am I, which equipment, what do I need to do?
