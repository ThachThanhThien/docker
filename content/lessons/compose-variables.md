---
slug: compose-variables
title: "Variables in Compose"
topic: docker-compose
kind: task
summary: "Keep the database password and other settings out of compose.yaml with ${VAR} interpolation and a .env file, and check the result with docker compose config."
goal: "Use ${VAR}, ${VAR:-default} and ${VAR:?error} in a Compose file, fill them from .env, tell env_file from environment, and preview the result."
requires: [docker-compose, environment-variables]
api: ["${VAR:-default}", ".env", "docker compose config"]
aliases: [compose-env-interpolation]
tags: [compose, environment-variables, interpolation, configuration]
related: [environment-variables, compose-for-development, secrets]
---
## Why you need it

> **Key idea:** one Compose file, **different** values on every machine.

The café's `compose.yaml` says `POSTGRES_PASSWORD: dev-only-password`. That's fine on a laptop,
but the file is shared in the café's Git repository, and the server must use a real password that
isn't written in a shared file. Other values differ too: the website's port on a developer's
laptop might be taken.

Compose can fill values into the file from outside when it reads it. That's **interpolation**.

## Interpolation

> **Key idea:** `${NAME}` in a Compose file is **replaced** by a variable's value.

```yaml
# cafe/compose.yaml (part)
services:
  web:
    image: nginx:1.30
    ports:
      - "${WEB_PORT:-8080}:80"
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
```

The three forms, from Compose's documentation:

| Write | Result |
|---|---|
| `${VAR}` | the value of `VAR`; empty if it isn't set |
| `${VAR:-default}` | the value of `VAR`, or `default` if it's unset or empty |
| `${VAR:?message}` | the value of `VAR`, or stop with `message` |

The café uses `:-` where a sensible default exists (the port) and `:?` where there isn't one (the
password). Plain `${VAR}` is risky: if a variable isn't set, Compose substitutes an empty string,
and the app runs with an empty setting. `:?` turns that mistake into a clear error.

If you need a literal `$` in the file, write `$$`, as in Compose's own health-check example.

## The .env file

> **Key idea:** Compose reads a `.env` file in the project folder **automatically**.

Values come from your terminal's environment, or from a file called `.env` in the project folder,
next to `compose.yaml`:

```text
# cafe/.env
# Local settings for this laptop. Never commit this file.
WEB_PORT=8081
DB_PASSWORD=dev-only-password
```

Same format as an env file for `docker run` (lesson 5.4): one `NAME=value` per line, `#` comments.
A variable set in your terminal wins over the same name in `.env`, so you can override one value
for one command:

```bash
WEB_PORT=9090 docker compose up -d
```

(In PowerShell, set it first with `$env:WEB_PORT = "9090"`.)

Keep `.env` out of Git (add it to `.gitignore`) and out of images (`.dockerignore`, lesson 5.2).
Commit an example instead, such as `.env.example` with placeholder values, so others know which
variables to set.

## Seeing the result

> **Key idea:** `docker compose config` shows the file **after** interpolation.

```bash
docker compose config
```

Compose prints the whole application as it will really apply it: every `${...}` replaced, defaults
filled in, files merged (lesson 8.5). If `DB_PASSWORD` is missing, this is where you see the `:?`
message, before anything starts. `docker compose config --environment` prints the variables used
for interpolation.

Run it whenever a setting doesn't seem to arrive: it shows exactly what Compose understood.

## environment and env_file

> **Key idea:** **interpolation** fills the Compose file; `environment` and `env_file` fill the **container**.

These are easy to mix up, so compare them:

- **Interpolation (`${VAR}` and `.env`)** happens when Compose reads `compose.yaml`. The container
  never sees `.env` itself; it only gets whatever ended up in its settings.
- **`environment:`** sets environment variables inside the container, like `docker run -e`.
- **`env_file:`** loads a whole file of variables into the container, like `--env-file`:

```yaml
# cafe/compose.yaml (part)
services:
  api:
    build: ./api
    env_file: api.env
    environment:
      PGHOST: db
```

If the same variable is set in both, the value from `environment` wins. And a variable that the
image sets with `ENV` (lesson 5.4) is the lowest priority of all: both override it.

> **You might think:** putting a variable in `.env` makes it available inside the containers.
>
> **Actually:** `.env` only fills `${...}` in the Compose file. A container gets a variable only
> through `environment` or `env_file`.

## Not for real secrets

Compose's documentation warns against using environment variables for sensitive information such
as passwords: anyone who can inspect a container sees them (lesson 5.4). For the café's laptops
that's acceptable; for the server, Compose has **secrets**, files mounted into the container at
`/run/secrets/`. Lesson 11.3 covers them.

## Try it

In the `cafe` folder from lesson 8.1:

1. Replace the `web` port with `"${WEB_PORT:-8080}:80"` and the password with
   `${DB_PASSWORD:?Set DB_PASSWORD in .env}`.
2. Run `docker compose config` without a `.env` file. It stops with the message
   *Set DB_PASSWORD in .env*.
3. Create `.env` with `DB_PASSWORD=dev-only-password` and run `docker compose config` again. The
   password is filled in and the port is `8080`, the default.
4. Add `WEB_PORT=8081` to `.env`, run `docker compose up -d`, and open `http://localhost:8081`.

## Common mistakes

- **`${VAR}` without a default or error.** A missing variable silently becomes empty.
- **Committing `.env`.** It holds each machine's settings and passwords. Commit `.env.example`.
- **Expecting `.env` inside the container.** Pass values with `environment` or `env_file`.
- **Debugging without `docker compose config`.** It shows what Compose actually understood.

## Recap

- `${VAR}` in a Compose file is replaced by a variable's value; unset means empty.
- `${VAR:-default}` supplies a default; `${VAR:?message}` stops with an error.
- Compose reads `.env` in the project folder; variables in the terminal win over it.
- `environment` and `env_file` set variables inside containers; `environment` wins.
- `docker compose config` shows the resolved file before anything starts.

**You now know how to keep the café's settings out of its Compose file.** Next, lesson 8.5 sets up a
comfortable way to develop with Compose.
