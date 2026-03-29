<purpose>
Graduate project to apps/ AND initialize PAUL in one headless step. No re-asking questions.
</purpose>

<when_to_use>
- User runs `/seed launch`
- Ready to go from idea → PAUL build workflow instantly
</when_to_use>

<process>

<step name="find_project" priority="first">
1. Check $ARGUMENTS for project name
2. If no argument: list available projects in `projects/`
3. Confirm project selection
</step>

<step name="quality_gate">
Run quality check: `@~/.qwen/seed-framework/checklists/planning-quality.md`

If incomplete: warn user, offer to continue ideation or proceed anyway.
</step>

<step name="graduate">
Execute graduation steps:
1. Create `apps/{project-name}/`
2. Copy PLANNING.md
3. Initialize git repo
4. Generate README.md
</step>

<step name="initialize_paul_headless">
**Read PLANNING.md and extract:**
- Milestones
- Phase breakdown
- Tech stack
- Success criteria

**Create `.paul/` structure:**
1. `.paul/PROJECT.md` — from PLANNING.md problem statement + tech stack
2. `.paul/ROADMAP.md` — from PLANNING.md phase breakdown
3. `.paul/STATE.md` — initialized at "Ready to plan"
4. `.paul/paul.json` — satellite manifest

**No questions asked** — all derived from PLANNING.md.
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
PROJECT LAUNCHED
════════════════════════════════════════

{project-name} → apps/{project-name}/

- Git repository initialized ✓
- README.md generated ✓
- PAUL initialized ✓
- Roadmap derived from PLANNING.md ✓

────────────────────────────────────────
Next Steps:
- cd apps/{project-name}
- /paul/plan — Create first executable plan
- /paul/progress — See current state
────────────────────────────────────────

PAUL Loop Ready:
┌─────────────────────────────────────┐
│  PLAN ──▶ APPLY ──▶ UNIFY          │
│    ○        ○        ○              │
└─────────────────────────────────────┘
```
</step>

</process>

<output>
- `apps/{project-name}/` created
- Git repo initialized
- PAUL initialized headlessly
- Ready for `/paul/plan`
</output>

<key_insight>
The magic of `/seed launch` is zero re-asking. PAUL derives everything from PLANNING.md:
- Milestones → ROADMAP.md
- Tech stack → PROJECT.md
- Phase breakdown → First plan ready
</key_insight>
