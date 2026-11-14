# Architecture

## Overview

Asclepius is one Docker image. The image contains:

- **The API:** Python 3.15, FastAPI, SQLAlchemy and SQLite.
- **The web UI:** React 19, TypeScript, Vite, Tailwind CSS and TanStack Query. The API serves the built files.

```
Browser ──HTTPS──► Nginx Proxy Manager ──HTTP──► Asclepius (port 8000)
                                                   ├── /api/v1/*   API
                                                   ├── /healthz    liveness probe
                                                   ├── /readyz     readiness probe
                                                   └── /*          web UI
                                                          │
                                                          ▼
                                                  /data/asclepius.db (SQLite)
```

## API

The API code is in `api/app/`:

| Folder | Content |
|---|---|
| `api/v1/` | The routes. A route only reads the request and calls a service. |
| `services/` | The logic of the application. |
| `db/` | The SQLite engine, the models and the repositories. Only the repositories make queries. |
| `schemas/` | The Pydantic models of the requests and the responses. |
| `core/` | The settings, the logs, the middleware, the errors and the authentication. |

### Logs

The API writes one JSON line for each event, with structlog. Each line of a request has the request ID. The client can send its own ID in the `X-Request-ID` header. The API returns the ID in the same header.

### Errors

Each error response has this format:

```json
{"detail": "A message for the user", "request_id": "6f1c..."}
```

The API never shows a stack trace or an internal path.

### Authentication

Asclepius has one account. The first visitor creates it. After that, the setup is closed. The session is a JWT in an `HttpOnly` cookie. All the routes need a session, except the health probes and the login routes. See [ADR-006](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0006-one-account.md).

### Health probes

| Route | Answer |
|---|---|
| `GET /healthz` | `200` when the process runs. |
| `GET /readyz` | `200` when the database answers, else `503`. The Docker healthcheck uses it. |

## Web UI

The web UI code is in `web/src/`:

| Folder | Content |
|---|---|
| `api/` | The HTTP client and the TanStack Query hooks. The components never call `fetch`. |
| `pages/` | One component for each route. |
| `components/` | The shared components. |
| `lib/` | The shared functions. |

The UI follows the light or dark mode of the system.

## Design decisions

The decisions and their reasons are in [`infra/adr/`](https://gitlab.com/personal6000245/project-asclepius/-/tree/main/infra/adr).
