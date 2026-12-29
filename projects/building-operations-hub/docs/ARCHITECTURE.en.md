# Target architecture: Building Operations Hub

[🇫🇷 Français](./ARCHITECTURE.md) · 🇬🇧 English

[← Project](../README.en.md) · [Documentation](./README.en.md)

> The target architecture is intentionally **application-centred**, with minimal automation.

```mermaid
flowchart TB
    U[Technician / lead / manager]
    --> APP[Power Apps Canvas]

    APP --> L1[(Sites / Buildings / Zones)]
    APP --> L2[(Equipment / Contacts)]
    APP --> L3[(Interventions / Feedback)]
    APP --> LIB[(Procedures / Media)]

    APP --> A1[Minimal target automation]

    A1 --> REVIEW[Content proposal review]
    A1 --> NOTIF[Optional notification]

    L3 --> BI[Optional Power BI]
```

## 1. What Power Apps owns

- hierarchical navigation;
- search;
- filters;
- context selection;
- procedure reading;
- contacts;
- proposal form;
- feedback;
- UX roles;
- messages and errors;
- responsive.

## 2. What SharePoint owns

- reference data;
- site/building/zone/equipment relationships;
- metadata;
- documents;
- contacts;
- interventions;
- feedback;
- proposals.

## 3. Minimal target automation

Two automations are enough for the target design:

### A. ReviewContentProposal
- triggered when a proposal is submitted;
- notifies the technical lead;
- records the decision and comment;
- sets the content to Published if approved.

### B. NotifyCriticalFeedback (optional)
- used only when a very low rating needs an alert;
- never blocks saving the feedback.

Everything else should remain in Power Apps + SharePoint to avoid turning a field application into an unnecessarily complex architecture.

## 4. Target performance

- filter by context before displaying;
- avoid global Refresh calls;
- load contacts/procedures on demand;
- keep user selections;
- keep only useful data in local collections.
