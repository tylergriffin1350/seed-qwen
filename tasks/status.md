<purpose>
Show all projects in the ideation pipeline and their current state.
</purpose>

<when_to_use>
- User runs `/seed status`
- Want to see all projects and their progress
</when_to_use>

<process>

<step name="scan_projects">
1. Check `projects/` directory for project folders
2. For each project, check for PLANNING.md
3. Determine state:
   - `ideating` — No PLANNING.md or incomplete
   - `ready` — PLANNING.md complete, not graduated
   - `graduated` — Exists in `apps/`
</step>

<step name="scan_apps">
1. Check `apps/` directory for graduated projects
2. Check if PAUL is initialized (`.paul/` exists)
3. Determine state:
   - `graduated` — In apps/, no `.paul/`
   - `building` — In apps/, has `.paul/`
</step>

<step name="display_status">
```
════════════════════════════════════════
SEED Pipeline Status
════════════════════════════════════════

## Ideation (projects/)

| Project | Type | State | Created |
|---------|------|-------|---------|
| {name} | {type} | ○ ideating | {date} |
| {name} | {type} | ✓ ready | {date} |

## Graduated (apps/)

| Project | Type | State | PAUL |
|---------|------|-------|------|
| {name} | {type} | ✓ graduated | ○ |
| {name} | {type} | ✓ building | ✓ |

────────────────────────────────────────
Commands:
- /seed — Start new ideation
- /seed graduate {name} — Graduate ready project
- /seed launch {name} — Launch with PAUL
────────────────────────────────────────
```
</step>

</process>

<output>
- Pipeline status displayed
- Clear next actions shown
</output>
