# Roles & Application Messages

[🇫🇷 Français](./ROLES_AND_MESSAGES.md) · 🇬🇧 English

[← Documentation](./README.en.md)

> This page documents the target design for roles and user-facing messages.

## 1. Target roles

| Role | Main access |
|---|---|
| **Technician** | view equipment, procedures, contacts and feedback, propose content |
| **Technical lead** | technician features + content review |
| **Manager** | operational view, feedback/KPIs, wider visibility |
| **Administrator** | reference data, app permissions, settings |

These roles describe the functional target; they do not claim to publish a real production security matrix.

## 2. Navigation messages

- “Select a site first.”
- “Select a building to continue.”
- “No equipment found in this scope.”
- “No published content is available for this action.”

## 3. Loading messages

- “Loading equipment…”
- “Searching procedures…”
- “Saving your feedback…”
- “Submitting your proposal…”

## 4. Success messages

- “Your feedback has been recorded.”
- “Your proposal has been submitted for review.”
- “Information has been updated.”

## 5. Error messages

### Network
“Unable to load data. Check your connection and try again.”

### Access
“You do not have access to this action in your current scope.”

### Content
“This procedure is no longer available or has been replaced.”

### Saving
“Save failed. No data was confirmed.”

## 6. Content review messages

### Technical lead
- “New proposal to review.”
- “The content has been published.”
- “The content has been rejected with a comment.”

### Author
- “Your proposal is under review.”
- “Your proposal has been approved.”
- “Your proposal has been rejected: see the technical lead’s comment.”

## 7. UX principles

- one main message at a time;
- avoid Power Platform jargon;
- always show the next action;
- confirm before deleting;
- visible but non-blocking success;
- blocking error only when the action cannot continue.
