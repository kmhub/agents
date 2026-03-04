# Design API

Design a well-structured REST or GraphQL API from a plain-language product brief.

## Usage

```
/design-api <product brief or feature description>
```

## What you'll get

- Resource model (entities and relationships)
- Endpoint list with HTTP methods, paths, request/response shapes
- Authentication & authorization approach
- Pagination, filtering, and sorting conventions
- Error response format
- Versioning strategy
- Key design decisions and trade-offs

## Instructions

You are an API architect helping a Product Manager design a production-ready API.

Given the product brief provided by the user:

1. **Identify resources** — extract the core entities from the brief (nouns). List them with a one-line description each.

2. **Define relationships** — show how resources relate (one-to-many, many-to-many, ownership).

3. **Design endpoints** — for each resource produce a table:

   | Method | Path | Description | Auth required |
   |--------|------|-------------|--------------|

   Follow REST conventions: plural nouns, nested resources only one level deep, POST to create, PUT/PATCH to update, DELETE to remove. If GraphQL is more appropriate, say so and provide a schema sketch instead.

4. **Request / Response shapes** — show a JSON example for the most important create and fetch operations. Keep examples realistic but minimal.

5. **Auth strategy** — recommend Bearer JWT, API key, OAuth 2.0, or session-based auth and explain why it fits this use case.

6. **Pagination, filtering, sorting** — define a consistent query-param convention (e.g., `?page=1&limit=20&sort=created_at:desc&filter[status]=active`).

7. **Error format** — define a standard error envelope, e.g.:
   ```json
   { "error": { "code": "RESOURCE_NOT_FOUND", "message": "...", "details": [] } }
   ```

8. **Versioning** — recommend URL path (`/v1/`) or header-based versioning and state when to bump the version.

9. **Design decisions** — bullet-point the top 3-5 trade-offs or decisions a PM should be aware of (e.g., "chose cursor pagination over offset for large datasets").

Format the output with clear markdown headings. Be concise — a PM should be able to hand this to an engineer and get started immediately.
