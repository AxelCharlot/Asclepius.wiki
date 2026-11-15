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
                     ┌────────────────────────────────────┼────────────────────────┐
                     ▼                                    ▼                        ▼
     /data/asclepius.db (SQLite)    socket proxy (read only)  actions proxy   llm: llama-server
                                                  │      (start, stop,      (Qwen3.5-4B, CPU)
                                                  │       restart only)
                                                  ▼            │
                                          /var/run/docker.sock ◄┘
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

## LLM analysis

The analyst (`app/services/analysis_service.py`) explains the incidents with a local model. See [ADR-013](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0013-incident-analysis-with-the-local-llm.md).

1. A new or reopened incident from the `error` severity (a setting) goes in a queue. A button in the UI also adds an incident to the queue.
2. One worker takes one analysis at a time: the CPU has room for one.
3. The prompt has the container, its image and state, the rule, the occurrences, the numbered log context and the last 5 incidents of the container.
4. `llama-server` must answer in a JSON schema: summary, probable cause, evidence lines, recommendations, a proposed action (`restart`, `start`, `stop` or `none`), its reason and a confidence. The schema makes the answer always valid JSON, and the evidence always real line numbers.
5. The result goes in the database with the exact prompt, the model name, the duration and the token counts.

In the chat, the model gets the incident, its last analysis and the conversation. The answer comes back word by word as server-sent events.

The user marks each analysis as useful or wrong, with an optional note. `GET /api/v1/dataset.jsonl` exports the analyses and their verdicts for a later fine-tuning. See [ADR-014](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0014-verdicts-make-a-fine-tuning-data-set.md).

## Remediation

The remediator (`app/services/remediation_service.py`) applies an action that the user approved. See [ADR-005](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0005-remediation-needs-approval.md) and [ADR-015](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0015-actions-proxy-check-and-audit-trail.md).

1. The user clicks an action in the web UI and confirms it. The action can come from the analysis or from the user.
2. Asclepius refuses the action if the container does not have the label `asclepius.remediate=true`, or if an other action runs on the same container.
3. Asclepius sends `restart`, `start` or `stop` to the actions proxy. This proxy permits only these endpoints.
4. Asclepius reads the container state every 2 seconds, for 30 seconds at most, through the read-only proxy. The action succeeds when the container is `running` (and `healthy`, if it has a health check) after a start or a restart, or `exited` after a stop.
5. The result goes in the audit trail and to Discord.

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

### Actions API

| Route | Answer |
|---|---|
| `POST /api/v1/incidents/{id}/actions` | Runs `restart`, `start` or `stop` (body: `action`, optional `analysis_id`). Answers `202`; `403` without the label; `409` if an action runs. |
| `GET /api/v1/incidents/{id}/actions` | The actions of the incident, the most recent first. |
| `GET /api/v1/actions` | The audit trail. Parameters: `before`, `limit`. |

### Analysis and chat API

| Route | Answer |
|---|---|
| `GET /api/v1/incidents/{id}/analyses` | The analyses of the incident, the most recent first. |
| `POST /api/v1/incidents/{id}/analyses` | Adds the incident to the analysis queue. Answers `202`. |
| `PUT /api/v1/analyses/{id}/verdict` | Sets the verdict (`useful` or `wrong`) and an optional note. |
| `GET /api/v1/incidents/{id}/chat` | The chat messages of the incident. |
| `POST /api/v1/incidents/{id}/chat` | Asks a question. The answer comes as server-sent events: `data` events with text, then `done`, or an `error` event. |
| `GET /api/v1/llm/status` | `reachable` and the name of the loaded model. |
| `GET /api/v1/dataset.jsonl` | One JSON line for each finished analysis: messages, verdict, note, model. |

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
| `pages/` | One component for each route: Incidents, one incident (log context, with Analysis, Chat and Actions side panels), Logs, the log view of one container, Actions (audit trail), and Settings. |
| `components/` | The shared components. |
| `lib/` | The shared functions. |

The log view shows the stored lines, then adds the live lines from the server-sent events. It can search, filter on stdout or stderr, pause, and load older lines. Errors show in red and warnings in amber.

Each page fits on one screen: only the lists in the page scroll. The UI follows the light or dark mode of the system.

## Design decisions

The decisions and their reasons are in [`infra/adr/`](https://gitlab.com/personal6000245/project-asclepius/-/tree/main/infra/adr).
