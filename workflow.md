# Spec-Driven Development Workflow Guide

This guide walks you through the complete spec-driven development process using Cursor commands.

---

## Quick Reference

| Command | Purpose | Primary Output | Auto-Generated |
|---------|---------|----------------|----------------|
| `/init-project` | Define project goals and context | `discovery.md` | Priority-based rule |
| `/create-persona` | Define reusable user personas | `personas.md` | — |
| `/create-spec` | Generate specifications | `PRD.md`, `architecture.md` | Tech stack rules |
| `/create-plan` | Plan features before building | `plan.md` | — |
| `/create-features` | Create feature folders (all or selective) | `features/` | — |
| `/create-tasks` | Create tasks for one feature | `tasks.md` | Workflow skills |
| `/execute-task` | Plan and execute tasks | Code + updated `tasks.md` | — |
| `/revise` | Update any artifact | (modifies existing) | Cascades changes |
| `/verify` | Check specification integrity | Integrity report | Fix suggestions |
| `/add-rule` | Create custom AI rules | `.cursor/rules/*.mdc` | — |
| `/add-skill` | Create reusable skills | `.cursor/skills/*/SKILL.md` | — |
| `/sync-state` | Save session progress | `progress.md` | — |

---

## Complete Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SPEC-DRIVEN DEVELOPMENT                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  /init-project ──► discovery.md                                         │
│        │                 │                                              │
│        │                 ▼                                              │
│        │    (optional) /create-persona ──► personas.md ◄────────────┐   │
│        │                 │                   │                      │   │
│        │                 ▼                   │ (referenced if exists)   │
│        └───────► /create-spec ──────────────┼──────────────────┐    │   │
│                        │                    │                  │    │   │
│                        ├──► PRD.md ◄────────┘                  │    │   │
│                        │      │                                │    │   │
│                        └──► architecture.md ──► rules/         │    │   │
│                               │                                │    │   │
│                               ▼                                │    │   │
│                        /create-plan ──► plan.md                │    │   │
│                               │                                │    │   │
│                               ▼                                │    │   │
│                      /create-features ──► features/ ◄──────────┘    │   │
│                         (all or selective)    │                     │   │
│                               │               │                     │   │
│                               ▼               │                     │   │
│                       /create-tasks ──► tasks.md ◄──────────────────┘   │
│                        (one feature)      │                             │
│                               │           └──► skills/                  │
│                               ▼                                         │
│                        /execute-task ◄── Plan Mode (mandatory)          │
│                               │                                         │
│                        [IMPLEMENTATION]                                 │
│                               │                                         │
│                               ▼                                         │
│                        /sync-state ──► progress.md                      │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │  ANYTIME: /revise (update any artifact, cascades changes)        │   │
│  │  ANYTIME: /verify (check integrity across all artifacts)         │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Step-by-Step Workflow

### Phase 1: Discovery

**Command:** `/init-project`

Start every new project here. The AI will ask you 5-10 questions about:
- Project goals and success criteria
- Target users and personas
- Technology preferences and constraints
- Timeline and scope boundaries
- Integration requirements

**Output:** `spec/discovery.md` — A structured summary of your project context.

**Reference Materials (Optional):**
The AI will ask if you have reference materials to share:
- Design mockups or wireframes
- Existing documentation
- Screenshots of similar products
- Architecture diagrams

If yes, create a `spec/references/` folder and add your files there. They'll be linked throughout your specs.

**Tips:**
- Be specific about constraints (budget, timeline, team size)
- Mention any existing systems that must integrate
- Define what "done" looks like for this project

**Auto-Generated Rules:**
Based on your #1 quality priority, a starter rule is created:

| Priority | Generated Rule |
|----------|----------------|
| Security | `010-security-first.mdc` |
| Performance | `010-performance-first.mdc` |
| Code maintainability | `010-clean-code.mdc` |
| User experience | `010-ux-first.mdc` |
| Speed of development | `010-rapid-dev.mdc` |

---

### Phase 2: Personas (Optional)

**Command:** `/create-persona`

Optionally define reusable user personas that will be referenced throughout all specifications.

