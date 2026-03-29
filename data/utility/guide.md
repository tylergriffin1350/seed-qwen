# Utility Type Guide

**Purpose:** Guide users through utility/script project ideation. Keep it tight.

---

## Section 1: Problem Statement

**Prompt:**
```
What single task does this utility solve?

One sentence: "Converts X to Y" or "Automates Z"
```

**Push for:**
- Single responsibility
- No feature creep

---

## Section 2: Input/Output

**Prompt:**
```
What goes in, what comes out?

Input: file, CLI args, stdin, API
Output: file, stdout, exit code
```

---

## Section 3: Tech Choice

**Prompt:**
```
What's the simplest tech for this?

- Bash/PowerShell script
- Python script
- Node.js CLI
- Other
```

**Push for:**
- Simplest viable option
- Existing dependencies OK

---

## Section 4: Usage Examples

**Prompt:**
```
Show example usage:

$ utility-name --input file.txt --output result.json
```

---

## Section 5: Edge Cases

**Prompt:**
```
What could go wrong?

- Invalid input
- Missing files
- Permission issues
```

---

## Section 6: Single Phase

**Prompt:**
```
This should be one phase. What's the build plan?

1. Create script structure
2. Implement core logic
3. Add error handling
4. Test with examples
```

---

**After all sections:** Generate PLANNING.md using `templates/planning-utility.md`
