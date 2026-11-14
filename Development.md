# Development

## Layout

```
api/     The Python API: FastAPI app, tests, pyproject.toml
web/     The React web UI: Vite + TypeScript
e2e/     The browser tests (Playwright) on the deployment image
infra/   Dockerfile, docker-compose.yml, entrypoint, ADRs
```

## Tests

The tests run in Docker containers, with the source mounted. You do not need Python or Node on your computer.

API tests (pytest, 100% line coverage):

```bash
docker run --rm -v "$PWD/api:/src" -w /src python:3.15.2-slim-trixie \
  sh -c 'pip install -q -e . -r requirements-dev.txt && coverage run -m pytest -q && coverage report'
```

Web tests (Vitest, 100% line coverage):

```bash
docker run --rm -v "$PWD/web:/src" -w /src node:26.13.0-alpine \
  sh -c 'npm install --ignore-scripts && npx tsc -b && npx vitest run --coverage'
```

Browser tests (Playwright), on a running instance with `COOKIE_SECURE=false`. If the instance already has an account, also set `ASCLEPIUS_USERNAME` and `ASCLEPIUS_PASSWORD`:

```bash
docker compose -f infra/docker-compose.yml -f infra/docker-compose.dev.yml up -d --build
docker run --rm --network host -e ASCLEPIUS_URL=http://127.0.0.1:8080 \
  -v "$PWD/e2e:/e2e" -w /e2e mcr.microsoft.com/playwright:v1.64.1-noble \
  sh -c 'npm install && npx playwright test'
```

## Rules

- Each API route has a test for the good case and a test for an error.
- A route only calls a service. A service never makes a query: a repository does.
- All the HTTP calls use `httpx`. All the logs use `structlog`.
- No external LLM provider. See [ADR-003](https://gitlab.com/personal6000245/project-asclepius/-/blob/main/infra/adr/0003-local-llm-only.md).
- Commit messages: `scope: message`, in lowercase, imperative, with no period.
