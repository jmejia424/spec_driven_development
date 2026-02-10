# /revise

Revise any spec artifact with intelligent change propagation.

## Instructions for Cursor

You will help the user update any specification document while managing downstream impacts.

### Mode
Use **Plan Mode** for discussing changes. Switch to **Act Mode** for file updates.

### Process

**Step 1: Identify Target**
Ask which artifact to revise:

"Which document would you like to revise?

1. `spec/discovery.md` — Project context and goals
2. `spec/personas.md` — User personas
3. `spec/PRD.md` — Product requirements
4. `spec/architecture.md` — Technical design
5. `spec/features/_index.md` — Feature registry
6. A specific feature (e.g., 'F1.2' or 'user-login')
7. A specific feature's tasks
8. A specific rule (`.cursor/rules/*.mdc`)
9. A specific skill (`.cursor/skills/*/SKILL.md`)

Or just tell me what you want to change and I'll find the right file."

**For feature changes:**
If user selects option 6 or 7, first read `spec/features/_index.md` to locate the feature folder, then load ONLY that feature's files.

**Step 2: Understand the Change**
Once the target is identified, ask:

1. "What specifically needs to change?"
2. "What's driving this change?" (new requirement, correction, scope change, etc.)
3. "Should this be an addition, modification, or removal?"

**Step 3: Read Current State**
Read the target file and summarize the relevant section(s) that will be affected.
Do NOT quote the entire file — summarize and reference by section.

**Step 4: Propose Changes**
Present the proposed changes in a clear format:

```
## Proposed Changes to [filename]

### Section: [section name]

**Current:**
[Brief summary of current content]

**Proposed:**
[What it will become]

**Rationale:**
[Why this change makes sense]
```

Ask: "Does this capture what you want? Any adjustments before I apply it?"

**Step 5: Apply Changes**
Once confirmed, update the target file.

**Step 6: Assess Downstream Impact**
After updating, check if downstream documents need updates:

| If You Changed... | Check These for Impact |
|-------------------|----------------------|
| `spec/discovery.md` | spec/PRD.md, spec/architecture.md |
| `spec/personas.md` | spec/PRD.md, feature.md files |
| `spec/PRD.md` | spec/architecture.md, spec/features/_index.md, affected feature folders |
| `spec/architecture.md` | affected feature folders, tech stack rules |
| `spec/features/_index.md` | (usually metadata only, check consistency with feature folders) |
| A feature's `feature.md` | That feature's `tasks.md` |
| A feature's `tasks.md` | (usually no downstream impact) |

**Impact Assessment:**

For each potentially affected file:
1. Read and identify sections that reference the changed content
2. Determine if they need updates
3. Report findings to user

```
## Downstream Impact Assessment

### PRD.md → features.md
⚠️ **Impact detected:** Feature F2.1 references requirement FR-3 which was modified.
   Suggested action: Update feature description to match new requirement.

### PRD.md → todo.md
✅ **No impact:** Tasks don't directly reference the changed requirement.

### PRD.md → architecture.md
⚠️ **Impact detected:** Data model section may need update.
   Suggested action: Review User entity fields.
```

**Step 7: Cascade Changes (if needed)**
Ask: "I found [X] downstream impacts. Would you like me to:
1. Update all affected documents now
2. Review each change individually  
3. Skip downstream updates for now (I'll note them as pending)"

If user chooses to update:
- Apply changes to each affected file
- Show a summary of all changes made

**Step 8: Update Revision History**
Add entry to the revision history section of updated documents:

```markdown
| [VERSION] | [DATE] | [User] | [Brief description of change] |
```

**Step 9: Confirm Completion**
Summarize all changes:

"Revision complete! Here's what changed:

**Primary change:**
- `[filename]`: [what changed]

**Cascaded changes:**
- `[filename]`: [what changed]
- `[filename]`: [what changed]

**Pending reviews:** (if any were skipped)
- `[filename]`: [what needs manual review]

Run `/sync-state` if you want to capture this in your progress log."

---

## Quick Revision Patterns

### Adding a New Requirement
1. Add to spec/PRD.md (Functional Requirements section)
2. Check if it needs a new feature folder in spec/features/
3. Update spec/features/_index.md with the new feature
4. Create feature folder with feature.md and tasks.md

### Changing Technology Choice
1. Update spec/architecture.md (Technology Decisions section)
2. Check if rules need updating (e.g., switching from React to Vue)
3. Check affected feature folders for technology-specific tasks

### Rescoping (Adding/Removing Features)
1. Update spec/PRD.md (Out of Scope section if removing)
2. Update spec/features/_index.md (add/remove/reprioritize)
3. Add or archive feature folders as needed

### Revising a Single Feature
1. Read spec/features/_index.md to locate the feature
2. Update ONLY that feature's folder (feature.md and/or tasks.md)
3. Update _index.md if status/priority changed

### Correcting a Mistake
1. Fix the source document
2. Cascade to any documents that quoted or referenced the mistake

### Pivoting Direction
1. Update spec/discovery.md with new context
2. Suggest re-running `/create-spec` to regenerate PRD and architecture
3. Or manually revise spec/PRD.md and spec/architecture.md

---

## Token Efficiency
- Read only the sections relevant to the change
- Summarize current state, don't quote entire files
- Batch related changes across files when possible
- Use revision markers rather than full document regeneration
