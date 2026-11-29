---
slug: compose-deployments
title: "Deployments with Compose"
topic: deployment
kind: task
summary: "Deploy a new version of the café on its server: pull an exact tag, recreate with a health gate, roll back by tag, and switch blue-green with nginx."
goal: "Run published images on a server with Compose, update and roll back by changing a version tag, wait for health with --wait, and switch traffic blue-green."
requires: [deployment-strategies, github-actions-builds, compose-variables]
api: ["docker compose pull", "up --wait", "nginx -s reload"]
aliases: []
tags: [deployment, compose, rollback, nginx]
related: [deployment-strategies, docker-socket, infrastructure-as-code]
---
## Why you need it

> **Key idea:** on the server, Compose runs **published** images; it never builds.

The café runs on one server, and one server doesn't need an orchestrator: Compose is enough. But the
server's Compose setup differs from a developer's. Docker's guide to Compose in production lists the
typical changes: remove bind mounts for application code, bind to different ports, and use an extra
file for production settings. And above all, the server runs the exact images the pipeline built and
tested (lesson 15.1), instead of building its own.

## Try it

**Step 1. Images, not builds.** On the server, the API service refers to the published image, with
the version taken from a variable (lesson 8.4):

```yaml
# server/compose.yaml (api service)
  api:
    image: ghcr.io/corner-cafe/cafe-api:${API_VERSION:?Set API_VERSION in .env}
    env_file: api.env
    secrets: [db_password]
    networks: [front, back]
    restart: unless-stopped
```

The rest is the stack from chapter 8 and Track 3: health check, limits, logging, secrets. The café
keeps this server version in its own `server/` folder; merging a `compose.prod.yaml` with `-f`, as in
lesson 8.5, works just as well. The server's `.env` names the version that should run:

```text
# server/.env
API_VERSION=1.4.2
```

The server logs in to ghcr.io once with a read-only token (`read:packages`, lesson 10.1).

**Step 2. Deploy a new version.** The pipeline published `1.4.3`. On the server (or from a laptop
through a Docker context over SSH, lesson 11.5), change `.env` to `API_VERSION=1.4.3`, then:

```bash
docker compose pull api
docker compose up -d --wait api
```

- `pull api` downloads the new image first, so the switch itself is quick.
- `up -d api` sees that the image changed and recreates only the API container: the recreate
  strategy, with a short gap (lesson 16.1).
- `--wait` returns only once the service is running and healthy, and fails if it doesn't get there:
  a health gate for your terminal.

Then check `docker compose ps` and the API's logs.

**Step 3. Roll back.** If `1.4.3` misbehaves, set `API_VERSION=1.4.2` again and run the same two
commands. The old image is still in the registry (and probably on the server), so the rollback takes
seconds. Nothing is rebuilt.

## Blue-green with nginx

> **Key idea:** two API services and one nginx **upstream** to switch between them.

To avoid even the short gap, the café runs two copies of the API, `api-blue` and `api-green`, each
with its own version variable, and lets nginx decide which one gets the traffic. nginx's `upstream`
block defines a group of servers; the café's nginx configuration on the server is a bind-mounted file
so it can be changed without a new image:

```nginx
# server/nginx/default.conf (part)
upstream cafe_api {
  server api-blue:3000;
}

server {
  listen 80;

  location /api/metrics {
    return 404;
  }

  location /api/ {
    proxy_pass http://cafe_api/;
  }
}
```

(The `/api/metrics` block keeps the metrics from lesson 14.2 private.) A deploy, with blue serving
`1.4.2`:

1. Set `GREEN_VERSION=1.4.3` in `.env`, then `docker compose pull api-green` and
   `docker compose up -d --wait api-green`. Green starts and passes its health check; blue still
   serves every customer.
2. Change `server api-blue:3000;` to `server api-green:3000;` in `default.conf`.
3. Tell nginx to reload its configuration:

```bash
docker compose exec web nginx -s reload
```

nginx applies the new configuration without dropping its open connections, and new requests go to
green. nginx's documentation stresses that configuration changes are not applied until the reload
command is sent.

To roll back, change the line back and reload again: blue never stopped. The next release goes to
blue, and the colours keep alternating.

A **canary** is one more edit: list both servers in the upstream with weights, such as `weight=9` and
`weight=1`, reload, and watch the metrics before moving all traffic.

> **You might think:** running `docker compose up -d --build` on the server is a normal deploy.
>
> **Actually:** that builds a new, untested image on the server. Pull the exact tag the pipeline
> tested, and deploy that.

## Common mistakes

- **`build:` in the server's Compose file.** The server builds its own image instead of the tested one.
- **`latest` as the version.** You can't tell what runs or roll back reliably; use exact tags.
- **Switching nginx before green is healthy.** Use `--wait` first.
- **Editing nginx's configuration without a reload.** Nothing changes until `nginx -s reload`.
- **Removing the old version right after the switch.** Keep it until the new one has proved itself.

## Recap

- On the server, services use `image:` with an exact tag from a variable; nothing is built.
- Deploy: change the version, `docker compose pull`, then `docker compose up -d --wait`.
- Roll back by setting the previous tag and running the same commands.
- Blue-green: two API services, an nginx `upstream`, switch with an edit and `nginx -s reload`.
- A weighted upstream turns the same setup into a canary.

**You now know how to deploy and roll back the café safely on one server.** Next, lesson 16.3 looks at
describing servers themselves as code.
