# Configuration

Asclepius reads its configuration from environment variables. The file `.env.example` lists them.

## Container variables

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `/data` | The folder of the SQLite database. Mount a volume on it. |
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

## Forgotten password

Run this command on the host, and type the new password:

```bash
docker exec -it asclepius python -m app.cli reset-password
```

The command signs out all the sessions.
