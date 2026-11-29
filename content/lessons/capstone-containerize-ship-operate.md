---
slug: capstone-containerize-ship-operate
title: "Project: build, ship and run the café"
topic: final-project
kind: build
summary: "The whole course in one project: a hardened, tested image, a production Compose file, a pipeline, a deploy with health gate and rollback, and a failure drill."
goal: "Put the café into production the way the course taught: build, test, publish, deploy, observe and recover, and check every step against a list."
requires: [github-actions-builds, compose-deployments, metrics, capabilities-and-read-only]
tags: [project, production, deployment, security]
related: [delivery-pipelines, compose-deployments, restarting-containers]
---
## What you'll build

The Corner Café ordering app, ready for production, using every track of the course:

- **A hardened, tested image** for the API: multi-stage, cached, non-root, with a built-in health
  check (chapters 5, 9 and 11).
- **A production Compose file** on the server: published images by exact tag, health-checked startup
  order, secrets, limits, rotated logs, restart policies, separate networks (chapters 6 to 8, 11, 13
  and 14).
- **A pipeline** that tests, tags and publishes the images to ghcr.io (chapter 15).
- **A deploy and a rollback** with a health gate (chapter 16).
- **Observation and a failure drill**: logs, metrics, and three things going wrong on purpose (chapters
  13 and 14).

Each step names the lesson to look back at. Work in the café's repository from lesson 8.6 and the
server folder from lesson 16.2; a local Docker can stand in for the server.

## Steps

**Step 1. The final API image.** This Dockerfile combines everything chapters 5, 9 and 11 added:

```docker
# cafe/api/Dockerfile
ARG NODE_VERSION=26
FROM node:${NODE_VERSION}-slim AS base
WORKDIR /app
COPY package.json package-lock.json ./

FROM base AS test
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN node --test

FROM base AS runtime
ENV NODE_ENV=production
ENV PORT=3000
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY server.js ./
RUN mkdir -p /app/uploads && chown node:node /app/uploads
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=5s --retries=3 CMD ["node", "-e", "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
CMD ["node", "server.js"]
```

The `server.js` it copies is the one from lessons 8.6, 11.3, 14.1 and 14.2: database password from a
file, JSON logs, `/health` and `/metrics`. Build the test stage locally first:
`docker build --target test .` (lesson 9.2).

**Step 2. Publish through the pipeline.** Use the workflow from lesson 15.2. Push a Git tag `v2.0.0`;
the run must show the test step passing before the push, and the package page must list `2.0.0`,
`2.0` and a `sha-...` tag. Do the same for the website image `cafe-web` (its Dockerfile from lesson
8.6, with the `/api/metrics` block from lesson 16.2 added to its `default.conf`), adding a second
build step or a second workflow.

**Step 3. The production Compose file.** On the server, in `server/compose.yaml`. The website first:

```yaml
# server/compose.yaml (part 1 of 4)
services:
  web:
    image: ghcr.io/corner-cafe/cafe-web:${WEB_VERSION:?Set WEB_VERSION in .env}
    ports:
      - "80:80"
    depends_on:
      api:
        condition: service_healthy
    mem_limit: 128m
    restart: unless-stopped
    logging:
      driver: local
    networks: [front]
```

The API: published image, secret, hardening, limits. Its health check comes from the image's
`HEALTHCHECK`:

```yaml
# server/compose.yaml (part 2 of 4)
  api:
    image: ghcr.io/corner-cafe/cafe-api:${API_VERSION:?Set API_VERSION in .env}
    environment:
      PGHOST: db
      PGUSER: postgres
      PGDATABASE: cafe
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: [no-new-privileges]
    mem_limit: 256m
    cpus: 0.5
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    logging:
      driver: local
    networks: [front, back]
```

The database, with its volume, first-start script and health check:

```yaml
# server/compose.yaml (part 3 of 4)
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_DB: cafe
    secrets: [db_password]
    volumes:
      - db-data:/var/lib/postgresql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d cafe"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    mem_limit: 512m
    restart: unless-stopped
    logging:
      driver: local
    networks: [back]
```

And the shared pieces:

```yaml
# server/compose.yaml (part 4 of 4)
secrets:
  db_password:
    file: ./secrets/db_password.txt

volumes:
  db-data:

networks:
  front:
  back:
```

Create `server/.env` with `WEB_VERSION=2.0.0` and `API_VERSION=2.0.0`, and the password file
`server/secrets/db_password.txt`, readable only by the administrator. Log the server in to ghcr.io with
a read-only token (lesson 10.1). The memory limits here are starting values; adjust them to what
`docker stats` shows under load (lesson 13.2).

**Step 4. Deploy.**

```bash
docker compose config --quiet
docker compose pull
docker compose up -d --wait
```

**Step 5. Release a change and roll it back.** Change something visible in the API (say, a new menu
item in `init.sql`'s data, or a message), tag `v2.0.1`, let the pipeline publish it, set
`API_VERSION=2.0.1`, then `docker compose pull api` and `docker compose up -d --wait api` (lesson 16.2).
Then roll back to `2.0.0` with the same two commands.

**Step 6. Observe.** Add the Prometheus service and `prometheus.yml` from lesson 14.2 (on `front`,
published to `127.0.0.1` only), place a few orders, and find `cafe_orders_placed_total` and the API's
memory in Prometheus. Read the API's JSON log lines with `docker compose logs api`.

**Step 7. A failure drill.** Break things on purpose, one at a time, and watch the setup respond:

1. **The database goes away.** `docker compose stop db`. The API keeps running and `/health` still
   answers, but `/api/menu` returns an error and the API logs the failed query (lesson 14.1). Because
   you stopped it by hand, the restart policy leaves the database stopped (lesson 13.1).
   `docker compose start db` brings it back, and the menu works again without touching the API.
2. **Too little memory.** Set `mem_limit: 32m` for the API and `up -d` again. Find the evidence:
   `docker inspect` on the API container shows `OOMKilled` and a rising `RestartCount` (lesson 13.3).
   Put the limit back.
3. **A broken release.** Set `API_VERSION` to a tag that doesn't exist. `docker compose pull api`
   fails before anything changes; the running version keeps serving. That's the value of pulling
   first.

## Check your work

| Area | Check | Lesson |
|---|---|---|
| Image | docker run --rm --entrypoint id on the image shows uid 1000 | 11.1 |
| Image | docker scout cves shows no critical findings, or you know why | 11.4 |
| Pipeline | a failing test stops the run before the push | 15.2 |
| Secrets | docker compose config shows no password; docker inspect neither | 11.3 |
| Network | only port 80 is published; /api/metrics returns 404 from outside | 14.2 |
| Data | docker compose down and up -d --wait keep every order | 6.2 |
| Health | docker compose ps shows db and api healthy | 8.3 |
| Recovery | database stop, OOM and bad tag behave as in step 7 | 13.3 |
| Rollback | the previous tag is redeployed in under a minute | 16.2 |
| Logs | log files rotate (local driver) | 14.1 |

## Recap

- The café's image is multi-stage, tested in the build, cached, non-root and health-checked.
- The pipeline publishes exact, tested versions to ghcr.io; the server never builds.
- The production Compose file pins versions and adds secrets, hardening, limits, logging and restarts.
- Deploys pull first, wait for health, and roll back by tag.
- Metrics, logs and a failure drill show the setup works when things go wrong.

**You've containerised, shipped and run the Corner Café, start to finish.** From here, the portal's
Kubernetes and CI/CD Pipelines courses go further into orchestration and delivery.
