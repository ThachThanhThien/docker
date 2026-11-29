---
slug: startup-order-and-health-checks
title: "Startup order and health checks"
topic: docker-compose
kind: concept
summary: "Why depends_on alone doesn't wait for the database to be ready, how a health check tells Compose when a service really works, and the HEALTHCHECK instruction."
goal: "Write health checks for the café's database and API, make services wait with condition: service_healthy, and read a container's health status."
requires: [compose-networks-and-volumes, cmd-and-entrypoint]
api: ["depends_on", "healthcheck", "HEALTHCHECK"]
aliases: [compose-depends-on-health, healthcheck-instruction]
tags: [compose, healthcheck, depends-on, startup]
related: [compose-networks-and-volumes, restarting-containers, deployment-strategies]
---
## Why you need it

> **Key idea:** **running** is not the same as **ready**.

The café starts its whole app with `docker compose up`. Sometimes the first few requests fail with
`ECONNREFUSED` (lesson 7.3), then everything works. The cause: PostgreSQL's container starts in a
moment, but the database inside needs several seconds to prepare its files before it accepts
connections. The API, started at the same time, tries too early.

## depends_on

> **Key idea:** plain `depends_on` controls the **order** of starting, nothing more.

```yaml
# cafe/compose.yaml (part)
services:
  api:
    build: ./api
    depends_on:
      - db
  db:
    image: postgres:18
```

With this short form, Compose creates and starts `db` before `api`, and stops them in the opposite
order. But Compose's documentation is explicit: it does not wait until a container is "ready", only
until it's running. With the short syntax, Compose does not wait for dependencies to be healthy.
The API still starts while PostgreSQL is busy preparing.

To wait for **ready**, Compose needs a way to ask the service whether it works. That's a health check.

## Health checks

> **Key idea:** a health check is a **command** Docker runs regularly to test a container.

> **Health check:** a command that Docker runs inside a container at a fixed interval. Exit code `0`
> means healthy; anything else counts as a failure.

Docker tracks the result as the container's **health status**:

- **starting**: the container hasn't passed a check yet;
- **healthy**: the last check passed;
- **unhealthy**: the check failed several times in a row.

`docker ps` and `docker compose ps` show it next to the status, so you can see at a glance which
containers really work.

For PostgreSQL, the image includes a tool made for exactly this, `pg_isready`, which reports
whether the server accepts connections. Compose's own startup-order example uses it:

```yaml
# cafe/compose.yaml (db)
  db:
    image: postgres:18
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d cafe"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
```

- **`test`** is the command. `CMD-SHELL` runs it as a string through a shell; `CMD` followed by a
  list runs a program directly, like exec form (lesson 5.3).
- **`interval`**: how often to check. **`timeout`**: how long one check may take.
- **`retries`**: how many failures in a row make the container unhealthy.
- **`start_period`**: a grace time at start-up during which failures don't count yet.

## Waiting for healthy

> **Key idea:** `condition: service_healthy` makes a service **wait** for its dependency's health check.

The long form of `depends_on` takes a condition per dependency:

```yaml
# cafe/compose.yaml (api)
  api:
    build: ./api
    depends_on:
      db:
        condition: service_healthy
```

Now Compose starts `db`, waits until its health check passes, and only then starts `api`. The
three conditions:

| Condition | Waits until the dependency |
|---|---|
| service_started | has been started (same as the short form) |
| service_healthy | passes its health check |
| service_completed_successfully | has run and exited with code 0 |

The third is for one-off jobs, such as a container that prepares the database and then exits.

```sequence
@steps
actor compose: docker compose up @neutral
actor db: db | PostgreSQL @amber
actor api: api | order API @primary
compose -> db: start
= The container runs; the database inside is still preparing. Status: starting.
note db: pg_isready passes after a few seconds
= Status: healthy.
compose -> api: start
= Only now, because of condition: service_healthy. Its first query works.
```

`docker compose up -d --wait` goes one step further for you at the terminal: the command returns
only once the services are running or healthy, which is handy in scripts.

## The API's health check

> **Key idea:** give the API a check too, so **nginx** can wait for it.

The API has had a `/health` route since lesson 5.6. The image has no `curl`, but it has Node.js,
which can make the request itself:

```yaml
# cafe/compose.yaml (api health check)
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 10s
      timeout: 5s
      retries: 3
```

The little program calls `/health` inside the container (here `localhost` is right: it's the
container itself) and exits with 0 if the answer is OK, 1 otherwise. With it, `web` can use
`condition: service_healthy` on `api`. Lesson 8.6 puts it together.

## The HEALTHCHECK instruction

> **Key idea:** a Dockerfile can **build in** a health check.

The same check can live in the image instead of the Compose file:

```docker
# cafe/api/Dockerfile (added line)
HEALTHCHECK --interval=10s --timeout=5s --retries=3 CMD ["node", "-e", "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
```

Then every container from the image, with or without Compose, gets a health status. A `healthcheck`
in the Compose file overrides the image's. The café keeps its checks in the Compose file, where
it can see the whole startup order in one place.

> **You might think:** `depends_on: [db]` means the API starts when the database is ready.
>
> **Actually:** it only starts the database container first. To wait for ready, give `db` a
> health check and use `condition: service_healthy`.

## Common mistakes

- **Relying on the short `depends_on`.** It orders starts; it doesn't wait for ready.
- **A health check that needs a missing tool.** `curl` isn't in every image; use what the image has.
- **No `start_period` for slow starters.** A database that takes a while to start is marked
  unhealthy too early.
- **Checking "is the process running".** A good check tests what users need: the database accepts
  connections, the API answers.

## Recap

- Short `depends_on` only orders starts; it doesn't wait for a service to be ready.
- A health check is a command Docker runs regularly; exit code 0 means healthy.
- Health status is starting, healthy or unhealthy, shown by `docker ps`.
- `condition: service_healthy` makes a service wait for its dependency's health check.
- `HEALTHCHECK` builds a check into an image; a Compose `healthcheck` overrides it.

**You now know how to start the café's services in the right order and at the right time.** Next,
lesson 8.4 moves settings like the password out of the Compose file.
