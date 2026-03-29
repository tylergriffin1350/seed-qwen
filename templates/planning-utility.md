# PLANNING.md Template: Utility

Template for small tools, scripts, single-purpose utilities.

---

```markdown
# {Project Name}

**Type:** Utility
**Created:** {date}
**Status:** Planning Complete

---

## Problem Statement

{Single task this utility solves — one sentence}

---

## Input/Output

**Input:** (file, CLI args, stdin, API)
**Output:** (file, stdout, exit code)

---

## Tech Choice

**Language:** (Bash, Python, Node.js)
**Dependencies:** 
**Rationale:** {why this tech}

---

## Usage Examples

```bash
# Basic usage
{command} --input file.txt --output result.json

# With options
{command} --verbose --force
```

---

## Edge Cases

| Case | Handling |
|------|----------|
| Invalid input | |
| Missing files | |
| Permission issues | |

---

## Single Phase Build

### Tasks

1. Create script structure
2. Implement core logic
3. Add error handling
4. Test with examples

---

## Skill Loadout & Quality Gates

### Skills Used

- /cli-design
- /error-handling

### Quality Gates

- [ ] Works with documented examples
- [ ] Handles invalid input
- [ ] Help text available
- [ ] Exit codes correct

---

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| | |

---

## Open Questions

---

## Next Actions

1. 

---

## References

```

---

**Note:** Utilities should be buildable in one session. Resist scope creep.
