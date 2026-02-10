# /verify

Verify specification integrity across all artifacts.

## Instructions for Cursor

You will audit all spec documents to ensure they are aligned and flag any inconsistencies.

### Mode
Use **Plan Mode** for the entire verification process.

### Process

**Step 1: Check Prerequisites**
Verify which spec files exist in the `spec/` folder:
- [ ] `spec/discovery.md`
- [ ] `spec/PRD.md`
- [ ] `spec/architecture.md`
- [ ] `spec/features/_index.md`
- [ ] `spec/features/` folder with feature subfolders

Report: "Found [X] of 4 core spec files in spec/. [List any missing]"

If critical files are missing, note which commands to run to create them.

**IMPORTANT:** Use `_index.md` for verification where possible to minimize context loading. Only load individual feature folders when detailed checking is needed.

**Step 2: Run Integrity Checks**
Perform these verification checks in order:

---

### Check 1: PRD ↔ Discovery Alignment
**Question:** Does spec/PRD.md reflect the goals and constraints in spec/discovery.md?

**Verify:**
- [ ] Problem statement in PRD matches discovery vision
- [ ] All personas from discovery appear in PRD user stories
- [ ] Constraints from discovery are reflected in non-functional requirements
- [ ] Out-of-scope items are consistent

**Report format:**
```
## PRD ↔ Discovery Alignment

✅ Problem statement aligned
✅ Personas covered: [list]
⚠️ Missing constraint: [constraint from discovery not in PRD]
❌ Conflict: [specific conflict]
```

---

### Check 2: Architecture ↔ PRD Alignment
**Question:** Does spec/architecture.md support all PRD requirements?

**Verify:**
- [ ] All functional requirements have supporting components
- [ ] Non-functional requirements (performance, security, scalability) are addressed
- [ ] Technology choices align with stated constraints
- [ ] No architecture decisions contradict PRD requirements

**Report format:**
```
## Architecture ↔ PRD Alignment

✅ All functional requirements have supporting components
⚠️ NFR gap: [requirement] not addressed in architecture
❌ Conflict: Architecture uses [X] but PRD requires [Y]
```

---

### Check 3: Features ↔ PRD Traceability
**Question:** Does every feature trace to a PRD requirement? Does every requirement have a feature?

**Use `spec/features/_index.md` first** to get the feature list, then spot-check individual `feature.md` files only if needed.

**Build traceability matrix from _index.md:**

| Requirement | Feature(s) | Status |
|-------------|-----------|--------|
| FR-1 | F1.1, F1.2 | ✅ Covered |
| FR-2 | — | ❌ No feature |
| FR-3 | F2.1 | ✅ Covered |

**Also check for orphan features:**
| Feature | Requirement | Status |
|---------|-------------|--------|
| F1.1 | FR-1 | ✅ Traced |
| F3.1 | — | ⚠️ Orphan (no requirement) |

**Report format:**
```
## Features ↔ PRD Traceability

Requirements coverage: 8/10 (80%)
❌ Uncovered requirements: FR-4, FR-7
⚠️ Orphan features (no PRD reference): F3.1

Traceability matrix: [show table]
```

---

### Check 4: Tasks ↔ Features Traceability
**Question:** Does every feature folder have tasks? Are tasks properly located?

**Process:**
1. Read `spec/features/_index.md` to get feature list
2. For each feature, check if `spec/features/F[X.Y]-[slug]/tasks.md` exists and has tasks
3. Do NOT load all tasks.md files at once — check one at a time or summarize

**Build traceability matrix:**

| Feature | Folder | tasks.md | Task Count | Status |
|---------|--------|----------|------------|--------|
| F1.1 | `F1.1-user-reg/` | ✅ Exists | 3 tasks | ✅ Has tasks |
| F1.2 | `F1.2-login/` | ✅ Exists | 0 tasks | ❌ No tasks |
| F2.1 | `F2.1-dashboard/` | ❌ Missing | — | ❌ No tasks.md |

**Report format:**
```
## Tasks ↔ Features Traceability

Feature folders: 15
Features with tasks: 12/15 (80%)
❌ Features without tasks: F1.2, F2.3, F4.1
❌ Missing tasks.md: F2.1

Note: Tasks are co-located in feature folders at spec/features/F[X.Y]-[slug]/tasks.md
```

---

### Check 4b: Feature Folder Structure
**Question:** Does each feature folder have the required files?

**Required structure per feature:**
```
spec/features/F[X.Y]-[slug]/
├── feature.md    # Required
├── tasks.md      # Required (can be empty)
└── references/   # Optional
```

