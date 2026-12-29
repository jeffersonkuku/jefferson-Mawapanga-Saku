# Technician guide (Building Operations Hub)

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← Portfolio](../../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#hub) · [📚 Complete documentation](./docs/README.en.md)

> A field application that guides a technician from the site to the right procedure, contact or reusable lesson learned.

<img src="./assets/apercu.gif" alt="The app in motion" width="100%">

*The screens shown below are in French.*

## ⚡ Understand in 30 seconds

**Problem:** procedures, equipment information, contacts and field knowledge are scattered and difficult to find quickly during an intervention.

**Solution:** organise the application exactly like the field environment: **Site → Building → Zone → Equipment → Action**.

**Result:** the technician does not need to know where files are stored; they simply follow the real intervention context.

```mermaid
flowchart LR
    A[Site] --> B[Building]
    B --> C[Zone]
    C --> D[Equipment]
    D --> E[Action]
    E --> F[Procedure / contact / lesson learned]
```

# Full image-by-image walkthrough

## 1. Operations hub

<a href="./assets/01-home.png"><img src="./assets/01-home.png" alt="Operations hub" width="100%"></a>

The home page groups the main field use cases: on-call assistance, post-intervention feedback and technical contacts. The user starts from a business need, not from a SharePoint folder or library.

## 2. Site selection

<a href="./assets/02-sites.png"><img src="./assets/02-sites.png" alt="Site selection" width="100%"></a>

The technician first selects the relevant site. This becomes the navigation context and avoids showing equipment unrelated to the intervention.

## 3. Building selection

<a href="./assets/03-buildings.png"><img src="./assets/03-buildings.png" alt="Building selection" width="100%"></a>

The building narrows the context without losing the selected site. The app mirrors the real physical hierarchy instead of forcing the user to know the data structure.

## 4. Floor or technical zone

<a href="./assets/04-floors.png"><img src="./assets/04-floors.png" alt="Floor / technical zone" width="100%"></a>

The journey then moves down to the floor or technical zone. This progressively narrows the information to the useful scope.

## 5. Equipment library

<a href="./assets/05-equipment-library.png"><img src="./assets/05-equipment-library.png" alt="Equipment library" width="100%"></a>

The library lets the technician search or filter equipment within the selected context. Equipment is found from the field context rather than from a file name.

## 6. Equipment action hub

<a href="./assets/06-equipment-detail.png"><img src="./assets/06-equipment-detail.png" alt="Equipment action hub" width="100%"></a>

Once the equipment is opened, the user chooses what is needed: start, stop, configuration, troubleshooting/lessons learned or another tutorial. The equipment becomes the starting point for all related knowledge.

```mermaid
flowchart LR
    A[Equipment] --> B[Start]
    A --> C[Stop]
    A --> D[Configuration]
    A --> E[Troubleshooting]
    A --> F[Other tutorials]
```
## 7. Start and commissioning procedure

<a href="./assets/07-start-tutorial.png"><img src="./assets/07-start-tutorial.png" alt="Start / commissioning procedure" width="100%"></a>

The procedure is directly linked to the selected equipment and action. The technician does not need to search a generic document for the correct section.

## 8. Configuration library

<a href="./assets/08-configuration.png"><img src="./assets/08-configuration.png" alt="Configuration library" width="100%"></a>

Several configuration tutorials can coexist for the same equipment. They remain independently searchable to cover different use cases.

## 9. Troubleshooting & lessons learned

<a href="./assets/09-troubleshooting.png"><img src="./assets/09-troubleshooting.png" alt="Troubleshooting & lessons learned" width="100%"></a>

Solutions found in the field can be structured as reusable knowledge. The goal is to avoid keeping troubleshooting only in an e-mail, notebook or one technician’s memory.

## 10. Technical contact directory

<a href="./assets/10-contacts.png"><img src="./assets/10-contacts.png" alt="Technical contact directory" width="100%"></a>

The directory helps users quickly find the right company, service, phone number or e-mail address for the technical context.

## 11. Intervention reference

<a href="./assets/11-barometry-reference.png"><img src="./assets/11-barometry-reference.png" alt="Intervention reference" width="100%"></a>

Before leaving feedback, the user links it to an intervention. This keeps useful reporting context instead of creating an isolated rating.

## 12. Technical-content proposal

<a href="./assets/12-content-proposal.png"><img src="./assets/12-content-proposal.png" alt="Technical-content proposal" width="100%"></a>

A user can propose new knowledge without publishing it directly. The proposal enters a validation process to protect the quality of the knowledge base.

```mermaid
flowchart LR
    A[Field proposal] --> B[Scope / rights check]
    B --> C[Review]
    C -->|Approved| D[Publication]
    C -->|Rejected| E[Return / archive]
    D --> F[Audit]
```
## 13. Post-intervention feedback

<a href="./assets/13-barometry-rating.png"><img src="./assets/13-barometry-rating.png" alt="Post-intervention feedback" width="100%"></a>

A simple rating captures feedback immediately after the intervention. This data can then support performance analysis and service improvement.

---

# 🔄 Overall business flow

```mermaid
flowchart TB
    A[Field need] --> B[Choose physical context]
    B --> C[Identify equipment]
    C --> D{Need?}
    D --> E[Procedure]
    D --> F[Troubleshooting]
    D --> G[Contact]
    E --> H[Intervention]
    F --> H
    G --> H
    H --> I[Feedback / new knowledge]
    I --> J[Approval if published]
    J --> K[Reusable by team]
```

# 🧩 Target application architecture

```mermaid
flowchart TB
    U[Technician / lead / manager] --> APP[Power Apps Canvas]

    APP --> REF[(Sites / Buildings / Zones)]
    APP --> EQ[(Equipment / Contacts)]
    APP --> LIB[(Procedures / Media)]
    APP --> INT[(Interventions / Feedback)]

    APP --> AUTO[Minimal target automation]
    AUTO --> REVIEW[Proposal review]
    AUTO --> NOTIF[Optional notification]
```

**Power Apps** owns most of the product: navigation, physical context, search, forms, UX roles, messages, responsive behaviour and state.

**SharePoint** acts as the reference store for sites, buildings, zones, equipment, contacts, procedures, interventions, feedback and proposals.

**Power Automate** is intentionally limited to a few useful target processes, mainly content-proposal approval and optionally critical notifications.

> **Transparency:** this section describes the simulated target design where automation was not delivered in the public package.

# 🛡️ Security & approval

UI properties such as `Visible` or `DisplayMode` are UX controls, not the only security boundary. Sensitive actions should be validated at the source or flow layer.

```mermaid
flowchart LR
    A[User action] --> B[Check identity / scope]
    B -->|Allowed| C[Controlled action]
    B -->|Rejected| D[Blocked]
    C --> E[Audit]
```

# 📱 Responsive design

The journey is designed for desktop, tablet and mobile so navigation remains usable in the field.

# 📚 Complete application documentation

| Link | What you will find |
|---|---|
| **[Documentation index](./docs/README.en.md)** | all project documentation links |
| **[Full application catalogue](./docs/APPLICATION_CATALOG.en.md)** | screens, navigation, states, dependencies, search, responsive |
| **[User journeys](./docs/USER_JOURNEY.en.md)** | technician, technical lead, manager, administrator |
| **[Target data model](./docs/DATA_MODEL.en.md)** | sites, buildings, zones, equipment, content, contacts, feedback |
| **[Roles & application messages](./docs/ROLES_AND_MESSAGES.en.md)** | roles, UX access, loading/success/error messages |
| **[Target architecture](./docs/ARCHITECTURE.en.md)** | Power Apps + SharePoint + minimal simulated automation |
| **[Security & approvals](./docs/SECURITY_AND_APPROVALS.en.md)** | permissions, content publishing, deletion, documents |

---

This public case study is sanitised: production packages, tenant identifiers, confidential data, real contacts and connection details are not published.
