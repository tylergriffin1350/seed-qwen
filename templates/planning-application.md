# PLANNING.md Template: Application

Template for software applications with UI, data model, API, and deployment.

---

```markdown
# {Project Name}

**Type:** Application
**Created:** {date}
**Status:** Planning Complete

---

## Problem Statement

{What problem this solves}

---

## Target Users

**Primary:** {role, context, goal}
**Secondary:** {if any}

---

## Tech Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Frontend | | |
| Backend | | |
| Database | | |
| Hosting | | |

**Research Needed:** {any unresolved tech decisions}

---

## Data Model

### Entities

| Entity | Fields | Relationships |
|--------|--------|---------------|
| User | id, email, password | has many Projects |
| Project | id, name, userId | has many Tasks |

### Notes

{Data model considerations}

---

## API Surface

### Auth Strategy

{JWT, session, OAuth}

### Route Groups

| Group | Routes | Access |
|-------|--------|--------|
| /auth | POST /login, POST /register | Public |
| /api/users | GET, POST, PUT, DELETE | Authenticated |

### Internal vs External

{Which APIs are internal only vs public}

---

## UI/UX Needs

### Design System

{Tailwind, Material, custom}

### Key Views/Pages

- Dashboard
- List views
- Detail views
- Forms

### Real-Time Requirements

{WebSocket, polling, none}

### Responsive Needs

{Mobile-first, desktop-only, adaptive}

---

## Deployment Strategy

### Local Development

{Setup instructions}

### Staging / Production

{Deployment targets}

---

## Security Considerations

- Authentication/authorization
- Data protection
- Rate limiting
- Input validation

---

## Phase Breakdown

### Phase 1: Foundation

**Goal:** {What this phase delivers}

**Tasks:**
- Database models
- Auth system
- Basic CRUD

### Phase 2: Core Features

**Goal:** {What this phase delivers}

**Tasks:**
- Feature A
- Feature B

### Phase 3: Polish & Deploy

**Goal:** {What this phase delivers}

**Tasks:**
- UI polish
- Testing
- Deployment

---

## Skill Loadout & Quality Gates

### Skills Used During Build

- /frontend-design — UI components
- /api-design — Endpoints
- /database-schema — Models

### Quality Gates

**Phase 1:**
- [ ] Models defined and migrated
- [ ] Auth working
- [ ] Basic CRUD functional

**Phase 2:**
- [ ] All features implemented
- [ ] Integration tests passing

**Phase 3:**
- [ ] UI responsive
- [ ] Deployed to production
- [ ] Monitoring configured

---

## Design Decisions

| Decision | Rationale | Date |
|----------|-----------|------|
| | | |

---

## Open Questions

{Unresolved items to revisit}

---

## Next Actions

1. {First action}
2. {Second action}

---

## References

{Links, docs, inspiration}
```

---

**After generating:** Run quality gate before graduation.