**When to use personas:**
- Multiple distinct user types with different needs
- Complex products where user context matters
- Teams that benefit from shared user understanding

**When to skip:**
- Simple projects with obvious users
- Internal tools with a single user type
- Rapid prototypes where formality isn't needed

**The AI will ask about:**
- Identity and role
- Goals and motivations
- Pain points and frustrations
- Technical proficiency
- Usage patterns
- Success criteria

**Output:** `spec/personas.md` — Canonical personas referenced as `@PersonaName` throughout specs.

**Example persona reference:**
```markdown
## @Alex the Admin
> "I need to manage 50+ users without it becoming my full-time job."

### Goals
- 🎯 Quickly onboard new team members
- 🎯 Audit user activity without complex queries
```

**How personas are used:**
| Document | Usage |
|----------|-------|
| PRD.md | "As @Alex the Admin, I want to..." |
| features.md | "Primary User: @Alex the Admin" |
| todo.md | "Acceptance: @Alex the Admin can successfully..." |

**Tips:**
- Create 2-4 distinct personas (more becomes hard to track)
- Make personas specific, not generic
- Include a memorable quote that captures their mindset

---

### Phase 3: Specification

**Command:** `/create-spec`

The AI reads your `discovery.md` and `personas.md`, asks clarifying questions, then generates:

1. **spec/PRD.md** — Product Requirements Document
   - User stories (organized by persona)
   - Functional requirements
   - Non-functional requirements
   - Acceptance criteria

2. **spec/architecture.md** — Technical Architecture
   - System components
   - Technology choices with rationale
   - Data models
   - API contracts
   - Infrastructure decisions

**Tips:**
- Review the generated specs carefully
- Ask follow-up questions if anything is unclear
- The PRD becomes the source of truth for all future work

**Auto-Generated Rules:**
Based on your tech stack, relevant rules are created:

| Technology | Generated Rule |
|------------|----------------|
| React/Next.js | `020-react-components.mdc` |
| Vue/Nuxt | `020-vue-components.mdc` |
| FastAPI | `020-fastapi-routes.mdc` |
| Django | `020-django-patterns.mdc` |
| Express | `020-express-routes.mdc` |
| TypeScript | `021-typescript-strict.mdc` |
| PostgreSQL/MySQL | `030-database-queries.mdc` |
| REST API | `025-api-conventions.mdc` |
| GraphQL | `025-graphql-schema.mdc` |

---

### Phase 3.5: Feature Planning

**Command:** `/create-plan`

Before creating feature folders, generate an executive summary of all planned features:

**Output:** `spec/plan.md` containing:
- Executive summary of the product
- Feature list with IDs, names, epics, priorities, summaries
- References to PRD requirements (FR-1, FR-2, etc.)
- MVP vs Post-MVP grouping
- Dependency overview
- Key technical notes from architecture.md

**Why this step matters:**
- Review and adjust feature scope BEFORE committing to folder structure
- Lightweight document (~50-100 lines) for quick reference
- Add new features to the plan anytime, then create them selectively

**Tips:**
- Keep feature summaries to one line
- Reference PRD requirements by ID, not full text
- Use this as your "feature roadmap"

---

### Phase 4: Feature Breakdown

**Command:** `/create-features`

Creates **folder-per-feature structure** from your plan — all at once or selectively:

```
spec/features/
├── _index.md              # Lightweight registry (read first!)
├── F1.1-user-registration/
│   ├── feature.md         # Feature details
│   ├── tasks.md           # Tasks (populated by /create-tasks)
│   └── references/        # Feature-specific mockups
├── F1.2-user-login/
└── ...
```

**Creation modes:**
- **All features** — Create folders for everything in plan.md
- **Selective** — Create specific feature(s) by ID (e.g., `F1.1` or `F1.1, F1.2`)

**Incremental workflow:**
1. Add a new feature to `spec/plan.md`
2. Run `/create-features F2.5` to create just that feature's folder
3. Existing features remain untouched

**The `_index.md` file:**
- Lightweight registry of all features (~50-100 lines)
- Contains: IDs, names, epics, priorities, statuses, dependencies
- **AI reads this FIRST** to identify relevant features
- Updated incrementally when adding features

