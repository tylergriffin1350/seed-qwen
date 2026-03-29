<purpose>
Graduate completed ideation to apps/ directory with git repo and README.
</purpose>

<when_to_use>
- User runs `/seed graduate`
- PLANNING.md is complete and ready for building
</when_to_use>

<process>

<step name="find_project" priority="first">
1. Check $ARGUMENTS for project name
2. If no argument: list available projects in `projects/`
3. Confirm project selection
</step>

<step name="quality_gate">
Run quality check: `@~/.qwen/seed-framework/checklists/planning-quality.md`

Verify PLANNING.md contains:
- [ ] Problem statement defined
- [ ] Tech stack resolved
- [ ] Phase breakdown present
- [ ] Design decisions documented
- [ ] Next actions clear

If incomplete: offer to continue ideation.
</step>

<step name="create_app_directory">
1. Create `apps/{project-name}/`
2. Copy PLANNING.md to `apps/{project-name}/PLANNING.md`
</step>

<step name="initialize_git">
```bash
cd apps/{project-name}
git init
git add .
git commit -m "Initial commit: {project-name}

Type: {type}
Plan: See PLANNING.md"
```
</step>

<step name="generate_readme">
Create `apps/{project-name}/README.md`:

```markdown
# {Project Name}

{Description from PLANNING.md}

## Tech Stack

{Technologies}

## Development

{Local dev setup}

## Planning

See PLANNING.md for detailed project plan.
```
</step>

<step name="update_workspace">
If BASE is installed, update `ACTIVE.md` with new project.
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
PROJECT GRADUATED
════════════════════════════════════════

{project-name} → apps/{project-name}/

- Git repository initialized ✓
- README.md generated ✓
- PLANNING.md copied ✓

────────────────────────────────────────
Next Steps:
- cd apps/{project-name}
- /paul/init — Start PAUL workflow
- Or start building directly
────────────────────────────────────────
```
</step>

</process>

<output>
- `apps/{project-name}/` created
- Git repo initialized
- README.md generated
- Ready for building
</output>
