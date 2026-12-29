# Absence & Delegation System

[🇫🇷 Français](./DELEGATION_SYSTEM.md) · 🇬🇧 English

[← Project](../README.en.md) · [Architecture](./ARCHITECTURE.en.md) · [Security](./SECURITY_GOVERNANCE.en.md) · [Flow catalogue](./FLOW_CATALOG.en.md)

> This page documents the complete temporary-delegation system: creation, period, scope, activation, use, expiry, audit and failure cases.

## 1. Why delegation exists

An absence should not block ticket processing, but it should not permanently change user roles or permissions either. Delegation is therefore treated as **temporary, traceable context**.

```mermaid
flowchart LR
    A[Primary user] --> B[Absence recorded]
    B --> C[Delegate]
    C --> D[Period + scope]
    D --> E[Temporary active context]
    E --> F[Automatic expiry]
    F --> G[Normal context restored]
```

## 2. Functional objects

| Item | Meaning |
|---|---|
| **Primary user** | person normally responsible or authorised |
| **Delegate** | person temporarily acting in the authorised scope |
| **Start date** | validity start |
| **End date** | validity end |
| **Scope** | where the delegation applies |
| **Status** | planned, active, expired, cancelled |
| **Audit trail** | who created/changed/cancelled the delegation |

## 3. Creating a delegation

```mermaid
flowchart LR
    A[Open profile / delegations]
    --> B[Choose delegate]
    --> C[Set period]
    --> D[Set scope]
    --> E[Validate rules]
    --> F[Save]
    --> G[Audit]
```

### Functional checks

- primary user and delegate must be resolvable in Microsoft 365;
- end date must be on or after start date;
- an expired delegation must not remain active;
- delegation must not turn temporary context into permanent permissions;
- cancellation should leave an audit trail instead of silently deleting history.

## 4. Activation

Delegation becomes active only when **the current date falls within the validity period**, the status allows use and the scope matches the requested action.

```mermaid
flowchart TD
    A[Requested action] --> B{Delegation exists?}
    B -->|No| C[Normal context]
    B -->|Yes| D{Active period?}
    D -->|No| C
    D -->|Yes| E{Scope matches?}
    E -->|No| C
    E -->|Yes| F[Delegated context]
```

## 5. How the app uses it

Power Apps resolves user context and relevant delegations when loading views or before a sensitive action. The goal is to adapt **visibility, scope and available actions**, not permanently copy the primary user’s permissions.

### Examples

- temporarily view tickets in a delegated scope;
- take ownership or reassign within the authorised scope;
- keep the real acting user identity in history;
- indicate that an action was performed under delegation when audited.

## 6. PA_ProfilAbsencesDelegations_V1

The documented **PA_ProfilAbsencesDelegations_V1** flow is the automation layer for profile/absence/delegation management.

```mermaid
flowchart LR
    APP[Power Apps] --> F[PA_ProfilAbsencesDelegations_V1]
    F --> DATA[(Profile / absence / delegation data)]
    DATA --> APP
    DATA -. temporary context .-> ACT[PA_ActionsTicket]
```

### Documented responsibilities

1. read profile context;
2. create or update absence/delegation;
3. return relevant delegations to the app;
4. keep period, status and user state consistent.

## 7. Delegation and security

> A delegation displayed in Power Apps is not enough to secure an action.

When an action changes critical data, context should be validated at the data/flow layer according to project rules.

```mermaid
flowchart LR
    A[User clicks]
    --> B[Delegation context in app]
    --> C[Sensitive-action validation]
    --> D{Allowed?}
    D -->|Yes| E[Mutation + audit]
    D -->|No| F[Explicit rejection]
```

## 8. Permission precedence

The recommended functional logic is: **permanent permissions first, temporary delegation as a limited extension**, never the reverse.

1. real identity  
2. permanent role  
3. permanent team(s)  
4. active compatible delegation  
5. action allowed in effective scope  

## 9. Expiry

```mermaid
flowchart LR
    A[Active delegation] --> B[End date reached]
    B --> C[Expired status]
    C --> D[Context removed]
    D --> E[Permanent rights only]
```

No manual cleanup should be required for normal work to continue after the end date.

## 10. Audit

The audit trail should make it possible to understand:

- who created it;
- primary user and delegate;
- validity period;
- scope;
- change or cancellation;
- real identity of the person performing an action.

## 11. Edge cases

### Expired delegation
automatically ignored.

### Cancelled delegation
no longer grants context but remains auditable.

### Absent user without delegate
the process should still allow administrative reassignment according to existing permissions.

### Overlapping delegations
they should be evaluated by scope and period without automatically merging all permissions.

### Delegate removed or unresolved
the delegation should be treated as unusable and flagged.

## 12. Dependencies

| Component | Relationship to delegation |
|---|---|
| Power Apps | shows and uses the temporary context |
| PA_ProfilAbsencesDelegations_V1 | manages profile, absence and delegation |
| PA_ActionsTicket | uses the effective context for business actions |
| PA_AdministrationAccesEquipes_V1 | provides the permanent team permissions |
| Administration journal | keeps the changes |
| Service tickets | adapts the visible scope to the effective context |

## 13. Summary

```mermaid
flowchart LR
    A[Permanent rights]
    --> C[Effective context]
    B[Active delegation]
    --> C
    C --> D[Visibility]
    C --> E[Allowed actions]
    D --> F[Audit]
    E --> F
```

The delegation system does not replace roles: it temporarily adds controlled, reversible context.