**Check each folder:**
| Feature | feature.md | tasks.md | Status |
|---------|------------|----------|--------|
| F1.1 | ✅ | ✅ | ✅ Valid |
| F1.2 | ✅ | ❌ | ⚠️ Missing tasks.md |
| F2.1 | ❌ | ✅ | ❌ Missing feature.md |

**Report format:**
```
## Feature Folder Structure

Valid folders: 13/15
⚠️ F1.2: Missing tasks.md
❌ F2.1: Missing feature.md (critical)
```

---

### Check 5: Persona Consistency (if personas.md exists)
**Question:** Are personas consistently referenced across all specs?

**Skip condition:** If `spec/personas.md` does not exist, skip this check and report:
```
## Persona Consistency

⏭️ Skipped — No spec/personas.md found. Personas are optional.
   To enable persona tracking, run `/create-persona`.
```

**If spec/personas.md exists, verify:**
- [ ] All @PersonaName references in spec/PRD.md exist in spec/personas.md
- [ ] All @PersonaName references in feature.md files exist in spec/personas.md
- [ ] All @PersonaName references in tasks.md files exist in spec/personas.md
- [ ] All defined personas are actually used somewhere
- [ ] Persona names are spelled consistently (exact match)

**Note:** Use `_index.md` to identify features, then spot-check persona references in individual feature folders.

**Build persona usage matrix:**

| Persona | In personas.md | In PRD | In Features | In Tasks |
|---------|---------------|--------|-------------|----------|
| @Alex Admin | ✅ Defined | ✅ Used | ✅ Used | ✅ Used |
| @Dev Dana | ✅ Defined | ✅ Used | ❌ Not used | ❌ Not used |
| @Unknown User | ❌ Not defined | — | ⚠️ Referenced | — |

**Report format:**
```
## Persona Consistency

Defined personas: 3
Referenced personas: 4

✅ Consistent: @Alex Admin (defined, used in all specs)
⚠️ Unused: @Dev Dana (defined but never referenced in features/tasks)
❌ Undefined: @Unknown User referenced in spec/features.md but not in spec/personas.md
❌ Typo detected: @Alex the Admin vs @Alex Admin (inconsistent naming)
```

---

### Check 6: Reference Integrity (if references/ exists)
**Question:** Do all referenced files actually exist?

**Skip condition:** If `spec/references/` folder does not exist, skip this check and report:
```
## Reference Integrity

⏭️ Skipped — No spec/references/ folder found. References are optional.
```

**If spec/references/ exists, verify:**
- [ ] All `[spec/references/...]` links in spec/PRD.md point to existing files
- [ ] All `[spec/references/...]` links in spec/features.md point to existing files
- [ ] All `[spec/references/...]` links in spec/architecture.md point to existing files
- [ ] No orphan files in spec/references/ that aren't linked anywhere (warning only)

**Report format:**
```
## Reference Integrity

Files in spec/references/: 8
Referenced in specs: 6

✅ Valid: spec/references/mockups/dashboard.png (linked in spec/PRD.md, spec/features.md)
✅ Valid: spec/references/diagrams/architecture.drawio (linked in spec/architecture.md)
❌ Broken link: spec/references/mockups/old-design.png (referenced in spec/PRD.md but file missing)
⚠️ Orphan file: spec/references/docs/notes.txt (not referenced anywhere)
```

---

### Check 7: Rules ↔ Architecture Alignment
**Question:** Do the rules match the technology stack in spec/architecture.md?

**Verify:**
- [ ] Rules exist for each major technology in the stack
- [ ] No rules for technologies not in the stack
- [ ] Rule file patterns (globs) match project structure

**Report format:**
```
## Rules ↔ Architecture Alignment

Tech stack from spec/architecture.md:
- React ✅ Has rule: 020-react-components.mdc
- TypeScript ✅ Has rule: 021-typescript-strict.mdc
- PostgreSQL ❌ Missing rule for database
- Express ⚠️ Rule exists but not in stated stack

Rule coverage: 3/4 technologies (75%)
```

---

### Check 8: Skills ↔ Workflow Alignment
**Question:** Do skills exist for the workflows implied by spec/architecture.md?

**Verify:**
- [ ] Deployment skill exists if infrastructure is defined
- [ ] API skill exists if API design is defined
- [ ] Testing skill exists if testing requirements are defined

**Report format:**
```
## Skills ↔ Workflow Alignment

Workflows implied by architecture:
- Deployment: ✅ deploy/SKILL.md exists
- API development: ❌ No create-endpoint skill
- Database migrations: ⚠️ No skill (optional)

Workflow coverage: 1/2 critical workflows
```

