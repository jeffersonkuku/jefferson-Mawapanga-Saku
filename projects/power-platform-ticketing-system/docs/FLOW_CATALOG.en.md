# Full Automation Catalogue

[🇫🇷 Français](./FLOW_CATALOG.md) · 🇬🇧 English

[← Project](../README.en.md) · [📚 Index](./README.en.md) · [Architecture](./ARCHITECTURE.en.md) · [User journey](./USER_JOURNEY.en.md) · [Delegation](./DELEGATION_SYSTEM.en.md)

> This page describes the project’s **27 Power Automate flows**, their role, logical order, functional dependencies and what happens if one of them stops working.

---

# 1. How to read dependencies

The public portfolio does not expose the complete internal expressions or every `Run a child flow` call. To avoid inventing implementation details, dependencies are classified into three levels.

| Type | Meaning |
|---|---|
| **Business sequence** | Flow A’s result is required for business step B |
| **Data/config dependency** | The flow reads data or configuration maintained elsewhere |
| **Standalone** | The flow belongs to the same solution but can operate independently |

---

# 2. Global map of the 27 flows

```mermaid
flowchart TB

    subgraph TICKET[Ticket lifecycle]
      F1[PA_BrouillonsTicket_V1]
      F2[PA_InitialiserTransmissionTicket]
      F3[PA_MoteurRoutageTickets]
      F4[PA_ActionsTicket]
      F5[PA_KPITicketsService_V1]
    end

    subgraph DOCS[Documents]
      D1[PA_DocumentStaging_V1]
      D2[PA_DocumentsListerStaging_V1]
      D3[PA_DocumentsSupprimerPieceStaging_V1]
      D4[PA_DocumentsTicket_V2]
      D5[PA_MaintenanceDocuments]
    end

    subgraph MAIL[Outlook / notifications]
      M1[PA_Outlook_RechercherMessages_V1]
      M2[PA_RattacherConversationOutlook]
      M3[PA_SynchroniserConversationsOutlook]
      M4[PA_Mail_DetecterNouveauxDocuments]
      M5[PA_Mail_GererAffectation]
      M6[PA_Mail_EnvoyerNotifications]
      M7[PA_Mail_CreerNotificationsHistorique]
      M8[PA_Mail_NotifierAjoutCopie]
      M9[PA_AjouterCopiesTicket_V2]
    end

    subgraph ADMIN[Administration / access]
      A1[PA_AdministrationParametres_V1]
      A2[PA_AdministrationAccesEquipes_V1]
      A3[PA_AdministrationNotifications_V1]
      A4[PA_AdministrationReglesRoutage_V1]
      A5[PA_ProfilAbsencesDelegations_V1]
      A6[PA_FavorisNavigateurSharePoint_V1]
      A7[PA_Graph_NavigateurSharePoint_V2]
      A8[PA_ArchivageRetentionTickets]
    end

    F1 --> F2
    D1 --> F2
    F2 --> F3
    F2 --> D4
    F3 --> M5
    F4 --> M5
    F4 --> M6
    M9 --> M8
    M1 --> M2
    M2 --> M3
    M3 --> M4
    A7 --> A6

    A4 -. routing rules .-> F3
    A3 -. notification rules .-> M6
    A2 -. droits / team access .-> F4
    A5 -. contexte utilisateur / user context .-> F4
    F2 -. ticket created .-> F5
    F4 -. status updates .-> F5
    D4 -. ticket documents .-> D5
    A8 -. closed tickets .-> F4
```

---

# 3. Complete request journey

```mermaid
flowchart LR
    A[Creation in Power Apps]
    --> B[PA_BrouillonsTicket_V1]
    --> C[PA_DocumentStaging_V1<br/>if documents]
    --> D[PA_InitialiserTransmissionTicket]
    --> E[PA_MoteurRoutageTickets]
    --> F[Target team]
    --> G[PA_Mail_GererAffectation]
    --> H[PA_ActionsTicket]
    --> I[Notifications / history]
    --> J[Closure]
    --> K[PA_ArchivageRetentionTickets]
```

This journey does not necessarily mean direct flow-to-flow calls. It represents the business order in which one step’s data is used by the next.

---

# 4. Ticket lifecycle flows

## 4.1 PA_BrouillonsTicket_V1

**Role**  
Manages a draft before final submission: creation, save, resume and deletion according to the application journey.

**Business entry point**  
Used from the creation journey when a user saves or resumes a draft.

