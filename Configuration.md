# Configuration

Asclepius reads its configuration from environment variables. The file `.env.example` lists them.

## Container variables

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `/data` | The folder of the SQLite database. Mount a volume on it. |
| `DOCKER_URL` | `http://socket-proxy:2375` | The read-only Docker socket proxy. |
| `LOG_RETENTION_HOURS` | `72` | The number of hours to keep the log lines. |
| `DOCKER_ACTIONS_URL` | `http://socket-proxy-actions:2375` | The actions proxy: start, stop and restart only. |
| `LLM_URL` | `http://llm:8080` | The `llama-server` of the homelab. Never an external provider. |
| `PUBLIC_URL` | `http://localhost:8080` | The address of the web UI. The Discord alerts link to it. |
| `COOKIE_SECURE` | `true` | The browser sends the session cookie only over HTTPS. Set `false` to use plain HTTP. |
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | The proxies that can give the client address (`X-Forwarded-For`). Set the network of the reverse proxy, for example `172.23.0.0/16`. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warning` or `error`. |
| `LOG_FORMAT` | `json` | `json` for production, `console` for development. |
| `CORS_ORIGINS` | `["http://localhost","http://localhost:5173"]` | The allowed origins. Use it only for development. |

Do not set `FORWARDED_ALLOW_IPS` to `*`. If you do, a client can send a false address and avoid the login limit.

## Compose variables

`docker compose` reads these variables. The container does not use them.

| Variable | Default | Description |
|---|---|---|
| `ASCLEPIUS_HTTP_PORT` | `8080` | The host port of the web UI. |
| `LLM_MODEL` | `unsloth/Qwen3.5-4B-GGUF:Q4_K_M` | The GGUF model that the `llm` service downloads on the first start (Hugging Face `repo:quant`). |
| `LLM_THREADS` | `4` | The CPU threads of the model: the number of physical cores of the host. |

## Settings page

The Settings page changes these settings. Asclepius keeps them in its database.

| Setting | Default | Description |
|---|---|---|
| Discord webhook | none | The webhook that receives the alerts. Only a `https://discord.com/api/webhooks/...` URL is accepted. |
| Alert severity | `warning` | The lowest severity that sends an alert. |
| Quiet hours | `24` | An incident with no new occurrence for this time is resolved. |
| Ignored containers | none | Asclepius does not collect these containers and opens no incident for them. |
| Detection rules | built-in rules | Enable, disable, change or add the rules. |
| Automatic analysis | on | The new incidents get an LLM analysis. |
| Analysis severity | `error` | The lowest severity that gets an automatic analysis. |

## Container labels

| Label | Effect |
|---|---|
| `asclepius.ignore=true` | Asclepius does not collect the logs of this container and opens no incident for it. |
| `asclepius.remediate=true` | Asclepius can restart, start and stop this container, after your approval. |

## Forgotten password

Run this command on the host, and type the new password:

```bash
docker exec -it asclepius python -m app.cli reset-password
```

The command signs out all the sessions.
