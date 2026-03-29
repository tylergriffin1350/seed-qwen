<purpose>
Add a custom project type to SEED's data layer.
</purpose>

<when_to_use>
- User runs `/seed add-type`
- Need a project type not in the default 5
</when_to_use>

<process>

<step name="get_type_name" priority="first">
Ask user:
```
What's the name of your custom type?
(Use lowercase, hyphens: e.g., "mobile-app", "data-pipeline")
```
</step>

<step name="get_rigor">
Ask user:
```
What rigor level?

1. Tight — Move fast, resist scope creep
2. Standard — Balanced exploration
3. Deep — Thorough, architecture matters
4. Creative — Loose and generative

Select (1-4):
```
</step>

<step name="get_description">
Ask user:
```
What's this type for? (one sentence)
Example: "Mobile apps with React Native and native modules"
```
</step>

<step name="get_sections">
Ask user:
```
What sections should PLANNING.md have for this type?
(Comma-separated: problem, users, tech, features, data, api, ui, deploy)
```
</step>

<step name="create_type_files">
Create directory: `~/.qwen/seed-framework/data/{type-name}/`

Create `config.md`:
```markdown
# {Type Name}

**Rigor:** {rigor}
**Description:** {description}

## Sections
{sections}

## Demeanor
{Based on rigor}
```

Create `guide.md`:
```markdown
# {Type Name} Guide

## Conversation Sections

{For each section, add prompt guidance}
```

Create `skill-loadout.md`:
```markdown
# Skill Loadout: {Type Name}

## Recommended Skills
- /skill-1 (for {work type})
- /skill-2 (for {work type})
```
</step>

<step name="display_confirmation">
```
════════════════════════════════════════
TYPE CREATED
════════════════════════════════════════

{type-name} added to SEED

Location: ~/.qwen/seed-framework/data/{type-name}/

Files created:
- config.md
- guide.md
- skill-loadout.md

────────────────────────────────────────
Next: /seed — Select "{type-name}" as type
────────────────────────────────────────
```
</step>

</process>

<output>
- Custom type created
- Ready for use in `/seed`
</output>