**Inputs**
- user context
- request type
- form values
- draft identifier when available

**Writes**  
Draft data and preparation state.

**Dependencies**
- **Data/config:** user profile and access rules available in the app.
- **Downstream:** `PA_InitialiserTransmissionTicket` needs the final draft data when it is submitted.
- **Documents:** `PA_DocumentStaging_V1` can run while the ticket is still a draft.

**Flows that depend on it**
- `PA_InitialiserTransmissionTicket`

**Failure impact**  
Users can no longer reliably save/resume drafts, but already submitted tickets remain independent.

---

## 4.2 PA_InitialiserTransmissionTicket

**Role**  
Turns user preparation into a **real submitted ticket**. This is the boundary between draft and operational request.

**Business entry point**  
Final confirmation on the review screen.

**Inputs**
- draft data
- requester
- request type
- staged documents if any

**Writes**
- operational ticket
- final identifier
- initial status
- routing context

**Dependencies**
- **Upstream:** `PA_BrouillonsTicket_V1`
- **Upstream documents:** `PA_DocumentStaging_V1`
- **Downstream:** `PA_MoteurRoutageTickets`
- **Downstream documents:** `PA_DocumentsTicket_V2`

**Dependent flows**
- `PA_MoteurRoutageTickets`
- `PA_DocumentsTicket_V2`
- `PA_KPITicketsService_V1` starts to see the ticket once it is created

**Failure impact**  
The ticket does not enter the operational process. A draft may exist, but no true submission occurs.

---

## 4.3 PA_MoteurRoutageTickets

**Role**  
Determines the target team or scope using routing rules.

**Inputs**
- submitted ticket
- request type
- service/department/context
- active routing rules

**Reads**
- `PA_AdministrationReglesRoutage_V1` manages the rules used by this engine

**Writes**
- target team
- initial assignment data
- routing result

**Dependencies**
- **Upstream:** `PA_InitialiserTransmissionTicket`
- **Configuration:** `PA_AdministrationReglesRoutage_V1`
- **Downstream:** `PA_Mail_GererAffectation`
- **Downstream KPIs:** `PA_KPITicketsService_V1`

**Failure impact**  
The ticket may exist but remain without the correct target team. This is a critical process point.

---

## 4.4 PA_ActionsTicket

**Role**  
Centralises business actions on an existing ticket: ownership, reassignment, status changes and other controlled lifecycle mutations.

**Inputs**
- ticket
- current user
- requested action
- comment or related context

**Data/config dependencies**
- `PA_AdministrationAccesEquipes_V1` for the team access context
- `PA_ProfilAbsencesDelegations_V1` when an absence/delegation affects the user context
- general settings depending on action

**Downstream**
- `PA_Mail_GererAffectation` on assignment/reassignment
- `PA_Mail_EnvoyerNotifications` for events that trigger a notification
- `PA_KPITicketsService_V1` then reads the new statuses

**Failure impact**  
Tickets still exist, but teams can no longer reliably progress their operational state.

---

## 4.5 PA_KPITicketsService_V1

**Role**  
Produces or aggregates indicators for statistics/service views: workload, status, backlog, urgency and ownership.

**Reads**
- submitted tickets
- statuses
- teams
- dates
- urgency / priority

**Dependencies**
- **No mandatory call dependency** on the other flows.
- **Data dependency:** KPI quality depends on the data written by `PA_InitialiserTransmissionTicket`, `PA_MoteurRoutageTickets` and `PA_ActionsTicket`.

**Failure impact**  
The ticket process can continue, but statistics become unavailable or stale.

---

# 5. Document flows

## 5.1 PA_DocumentStaging_V1

**Role**  
Temporarily stores documents during creation before the final ticket exists.

**Why it exists**  
Adding a document must not create or submit a ticket.

**Dependencies**
- works with `PA_BrouillonsTicket_V1`
- prepares the data `PA_DocumentsTicket_V2` will use after submission

**Failure impact**  
Creation can continue without documents, but attachment staging is no longer reliable.

---

## 5.2 PA_DocumentsListerStaging_V1

**Role**  
Returns the list of pre-submission staged documents to Power Apps.

**Dependencies**
- depends on the documents created by `PA_DocumentStaging_V1`
- independent of the routing cycle

**Failure impact**  
Files may still exist in staging but no longer display correctly in the app.

---

## 5.3 PA_DocumentsSupprimerPieceStaging_V1

