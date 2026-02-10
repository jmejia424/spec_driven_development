# /create-spec

Generate PRD.md and architecture.md from project discovery.

## Instructions for Cursor

You will read `discovery.md`, ask clarifying questions, then generate specification documents.

### Mode
Use **Plan Mode** for drafting. Switch to **Act Mode** only for final file creation.

### Prerequisites
Check if `spec/discovery.md` exists. If not:
```
I don't see a spec/discovery.md file. Please run `/init-project` first to 
establish your project context.
```

### Process

**Step 1: Read Discovery, Personas, and References**
Read `spec/discovery.md` and summarize the key points (don't quote the entire file).

Also check if `spec/personas.md` exists:
- If yes: Use defined personas for user stories (reference as @PersonaName)
- If no: Use user types described in spec/discovery.md (no @ prefix needed)

Check if `spec/references/` folder exists:
- If yes: List available reference materials and note which are relevant to requirements
- Reference materials in specs using: `[See: spec/references/filename.png]`

**Step 2: Identify Gaps**
Analyze the discovery document for gaps in:
- User stories and use cases
- Functional requirements
- Non-functional requirements (performance, security, scalability)
- Technical decisions that need to be made
- Integration points
- Data models

**Step 3: Clarifying Questions**
Ask 3-5 targeted questions to fill the gaps. Examples:
- "For the [persona], what's the most critical workflow they need?"
- "What authentication method should we use?"
- "What's the expected data volume in the first year?"
- "Should [feature] support offline mode?"

**Also ask about references (optional):**
"Do you have any additional reference materials for this phase?
- UI mockups or wireframes for specific features
- Technical diagrams
- Example API responses
- Screenshots of competitor features

If yes, add them to `spec/references/` and let me know."

Wait for answers before proceeding.

**Step 4: Generate spec/PRD.md**
Create `spec/PRD.md` with this structure:

```markdown
# Product Requirements Document

> Project: [Name from discovery]
> Version: 1.0
> Last Updated: [DATE]

## Overview

### Purpose
[1-2 sentence summary of what this product does]

### Background
[Why this product needs to exist]

## User Stories

> If `personas.md` exists, reference personas using @PersonaName syntax.
> Otherwise, use descriptive role names from discovery.md.

### [Persona or Role Name]
- As a [persona/role], I want to [action] so that [benefit]
- As a [persona/role], I want to [action] so that [benefit]

### [Persona or Role Name 2]
- As a [persona/role], I want to [action] so that [benefit]

[Continue for each persona in spec/personas.md, or each user type from spec/discovery.md]

## Functional Requirements

### FR-1: [Requirement Name]
**Description:** [What the system must do]
**Acceptance Criteria:**
- [ ] [Testable criterion]
- [ ] [Testable criterion]
**Priority:** [Must Have / Should Have / Nice to Have]

### FR-2: [Continue...]

## Non-Functional Requirements

### Performance
- [Specific, measurable performance requirements]

### Security
- [Authentication, authorization, data protection requirements]

### Scalability
- [Growth expectations and how system should handle them]

### Reliability
- [Uptime requirements, error handling expectations]

## Out of Scope
- [Explicitly excluded features from discovery.md]

## Reference Materials
> Links to supporting documents in `spec/references/` folder

| Requirement | Reference | Description |
|-------------|-----------|-------------|
| FR-1 | [spec/references/login-mockup.png] | Login screen design |
| FR-3 | [spec/references/api-spec.md] | Third-party API documentation |

## Glossary
| Term | Definition |
|------|------------|
| [Term] | [Definition] |

## Revision History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [DATE] | AI + [User] | Initial draft |
```

**Step 5: Generate spec/architecture.md**
Create `spec/architecture.md` with this structure:

```markdown
# Technical Architecture

> Project: [Name]
> Version: 1.0
> Last Updated: [DATE]

## System Overview

[High-level description of the system architecture]

## Architecture Diagram

```
[ASCII diagram or description of component relationships]
```

## Components

### [Component 1 Name]
**Purpose:** [What it does]
**Technology:** [Specific tech choices]
**Responsibilities:**
- [Responsibility 1]
- [Responsibility 2]

### [Component 2 Name]
[Continue for each major component]

## Technology Decisions

### Decision: [Topic, e.g., "Database Selection"]
**Choice:** [What was chosen]
**Rationale:** [Why this choice]
**Alternatives Considered:** [What else was evaluated]
**Trade-offs:** [Known limitations of this choice]

## Data Model

### [Entity 1]
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| [field] | [type] | [description] |

### [Entity 2]
[Continue for key entities]

## API Design

### [Endpoint/Interface 1]
**Method:** [GET/POST/etc. or function signature]
**Purpose:** [What it does]
**Request:** [Parameters or payload]
**Response:** [Return format]

## Infrastructure

### Deployment Architecture
[Description of deployment environment]

### Environments
| Environment | Purpose | URL/Location |
|-------------|---------|--------------|
| Development | Local dev | localhost |
| Staging | Pre-prod testing | [URL] |
| Production | Live system | [URL] |

## Security Architecture

### Authentication
[How users are authenticated]

### Authorization
[How permissions are managed]

### Data Protection
[Encryption, PII handling, etc.]

## Observability

### Logging
[Logging strategy]

### Monitoring
[Metrics and alerting approach]

## Open Technical Questions
- [ ] [Unresolved decision 1]
- [ ] [Unresolved decision 2]
```

**Step 6: Auto-Generate Tech Stack Rules**
Based on the technology choices in architecture.md, create relevant rules.

**Detection and Rule Mapping:**

| If Stack Includes... | Create Rule |
|---------------------|-------------|
| React/Next.js | `020-react-components.mdc` |
| Vue/Nuxt | `020-vue-components.mdc` |
| Python/FastAPI | `020-fastapi-routes.mdc` |
| Python/Django | `020-django-patterns.mdc` |
| Node/Express | `020-express-routes.mdc` |
| TypeScript | `021-typescript-strict.mdc` |
| PostgreSQL/MySQL | `030-database-queries.mdc` |
| REST API | `025-api-conventions.mdc` |
| GraphQL | `025-graphql-schema.mdc` |

**Rule Templates:**

For **React** projects, create `.cursor/rules/020-react-components.mdc`:
```markdown
---
description: React component patterns and best practices
globs: **/*.{tsx,jsx}
alwaysApply: false
---
# React Component Standards

## Component Structure
- One component per file
- Use functional components with hooks
- Props interface defined above component

## Naming
- PascalCase for components: `UserProfile.tsx`
- camelCase for hooks: `useUserData.ts`
- Handle files: `ComponentName.tsx`

## Patterns
- Prefer composition over prop drilling
- Use custom hooks for reusable logic
- Colocate styles, tests, and types with components

## State Management
- useState for local component state
- useContext for shared state (limited scope)
- External store for complex app state

## Prohibited
- Class components (unless required by library)
- Inline function definitions in JSX (performance)
- Index as key for dynamic lists
```

For **FastAPI** projects, create `.cursor/rules/020-fastapi-routes.mdc`:
```markdown
---
description: FastAPI route and endpoint patterns
globs: **/*.py
alwaysApply: false
---
# FastAPI Standards

## Route Organization
- Group routes by resource in separate files
- Use APIRouter for route grouping
- Consistent URL patterns: `/api/v1/{resource}`

## Request/Response
- Use Pydantic models for request/response schemas
- Define explicit status codes
- Return appropriate HTTP status codes

## Error Handling
- Use HTTPException for expected errors
- Custom exception handlers for domain errors
- Never expose internal errors to clients

## Dependencies
- Use Depends() for shared logic
- Database sessions as dependencies
- Auth as dependency injection
```

For **TypeScript** projects, create `.cursor/rules/021-typescript-strict.mdc`:
```markdown
---
description: TypeScript strict mode conventions
globs: **/*.{ts,tsx}
alwaysApply: false
---
# TypeScript Standards

## Type Safety
- No `any` type (use `unknown` if truly unknown)
- Explicit return types on functions
- Use strict null checks

## Interfaces vs Types
- Interfaces for object shapes
- Types for unions, intersections, primitives
- Prefix interfaces with `I` only if project convention

## Generics
- Use meaningful generic names: `TItem`, `TResponse`
- Constrain generics when possible
- Document complex generic types

## Imports
- Use absolute imports with path aliases
- Group imports: external, internal, types
```

For **REST API** projects, create `.cursor/rules/025-api-conventions.mdc`:
```markdown
---
description: REST API design conventions
globs: **/api/**/*.{ts,js,py}
alwaysApply: false
---
# REST API Conventions

## URL Structure
- Use nouns, not verbs: `/users` not `/getUsers`
- Plural resources: `/users`, `/orders`
- Nested resources: `/users/{id}/orders`

## HTTP Methods
- GET: Read (idempotent)
- POST: Create
- PUT: Full update (idempotent)
- PATCH: Partial update
- DELETE: Remove (idempotent)

## Response Format
- Consistent envelope: `{ data, meta, errors }`
- Include pagination for lists
- Use appropriate status codes

## Error Responses
- 400: Bad request (validation errors)
- 401: Unauthorized (no/invalid auth)
- 403: Forbidden (no permission)
- 404: Not found
- 500: Internal server error
```

For **Database** projects, create `.cursor/rules/030-database-queries.mdc`:
```markdown
---
description: Database query patterns and safety
globs: **/*.{ts,js,py,go}
alwaysApply: false
---
# Database Standards

## Query Safety
- Always use parameterized queries
- Never interpolate user input into SQL
- Validate input before querying

## Performance
- Add indexes for frequently queried columns
- Avoid SELECT * in production code
- Use LIMIT for potentially large result sets
- Watch for N+1 query patterns

## Transactions
- Use transactions for multi-step operations
- Keep transactions short
- Handle rollback scenarios

## Migrations
- Always create reversible migrations
- Test migrations on copy of production data
- Never modify deployed migrations
```

**Step 7: Review & Confirm**
Summarize what was created and ask:
"I've generated:
- `PRD.md` — Product requirements
- `architecture.md` — Technical architecture
- `.cursor/rules/[tech-specific].mdc` — [X] rules based on your tech stack

Rules created:
[List the rules created]

Questions:
1. Do the requirements capture your vision correctly?
2. Are there any technical decisions you disagree with?
3. Should I adjust priorities on any features?
4. Want me to customize any of the generated rules?

Once confirmed, run `/create-features` to break this into a feature list."

### Token Efficiency
- Reference spec/discovery.md by path, don't copy it entirely
- Summarize sections rather than quoting verbatim
- Use bullet points over prose where possible
