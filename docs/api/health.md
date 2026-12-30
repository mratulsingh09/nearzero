# Health API

Public health-check endpoints for uptime monitors and load balancers. No authentication is required, and responses include `Cache-Control: no-store`.

## `GET /api/v1/health` (also `GET /api/health`)

Checks whether the control plane is running and can reach its database.

- **Who may call it:** Anyone (unauthenticated).
- **Request:** No body or query parameters.
- **Response (`200 OK`):**

```json
{
  "status": "ok",
  "version": "0.1.0",
  "checks": {
    "database": "ok"
  }
}
```

- **Errors (`503 Service Unavailable`):** Returned when the database check fails:

```json
{
  "status": "degraded",
  "version": "0.1.0",
  "checks": {
    "database": "error"
  }
}
```