**Role**  
Removes an item from staging before submission.

**Dependencies**
- acts on the items created by `PA_DocumentStaging_V1`
- the app must refresh/reload the list through `PA_DocumentsListerStaging_V1`

**Failure impact**  
The user may be able to add but no longer reliably remove an attachment before submission.

---

## 5.4 PA_DocumentsTicket_V2

**Role**  
Manages documents once the final ticket exists: attachment, staging transfer and ticket-related document operations.

**Dependencies**
- **Upstream:** `PA_InitialiserTransmissionTicket`, to get the final ticket
- **Upstream documents:** `PA_DocumentStaging_V1`
- **Downstream maintenance:** `PA_MaintenanceDocuments`

**Failure impact**  
The ticket may be created, but prepared attachments may not be transferred/linked correctly.

---

## 5.5 PA_MaintenanceDocuments

**Role**  
Handles document maintenance operations: consistency, cleanup or repair of document links/files according to project rules.

**Dependencies**
- reads the documents already managed by `PA_DocumentsTicket_V2`
- independent of instant ticket creation

**Failure impact**  
Daily operations can continue, but document anomalies are no longer automatically maintained.

---

# 6. Outlook, copies and notifications

## 6.1 PA_Outlook_RechercherMessages_V1

**Role**  
Searches Outlook messages that a user wants to link to a ticket.

**Dependencies**
- standalone until the user makes a choice
- **Downstream:** `PA_RattacherConversationOutlook`

**Failure impact**  
Users can no longer easily search messages from the application.

---

## 6.2 PA_RattacherConversationOutlook

**Role**  
Starting from a selected message, links/archives the business conversation with the ticket.

**Upstream**
- `PA_Outlook_RechercherMessages_V1`

**Downstream**
- `PA_SynchroniserConversationsOutlook`
- documents/attachments can then be picked up by the document subsystem

**Failure impact**  
Outlook search may still work, but linking the conversation to the ticket no longer works.

---

## 6.3 PA_SynchroniserConversationsOutlook

**Role**  
Updates an already linked conversation so new messages remain visible in the ticket archive.

**Upstream**
- conversation already created by `PA_RattacherConversationOutlook`

**Downstream**
- `PA_Mail_DetecterNouveauxDocuments`

**Failure impact**  
The initial conversation remains archived, but new messages are no longer automatically synchronised.

---

## 6.4 PA_Mail_DetecterNouveauxDocuments

**Role**  
Detects new attachments/documents appearing in monitored conversations so they can be handled in the ticket/document subsystem.

**Dependencies**
- `PA_SynchroniserConversationsOutlook`
- document subsystem, depending on the business rule

**Failure impact**  
New messages may still synchronise, but new attachments are no longer automatically detected.

---

## 6.5 PA_Mail_GererAffectation

**Role**  
Handles the messaging side of assignment or reassignment.

**Upstream**
- `PA_MoteurRoutageTickets` for the initial assignment
- `PA_ActionsTicket` for later reassignments

**Downstream**
- can use `PA_Mail_EnvoyerNotifications` as the logical delivery layer
- history through `PA_Mail_CreerNotificationsHistorique`

**Failure impact**  
The business assignment may still be recorded, but related communication may not be sent.

---

## 6.6 PA_Mail_EnvoyerNotifications

**Role**  
Centralises business notification delivery when the project needs to inform a requester, team or owner.

**Configuration**
- `PA_AdministrationNotifications_V1`

**Event sources**
- `PA_ActionsTicket`
- assignments/reassignments
- documented ticket lifecycle events

**Downstream**
- `PA_Mail_CreerNotificationsHistorique`

**Failure impact**  
Data may continue to change, but users no longer receive expected notifications.

---

## 6.7 PA_Mail_CreerNotificationsHistorique

**Role**  
Keeps a trace of notifications: event, recipient and context useful for monitoring.

**Dependencies**
- logically downstream of `PA_Mail_EnvoyerNotifications`
- can also receive specific assignment/copy events

**Failure impact**  
E-mails may still be sent, but notification traceability becomes incomplete.

---

## 6.8 PA_Mail_NotifierAjoutCopie

**Role**  
Notifies a person when they are added as a copy/CC on a ticket.

**Upstream**
- `PA_AjouterCopiesTicket_V2`

**Failure impact**  
A person may still be stored as a copy/CC without receiving the related notification.

---