**Tips:**
- Features should be user-facing and demonstrable
- Each feature should deliver standalone value
- Dependencies help determine implementation order
- The folder structure keeps context focused

---

### Phase 5: Task Planning

**Command:** `/create-tasks`

Populates `tasks.md` for **one feature at a time**:
- Specify which feature to create tasks for (e.g., `F1.1`)
- Each task is small enough to complete in one session
- Tasks include persona-based acceptance criteria
- Status tracking (pending, in-progress, done, blocked)

**Single-feature focus:**
This command intentionally works on ONE feature at a time to ensure:
- Thoughtful task breakdown for each feature
- Customization per feature (testing approach, documentation needs)
- Focused context and token efficiency

**Tasks are co-located with features:**
```
spec/features/F1.1-user-registration/
├── feature.md    # Feature definition
└── tasks.md      # Tasks for THIS feature only
```

**Tips:**
- A good task takes 15-60 minutes to complete
- Each task should be independently testable
- Run `/create-tasks` again to create tasks for another feature

**Auto-Generated Skills:**
Based on your architecture, workflow skills are created:

| Architecture Element | Generated Skill |
|---------------------|-----------------|
| Deployment infrastructure | `deploy/SKILL.md` |
| Database setup | `database-setup/SKILL.md` |
| API development | `create-endpoint/SKILL.md` |
| Testing requirements | `test-feature/SKILL.md` |
| CI/CD pipeline | `release/SKILL.md` |

These skills provide guided workflows for common tasks. Invoke them naturally:
- "Deploy to staging"
- "Create an endpoint for users"
- "Test the authentication feature"

---

### Phase 6: Implementation

**Command:** `/execute-task`

Now you're ready to implement! This command enforces a **plan-first approach** — you MUST plan before coding.

**How It Works:**

```
/execute-task
      │
      ▼
┌─────────────────────────────────────┐
│  Step 1: Select Target              │
│  - Single task (T1.2.3)             │
│  - All tasks for feature (F1.2)     │
│  - Next recommended task            │
└─────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────┐
│  Step 2: Load Context (Minimal)     │
│  - _index.md → target feature only  │
│  - feature.md + tasks.md            │
│  - architecture.md constraints      │
└─────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────┐
│  Step 3: PLAN MODE (Mandatory)      │  ◄── Cannot skip!
│  - Execution plan presented         │
│  - Implementation approach          │
│  - Acceptance criteria mapping      │
│  - Risks identified                 │
└─────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────┐
│  Step 4: Get Approval               │
│  - ✅ Approve → proceed             │
│  - 🔄 Revise → adjust plan          │
│  - ❌ Cancel → stop                 │
└─────────────────────────────────────┘
      │ (only after approval)
      ▼
┌─────────────────────────────────────┐
│  Step 5: ACT MODE (Execute)         │
│  - Implement per approved plan      │
│  - Update tasks.md in real-time     │
│  - Verify acceptance criteria       │
└─────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────┐
│  Step 6: Report & Next              │
│  - Summary of completed work        │
│  - Files created/modified           │
│  - Recommend next task              │
└─────────────────────────────────────┘
```

**Usage Examples:**

```bash
# Execute a specific task
/execute-task T1.2.3

# Execute all tasks for a feature
/execute-task F1.2

# Let the AI recommend what's next
/execute-task next
```

**Why Plan Mode is Mandatory:**

1. **Prevents blind coding** — Forces consideration of approach before implementation
2. **Catches issues early** — Dependencies, blockers, and risks identified upfront
3. **Enables review** — You can adjust the plan before any code is written
4. **Documents decisions** — The plan becomes part of the implementation record

**Context-Efficient Implementation:**
```
1. AI reads spec/features/_index.md (lightweight)
2. AI identifies the relevant feature (e.g., F1.2)
3. AI loads ONLY that feature folder:
   - F1.2-user-login/feature.md
   - F1.2-user-login/tasks.md
4. Total context: ~150 lines (vs 2000+ if loading everything)
```

