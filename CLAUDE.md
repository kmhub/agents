# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**Repository**: `kmhub/agents`
**Purpose**: Agents — an AI agents project (currently in early setup phase).
**Status**: Initial scaffolding. Source code and infrastructure are to be added.

## Repository Structure

```
agents/
├── README.md       # Project overview (minimal, to be expanded)
└── CLAUDE.md       # This file — guidance for AI assistants
```

As the project grows, update this section to reflect the actual layout.

## Git Workflow

### Branch Naming

- All Claude-driven feature branches must follow the pattern:
  `claude/<short-description>-<session-id>`
  Example: `claude/add-claude-documentation-fqadx`
- Human-authored branches should follow the project's standard convention (to be defined as the team grows).
- **Never push to `main` or `master` directly.**

### Commit Signing

Commits are **required to be signed** via SSH GPG:
- Signing key: `/home/claude/.ssh/commit_signing_key.pub`
- Config: `commit.gpgsign=true`
- Do **not** skip signing with `--no-gpg-sign` or `--no-verify`.

### Push Convention

Always push with tracking:
```bash
git push -u origin <branch-name>
```

If push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s). Do **not** retry on 403 (permission) errors — investigate the branch name first.

### Pull Requests

- Develop on your feature branch, then open a PR targeting `main`.
- PR titles should be concise (≤ 70 characters).
- Include a short summary and a test plan in the PR body.

## Development Conventions

### General

- Keep changes focused and minimal — avoid over-engineering.
- Do not add features, docstrings, or error handling beyond what is requested.
- Prefer editing existing files over creating new ones.
- Do not create documentation files (`.md`, `README`) unless explicitly requested.

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.
- Validate only at system boundaries (user input, external APIs); trust internal code.
- Do not commit secrets, credentials, or `.env` files.

### Code Style

*(To be defined when source code is added. Update this section with language/framework-specific linting, formatting, and testing conventions.)*

## Testing

*(No test infrastructure exists yet. Once added, document how to run tests here.)*

```bash
# Example — replace with actual commands once defined:
# npm test
# pytest
# cargo test
```

## Build & Deployment

*(No build or CI/CD pipeline exists yet. Document scripts and workflows here when added.)*

## Environment Variables

*(No environment variables defined yet. Add a `.env.example` file and document required variables here when the project requires them.)*

## Key Reminders for AI Assistants

1. This repo is in early-stage setup — do not assume any framework or language is in use.
2. Always work on the designated `claude/` feature branch; never commit directly to `main`.
3. Commit signing is mandatory — do not bypass it.
4. Update this `CLAUDE.md` whenever significant new structure, conventions, or tooling is introduced.
5. When the project grows, add language/framework-specific sections (linting rules, test commands, build steps).
