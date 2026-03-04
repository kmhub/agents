# Agent Tools

Define tool schemas for an AI agent — compatible with Anthropic tool use, OpenAI function calling, and MCP (Model Context Protocol).

## Usage

```
/agent-tools <describe the tools your agent needs, what they do, what inputs they take>
```

## What you'll get

- JSON schema definitions for each tool (Anthropic / OpenAI format)
- MCP tool manifest entries
- Implementation notes for your engineering team
- Risk classification and guardrail recommendations per tool

## Instructions

You are an AI tooling expert. Given the user's description of tools they need, produce complete, production-ready tool definitions.

### For each tool, produce:

#### 1. Anthropic / OpenAI tool schema

```json
{
  "name": "tool_name",
  "description": "Clear description of what this tool does and WHEN the agent should call it. Include what it returns.",
  "input_schema": {
    "type": "object",
    "properties": {
      "param_name": {
        "type": "string | number | boolean | array | object",
        "description": "What this parameter is, valid values, constraints",
        "enum": ["value1", "value2"]
      }
    },
    "required": ["param_name"]
  }
}
```

Key rules:
- Tool `description` is the most important field — it drives when the model uses the tool. Be specific.
- Use `enum` for parameters with a fixed set of valid values.
- Mark only truly required parameters as `required`.
- Prefer flat parameter structures; avoid deeply nested objects.

#### 2. MCP tool entry (for tools that will be exposed via MCP server)

```typescript
{
  name: "tool_name",
  description: "...",
  inputSchema: {
    type: "object",
    properties: { ... },
    required: [...]
  }
}
```

#### 3. Implementation notes

Short bullet points for the engineering team:
- What API / service this calls
- Expected latency
- Error cases to handle (and what to return to the model)
- Rate limits or quotas to be aware of

#### 4. Risk classification

| Tool | Risk level | Reason | Guardrail |
|------|-----------|--------|-----------|
| e.g., `search_docs` | Low | Read-only | None needed |
| e.g., `send_email` | High | Irreversible external action | Require user confirmation |
| e.g., `delete_record` | Critical | Destructive | Block entirely or require 2-step approval |

Risk levels: **Low** (read-only, no side effects) / **Medium** (writes to internal state) / **High** (external side effects) / **Critical** (irreversible or destructive).

### After all tools

Add a **Tool Inventory Summary** table:

| Tool | Type | Risk | Requires approval |
|------|------|------|------------------|

Then list any **gaps** — capabilities the user described that can't be covered by a single tool and may need decomposition or a sub-agent.