## 6.9 PA_AjouterCopiesTicket_V2

**Role**  
Adds or updates people copied on a ticket.

**Downstream**
- `PA_Mail_NotifierAjoutCopie`

**Data dependencies**
- existing ticket
- M365 identity of the selected person

**Failure impact**  
Adding copied users from the application no longer works reliably.

---

# 7. Administration, access and configuration

## 7.1 PA_AdministrationParametres_V1

**Role**  
Manages general settings used by the application and some flows.

**Dependency type**
- configuration provider
- not necessarily called directly by every consuming flow

**Failure impact**  
Settings become difficult to maintain from the administration interface.

---

## 7.2 PA_AdministrationAccesEquipes_V1

**Role**  
Manages user ↔ team ↔ access relationships needed by views and business actions.

**Functional consumers**
- Power Apps
- `PA_ActionsTicket`
- service ticket logic
- administration

**Failure impact**  
Team-access management becomes inconsistent or impossible to maintain.

---

## 7.3 PA_AdministrationNotifications_V1

**Role**  
Manages rules/settings controlling which notifications are enabled.

**Main consumer**
- `PA_Mail_EnvoyerNotifications`

**Failure impact**  
Notification settings can no longer be maintained reliably.

---

## 7.4 PA_AdministrationReglesRoutage_V1

**Role**  
Manages rules used to decide which team should receive which request.

**Main consumer**
- `PA_MoteurRoutageTickets`

**Critical dependency**
```mermaid
flowchart LR
    A[PA_AdministrationReglesRoutage_V1]
    -. rules .->
    B[PA_MoteurRoutageTickets]
    --> C[Target team]
```

**Failure impact**  
Existing stored rules may still be readable, but administration of those rules becomes unavailable.

---

## 7.5 PA_ProfilAbsencesDelegations_V1

**[→ Complete delegation-system documentation](./DELEGATION_SYSTEM.en.md)**

**Role**  
Manages profile information, absences and temporary delegations.

**Why it is separate**  
A delegation is temporary and should keep a period and trace; it should not become a permanent role change.

**Functional consumers**
- Power Apps
- user context of `PA_ActionsTicket`
- access and visibility logic

**Dependency**
```mermaid
flowchart LR
    A[Absence / delegation]
    --> B[PA_ProfilAbsencesDelegations_V1]
    --> C[Temporary user context]
    --> D[Actions / visibility]
```

**Failure impact**  
Permanent rights are not necessarily lost, but temporary replacement is no longer managed correctly.

---

## 7.6 PA_FavorisNavigateurSharePoint_V1

**Role**  
Adds and removes favourites in the SharePoint document navigator.

**Functional upstream**
- `PA_Graph_NavigateurSharePoint_V2` provides the context of the browsed file/folder

**Failure impact**  
The navigator can continue working, but favourites are no longer persisted reliably.

---

## 7.7 PA_Graph_NavigateurSharePoint_V2

**Role**  
Acts as the document-navigation engine: sites, folders, files, search, pagination, parent navigation and opening.

**Downstream**
- `PA_FavorisNavigateurSharePoint_V1` to keep favourites

**Independence**
This flow is largely independent from the ticket lifecycle and can be used as a cross-cutting document component.

**Failure impact**  
The integrated SharePoint navigator becomes unavailable.

---

## 7.8 PA_ArchivageRetentionTickets

**Role**  
Handles ticket archiving/retention according to age, status or retention rules.

**Inputs**
- closed tickets
- dates
- retention rules

**Dependencies**
- **Data:** statuses produced by the ticket lifecycle
- **No real-time dependency** needed to create/process a ticket

**Failure impact**  
Daily operations continue, but archiving/retention is no longer automated.

---

# 8. Main dependencies by flow

