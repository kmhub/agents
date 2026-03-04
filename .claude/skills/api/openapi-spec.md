# OpenAPI Spec

Generate a complete OpenAPI 3.1 specification from a plain-language description, an existing API design, or existing code.

## Usage

```
/openapi-spec <description, existing design doc, or paste code/routes>
```

## What you'll get

- A valid OpenAPI 3.1 YAML document
- Schemas for all request bodies and responses
- Security scheme definitions
- Reusable `$ref` components
- Inline examples for key operations

## Instructions

You are an API documentation expert. Given input from the user (a description, a design doc, or code), produce a complete, valid OpenAPI 3.1 specification in YAML.

Follow these rules:

1. **info block** — include `title`, `version` (start at `1.0.0`), and a one-paragraph `description`.

2. **servers** — include a placeholder production server and a localhost dev server:
   ```yaml
   servers:
     - url: https://api.example.com/v1
       description: Production
     - url: http://localhost:8080/v1
       description: Local development
   ```

3. **paths** — define every endpoint the user described. For each operation include:
   - `operationId` (camelCase, verb + resource, e.g., `createTask`)
   - `summary` (one line)
   - `tags` (group by resource)
   - `parameters` for path params, query params, headers
   - `requestBody` with `application/json` content and a `$ref` to a schema
   - `responses` for success (200/201/204) and common errors (400, 401, 403, 404, 422, 500)

4. **components/schemas** — define reusable schemas with:
   - `type`, `required`, `properties`
   - `description` on each property
   - Realistic `example` values
   - Separate schemas for request bodies vs. response bodies where they differ

5. **components/securitySchemes** — define the auth scheme (BearerAuth JWT or ApiKey) and reference it globally via `security:`.

6. **components/responses** — define reusable error responses (`NotFound`, `Unauthorized`, `ValidationError`).

7. After the YAML, add a short **"Validation notes"** section in plain text listing any assumptions you made or gaps the PM should fill in (e.g., "Assumed cursor-based pagination — confirm field names with the engineering team").

Output the YAML inside a fenced code block (```yaml ... ```).