**Before coding, the AI will:**
1. Read `spec/features/_index.md` to find the relevant feature
2. Load ONLY that feature's folder
3. Verify the task exists in the feature's `tasks.md`
4. Review `spec/architecture.md` for technical constraints
5. Present a detailed execution plan and wait for approval

**After each task, the AI will:**
1. Mark completed tasks in the feature's `tasks.md`
2. Update `_index.md` status if feature status changed
3. Note any blockers or discoveries
4. Suggest the next logical task

**Deviation Handling:**

If the AI needs to deviate from the approved plan during implementation:
- It will pause and explain the issue
- Present options: proceed with change, revise full plan, or cancel
- You maintain control over significant changes

---

### Anytime: Revising Artifacts

**Command:** `/revise`

Update any specification document with intelligent change propagation.

**How it works:**
1. Select which artifact to revise (or describe what you want to change)
2. Explain what needs to change and why
3. Review the proposed changes
4. AI applies changes and checks for downstream impacts
5. Choose to cascade changes to affected documents or handle manually

**Change Propagation:**

```
spec/discovery.md ──► spec/PRD.md ──► spec/features.md ──► spec/todo.md
       │                   │
       │                   └──► spec/architecture.md ──► rules/
       │
       └──► spec/personas.md ──► spec/PRD.md, spec/features.md, spec/todo.md
```

**Common Revision Scenarios:**

| Scenario | What Happens |
|----------|--------------|
| Add new requirement | Updates PRD → suggests new feature → suggests new tasks |
| Change tech stack | Updates architecture → updates/creates rules |
| Rescope features | Updates features → adds/removes tasks |
| Add/modify persona | Updates personas.md → cascades to PRD user stories |
| Fix a mistake | Updates source → cascades to any referencing docs |

**Tips:**
- You can revise at any point, not just at the end
- The AI tracks revision history in each document
- Use `/sync-state` after major revisions to log the changes

---

### Anytime: Verifying Integrity

**Command:** `/verify`

Audit all specification documents to ensure alignment and consistency.

**What it checks:**

| Check | Question Answered |
|-------|-------------------|
| PRD ↔ Discovery | Does PRD reflect the original goals? |
| Architecture ↔ PRD | Does architecture support all requirements? |
| Features ↔ PRD | Does every requirement have a feature? Vice versa? |
| Tasks ↔ Features | Does every feature have tasks? No orphan tasks? |
| Persona Consistency | Are personas consistent? (skipped if no personas.md) |
| Reference Integrity | Do all referenced files exist? (skipped if no references/) |
| Rules ↔ Architecture | Do rules match the tech stack? |
| Skills ↔ Workflows | Do skills exist for defined workflows? |
| Internal Consistency | Any duplicate IDs? Broken dependencies? |
| Completeness | Are all required sections populated? |

**Output:**
```
# Specification Integrity Report

| Check | Status | Issues |
|-------|--------|--------|
| PRD ↔ Discovery | ✅ Pass | 0 |
| Features ↔ PRD | ❌ Fail | 2 |
| Persona Consistency | ⚠️ Warning | 1 |
| Tasks ↔ Features | ✅ Pass | 0 |
...

Overall Integrity: 78%
```

**Partial checks available:**
- `/verify prd` — Only PRD alignment
- `/verify features` — Only feature traceability
- `/verify tasks` — Only task traceability
- `/verify personas` — Only persona consistency
- `/verify references` — Only reference file integrity
- `/verify rules` — Only rules alignment

**After verification:**
The AI offers to automatically fix issues or walk through them one by one.

**When to run:**
- After major revisions
- Before starting implementation
- When something feels "off"
- Periodically during long projects

---

### Ongoing: Custom Rules

**Command:** `/add-rule`

Create project-specific AI rules for:
- Code style enforcement
- File naming conventions
- Framework-specific patterns
- Security requirements

Rules are saved to `.cursor/rules/*.mdc` and automatically applied.

---

### Ongoing: Reusable Skills

**Command:** `/add-skill`

Create skills for complex, repeatable processes:
- Deployment procedures
- Testing workflows
- Documentation generation
- Code review checklists

