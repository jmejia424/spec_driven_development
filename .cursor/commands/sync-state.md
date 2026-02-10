# /sync-state

Summarize the current session and update progress tracking.

## Instructions for Cursor

You will capture the current session state, update `progress.md`, and prepare for context continuity.

### Mode
Use **Plan Mode** for analysis. Switch to **Act Mode** for file updates.

### Process

**Step 1: Gather State**
Collect information about the current session:

1. **Check spec/todo.md** — What tasks are in progress, completed this session, or blocked?
2. **Check recent file changes** — What files were created or modified?
3. **Review conversation** — What was discussed, decided, or discovered?
4. **Identify open questions** — What remains unresolved?

**Step 2: Update spec/todo.md**
If any tasks are out of sync with reality:
- Mark completed tasks as ✅ Complete
- Update in-progress tasks with notes
- Add newly discovered tasks
- Note any blockers

**Step 3: Generate/Update spec/progress.md**
Create or append to `spec/progress.md`:

```markdown
# Progress Log

## Session: [DATE] [TIME]

### Summary
[2-3 sentence summary of what was accomplished]

### Completed Tasks
- ✅ T[X.X.X]: [Task name] — [Brief completion note]
- ✅ T[X.X.X]: [Task name]

### In Progress
- 🔨 T[X.X.X]: [Task name] — [Current state and next action]

### Blocked
- ⏸️ T[X.X.X]: [Task name] — Blocked by: [reason]

### Key Decisions
- **[Decision topic]:** [What was decided and why]

### Discoveries
- [Important finding that affects future work]
- [Technical insight or constraint discovered]

### Open Questions
- [ ] [Unresolved question needing user input]
- [ ] [Technical question needing research]

### Files Changed
- `[file path]` — [What changed]
- `[file path]` — [What changed]

### Next Steps
1. [Most logical next task]
2. [Follow-up task]
3. [Task after that]

---

[Previous sessions remain below...]
```

**Step 4: Context Reset Guidance**
Provide instructions for resuming:

"Session state saved to `spec/progress.md`.

**To resume later:**
1. Start a new chat
2. Say: 'Continue working on [project name]. Check spec/progress.md for context.'
3. I'll read the progress log and pick up where we left off.

**Current state:**
- [X] tasks completed this session
- [Y] tasks in progress
- [Z] tasks blocked

**Recommended next task:** T[X.X.X] — [Task name]"

**Step 5: Optional Cleanup**
Ask if the user wants to:
- Archive completed tasks to a separate file
- Summarize and close long-running threads
- Update any spec documents based on discoveries

### Token Efficiency
- Summarize, don't transcribe
- Reference file paths, don't quote contents
- Keep progress entries scannable

### Session Boundary Detection
Proactively suggest running this command when:
- User says "that's all for now", "done for today", "taking a break"
- Context seems cluttered or confused
- Starting a significantly different task
- More than 10 messages since last sync
