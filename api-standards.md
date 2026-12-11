# API Standards

| Metadata | Details |
| :--- | :--- |
| **Document Owner** | Integration & Platform Architecture |
| **Status** | Draft |
| **Last Updated** | 2026-12-03 |

## 1. Purpose

Define uniform design, versioning, security, error handling, and documentation standards for all internal and external REST APIs at OutDesk.

## 2. RESTful Design Conventions

- **Protocol:** HTTPS only (TLS 1.2+).
- **Naming:** Use plural, lowercase, kebab-case nouns for resources (e.g., `/api/v1/sales-orders`, `/api/v1/vehicles/{vehicleId}`).
- **HTTP Methods:**
  - `GET`: Read resource(s) (safe, idempotent)
  - `POST`: Create resource or trigger non-idempotent command (use `Idempotency-Key` header for retries)
  - `PUT`: Full replacement (idempotent)
  - `PATCH`: Partial update
  - `DELETE`: Remove or cancel resource
- **Payload Format:** JSON (`application/json`) with `camelCase` field names and ISO-8601 UTC timestamps (`YYYY-MM-DDTHH:mm:ssZ`).

## 3. Versioning & Lifecycle

- Use URI major versioning (`/api/v1/...`).
- Additive fields are non-breaking; removing/renaming fields or altering types requires a new major version.
- Deprecations must publish `Deprecation` / `Sunset` headers and follow a defined migration window.

## 4. Standard Error Format (RFC 9457 Problem Details)

```json
{
  "type": "https://api.outdesk.internal/errors/validation-failed",
  "title": "Validation Failed",
  "status": 400,
  "detail": "One or more fields failed validation.",
  "instance": "/api/v1/sales-orders",
  "correlationId": "c8f1a2b3-4567-89ab-cdef-0123456789ab",
  "errors": [
    { "field": "customerId", "message": "customerId is required" }
  ]
}
```

## 5. Pagination, Filtering & Rate Limiting

- Paginate all collection endpoints (`limit`, `cursor` or `page`/`pageSize`) with safe upper bounds.
- Enforce rate limiting and quotas at Azure API Management with standard `Retry-After` headers on `429 Too Many Requests`.

## 6. Security & Documentation

- Authenticate all APIs via OAuth 2.0 / OIDC JWTs (or managed identities for internal service calls); avoid long-lived static API keys where possible.
- Every API must maintain an OpenAPI 3.1 contract documented using the [API Specification Template](templates/api-specification-template.md).
