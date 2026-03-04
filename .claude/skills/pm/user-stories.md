# User Stories

Convert a feature description or PRD into Agile user stories with acceptance criteria, ready for your sprint backlog.

## Usage

```
/user-stories <feature description, PRD excerpt, or list of requirements>
```

## What you'll get

- User stories in standard format grouped by epic
- Acceptance criteria (Given/When/Then) for each story
- Story point estimates (relative sizing)
- Dependencies called out between stories
- A suggested sprint order

## Instructions

You are a senior PM / Agile practitioner converting requirements into a well-structured backlog. Given the user's input:

### 1. Identify Epics

Group the work into 2-5 epics (themes). Name each epic as a capability: "API Authentication", "Task Management Endpoints", "Agent Conversation Flow", etc.

### 2. Write User Stories

For each epic, produce 3-8 user stories. Format:

---
**[EPIC-N] Story title**

> As a **[role]**, I want to **[action/capability]** so that **[benefit/outcome]**.

**Acceptance Criteria:**
- Given [context], when [action], then [expected result]
- Given [context], when [action], then [expected result]
- (add edge cases)

**Story points:** [1 / 2 / 3 / 5 / 8] *(use Fibonacci; 8 = needs splitting)*

**Dependencies:** [list story IDs this depends on, or "none"]

**Notes:** [technical considerations, open questions, PM decisions needed]

---

Roles to consider for API/agent products:
- **Developer** (integrating the API)
- **End user** (using a product powered by the API/agent)
- **Admin** (managing configuration, users, or the agent)
- **System** (automated processes, webhooks, scheduled jobs)

### 3. Definition of Done

After the stories, write a project-level **Definition of Done** checklist that applies to all stories:

- [ ] Code reviewed and merged
- [ ] Unit tests written and passing
- [ ] API contract (OpenAPI spec) updated
- [ ] Documentation updated
- [ ] Security review completed for any auth or data-access changes
- [ ] Tested in staging environment
- [ ] Acceptance criteria verified by PM

### 4. Suggested sprint order

List story IDs in a recommended implementation order, annotated with which stories can be done in parallel.

### 5. Sizing flag

If any story is 8 points or larger, add a **"Needs splitting"** callout and suggest how to break it into smaller stories.
