<purpose>
Guide users through type-aware project ideation. Takes raw ideas and shapes them into structured PLANNING.md documents.
</purpose>

<when_to_use>
- User runs `/seed` or `/seed ideate`
- Starting a new project
- Shaping vague ideas into concrete plans
</when_to_use>

<process>

<step name="welcome" priority="first">
Display welcome:
```
════════════════════════════════════════
SEED: Guided Ideation
════════════════════════════════════════

I'll help you shape your idea into a structured plan.
First, let's select a project type.

Project Types:
1. Application — Software with UI, data model, API (Deep rigor)
2. Workflow — Claude Code commands, hooks, skills (Standard rigor)
3. Client — Client websites, business context (Standard rigor)
4. Utility — Small tools, scripts, single-purpose (Tight rigor)
5. Campaign — Content, marketing, launches (Creative rigor)

Which type? (1-5 or name)
```
</step>

<step name="select_type">
1. Wait for user selection
2. Validate type (application/workflow/client/utility/campaign)
3. Store selected type
4. Load type-specific config from `@~/.qwen/seed-framework/data/{type}/config.md`
</step>

<step name="load_guide">
Load `@~/.qwen/seed-framework/data/{type}/guide.md` for conversation sections.
</step>

<step name="guided_exploration">
**For each section in guide.md:**

1. Present section prompt
2. Ask user for input
3. Offer suggestions if user is stuck
4. Push toward decisions when needed
5. Store responses for PLANNING.md

**Typical sections:**
- Problem Statement
- Target Users
- Tech Stack
- Core Features
- Data Model (if applicable)
- API Surface (if applicable)
- UI/UX Needs (if applicable)
- Deployment Strategy
- Phase Breakdown
</step>

<step name="generate_planning">
Create `projects/{project-name}/PLANNING.md` using template:
`@~/.qwen/seed-framework/templates/planning-{type}.md`

Populate with collected responses.
</step>

<step name="display_summary">
```
════════════════════════════════════════
PLANNING COMPLETE
════════════════════════════════════════

Project: {project-name}
Type: {type}
Location: projects/{project-name}/PLANNING.md

────────────────────────────────────────
Next Steps:
- /seed graduate — Move to apps/ with git repo
- /seed launch — Graduate + initialize PAUL
- Continue refining PLANNING.md
────────────────────────────────────────
```
</step>

</process>

<output>
- `projects/{project-name}/PLANNING.md` created
- Ready for graduation or launch
</output>