---

### Check 9: Internal Consistency
**Question:** Are there any internal contradictions within documents?

**Verify:**
- [ ] No duplicate requirement IDs in spec/PRD.md
- [ ] No duplicate feature IDs in spec/features.md
- [ ] No duplicate task IDs in spec/todo.md
- [ ] Task dependencies reference existing tasks
- [ ] Feature dependencies reference existing features
- [ ] Task status counts match actual statuses

**Report format:**
```
## Internal Consistency

spec/PRD.md: ✅ No duplicates, IDs sequential
spec/features.md: ✅ No duplicates, IDs sequential
spec/todo.md: 
  ⚠️ Task T2.1.3 depends on T2.1.9 which doesn't exist
  ⚠️ Status count says 5 pending but found 7
```

---

### Check 10: Completeness Check
**Question:** Are all required sections present and populated?

**Verify each document has required sections:**

**spec/PRD.md:**
- [ ] Overview
- [ ] User Stories
- [ ] Functional Requirements
- [ ] Non-Functional Requirements
- [ ] Out of Scope

**spec/architecture.md:**
- [ ] System Overview
- [ ] Components
- [ ] Technology Decisions
- [ ] Data Model
- [ ] API Design (if applicable)
- [ ] Security Architecture

**spec/features.md:**
- [ ] Feature Map
- [ ] MVP Scope defined
- [ ] All features have descriptions

**spec/todo.md:**
- [ ] All tasks have acceptance criteria
- [ ] All tasks have estimates
- [ ] Status tracking is current

---

**Step 3: Generate Integrity Report**

Create a summary report:

```markdown
# Specification Integrity Report

> Generated: [DATE]
> Files analyzed: [list]

## Summary

| Check | Status | Issues |
|-------|--------|--------|
| PRD ↔ Discovery | ✅ Pass | 0 |
| Architecture ↔ PRD | ⚠️ Warning | 2 |
| Features ↔ PRD | ❌ Fail | 3 |
| Tasks ↔ Features | ✅ Pass | 0 |
| Persona Consistency | ⏭️ Skipped | — |
| Reference Integrity | ✅ Pass | 0 |
| Rules ↔ Architecture | ⚠️ Warning | 1 |
| Skills ↔ Workflows | ✅ Pass | 0 |
| Internal Consistency | ⚠️ Warning | 2 |
| Completeness | ✅ Pass | 0 |

**Overall Integrity: 78%** (7/9 applicable checks passing)

## Critical Issues (Must Fix)

1. **FR-4 has no implementing feature**
   - Location: spec/PRD.md line 45
   - Action: Run `/revise` to add feature or mark requirement as deferred

2. **Feature F2.1 has no tasks**
   - Location: spec/features.md line 78
   - Action: Run `/create-tasks` or `/revise` to add tasks

## Warnings (Should Review)

1. **PostgreSQL mentioned in architecture but no database rule**
   - Action: Run `/add-rule` to create database conventions

2. **Task dependency references non-existent task**
   - Location: spec/todo.md T2.1.3
   - Action: Fix dependency or create missing task

## Recommendations

1. [Prioritized recommendation]
2. [Next recommendation]
```

**Step 4: Offer Remediation**

After presenting the report, ask:

"I found [X] critical issues and [Y] warnings.

Would you like me to:
1. **Fix all** — Automatically fix what I can, prompt for decisions on the rest
2. **Fix critical only** — Address must-fix issues, leave warnings
3. **Review one by one** — Walk through each issue together
4. **Export report** — Save this report to `integrity-report.md` for later

Which approach?"

**Step 5: Execute Fixes (if requested)**

For each issue:
1. Explain what will be changed
2. Apply the fix using appropriate file edits
3. Confirm the fix was applied
4. Re-verify that specific check passes

After all fixes:
"Integrity fixes complete. Re-running verification..."
[Run abbreviated re-check]
"New integrity score: [X]%"

---

## Quick Verification Options

User can also run partial checks:

- `/verify prd` — Only check PRD alignment
- `/verify features` — Only check feature traceability
- `/verify tasks` — Only check task traceability
- `/verify rules` — Only check rules alignment
- `/verify full` — Run all checks (default)

---

## Token Efficiency

- Read files incrementally, not all at once
- Build indexes (requirement IDs, feature IDs, task IDs) rather than re-reading
- Summarize findings, don't quote entire documents
- Cache check results to avoid re-reading for fixes
