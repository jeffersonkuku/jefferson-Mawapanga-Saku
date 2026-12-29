# Full Application Catalogue

[🇫🇷 Français](./APPLICATION_CATALOG.md) · 🇬🇧 English

[← Project](../README.en.md) · [Documentation](./README.en.md)

> This page describes **how Building Operations Hub was intended to work as a complete product**, primarily on the Power Apps side.

## 1. Overall structure

```mermaid
flowchart TB
    HOME[Home]
    HOME --> SITES[Sites]
    SITES --> BUILD[Buildings]
    BUILD --> ZONES[Zones]
    ZONES --> EQUIP[Equipment]
    EQUIP --> ACTIONS[Equipment actions]
    ACTIONS --> PROC[Procedures]
    ACTIONS --> CONF[Configuration]
    ACTIONS --> TROUBLE[Troubleshooting / REX]
    HOME --> CONTACTS[Contacts]
    HOME --> FEEDBACK[Feedback]
    HOME --> PROPOSAL[Content proposal]
```

## 2. Navigation state

The app keeps navigation context so users do not have to reselect the same information on every screen.

### Target state
- `SelectedSite`
- `SelectedBuilding`
- `SelectedZone`
- `SelectedEquipment`
- `SelectedAction`
- `SearchText`
- `CurrentUserRole`
- `IsLoading`
- `LastError`

```mermaid
flowchart LR
    A[SelectedSite] --> B[SelectedBuilding]
    B --> C[SelectedZone]
    C --> D[SelectedEquipment]
    D --> E[SelectedAction]
```

## 3. Home

**Goal**  
Give immediate access to four field needs: inspect equipment, find a contact, report/propose information, leave feedback.

**Shows**
- business shortcuts;
- recent activity if available;
- user context;
- loading state.

**Navigation**
- Equipment → Sites
- Contact → Contacts
- Proposal → Content proposal
- Feedback → Feedback

## 4. Sites screen

**Input:** user coming from Home.  
**Reads:** Sites table.  
**Filters:** text search, active status, user scope if needed.

**Output**: `SelectedSite`.

**Empty state**  
“No site is available for your scope.”

## 5. Buildings screen

**Depends on**: `SelectedSite`.  
**Reads:** Buildings filtered by SiteId.  
**Output**: `SelectedBuilding`.

Back navigation keeps the selected site.

## 6. Zones screen

**Depends on:** Site + Building.  
**Reads:** Zones filtered by BuildingId.  
**Output:** `SelectedZone`.

If a building has no useful intermediate level, the target design can allow direct navigation to equipment.

## 7. Equipment library

**Depends on:** Site/Building/Zone.  
**Features**
- search by name/reference;
- family/type filter;
- active/inactive filter;
- open the detail;
- reset search;
- explicit empty result.

**Output:** `SelectedEquipment`.

```mermaid
flowchart LR
    A[Physical context] --> B[Equipment filter]
    B --> C[User search]
    C --> D[Result list]
    D --> E[SelectedEquipment]
```

## 8. Equipment detail

This screen is the **knowledge hub**.

### Target actions
- Start
- Stop
- Configuration
- Troubleshooting
- Lessons learned
- Other tutorials
- Related contacts

**Depends on:** `SelectedEquipment`.  
**Output:** `SelectedAction`.

## 9. Procedure viewer

**Input:** equipment + action.  
**Reads:** TechnicalContent.  
**Shows**
- title;
- version;
- type;
- content;
- media/document;
- last update date;
- approval/publication.

**Messages**
- content unavailable;
- version replaced;
- document not accessible;
- no published procedure.

## 10. Configuration

Several configuration guides can be linked to the same equipment. Users can search by title or category and open the relevant one.

## 11. Troubleshooting and lessons learned

**Goal**
- build knowledge from incidents;
- find a solution already used;
- filter by symptom/type;
- separate published content from pending proposals.

```mermaid
flowchart LR
    A[Symptom] --> B[Search lessons learned]
    B --> C{Found?}
    C -->|Yes| D[Apply]
    C -->|No| E[Propose content]
```

## 12. Technical contacts

**Filters**
- site;
- building;
- trade/specialty;
- company;
- search by name.

**Actions**
- call;
- e-mail;
- copy contact details;
- see the context.

**Empty message**
“No technical contact matches these filters.”

## 13. Intervention reference

Before feedback or lessons learned, users can select an intervention so the response has usable context.

## 14. Content proposal

### Target form
- site;
- equipment;
- content type;
- title;
- description;
- attachment/document;
- comment;
- author.

### Statuses
```mermaid
flowchart LR
    A[Local draft] --> B[Submitted]
    B --> C[In review]
    C -->|Approved| D[Published]
    C -->|Rejected| E[Rejected + comment]
```

A small target automation can notify a reviewer and record the decision. The core of the project remains the application and its knowledge base.

## 15. Feedback and ratings

**Inputs**
- intervention;
- site;
- rating;
- optional comment.

**Output**
- Feedback record;
- user confirmation.

**Success message**
“Thank you, your feedback has been recorded.”

## 16. Target global search

A global search can aggregate equipment, procedures and contacts while preserving selected context.

```mermaid
flowchart LR
    A[Search text]
    --> B[Equipment]
    A --> C[TechnicalContent]
    A --> D[Contacts]
    B --> E[Grouped results]
    C --> E
    D --> E
```

## 17. Loading & errors

### Loading state
- light overlay;
- duplicate actions disabled;
- short text;
- timeout handled.

### Errors
- network;
- access denied;
- content deleted;
- data not found;
- save failed.

Errors should be understandable without exposing raw technical details to technicians.

## 18. Responsive behaviour

| Device | Target behaviour |
|---|---|
| Desktop | full navigation + grids |
| Tablet | condensed navigation + cards |
| Mobile portrait | vertical stack + touch buttons |
| Mobile landscape | two columns when possible |

## 19. Screen dependencies

```mermaid
flowchart TB
    HOME --> SITE
    SITE --> BUILD
    BUILD --> ZONE
    ZONE --> EQUIP
    EQUIP --> DETAIL
    DETAIL --> PROC
    DETAIL --> CONFIG
    DETAIL --> REX
    HOME --> CONTACT
    HOME --> FB
    HOME --> PROP
    REX --> PROP
    FB --> INTERV[Intervention reference]
    PROP --> EQUIP
```

## 20. What is simulated

This catalogue describes the **target solution** as if the application had been completed across its full functional scope. Screens and journeys are based on the presented project; server-side mechanisms not publicly delivered are explicitly treated as target design.