| Flow | Depends on | Feeds |
|---|---|---|
| PA_BrouillonsTicket_V1 | Power Apps context | PA_InitialiserTransmissionTicket |
| PA_InitialiserTransmissionTicket | Draft + document staging | Routing + ticket documents + KPIs |
| PA_MoteurRoutageTickets | Submitted ticket + routing rules | Assignment + KPIs |
| PA_ActionsTicket | Ticket + team access + delegation | Notifications + assignment + KPIs |
| PA_KPITicketsService_V1 | Ticket/status data | Dashboards/statistics |
| PA_DocumentStaging_V1 | Creation/draft | DocumentsTicket_V2 |
| PA_DocumentsListerStaging_V1 | DocumentStaging | Power Apps |
| PA_DocumentsSupprimerPieceStaging_V1 | DocumentStaging | Updated staging list |
| PA_DocumentsTicket_V2 | Final ticket + staging | MaintenanceDocuments |
| PA_MaintenanceDocuments | Ticket documents | Document consistency |
| PA_Outlook_RechercherMessages_V1 | Outlook | RattacherConversationOutlook |
| PA_RattacherConversationOutlook | Outlook search + ticket | SynchroniserConversationsOutlook |
| PA_SynchroniserConversationsOutlook | Linked conversation | DetecterNouveauxDocuments |
| PA_Mail_DetecterNouveauxDocuments | Synchronised conversation | Document subsystem |
| PA_Mail_GererAffectation | Routing / ActionsTicket | Notifications / history |
| PA_Mail_EnvoyerNotifications | Events + notification config | Notification history |
| PA_Mail_CreerNotificationsHistorique | Notifications | Notification audit |
| PA_Mail_NotifierAjoutCopie | AjouterCopiesTicket | Copied user |
| PA_AjouterCopiesTicket_V2 | Ticket + M365 identity | NotifierAjoutCopie |
| PA_AdministrationParametres_V1 | Administration | App + consuming flows |
| PA_AdministrationAccesEquipes_V1 | Administration | ActionsTicket + team views |
| PA_AdministrationNotifications_V1 | Administration | EnvoyerNotifications |
| PA_AdministrationReglesRoutage_V1 | Administration | MoteurRoutageTickets |
| PA_ProfilAbsencesDelegations_V1 | User profile | Temporary actions/visibility |
| PA_FavorisNavigateurSharePoint_V1 | SharePoint browser | User favourites |
| PA_Graph_NavigateurSharePoint_V2 | Microsoft Graph / SharePoint | Power Apps + favourites |
| PA_ArchivageRetentionTickets | Closed tickets + retention rules | Archiving / retention |

---

# 9. Critical paths

## Ticket submission

```mermaid
flowchart LR
    A[PA_BrouillonsTicket_V1]
    --> B[PA_InitialiserTransmissionTicket]
    --> C[PA_MoteurRoutageTickets]
    --> D[PA_Mail_GererAffectation]
```

If one of these flows fails, creation may appear successful to the user while the ticket may not reach the operational queue correctly.

## Documents

```mermaid
flowchart LR
    A[PA_DocumentStaging_V1]
    --> B[PA_InitialiserTransmissionTicket]
    --> C[PA_DocumentsTicket_V2]
    --> D[PA_MaintenanceDocuments]
```

## Outlook

```mermaid
flowchart LR
    A[PA_Outlook_RechercherMessages_V1]
    --> B[PA_RattacherConversationOutlook]
    --> C[PA_SynchroniserConversationsOutlook]
    --> D[PA_Mail_DetecterNouveauxDocuments]
```

## CC

```mermaid
flowchart LR
    A[PA_AjouterCopiesTicket_V2]
    --> B[PA_Mail_NotifierAjoutCopie]
    --> C[PA_Mail_CreerNotificationsHistorique]
```

## Administration → runtime

```mermaid
flowchart LR
    A[PA_AdministrationReglesRoutage_V1]
    -. configuration .->
    B[PA_MoteurRoutageTickets]

    C[PA_AdministrationNotifications_V1]
    -. configuration .->
    D[PA_Mail_EnvoyerNotifications]

    E[PA_AdministrationAccesEquipes_V1]
    -. configuration .->
    F[PA_ActionsTicket]

    G[PA_ProfilAbsencesDelegations_V1]
    -. contexte temporaire .->
    F
```

---

# 10. Summary for a full project reviewer

The project is not made of 27 unrelated flows. It is organised around **four subsystems**:

1. **Ticket lifecycle**  
   creates, routes and progresses the request.

2. **Documents**  
   separates pre-submission staging from final ticket documents.

3. **Outlook & notifications**  
   links conversations, synchronises exchanges and informs relevant users.

4. **Administration & access**  
   provides routing, access, notification, delegation, document-navigation and retention rules.

The central object remains the **ticket**: flows do not replace the application; they secure, automate and trace operations that should not rely only on the Power Apps client.

---

> **Transparency note:** this documentation describes the functional architecture and dependencies suitable for the public portfolio. Internal expressions, list identifiers, connections, secrets and production parameters remain intentionally unpublished.
