# PM Skills Repo — APIs & Agents

A collection of Claude Code skills (slash commands) tailored for Product Managers building APIs and AI agents. Drop this repo into your project or reference it as a shared skills source so your whole team gets consistent, PM-friendly shortcuts.

## What's inside

| Category | Skill | What it does |
|---|---|---|
| **API Design** | `/design-api` | Design a REST or GraphQL API from a product brief |
| **API Design** | `/openapi-spec` | Generate an OpenAPI 3.1 spec from a description or existing code |
| **API Design** | `/api-review` | Review an API design for consistency, security & usability |
| **Agents** | `/design-agent` | Design an AI agent: goal, tools, memory, and guardrails |
| **Agents** | `/agent-system-prompt` | Write or refine a system prompt for an AI agent |
| **Agents** | `/agent-tools` | Define tool schemas (function calling / MCP) for an agent |
| **PM Workflow** | `/prd` | Generate a Product Requirements Document |
| **PM Workflow** | `/user-stories` | Convert requirements into Agile user stories with acceptance criteria |
| **PM Workflow** | `/api-test-plan` | Write a test plan for an API — happy paths, edge cases, auth |

## Quick start

### Option A — copy skills into your project

```bash
cp -r .claude/skills /your-project/.claude/skills
```

Then add them to your project's `.claude/settings.json`:

```json
{
  "skills": {
    "dirs": [".claude/skills"]
  }
}
```

### Option B — use this repo directly in Claude Code on the web

Clone or fork this repo. The session-start hook (`.claude/hooks/session-start.sh`) will run automatically and prepare the environment.

## Using a skill

Type the slash command in Claude Code chat:

```
/design-api I need an API for a task management app. Users can create projects,
add tasks with due dates, assign tasks to team members, and get a dashboard
showing overdue items.
```

Claude will follow the skill's structured prompt and return a consistent, PM-ready output.

## Contributing

1. Add a new `.md` file under `.claude/skills/<category>/`
2. Follow the format used by existing skills (see any `.md` in the skills directory)
3. Update this README table
4. Open a PR

## Structure

```
.
├── README.md
└── .claude/
    ├── settings.json
    ├── hooks/
    │   └── session-start.sh
    └── skills/
        ├── api/
        │   ├── design-api.md
        │   ├── openapi-spec.md
        │   └── api-review.md
        ├── agents/
        │   ├── design-agent.md
        │   ├── agent-system-prompt.md
        │   └── agent-tools.md
        └── pm/
            ├── prd.md
            ├── user-stories.md
            └── api-test-plan.md
```
