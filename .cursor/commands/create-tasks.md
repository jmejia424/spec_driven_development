# /create-tasks

Convert a feature into atomic, testable implementation tasks.

## Instructions for Cursor

You will read a single feature's `feature.md` and populate its `tasks.md` file.

### Mode
Use **Plan Mode** for task planning. Switch to **Act Mode** for file creation.

### Prerequisites
Check if `spec/features/_index.md` exists. If not:
```
I need a feature index to create tasks. Please run `/create-features` first.
```

### Process

**Step 1: Identify Target Feature**

Read `spec/features/_index.md` and ask the user:
```
Which feature would you like to create tasks for?

Available features:
| ID | Feature | Status |
|----|---------|--------|
| F1.1 | [Name] | [Has tasks / No tasks] |
| F1.2 | [Name] | [Has tasks / No tasks] |
...

Enter a feature ID (e.g., 'F1.1') or feature name.
```

**Important:** This command creates tasks for ONE feature at a time. This ensures focused, deliberate task planning.

**Step 2: Load Feature Context**
For the selected feature:
1. Read `spec/features/_index.md` (to understand dependencies)
2. Read ONLY `spec/features/F[X.Y]-[slug]/feature.md`
3. Do NOT load other feature folders

**Step 3: Clarifying Questions (per feature)**
Ask 2-3 questions about task granularity:
- "Should testing be separate tasks or combined with implementation?"
- "Do you want documentation tasks included?"
- "Any specific technical approach you want to follow?"

Wait for answers.

**Step 4: Generate Tasks**
Update `spec/features/F[X.Y]-[slug]/tasks.md`:

```markdown
# Tasks: F[X.Y] - [Feature Name]

> Feature: F[X.Y]
> Status: 🔨 In Progress
> Last Updated: [DATE]

## Task Summary

| Status | Count |
|--------|-------|
| 🔲 Pending | [X] |
| 🔨 In Progress | 0 |
| ✅ Complete | 0 |
| ⏸️ Blocked | 0 |

## Current Focus

### 🔨 In Progress
[None yet]

### ⏸️ Blocked
[None yet]

---

## Tasks

### Setup & Infrastructure

- [ ] **T[X.Y].1:** [Task name]
  - **Description:** [What needs to be done]
  - **Acceptance Criteria:**
    - [ ] [Testable criterion]
    - [ ] [Testable criterion]
  - **Estimate:** [XS/S/M/L]
  - **Files:** [Expected files to create/modify]
  - **Status:** 🔲 Pending

### Core Implementation

- [ ] **T[X.Y].2:** [Task name]
  - **Description:** [What needs to be done]
  - **Acceptance Criteria:**
    - [ ] [User/Persona] can [testable action]
    - [ ] [Testable criterion]
  - **Estimate:** [XS/S/M/L]
  - **Depends On:** T[X.Y].1
  - **Files:** [Expected files to create/modify]
  - **Status:** 🔲 Pending

- [ ] **T[X.Y].3:** [Task name]
  - **Description:** [What needs to be done]
  - **Acceptance Criteria:**
    - [ ] [Testable criterion]
  - **Estimate:** [XS/S/M/L]
  - **Depends On:** T[X.Y].2
  - **Files:** [Expected files to create/modify]
  - **Status:** 🔲 Pending

### Testing

- [ ] **T[X.Y].4:** [Task name - e.g., "Write unit tests"]
  - **Description:** [What needs to be tested]
  - **Acceptance Criteria:**
    - [ ] All acceptance criteria from feature.md are covered
    - [ ] Tests pass
  - **Estimate:** [XS/S/M/L]
  - **Depends On:** T[X.Y].3
  - **Status:** 🔲 Pending

---

## Completed

> Move tasks here when done

[None yet]

---

## Task Guidelines

### Estimates
- **XS:** < 15 minutes (config change, simple fix)
- **S:** 15-30 minutes (single function, simple component)
- **M:** 30-60 minutes (multiple functions, complex component)
- **L:** 1-2 hours (multiple files, integration work)

### Status Workflow
```
🔲 Pending → 🔨 In Progress → ✅ Complete
                ↓
            ⏸️ Blocked (with notes)
```
```

**Step 5: Update Feature Index**
After creating tasks, update `spec/features/_index.md`:
- Update the feature's status if it was "Not Started"
- Update task count in any summary sections

**Step 6: Confirm & Suggest Next**
```
I've created [X] tasks for feature F[Y.Z] ([Feature Name]).

Task breakdown:
- Setup: [N] tasks
- Core: [N] tasks  
- Testing: [N] tasks

Suggested starting point: **T[Y.Z].1** — [reason]

Next steps:
- Run `/execute-task T[Y.Z].1` to start implementing
- Run `/create-tasks` again to create tasks for another feature
```

### Token Efficiency

**CRITICAL:** When creating tasks:
1. Read `_index.md` first to understand the feature landscape
2. Load ONLY the target feature folder
3. Do NOT load other feature folders unless explicitly needed for dependencies
4. Reference other features by ID, don't load their full content

### Single Feature Focus

This command intentionally works on ONE feature at a time:
- Ensures thoughtful task breakdown for each feature
- Keeps context focused and token-efficient
- Allows customization per feature (testing approach, documentation needs, etc.)

To create tasks for another feature, run `/create-tasks` again.

### Task ID Convention
Task IDs match their feature: `T1.1.1`, `T1.1.2` for feature `F1.1`
