# /create-plan

Generate an executive summary of all planned features before creating folder structure.

## Instructions for Cursor

You will read the PRD and architecture documents and generate a lightweight feature plan.

### Mode
Use **Plan Mode** for analysis and drafting. Switch to **Act Mode** for file creation.

### Prerequisites
Check if `spec/PRD.md` exists. If not:
```
I need a PRD to create a feature plan. Please run `/create-spec` first.
```

### Process

**Step 1: Read Source Documents**
Read the following and summarize key points (don't quote entirely):
1. `spec/PRD.md` — Extract functional requirements and user stories
2. `spec/architecture.md` — Extract technical constraints and decisions

**Step 2: Propose Feature Breakdown**
Present a draft feature list:

```markdown
## Proposed Features

Based on the PRD, here are the features I've identified:

| ID | Feature | Epic | Priority | Summary | PRD Refs |
|----|---------|------|----------|---------|----------|
| F1.1 | [Name] | [Epic] | [Must/Should/Nice] | [1-line summary] | FR-X, FR-Y |
| F1.2 | [Name] | [Epic] | [Must/Should/Nice] | [1-line summary] | FR-Z |

**MVP Scope:** F1.1, F1.2, F2.1
**Post-MVP:** F2.2, F3.1

**Dependencies:**
- F1.2 depends on F1.1
- F2.1 depends on F1.2

Does this breakdown look right? Should any features be:
- Combined or split?
- Re-prioritized?
- Added or removed?
```

Wait for user feedback and adjust as needed.

**Step 3: Clarifying Questions**
Ask 2-3 targeted questions:
- "Should [X and Y] be one feature or two?"
- "Is [feature] critical for MVP or can it wait?"
- "Any features missing that aren't explicit in the PRD?"

Wait for answers.

**Step 4: Generate spec/plan.md**
Create `spec/plan.md` with this structure:

```markdown
# Feature Plan

> Project: [Name from PRD]
> Version: 1.0
> Last Updated: [DATE]

## Executive Summary

[2-3 sentence overview of what will be built, derived from PRD overview]

## Planned Features

| ID | Feature | Epic | Priority | Summary | PRD Refs |
|----|---------|------|----------|---------|----------|
| F1.1 | [Name] | [Epic 1] | 🔴 Must | [1-line summary] | FR-1, FR-2 |
| F1.2 | [Name] | [Epic 1] | 🔴 Must | [1-line summary] | FR-3 |
| F2.1 | [Name] | [Epic 2] | 🟡 Should | [1-line summary] | FR-4 |
| F2.2 | [Name] | [Epic 2] | 🟢 Nice | [1-line summary] | FR-5 |

## Epic Overview

### Epic 1: [Epic Name]
> [One-line description of this epic's purpose]

Features: F1.1, F1.2

### Epic 2: [Epic Name]
> [One-line description]

Features: F2.1, F2.2

## MVP Scope

The minimum viable product includes:

- [ ] F1.1: [Feature Name] — [Why it's MVP]
- [ ] F1.2: [Feature Name] — [Why it's MVP]
- [ ] F2.1: [Feature Name] — [Why it's MVP]

## Post-MVP

Deferred features and rationale:

- F2.2: [Feature Name] — Deferred because: [reason]
- F3.1: [Feature Name] — Deferred because: [reason]

## Dependencies

```
F1.1 ──> (none)
F1.2 ──> F1.1
F2.1 ──> F1.2
F2.2 ──> F2.1
```

## Technical Notes

Key architectural decisions that affect feature implementation:

- **Authentication:** [Approach from architecture.md]
- **Database:** [Technology and key schema notes]
- **API Design:** [REST/GraphQL, key patterns]
- **[Other relevant technical context]**

## Open Questions

- [ ] [Any unresolved questions from the planning process]
- [ ] [Decisions that need stakeholder input]

## Revision History

| Date | Change | Author |
|------|--------|--------|
| [DATE] | Initial plan created | AI + [User] |
```

**Step 5: Review & Confirm**
Summarize what was created:
```
I've created `spec/plan.md` with [X] features organized into [Y] epics.

MVP: [list MVP features]
Post-MVP: [list deferred features]

Next steps:
1. Review the plan and run `/revise` if changes are needed
2. Run `/create-features` to create feature folders (all or selective)
3. Add new features to plan.md anytime, then create them with `/create-features F[X.Y]`

Does the plan look correct?
```

### Token Efficiency
- Summarize PRD and architecture findings, don't quote them entirely
- The plan.md file should be ~50-100 lines (lightweight)
- Reference PRD requirements by ID (e.g., "FR-1") rather than copying text

### Adding Features Later

When the user wants to add a new feature to an existing plan:
1. Read current `spec/plan.md`
2. Ask about the new feature's details
3. Add it to the appropriate sections (feature table, epic, MVP/Post-MVP, dependencies)
4. Update revision history
5. Remind user to run `/create-features F[X.Y]` to create the folder

### Feature ID Convention
- Epic 1 features: F1.1, F1.2, F1.3...
- Epic 2 features: F2.1, F2.2, F2.3...
- The first digit is the epic number, second is the feature number within that epic