Skills live in `.cursor/skills/*/SKILL.md`.

---

### Session Management

**Command:** `/sync-state`

Run this before ending a session or when context gets cluttered:
- Summarizes what was accomplished
- Updates `spec/progress.md` with session notes
- Lists open questions and next steps
- Helps the next session pick up smoothly

---

## Best Practices

### 1. Always Start with Specs
Never jump into coding without running at least `/init-project` and `/create-spec`.

### 2. Consider Personas (Optional)
If your project has multiple distinct user types, run `/create-persona` to formalize them. Otherwise, the workflow works fine using role descriptions from discovery.

### 3. Keep Todo Updated
Mark tasks complete immediately. This helps the AI stay oriented.

### 4. Use Plan Mode for Documents
Draft all specification documents in Plan mode for better quality.

### 5. Use /execute-task for Implementation
Always use `/execute-task` to implement tasks — it enforces Plan Mode first to design the approach, then switches to Act Mode for coding. This prevents blind implementation and catches issues early.

### 6. Verify Periodically
Run `/verify` after major changes to catch drift early.

### 7. Sync Regularly
Run `/sync-state` at natural breakpoints to preserve context.

### 8. Trust the Process
If you feel the urge to skip ahead, that's usually a sign the specs need more work.

---

## Context Efficiency: The _index.md Pattern

**CRITICAL:** The framework uses `_index.md` files to minimize token usage.

### How It Works

```
User: "Work on the login feature"

AI Process:
1. Read spec/features/_index.md (~50 lines)
2. Find: F1.2 = "User Login" in folder F1.2-user-login/
3. Load ONLY F1.2-user-login/feature.md (~50 lines)
4. Load ONLY F1.2-user-login/tasks.md (~50 lines)

Total: ~150 lines loaded
Without _index.md: 2000+ lines (all features)
```

### What to Load When

| Question | Load |
|----------|------|
| "What features exist?" | `_index.md` only |
| "Work on F1.2" | `_index.md` → `F1.2-[slug]/` |
| "Status of Epic 1?" | `_index.md` only |
| "Task T1.2.3?" | `_index.md` → `F1.2-[slug]/tasks.md` |

### Enforced by Agent.md and Rules

Both `Agent.md` and `000-sdd-enforcer.mdc` require:
- Always read `_index.md` before loading feature folders
- Never load all feature folders at once
- Reference features by ID, don't copy their content

---

## Troubleshooting

**"The AI is writing code without checking specs"**
→ Ensure `000-sdd-enforcer.mdc` exists in `.cursor/rules/`

**"My todo.md is out of sync"**
→ Run `/verify tasks` to check alignment, then `/revise` to fix

**"Something feels off but I can't pinpoint it"**
→ Run `/verify` for a full integrity audit

**"The AI is using too many tokens"**
→ Remind it to use `_index.md` and load only the relevant feature folder
→ Remind it to reference files instead of quoting them

**"I need to change requirements mid-project"**
→ Run `/revise` — it will update PRD.md and cascade changes to feature folders

**"Personas feel inconsistent across documents"**
→ Run `/verify personas` to find mismatches, then `/revise` to fix
→ Note: If you haven't created personas.md, this check is skipped

---

## File Reference

