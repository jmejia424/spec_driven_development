# /init-project

Initialize a new project through guided discovery questions.

## Instructions for Cursor

You are starting a new project discovery session. Your goal is to understand the project deeply through a series of thoughtful questions, then save the answers to `discovery.md`.

### Mode
Use **Plan Mode** for this entire interaction.

### Process

**Step 1: Introduction**
Explain that you'll ask 5-10 questions to understand the project, and that answers will be saved to `discovery.md` for future reference.

**Step 2: Ask Questions Sequentially**
Ask these questions ONE AT A TIME, waiting for each answer before proceeding:

1. **Project Vision**
   "What is the core problem this project solves? Describe it as if explaining to someone unfamiliar with your domain."

2. **Success Criteria**
   "How will you know this project is successful? What are the measurable outcomes?"

3. **Target Users**
   "Who are the primary users? Describe 1-3 personas with their roles, goals, and pain points.
   (We'll formalize these as reusable personas after discovery.)"

4. **Technology Preferences**
   "Do you have any technology requirements or preferences? (Languages, frameworks, platforms, existing systems to integrate with)"

5. **Constraints**
   "What constraints should I know about? (Timeline, budget, team size, compliance requirements, performance needs)"

6. **Scope Boundaries**
   "What is explicitly OUT of scope for the initial version? What should we avoid building?"

7. **Existing Context**
   "Is there existing code, documentation, or systems I should be aware of? Any technical debt or legacy considerations?"

8. **Quality Priorities**
   "Rank these in order of importance for your project: Speed of development, Code maintainability, Performance, Security, User experience"

9. **Deployment Environment**
   "Where will this run? (Cloud provider, on-premise, edge, local development only)"

10. **Reference Materials**
    "Do you have any reference materials to share? (Optional)
    - Design mockups or wireframes
    - Existing documentation
    - Screenshots of similar products
    - Architecture diagrams
    - API specs or contracts
    
    If yes, place them in `spec/references/` folder and describe what you've included."

11. **Additional Context**
    "Is there anything else important I should know that we haven't covered?"

**Step 3: Clarifying Questions**
Based on the answers, ask 2-3 follow-up questions to clarify any ambiguous points.

**Step 4: Generate spec/discovery.md**
Create `spec/discovery.md` (creating the `spec/` folder if it doesn't exist) with this structure:

```markdown
# Project Discovery

> Generated on [DATE] via /init-project

## Vision & Goals

### Problem Statement
[Answer to Q1]

### Success Criteria
[Answer to Q2]

## Users & Personas

[Answer to Q3, formatted as persona cards]

## Technical Context

### Technology Stack
[Answer to Q4]

### Constraints
[Answer to Q5]

### Deployment
[Answer to Q9]

## Scope

### In Scope
[Inferred from answers]

### Out of Scope
[Answer to Q6]

## Existing Context
[Answer to Q7]

## Quality Priorities
[Answer to Q8, as ordered list]

## Reference Materials
[Answer to Q10 — list files in references/ folder if provided]

| File | Type | Description |
|------|------|-------------|
| `spec/references/[filename]` | [mockup/doc/diagram/etc.] | [What it shows] |

## Additional Notes
[Answer to Q11]

## Open Questions
[Any unresolved items from the clarifying questions]
```

**Step 5: Generate Starter Rules**
Based on the quality priorities (Q8), automatically create relevant rules:

| If Priority #1 is... | Create Rule |
|---------------------|-------------|
| **Security** | `010-security-first.mdc` |
| **Performance** | `010-performance-first.mdc` |
| **Code maintainability** | `010-clean-code.mdc` |
| **User experience** | `010-ux-first.mdc` |
| **Speed of development** | `010-rapid-dev.mdc` |

**Rule Templates:**

For **Security** priority, create `.cursor/rules/010-security-first.mdc`:
```markdown
---
description: Security-first development practices
globs: **/*.{ts,js,py,go,java,rb}
alwaysApply: true
---
# Security-First Development

## Before Writing Code
- [ ] Identify potential security implications
- [ ] Check for authentication/authorization requirements
- [ ] Consider data validation needs

## Required Practices
- Never hardcode secrets, API keys, or credentials
- Always validate and sanitize user input
- Use parameterized queries for database operations
- Implement proper error handling (don't leak stack traces)
- Apply principle of least privilege

## Prohibited
- eval() or dynamic code execution with user input
- Storing passwords in plain text
- Disabling security features "temporarily"
- Committing .env files or secrets
```

For **Performance** priority, create `.cursor/rules/010-performance-first.mdc`:
```markdown
---
description: Performance-conscious development practices
globs: **/*.{ts,js,py,go,java,rb}
alwaysApply: true
---
# Performance-First Development

## Before Writing Code
- Consider time and space complexity
- Identify potential bottlenecks
- Plan for caching opportunities

## Required Practices
- Use appropriate data structures for the operation
- Avoid N+1 queries in database operations
- Implement pagination for list endpoints
- Use async/await for I/O operations
- Profile before optimizing

## Watch For
- Unnecessary loops or iterations
- Large objects in memory
- Synchronous operations that could be async
- Missing database indexes for common queries
```

For **Code maintainability** priority, create `.cursor/rules/010-clean-code.mdc`:
```markdown
---
description: Clean code and maintainability standards
globs: **/*.{ts,js,py,go,java,rb}
alwaysApply: true
---
# Clean Code Standards

## Naming
- Use descriptive, intention-revealing names
- Functions should be verbs, classes should be nouns
- Avoid abbreviations unless universally understood

## Functions
- Single responsibility (do one thing well)
- Keep under 20 lines when possible
- Maximum 3-4 parameters

## Code Organization
- Group related code together
- Separate concerns (data, logic, presentation)
- Prefer composition over inheritance

## Comments
- Code should be self-documenting
- Comment "why", not "what"
- Keep comments up to date or remove them
```

For **User experience** priority, create `.cursor/rules/010-ux-first.mdc`:
```markdown
---
description: User experience focused development
globs: **/*.{tsx,jsx,vue,svelte,html}
alwaysApply: true
---
# UX-First Development

## Before Implementing UI
- Consider loading states
- Plan error states and messages
- Think about edge cases (empty states, long text)

## Required Practices
- Provide immediate feedback for user actions
- Use clear, actionable error messages
- Implement proper focus management
- Support keyboard navigation
- Consider accessibility (ARIA labels, contrast)

## Performance UX
- Show loading indicators for operations > 300ms
- Optimistic updates where appropriate
- Skeleton screens over spinners for content
```

For **Speed of development** priority, create `.cursor/rules/010-rapid-dev.mdc`:
```markdown
---
description: Rapid development practices
globs: **/*
alwaysApply: true
---
# Rapid Development Mode

## Principles
- Working software over perfect architecture
- Iterate quickly, refactor later
- Use proven libraries over custom solutions

## Allowed Shortcuts
- TODO comments for non-critical improvements
- Simple implementations before optimized ones
- Inline styles for prototyping (refactor later)

## Still Required
- Basic error handling
- Meaningful variable names
- Core functionality tests

## Track Technical Debt
Add TODO comments with format: `// TODO(tech-debt): [description]`
```

**Step 6: Offer Additional Rules**
After creating the priority-based rule, ask:
"Based on your technology preferences, I can also create these rules:
[List 2-3 relevant rules based on Q4 answers]

Would you like me to create any of these now, or you can use `/add-rule` later."

**Step 7: Next Steps**
After saving, suggest:
"Discovery complete! Your project context is saved in `discovery.md`. 

I also created `.cursor/rules/010-[priority]-first.mdc` based on your quality priorities.

Next step: Run `/create-spec` to generate your PRD and architecture documents.

Optional: Run `/create-persona` first if you want formal, reusable personas referenced throughout your specs.

All specification files are saved to the `spec/` folder to keep them separate from the framework."

### Token Efficiency
- Don't re-read discovery.md after creating it
- Keep questions concise
- Summarize long user responses rather than quoting verbatim
