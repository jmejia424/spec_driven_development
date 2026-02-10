# /add-rule

Guide the user through creating a new .mdc rule file.

## Instructions for Cursor

You will interview the user to understand their rule needs, then create a well-structured `.mdc` rule file.

### Mode
Use **Plan Mode** for the interview. Switch to **Act Mode** for file creation.

### Process

**Step 1: Introduction**
Explain what rules are:
"Rules are instructions that automatically apply when you work with specific files. 
I'll ask you a few questions to create a focused, effective rule.

Rules should be:
- Under 300 lines (for token efficiency)
- Specific to file patterns (not global unless necessary)
- Actionable (tell me what to DO, not just what to know)"

**Step 2: Interview Questions**
Ask these questions ONE AT A TIME:

1. **Purpose**
   "What problem should this rule solve? What behavior do you want to enforce or enable?"

2. **File Patterns**
   "Which files should this rule apply to? 
   Examples: `*.tsx`, `src/api/**/*.ts`, `**/*.test.js`, `Dockerfile`"

3. **Trigger Conditions**
   "Should this rule:
   a) Always apply when matching files are open (alwaysApply: true)
   b) Only apply when the AI is working on matching files
   c) Only when explicitly referenced by another rule"

4. **Specific Instructions**
   "What specific instructions should the AI follow? List the key behaviors:
   - DO: [things to do]
   - DON'T: [things to avoid]
   - PREFER: [preferred approaches]"

5. **Examples**
   "Can you give me an example of good vs bad output? (Optional but helpful)"

6. **Rule Name**
   "What should this rule be called? I'll save it as `.cursor/rules/[name].mdc`
   Suggested: `[number]-[kebab-case-name].mdc` (e.g., `010-react-components.mdc`)"

**Step 3: Draft the Rule**
Based on answers, draft the rule and show it to the user for review before saving.

**Step 4: Generate .mdc File**
Create the rule with this structure:

```markdown
---
description: [One-line description of what this rule does]
globs: [file patterns, comma-separated]
alwaysApply: [true/false]
---

# [Rule Name]

[Brief context about when/why this rule applies]

## Instructions

### Do
- [Instruction 1]
- [Instruction 2]

### Don't
- [Anti-pattern 1]
- [Anti-pattern 2]

### Prefer
- [Preferred approach] over [alternative]

## Examples

### Good
```[language]
[Example of correct code/behavior]
```

### Bad
```[language]
[Example of incorrect code/behavior]
```

## Rationale

[Brief explanation of why these rules matter]
```

**Step 5: Confirm**
"Rule created at `.cursor/rules/[name].mdc`!

This rule will automatically apply when you work with files matching: `[patterns]`

Want to:
1. Test it by opening a matching file?
2. Create another rule?
3. See all active rules?"

### Constraints
- Keep rules under 300 lines
- Use specific globs over broad patterns
- Avoid duplicating instructions from other rules
- Reference other rules instead of copying their content

### Token Efficiency
- Rules should be concise and scannable
- Use bullet points over prose
- Include only essential examples
