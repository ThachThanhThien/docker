---
slug: docker-compose
title: "Docker Compose"
topic: docker-compose
kind: task
summary: "Describe the café's three containers in one compose.yaml and start, watch and stop them all with docker compose up, ps, logs and down."
goal: "Write a compose.yaml with services built from a Dockerfile and taken from images, and run the whole app with docker compose up, ps, logs and down."
requires: [project-order-api-container, volumes, user-defined-networks]
api: ["compose.yaml", "docker compose up", "docker compose down"]
aliases: [compose-specification, compose-services-and-build, compose-up-and-down]
tags: [compose, services, yaml, multi-container]
related: [compose-networks-and-volumes, startup-order-and-health-checks, project-cafe-compose]
---
## Why you need it

> **Key idea:** Compose turns many `docker run` commands into **one** file.

By now the café's app is three containers: nginx for the website, the order API and PostgreSQL.
Starting them takes a network, a volume and three long `docker run` commands with the right flags in
the right order. Every developer has to type them correctly, and nobody remembers them a month
later.

**Docker Compose** is a tool for defining and running multi-container applications. You describe
the whole app once, in a file, and start it with one command.

## Compose files

> **Key idea:** a Compose file lists the app's **services**: one per kind of container.

A Compose file is written in **YAML**, a plain-text format where indentation (spaces, never tabs)
shows what belongs to what. The default file name is `compose.yaml`. Compose also accepts the
older `docker-compose.yaml` and `docker-compose.yml`, and prefers `compose.yaml` if both exist.

The file describes the app with a few kinds of things. The two that matter now:

- **services**: each service is one part of the app, run as one or more containers from the same
  image: `web`, `api` and `db` for the café.
- **volumes**: named volumes the services use, such as the database's data (lesson 6.2).

Networks, configs and secrets come later. The format is the **Compose Specification**, an open
standard; older files sometimes start with a `version:` line, which is obsolete: Compose only warns
about it.

## Try it

**Step 1. Write the file.** In a folder `cafe`, put the API from lesson 5.6 in `cafe/api`, and
create `cafe/compose.yaml`:

```yaml
# cafe/compose.yaml
services:
  web:
    image: nginx:1.30
    ports:
      - "8080:80"
  api:
    build: ./api
    ports:
      - "3000:3000"
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: dev-only-password
    volumes:
      - db-data:/var/lib/postgresql

volumes:
  db-data:
```

Read it as three `docker run` commands written down:

- **`web`** runs the `nginx:1.30` image with port 80 published on 8080. Keep ports quoted:
  Compose's reference says `HOST:CONTAINER` should always be written as a quoted string.
- **`api`** has `build` instead of `image`: Compose builds the image from the Dockerfile in
  `./api` (lesson 5.6) before starting it.
- **`db`** runs PostgreSQL with its password setting and the named volume `db-data` mounted at its
  data folder. The top-level `volumes:` section declares that volume.

The API doesn't talk to the database yet; lesson 8.6 connects them. This lesson is about running
the three together.

**Step 2. Start everything.** In the `cafe` folder:

```bash
docker compose up -d
```

Compose builds the API image, pulls nginx and PostgreSQL if needed, creates a network and the
volume, and starts the three containers. `-d` (or `--detach`) runs them in the background, like
`docker run -d`.

**Step 3. Look at it.**

```bash
docker compose ps
```

It lists the project's running containers with their status and ports. Their names start with the
project name, `cafe`, which Compose takes from the folder's name. Open `http://localhost:8080` (the
nginx welcome page) and `http://localhost:3000/menu` (the API).

**Step 4. Read the logs.**

```bash
docker compose logs -f api
```

The logs of one service, followed. Without a service name you get every service's logs, each line
prefixed with its service. Ctrl+C stops following.

**Step 5. Stop and remove.**

```bash
docker compose down
```

This removes the containers and the network Compose created. The named volume `db-data` stays,
with the database's data in it (lesson 8.2 shows how to remove it too).

## The command

> **Key idea:** it's `docker compose`, with a **space**.

Compose is part of Docker: a plugin that adds the `compose` command to `docker` (installed with
Docker Desktop, and as `docker-compose-plugin` on Linux, lesson 2.2). Old tutorials write
`docker-compose` with a hyphen; that was a separate, older program. As of November 2026 the
current Compose release is 5.8.

The commands you'll use most:

| Command | What it does |
|---|---|
| `docker compose up -d` | creates and starts everything in the background |
| `docker compose up -d --build` | rebuilds images first, then starts |
| `docker compose ps` | lists the project's containers |
| `docker compose logs -f api` | follows one service's logs |
| `docker compose exec api sh` | opens a shell in a running service |
| `docker compose down` | stops and removes containers and networks |

`up` is safe to run again: Compose compares the file with what's running and only recreates
containers whose settings or images changed.

> **You might think:** after editing the API's code, `docker compose up -d` runs the new version.
>
> **Actually:** Compose reuses the image it built before. Add `--build` to rebuild it (or use
> watch mode, lesson 8.5).

## Common mistakes

- **Tabs in YAML.** YAML indentation must be spaces. A tab makes the whole file invalid.
- **Unquoted ports.** Write `"8080:80"` with quotes, as the reference advises.
- **Typing `docker-compose`.** Use `docker compose`, with a space.
- **Forgetting `--build`.** Code changes don't reach a running service until the image is rebuilt.
- **Running commands in another folder.** Compose looks for `compose.yaml` in the current folder.

## Recap

- Docker Compose defines and runs multi-container apps from one file, `compose.yaml`.
- Each service is one part of the app, from an `image` or a `build` folder.
- `docker compose up -d` starts everything; `ps`, `logs` and `exec` look inside.
- `docker compose down` removes containers and networks but keeps named volumes.
- The command is `docker compose`; `version:` in a file is obsolete.

**You now know how to run the café's whole app with one command.** Next, lesson 8.2 looks at the
network and volume Compose created for you.
