# Workflow Type Guide

**Purpose:** Guide users through workflow/automation project ideation.

---

## Section 1: Problem Statement

**Prompt:**
```
What repetitive task does this workflow automate?

"Developers need to X manually, this workflow automates it"
```

---

## Section 2: Target Users

**Prompt:**
```
Who will use this workflow?

- Solo developer
- Team workflow
- CI/CD pipeline
- All of the above
```

---

## Section 3: Workflow Type

**Prompt:**
```
What type of workflow is this?

1. Slash command — /custom-command
2. Hook — PreToolUse, post-action
3. Skill — Domain expertise package
4. Automation — CI/CD, scheduled
```

---

## Section 4: Commands/Triggers

**Prompt:**
```
How is this workflow triggered?

- Manual: /command-name
- Automatic: on file change, on deploy
- Scheduled: daily, weekly
```

---

## Section 5: Integration Points

**Prompt:**
```
What systems does this integrate with?

- Git/GitHub
- Package managers
- External APIs
- Other workflows
```

---

## Section 6: Phase Breakdown

**Prompt:**
```
How should this be built?

Phase 1: Core trigger + basic action
Phase 2: Edge cases + error handling
Phase 3: Documentation + polish
```

---

## Section 7: Success Criteria

**Prompt:**
```
How do you know this works?

- [ ] Trigger fires correctly
- [ ] Action completes successfully
- [ ] Error handling works
- [ ] Documentation complete
```

---

**After all sections:** Generate PLANNING.md using `templates/planning-workflow.md`
