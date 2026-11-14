# Docker setup

## Run from the source

```bash
cp .env.example .env
docker compose -f infra/docker-compose.yml up -d --build
```

Open `http://<host>:8080` and create your account. To use plain HTTP, set `COOKIE_SECURE=false` in `.env`.

## Run the published image

The CI publishes the image in the GitLab registry of the project:

```
registry.gitlab.com/personal6000245/project-asclepius:latest
registry.gitlab.com/personal6000245/project-asclepius:vX.Y.Z
```

Example of a compose service:

```yaml
services:
  asclepius:
    image: registry.gitlab.com/personal6000245/project-asclepius:latest
    container_name: asclepius
    environment:
      - FORWARDED_ALLOW_IPS=172.23.0.0/16
    volumes:
      - /srv/asclepius:/data
    restart: unless-stopped
```

## The image

- A multi-stage build: Node 26 builds the web UI, and Python 3.15 runs the API.
- The image runs as UID 1000. The host folder on `/data` must be writable by UID 1000.
- Only `/data` keeps data. A backup of `/data/asclepius.db` is a full backup.
- The healthcheck calls `/readyz` each 30 seconds.
- Put a reverse proxy in front of Asclepius for TLS. In the homelab, it is Nginx Proxy Manager.
