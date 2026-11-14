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
                              ┌───────────────────────────┤
                              ▼                           ▼
              /data/asclepius.db (SQLite)       socket proxy (read only)
                                                          │
                                                          ▼
                                                 /var/run/docker.sock
```

## Log collection

The collector is a background task of the API (`app/services/collector.py`).

1. It gets the list of containers from the Docker API.
2. For each running container, it opens the log stream and reads each new line.
3. It masks the secrets in the line: passwords, tokens, API keys, URL credentials and JWTs become `[REDACTED]`.
4. It writes the lines to SQLite in batches: each second, or each 200 lines.
5. It sends the stored lines to the open log views.
6. It reads the Docker events. When a container starts, the collector opens its log stream.

The collector uses a socket proxy that permits only read requests on the containers and the events. Asclepius never mounts the Docker socket. See [ADR-010](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0010-log-collection-through-a-read-only-socket-proxy.md).

After a restart, the collector continues from the last stored line of each container. A job deletes the lines older than `LOG_RETENTION_HOURS` each hour.

A container with the label `asclepius.ignore=true` is not collected.

## Incident detection

The detector (`app/services/detector.py`) finds the incidents with rules. It does not use the LLM. See [ADR-011](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0011-rules-fingerprints-and-context-for-incidents.md).

- **Line rules** are regular expressions. The detector applies them to each stored log line.
- **Event rules** watch the Docker events: an exit code other than 0, an OOM kill, an unhealthy container, and a restart loop (3 stops in 10 minutes).

When a rule matches:

1. The detector makes a fingerprint from the container, the rule and the message. Numbers, dates, UUIDs, IP addresses and hexadecimal values do not change the fingerprint.
2. If an open incident has the same fingerprint, its number of occurrences increases.
3. If a resolved incident has the same fingerprint, it opens again.
4. Else, a new incident opens.

An incident keeps a copy of the 20 log lines before the trigger and the 20 lines after it. An unhealthy incident also keeps the output of the last health checks. The lines of one container in the 2 seconds after a trigger make no new trigger: a message and its traceback make one incident.

An incident with no new occurrence for 24 hours (a setting) is resolved.

## Discord alerts

The notifier (`app/services/notifier.py`) posts a message to the Discord webhook when an incident opens, opens again or is resolved. It sends 10 messages per minute at most, and only from the severity that the settings give. See [ADR-012](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0012-discord-alerts.md).

### Containers API

| Route | Answer |
|---|---|
| `GET /api/v1/containers` | The containers, their state, their last log line time, and `docker_reachable`. |
| `GET /api/v1/containers/{name}/logs` | One page of log lines, oldest first. Parameters: `search`, `stream` (`stdout` or `stderr`), `before` (a line id), `limit` (1 to 1000). |
| `GET /api/v1/containers/{name}/logs/stream` | The new lines, live, as server-sent events. |

### Incidents, rules and settings API

| Route | Answer |
|---|---|
| `GET /api/v1/incidents` | One page of incidents, the most recent first, and the number of open incidents. Parameters: `status` (`open` or `resolved`), `container`, `before`, `limit`. |
| `GET /api/v1/incidents/{id}` | One incident with its log context. |
| `POST /api/v1/incidents/{id}/resolve` | Resolves the incident. |
| `POST /api/v1/incidents/{id}/reopen` | Opens the incident again. |
| `GET /api/v1/rules` | The detection rules. |
| `POST /api/v1/rules` | Adds a line rule. |
| `PUT /api/v1/rules/{id}` | Changes a rule: `enabled`, `severity`, `name`, `pattern` (line rules only). |
| `DELETE /api/v1/rules/{id}` | Deletes a custom rule. A built-in rule cannot be deleted. |
| `GET /api/v1/settings` | The settings. The webhook URL is never sent: only `discord_webhook_configured`. |
| `PUT /api/v1/settings` | Changes the settings. An empty `discord_webhook_url` removes the webhook. |
| `POST /api/v1/settings/discord/test` | Sends a test message to the given webhook, or to the saved one. |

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
| `pages/` | One component for each route: Incidents, one incident, Logs, the log view of one container, and Settings. |
| `components/` | The shared components. |
| `lib/` | The shared functions. |

The log view shows the stored lines, then adds the live lines from the server-sent events. It can search, filter on stdout or stderr, pause, and load older lines. Errors show in red and warnings in amber.

Each page fits on one screen: only the lists in the page scroll. The UI follows the light or dark mode of the system.

## Design decisions

The decisions and their reasons are in [`infra/adr/`](https://gitlab.com/personal6000245/project-asclepius/-/tree/main/infra/adr).
