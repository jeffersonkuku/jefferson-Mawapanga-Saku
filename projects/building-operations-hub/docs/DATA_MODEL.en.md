# Target Data Model

[🇫🇷 Français](./DATA_MODEL.md) · 🇬🇧 English

[← Documentation](./README.en.md)

> This page is a **target-design simulation** of the storage required by the application.

## Main entities

```mermaid
erDiagram
    SITES ||--o{ BUILDINGS : contains
    BUILDINGS ||--o{ ZONES : contains
    ZONES ||--o{ EQUIPMENT : contains
    EQUIPMENT ||--o{ TECHNICAL_CONTENT : has
    EQUIPMENT ||--o{ CONTACT_LINKS : has
    CONTACTS ||--o{ CONTACT_LINKS : linked
    EQUIPMENT ||--o{ CONTENT_PROPOSALS : receives
    INTERVENTIONS ||--o{ FEEDBACK : receives
    INTERVENTIONS }o--|| EQUIPMENT : concerns
```

### Sites
- Id
- Name
- Code
- Active
- Region/Location

### Buildings
- Id
- SiteId
- Name
- Code
- Active

### Zones
- Id
- BuildingId
- Name
- Floor/Type
- Active

### Equipment
- Id
- ZoneId
- Name
- Reference
- Family
- Type
- Status
- Criticality

### TechnicalContent
- Id
- EquipmentId
- ContentType
- Title
- Summary
- DocumentUrl
- Version
- Status
- PublishedAt
- UpdatedBy

### Contacts
- Id
- Name
- Company
- Specialty
- Phone
- Email
- Active

### ContactLinks
- EquipmentId / SiteId
- ContactId
- Priority

### Interventions
- Id
- EquipmentId
- Reference
- Date
- Status
- Technician

### Feedback
- InterventionId
- Rating
- Comment
- CreatedBy
- CreatedAt

### ContentProposals
- EquipmentId
- Type
- Title
- Description
- Attachment
- Status
- ReviewerComment
- CreatedBy
- ReviewedBy

## Libraries

### Procedures
published procedures and related media.

### ProposalAttachments
files submitted with proposals before approval.

## Central rule

The physical hierarchy is stored as data relationships, not hard-coded in screens.
