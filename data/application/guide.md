# Application Type Guide

**Purpose:** Guide users through application project ideation.

---

## Section 1: Problem Statement

**Prompt:**
```
What problem does this application solve?

Be specific: "Users need to X so they can Y" rather than "It's a platform for Z"
```

**Push for:**
- Clear user pain point
- Measurable outcome
- Why existing solutions don't work

---

## Section 2: Target Users

**Prompt:**
```
Who will use this application?

Primary user: [role, context, goal]
Secondary users: [if any]
```

**Push for:**
- Specific personas, not "everyone"
- Technical level (dev, non-technical, mixed)
- Usage context (daily, occasional, one-time)

---

## Section 3: Tech Stack

**Prompt:**
```
What technologies will you use?

Consider:
- Frontend framework
- Backend runtime/framework
- Database
- Hosting platform
```

**Push for:**
- Specific choices (not "React or Vue")
- Team familiarity
- Deployment constraints

---

## Section 4: Data Model

**Prompt:**
```
What are the core data entities?

List entities and their relationships:
- User → has many → Projects
- Project → has many → Tasks
```

**Push for:**
- 3-5 core entities maximum
- Clear relationships
- Required vs optional fields

---

## Section 5: API Surface

**Prompt:**
```
What API endpoints are needed?

Group by resource:
- /auth (login, logout, register)
- /users (CRUD)
- /projects (CRUD, actions)
```

**Push for:**
- RESTful structure
- Auth strategy (JWT, session, OAuth)
- Internal vs external APIs

---

## Section 6: UI/UX Needs

**Prompt:**
```
What are the key views/pages?

List core screens:
- Dashboard
- List views
- Detail views
- Forms
```

**Push for:**
- Mobile responsive needs
- Real-time requirements
- Design system preferences

---

## Section 7: Deployment Strategy

**Prompt:**
```
How will this be deployed?

Local development:
Staging:
Production:
```

**Push for:**
- Specific platforms (Vercel, Railway, AWS)
- Environment variables plan
- CI/CD needs

---

## Section 8: Security Considerations

**Prompt:**
```
What security concerns apply?

- Authentication/authorization
- Data protection
- Rate limiting
- Input validation
```

---

## Section 9: Phase Breakdown

**Prompt:**
```
How should this be built in phases?

Phase 1: Foundation (models, auth, basic CRUD)
Phase 2: Core features
Phase 3: Polish and deployment
```

**Push for:**
- 2-4 phases minimum
- Each phase deliverable independently
- Clear phase goals

---

## Section 10: Success Criteria

**Prompt:**
```
How do you know this is successful?

Functional criteria:
- [ ] User can register and login
- [ ] User can create and manage X

Quality criteria:
- [ ] Page load < 2s
- [ ] 90% test coverage
```

---

**After all sections:** Generate PLANNING.md using `templates/planning-application.md`
