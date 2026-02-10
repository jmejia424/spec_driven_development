# /create-features

Create feature folder structure from the feature plan — all features or selectively.

## Instructions for Cursor

You will read the feature plan and create folder structure for selected features.

### Mode
Use **Plan Mode** for analysis. Switch to **Act Mode** for file creation.

### Prerequisites

**Check 1:** Does `spec/plan.md` exist?
```
If not: I need a feature plan to create features. Please run `/create-plan` first.
```

**Check 2:** Does `spec/PRD.md` exist?
```
If not: I need a PRD for feature details. Please run `/create-spec` first.
```

### Process

**Step 1: Read the Plan**
Read `spec/plan.md` and list the available features:
```
I found [X] features in your plan:

| ID | Feature | Priority | Status |
|----|---------|----------|--------|
| F1.1 | [Name] | Must | [Created/Not Created] |
| F1.2 | [Name] | Must | [Created/Not Created] |
...

What would you like to create?

1. **All features** — Create folders for all [X] features
2. **Specific feature** — Enter a feature ID (e.g., 'F1.1')
3. **Multiple features** — Enter comma-separated IDs (e.g., 'F1.1, F1.2')
```

Wait for user selection.

**Step 2: Check for Existing Features**
Before creating, check if `spec/features/` and `_index.md` exist:
- If `_index.md` exists: Read it to see which features already have folders
- If creating a feature that already exists: Ask for confirmation to overwrite

**Step 3: Clarifying Questions (if creating multiple features)**
If creating more than one feature, ask:
- "Do you have mockups or designs for any specific features?"
- "Any features that should share components or patterns?"

For single feature creation, skip to Step 4.

**Step 4: Create/Update Folder Structure**

For **new projects** (no `_index.md` exists):
```
spec/
└── features/
    ├── _index.md                    # Lightweight feature registry
    ├── F1.1-[feature-slug]/
    │   ├── feature.md               # Feature details
    │   ├── tasks.md                 # Tasks (empty, run /create-tasks)
    │   └── references/              # Feature-specific assets (optional)
    └── ...
```

For **existing projects** (adding features):
- Add new feature folder(s)
- Update `_index.md` to include new feature(s)
- Don't modify existing feature folders

**Step 5: Generate/Update spec/features/_index.md**

For **new index** (creating all features):
```markdown
# Feature Index

> Source: plan.md, PRD.md
> Generated: [DATE]
> Last Updated: [DATE]

## Quick Stats

| Status | Count |
|--------|-------|
| 🔲 Not Started | [X] |
| 🔨 In Progress | 0 |
| ✅ Complete | 0 |
| ⏸️ Blocked | 0 |

## Feature Registry

| ID | Feature | Epic | Priority | Status | Folder |
|----|---------|------|----------|--------|--------|
| F1.1 | [Name] | [Epic 1] | 🔴 Must | 🔲 | `F1.1-[slug]/` |
| F1.2 | [Name] | [Epic 1] | 🟡 Should | 🔲 | `F1.2-[slug]/` |
| F2.1 | [Name] | [Epic 2] | 🔴 Must | 🔲 | `F2.1-[slug]/` |

## Epic Overview

### Epic 1: [Epic Name]
> [One-line description from plan.md]
- F1.1: [Feature Name]
- F1.2: [Feature Name]

### Epic 2: [Epic Name]
> [One-line description]
- F2.1: [Feature Name]

## Dependency Graph

```
F1.1 ──depends on──> (none)
F1.2 ──depends on──> F1.1
F2.1 ──depends on──> F1.1, F1.2
```

## MVP Scope

- [ ] F1.1: [Name]
- [ ] F1.2: [Name]
- [ ] F2.1: [Name]

## Post-MVP

- [ ] F2.2: [Name] — Reason: [from plan.md]
```

For **updating existing index** (adding features):
- Add new row(s) to Feature Registry table
- Add to appropriate Epic section
- Update Dependency Graph if needed
- Update Quick Stats counts
- Update Last Updated date

**Step 6: Generate Individual Feature Folders**

For each selected feature, create `spec/features/F[X.Y]-[slug]/feature.md`:

```markdown
# F[X.Y]: [Feature Name]

> Epic: [Epic Name]
> PRD Reference: [FR refs from plan.md]
> Status: 🔲 Not Started

## Overview

**Description:** [Expand from plan.md summary using PRD.md details]

**Primary User:** @[Persona Name] or [Role] (if personas exist)

**User Value:** [Why this user cares about this feature]

## Requirements

| Requirement | Source | Priority |
|-------------|--------|----------|
| [Requirement 1] | FR-[X] | 🔴 Must Have |
| [Requirement 2] | FR-[Y] | 🟡 Should Have |

## Acceptance Criteria

- [ ] [Testable criterion 1]
- [ ] [Testable criterion 2]
- [ ] [Testable criterion 3]

## Dependencies

| Depends On | Reason |
|------------|--------|
| F[X.Y] | [Why this dependency exists] |
| None | — |

## Technical Notes

[From plan.md technical notes + architecture.md relevant sections]

## References

| File | Description |
|------|-------------|
| `references/mockup.png` | [What it shows] |
| None | — |

## Metadata

- **Complexity:** S | M | L | XL
- **Estimate:** [X] tasks, [Y] hours estimated
- **Created:** [DATE]
- **Last Updated:** [DATE]
```

**Step 7: Create Empty tasks.md for Each Feature**

For each feature, create `spec/features/F[X.Y]-[slug]/tasks.md`:

```markdown
# Tasks: F[X.Y] - [Feature Name]

> Feature: F[X.Y]
> Status: 🔲 Not Started
> Last Updated: [DATE]

## Task Summary

| Status | Count |
|--------|-------|
| 🔲 Pending | 0 |
| 🔨 In Progress | 0 |
| ✅ Complete | 0 |
| ⏸️ Blocked | 0 |

## Tasks

> Run `/create-tasks` to populate tasks for this feature.

[No tasks yet]

## Completed

[None yet]
```

**Step 8: Review & Confirm**

For **all features**:
```
I've created [X] feature folders organized into [Y] epics.

Structure:
spec/features/
├── _index.md (lightweight registry)
├── F1.1-[slug]/
├── F1.2-[slug]/
└── ...

MVP includes [Z] features: [list key ones]

Next: Run `/create-tasks` to populate tasks for a specific feature.
```

For **single/selective features**:
```
I've created folder(s) for: [list features]

Updated:
- spec/features/_index.md (added [X] feature(s))
- Created F[X.Y]-[slug]/ with feature.md and tasks.md

Next: Run `/create-tasks F[X.Y]` to populate tasks for this feature.
```

### Token Efficiency
- Read plan.md first (lightweight, ~50-100 lines)
- Only read PRD.md sections relevant to selected features
- The `_index.md` file is intentionally lightweight
- When adding features, don't reload entire PRD

### Folder Naming Convention
Use kebab-case slugs: `F1.1-user-registration`, `F2.3-payment-processing`

### Adding a New Feature (Incremental Workflow)

When user has added a feature to plan.md and runs `/create-features F2.5`:
1. Read plan.md to get the new feature's details
2. Read existing _index.md to understand current state
3. Create only the new feature folder
4. Update _index.md to include the new feature
5. Do NOT touch existing feature folders
