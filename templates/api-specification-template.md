# API Specification Template

| Metadata | Details |
| :--- | :--- |
| **API Name** | _[Service / Domain API Name]_ |
| **Version** | v1.0.0 |
| **Owner Team** | _[Team]_ |
| **Base URL (Prod)** | `https://api.outdesk.internal/api/v1/...` |
| **OpenAPI Contract** | _[Link to openapi.yaml]_ |
| **Last Updated** | YYYY-MM-DD |

## 1. Overview
_[Brief summary of the API's domain responsibility, consumers, and lifecycle status.]_

## 2. Authentication & Authorization
- **Auth Scheme:** OAuth 2.0 Bearer JWT (Microsoft Entra ID)
- **Required Scopes / Roles:** _[e.g., `orders.read`, `orders.write`]_
- **Rate Limit / Quota:** _[e.g., 100 requests/min per client]_

## 3. Common Headers
| Header | Required | Description |
| :--- | :--- | :--- |
| `Authorization` | Yes | `Bearer <access_token>` |
| `X-Correlation-ID` | Recommended | UUID for end-to-end distributed tracing |
| `Idempotency-Key` | Required on `POST` | Unique key preventing duplicate creation on retry |

## 4. Endpoints Summary
| Method | Path | Description | Auth Scope |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/resources` | List resources (paginated) | `resource.read` |
| `GET` | `/api/v1/resources/{id}` | Retrieve single resource | `resource.read` |
| `POST` | `/api/v1/resources` | Create resource | `resource.write` |
| `PATCH` | `/api/v1/resources/{id}` | Partially update resource | `resource.write` |

## 5. Endpoint Details

### `POST /api/v1/resources`
**Request Body:**
```json
{
  "name": "Example Resource",
  "externalReference": "REF-12345"
}
```

**Success Response (`201 Created`):**
```json
{
  "id": "res_01HXYZ",
  "name": "Example Resource",
  "externalReference": "REF-12345",
  "createdAt": "2026-12-03T00:00:00Z"
}
```

## 6. Error Responses
All errors conform to RFC 9457 Problem Details per [API Standards](../api-standards.md).

| HTTP Status | Scenario |
| :--- | :--- |
| `400 Bad Request` | Schema or business validation error |
| `401 Unauthorized` | Missing or invalid bearer token |
| `403 Forbidden` | Insufficient scope or role |
| `404 Not Found` | Resource does not exist |
| `409 Conflict` | Duplicate resource or state conflict |
| `429 Too Many Requests` | Rate limit exceeded (see `Retry-After`) |
| `500 Internal Server Error` | Unexpected server error |

## 7. Changelog & Deprecation Policy
- **v1.0.0:** Initial release.