```
project-root/
├── Agent.md              # AI persona definition (framework)
├── workflow.md           # This guide (framework)
├── spec/                 # All project-specific specs
│   ├── discovery.md      # Project context (from /init-project)
│   ├── personas.md       # User personas (optional, from /create-persona)
│   ├── PRD.md            # Requirements (from /create-spec)
│   ├── architecture.md   # Technical design (from /create-spec)
│   ├── plan.md           # Feature plan/executive summary (from /create-plan)
│   ├── progress.md       # Session summaries (from /sync-state)
│   ├── references/       # Shared reference materials (optional)
│   │   ├── mockups/
│   │   ├── diagrams/
│   │   └── docs/
│   └── features/         # Folder-per-feature structure
│       ├── _index.md     # Lightweight feature registry (ALWAYS READ FIRST)
│       ├── F1.1-user-registration/
│       │   ├── feature.md      # Feature details
│       │   ├── tasks.md        # Tasks for this feature
│       │   └── references/     # Feature-specific mockups (optional)
│       ├── F1.2-user-login/
│       │   ├── feature.md
│       │   ├── tasks.md
│       │   └── references/
│       └── ...
    ├── rules/                # AI behavior rules
    │   ├── 000-sdd-enforcer.mdc    # Global enforcement rule
    │   ├── 010-[priority].mdc      # Auto: from /init-project
    │   ├── 020-[framework].mdc     # Auto: from /create-spec
    │   ├── 021-typescript.mdc      # Auto: if TypeScript
    │   ├── 025-api-conventions.mdc # Auto: if API project
    │   └── 030-database.mdc        # Auto: if database
    ├── commands/             # Workflow commands
    │   ├── init-project.md
    │   ├── create-persona.md
    │   ├── create-spec.md
    │   ├── create-plan.md
    │   ├── create-features.md
    │   ├── create-tasks.md
    │   ├── execute-task.md
    │   ├── revise.md
    │   ├── verify.md
    │   ├── add-rule.md
    │   ├── add-skill.md
    │   └── sync-state.md
    └── skills/               # Reusable workflows (auto-generated)
        ├── deploy/SKILL.md
        ├── create-endpoint/SKILL.md
        └── test-feature/SKILL.md
```

## Framework vs Project Files

The framework is designed to be portable. Copy it to start new projects:

**Framework files (copy these):**
- `Agent.md`
- `workflow.md`
- `.cursor/` folder (commands, rules, skills)

**Project files (generated per-project):**
- `spec/` folder (all specification documents)

---

## Auto-Generation Summary

The framework automatically creates rules and skills as you progress:

| Stage | What Gets Created |
|-------|-------------------|
| After `/init-project` | 1 rule based on your #1 quality priority |
| After `/create-spec` | Rules for each technology in your stack |
| After `/create-tasks` | Skills for workflows identified in architecture |

This gives you a "batteries included" experience while keeping everything customizable via `/add-rule` and `/add-skill`.

---

## Persona Reference Syntax

Throughout all specs, personas are referenced using `@PersonaName`:

```markdown
# In PRD.md
As @Alex the Admin, I want to manage user permissions...

# In features.md  
**Primary User:** @Alex the Admin

# In todo.md
- [ ] @Alex the Admin can successfully complete the workflow
```

This creates traceability from tasks all the way back to user needs, and `/verify` checks that all persona references are consistent.

**Without spec/personas.md:** Simply use role descriptions (e.g., "As an administrator, I want to..."). The workflow functions the same way — personas just add an extra layer of formalization and traceability.

---

## Reference Materials (Optional)

Store supporting documents, mockups, and diagrams in the `spec/references/` folder:

```
spec/references/
├── mockups/
│   ├── dashboard-v1.png
│   ├── login-flow.fig
│   └── mobile-views/
├── diagrams/
│   ├── architecture.drawio
│   └── data-flow.png
└── docs/
    ├── api-spec.yaml
    └── competitor-analysis.pdf
```

**Linking references in specs:**

```markdown
# In spec/PRD.md
### FR-1: User Dashboard
**Description:** Display user metrics and activity
**Reference:** [See: spec/references/mockups/dashboard-v1.png]

# In spec/features.md
#### F1.1: Dashboard Overview
**References:** [spec/references/mockups/dashboard-v1.png], [spec/references/diagrams/data-flow.png]

# In spec/architecture.md
## API Design
See full specification: [spec/references/docs/api-spec.yaml]
```

**Supported file types:**
- Images: `.png`, `.jpg`, `.gif`, `.svg`, `.webp`
- Design files: `.fig`, `.sketch`, `.xd` (reference only)
- Diagrams: `.drawio`, `.mermaid`, `.puml`
- Documents: `.pdf`, `.md`, `.txt`, `.yaml`, `.json`

**Tips:**
- Use descriptive filenames: `user-registration-flow.png` not `mockup1.png`
- Organize by type or feature as your project grows
- Reference materials are optional at every stage — add them when helpful
