# /create-persona

Create or update a user persona for consistent reference across all specifications.

## Instructions for Cursor

You will interview the user to define a persona, then save it to `personas.md` for reference throughout the project.

### Mode
Use **Plan Mode** for the interview. Switch to **Act Mode** for file creation.

### Process

**Step 1: Check Existing Personas**
Read `spec/personas.md` if it exists and list current personas:

"Current personas defined:
- [Persona 1 name] — [one-line summary]
- [Persona 2 name] — [one-line summary]

Would you like to:
1. Create a new persona
2. Update an existing persona
3. View a persona in detail"

If no spec/personas.md exists:
"No personas defined yet. Let's create your first one."

**Step 2: Interview for New Persona**
Ask these questions ONE AT A TIME:

1. **Identity**
   "What should we call this persona? (e.g., 'Alex the Admin', 'Developer Dana', 'End User Emma')"

2. **Role**
   "What is their role or title? What do they do day-to-day?"

3. **Goals**
   "What are their primary goals when using this product? What are they trying to accomplish?"

4. **Pain Points**
   "What frustrations or challenges do they currently face? What problems does this product solve for them?"

5. **Context**
   "What's their technical proficiency? What tools/systems do they currently use? Any relevant background?"

6. **Behaviors**
   "How often would they use this product? In what situations? Any specific workflows?"

7. **Success Criteria**
   "How would this persona measure success? What would make them say 'this product is great'?"

8. **Quote**
   "Give me a quote that captures this persona's mindset or a key thing they might say."

**Step 3: Generate Persona Card**
Create or append to `spec/personas.md`:

```markdown
# Personas

> Canonical user personas for this project. Reference by name in PRD, features, and tasks.
> 
> Last updated: [DATE]

---

## [Persona Name]

> "[Quote that captures their mindset]"

### Overview
| Attribute | Value |
|-----------|-------|
| **Role** | [Role/title] |
| **Tech Proficiency** | [Low/Medium/High] |
| **Usage Frequency** | [Daily/Weekly/Occasional] |

### Goals
- 🎯 [Primary goal 1]
- 🎯 [Primary goal 2]
- 🎯 [Primary goal 3]

### Pain Points
- 😤 [Frustration 1]
- 😤 [Frustration 2]
- 😤 [Frustration 3]

### Context & Background
[Paragraph about their situation, tools they use, relevant background]

### Key Behaviors
- [Behavior/workflow 1]
- [Behavior/workflow 2]

### Success Looks Like
- ✅ [Success criterion 1]
- ✅ [Success criterion 2]

### How to Reference
Use `@[Persona Name]` in specs to indicate this persona is relevant:
- In PRD: "As @[Persona Name], I want to..."
- In features: "Primary user: @[Persona Name]"
- In tasks: "Acceptance: @[Persona Name] can successfully..."

---

[Additional personas below...]
```

**Step 4: Update Cross-References**
After creating the persona, check if these files exist and offer to update them:

1. **spec/discovery.md** — Add persona to Users & Personas section
2. **spec/PRD.md** — Add/update user stories for this persona
3. **spec/features.md** — Tag relevant features with this persona

Ask: "Would you like me to update existing specs to reference @[Persona Name]?"

**Step 5: Confirm & Suggest**
"Persona '@[Name]' created and saved to `spec/personas.md`.

You can now reference this persona throughout your specs:
- PRD user stories: 'As @[Name], I want to...'
- Features: 'Primary user: @[Name]'
- Tasks: 'Verify @[Name] can complete the workflow'

Want to:
1. Create another persona
2. Update existing specs to reference this persona
3. Done for now"

---

## Updating Existing Personas

If user wants to update:
1. Show current persona details
2. Ask what needs to change
3. Apply updates to spec/personas.md
4. Offer to cascade changes to spec/PRD.md, spec/features.md where persona is referenced

---

## Persona Reference Syntax

Throughout all specs, personas should be referenced as `@PersonaName`:

**In spec/PRD.md:**
```markdown
### User Stories — @Alex the Admin
- As @Alex the Admin, I want to manage user permissions so that I can control access
```

**In spec/features.md:**
```markdown
#### F1.1: Role Management Dashboard
**Primary User:** @Alex the Admin
**Secondary Users:** @Developer Dana
```

**In spec/todo.md:**
```markdown
- [ ] **T1.1.1:** Build permissions grid
  - **Acceptance Criteria:**
    - [ ] @Alex the Admin can view all users and their roles
    - [ ] @Alex the Admin can modify roles with one click
```

---

## Token Efficiency
- Keep persona cards concise (aim for 20-30 lines each)
- Reference by name, don't copy full persona into other docs
- Link to personas.md rather than duplicating content
