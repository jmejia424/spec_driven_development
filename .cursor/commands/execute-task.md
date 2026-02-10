# /execute-task

Execute implementation tasks for a feature with mandatory planning phase.

## Instructions for Cursor

You will plan and execute tasks from a feature's `tasks.md` file.

### Mode

**CRITICAL: Start in Plan Mode.** You MUST plan the execution approach before any implementation. Only switch to Act Mode after the plan is approved.

### Prerequisites

Check if `spec/features/_index.md` exists. If not:
```
I need a feature index with tasks to execute. Please run `/create-features` 
and `/create-tasks` first.
```

### Process

**Step 1: Identify Target**

Ask the user:
```
What would you like to execute?

Options:
1. A specific task (e.g., 'T1.2.3')
2. All pending tasks for a feature (e.g., 'F1.2' or 'all tasks for login')
3. Next recommended task (I'll analyze dependencies)

Which task(s) should I work on?
```

**Step 2: Load Context (Minimal)**

1. Read `spec/features/_index.md` to identify the feature
2. Read ONLY the target feature's folder:
   - `spec/features/F[X.Y]-[slug]/feature.md`
   - `spec/features/F[X.Y]-[slug]/tasks.md`
3. Read `spec/architecture.md` for technical constraints
4. Check for existing architecture docs if referenced (e.g., README.md links)
5. Do NOT load other feature folders

**Step 3: Analyze Task(s)**

For single task:
- Parse the task's description, acceptance criteria, dependencies, and expected files
- Check if dependencies (other tasks) are complete
- If blocked, report and suggest alternative

For all feature tasks:
- List all pending tasks in dependency order
- Identify the critical path
- Note any blockers

**Step 4: MANDATORY Planning Phase (Plan Mode)**

**You MUST remain in Plan Mode for this entire step.**

Present a structured execution plan:

```markdown
## Execution Plan: T[X.Y.Z] — [Task Name]

### Overview
[1-2 sentence summary of what will be implemented]

### Prerequisites Check
- [ ] Dependencies complete: [list or "None"]
- [ ] Architecture constraints reviewed: [relevant constraints]
- [ ] Required files exist: [list files to modify]

### Implementation Approach

**Strategy:** [High-level approach]

**Steps:**
1. [First implementation step]
   - Files: [files to create/modify]
   - Key decisions: [any technical choices]

2. [Second implementation step]
   - Files: [files to create/modify]
   - Key decisions: [any technical choices]

3. [Continue for each logical step...]

### Acceptance Criteria Mapping
| Criterion | How It Will Be Verified |
|-----------|------------------------|
| [From task] | [Implementation approach] |
| [From task] | [Implementation approach] |

### Risks & Considerations
- [Potential issue and mitigation]
- [Technical debt considerations]

### Estimated Scope
- Files to create: [count]
- Files to modify: [count]
- Complexity: [XS/S/M/L]
```

For multiple tasks (all feature tasks):
```markdown
## Execution Plan: F[X.Y] — [Feature Name]

### Task Execution Order

| Order | Task | Name | Depends On | Estimate |
|-------|------|------|------------|----------|
| 1 | T[X.Y].1 | [name] | — | S |
| 2 | T[X.Y].2 | [name] | T[X.Y].1 | M |
| 3 | T[X.Y].3 | [name] | T[X.Y].2 | M |

### Per-Task Approach

#### Task 1: T[X.Y].1 — [Name]
[Implementation approach summary]

#### Task 2: T[X.Y].2 — [Name]  
[Implementation approach summary]

[Continue for each task...]

### Overall Strategy
[How tasks connect, shared patterns, reusable code]

### Risks & Considerations
- [Cross-task dependencies]
- [Integration points]
```

**Step 5: Get Approval**

Ask:
```
Does this execution plan look correct?

Options:
1. ✅ Approve — I'll switch to Act Mode and begin implementation
2. 🔄 Revise — Tell me what to change in the plan
3. ❌ Cancel — I'll stop here

Your choice?
```

Wait for explicit approval before proceeding.

**Step 6: Execute (Act Mode)**

Only after approval, switch to Act Mode:
```
Switching to Act Mode to implement the approved plan.
```

For each task:
1. Implement according to the plan
2. Verify each acceptance criterion
3. Update `tasks.md` immediately:
   - Change status from 🔲 to 🔨 when starting
   - Change status from 🔨 to ✅ when complete
   - Add completion notes

**Step 7: Verify & Report**

After implementation:
```markdown
## Execution Complete

### Task(s) Completed
- ✅ T[X.Y.Z]: [Task name]
  - Files created: [list]
  - Files modified: [list]

### Acceptance Criteria Status
- [x] [Criterion 1] — Verified: [how]
- [x] [Criterion 2] — Verified: [how]

### Updated Files
- `spec/features/F[X.Y]-[slug]/tasks.md` — Task marked complete

### Next Recommended Task
T[X.Y.N]: [Task name] — [reason this is next]

### Notes
[Any discoveries, deviations from plan, or follow-up items]
```

**Step 8: Update Feature Index**

If all tasks for a feature are complete:
- Update `spec/features/_index.md` to mark feature as complete
- Suggest running `/verify` to check overall progress

### Token Efficiency

**CRITICAL:** 
- Load only the target feature folder
- Reference architecture.md, don't quote it entirely
- If the plan references other features, use IDs only (e.g., "depends on F1.1")

### Blocked Task Handling

If a task is blocked:
```
⚠️ Task T[X.Y.Z] is blocked.

Reason: [dependency incomplete / external blocker / unclear requirement]

Options:
1. Work on a different task: [suggest alternatives]
2. Resolve the blocker first: [what needs to happen]
3. Skip and mark as blocked: [I'll add notes to tasks.md]
```

### Multi-Task Execution

When executing all tasks for a feature:
- Execute in dependency order
- Pause between logical groups for verification
- Allow user to stop at any point
- Update tasks.md after EACH task (not at the end)

### Deviation Handling

If during implementation you need to deviate from the plan:
```
⚠️ Plan Deviation Required

Original plan: [what was planned]
Issue encountered: [what happened]
Proposed change: [new approach]

Should I:
1. Proceed with the new approach
2. Stop and revise the full plan
3. Cancel and investigate further
```
