---
slug: compose-for-development
title: "Compose for development"
topic: docker-compose
kind: task
summary: "Developer-only settings in compose.override.yaml, extra tools behind profiles, and code changes without rebuilding using docker compose watch."
goal: "Split shared and developer-only settings across Compose files, use profiles for optional services, and set up watch to sync and restart on code changes."
requires: [compose-variables, bind-mounts]
api: ["compose.override.yaml", "profiles", "develop.watch"]
aliases: [compose-profiles-and-overrides]
tags: [compose, development, profiles, watch]
related: [compose-variables, bind-mounts, deployment-strategies]
---
## Why you need it

> **Key idea:** developers need **extras** that the server must never have.

The café's `compose.yaml` describes the app as it should run anywhere. Developers want more on
their laptops: the API's port published so they can call it directly, a database tool to look at
the tables, and their code changes showing up without a rebuild after every save. Putting all that
in `compose.yaml` would put it on the server too.

Compose has three tools for this: override files, profiles and watch.

## Override files

> **Key idea:** `compose.override.yaml` is read **automatically** and merged on top.

When you run `docker compose up`, Compose reads `compose.yaml` and, if it exists, also
`compose.override.yaml` in the same folder, and merges the two. The override adds or changes
settings; it doesn't need to repeat anything.

The café's developers get this file (and the server doesn't have it):

```yaml
# cafe/compose.override.yaml
services:
  api:
    ports:
      - "127.0.0.1:3000:3000"
```

On a laptop, `docker compose up -d` now publishes the API on port 3000, reachable only from the
laptop itself (lesson 3.3). The shared `compose.yaml` stays as it was.

You can also name the files yourself with `-f`. Compose merges them in the order given, and then
skips `compose.override.yaml`:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

That's how the café will add server-only settings later (lesson 16.2). To see the merged result of
any combination, add `config` instead of `up -d` (lesson 8.4).

## Profiles

> **Key idea:** a service with a **profile** only starts when you ask for it.

The café's developers sometimes want **Adminer**, a small web tool for looking at database tables.
Not always, and never on the server. A profile makes a service optional:

```yaml
# cafe/compose.override.yaml (added)
  adminer:
    image: adminer
    profiles: [tools]
    ports:
      - "127.0.0.1:8081:8080"
```

Compose's rule: services without a `profiles` attribute are always enabled. Services with one start
only when one of their profiles is active:

```bash
docker compose --profile tools up -d
```

Without `--profile tools`, the café runs as usual and Adminer doesn't exist. With it, open
`http://localhost:8081` and log in to server `db` with the database's user and password. Setting
`COMPOSE_PROFILES=tools` does the same as the flag.

## Watch

> **Key idea:** **watch** copies changed files into the container and restarts or rebuilds it.

A bind mount (lesson 6.3) is one way to see code changes live. Compose has a more precise one:
**watch**. You list which files to watch and what to do when they change, under `develop:`:

```yaml
# cafe/compose.override.yaml (api, added)
  api:
    develop:
      watch:
        - action: sync+restart
          path: ./api/server.js
          target: /app/server.js
        - action: rebuild
          path: ./api/package.json
```

Then start the app with watching:

```bash
docker compose up --watch
```

(or run `docker compose watch` next to an already running app). What happens on a change:

| Action | On change |
|---|---|
| sync | copies the file into the running container |
| sync+restart | copies it, then restarts the container |
| rebuild | rebuilds the image and replaces the container |

The café's API reads `server.js` only when it starts, so it needs `sync+restart`: save the file and
a moment later the new code runs. A change to `package.json` means new dependencies, so that one
rebuilds. Paths are relative to the project folder.

Watch has a few requirements from Compose's documentation:

- It only works for services with a `build:` section; it doesn't track services that use a
  ready-made image.
- The image must contain the tools `stat`, `mkdir` and `rmdir` (the `node` image does).
- The container's user must be allowed to write to the target path.

Unlike a bind mount, watch only touches the files you listed, and nothing from the container flows
back into your project.

> **You might think:** with watch running, the image contains my latest code.
>
> **Actually:** `sync` changes the running container only. The image is rebuilt only by a
> `rebuild` action or `--build`. Before you ship, build the image again.

## Try it

In the `cafe` folder:

1. Create `compose.override.yaml` with the API's published port and the `adminer` service from
   this lesson, then run `docker compose up -d`. `docker compose ps` shows no Adminer.
2. Run `docker compose --profile tools up -d`. Now Adminer runs on `http://localhost:8081`.
3. Add the `develop.watch` section to the API and run `docker compose up --watch`.
4. Change a price in `server.js` and save. The log shows the API restarting, and
   `http://localhost:3000/menu` returns the new price.

## Common mistakes

- **Putting developer settings in `compose.yaml`.** They end up on the server. Use the override file.
- **Committing `compose.override.yaml` when it differs per developer.** Share a template if needed.
- **Expecting a profile service to start.** It needs `--profile` or `COMPOSE_PROFILES`.
- **`sync` for code read only at start-up.** The file changes but the program keeps running the old
  version; use `sync+restart`.
- **Watch on an image-only service.** Watch needs a `build:` section.

## Recap

- `compose.override.yaml` is merged automatically on top of `compose.yaml`.
- `-f` names the files to merge, in order; then the override file isn't read.
- Services with `profiles` start only when a profile is active (`--profile tools`).
- `develop.watch` syncs, syncs and restarts, or rebuilds when files change.
- Start it with `docker compose up --watch`; watch needs a `build:` section.

**You now know how to make Compose comfortable for development without touching production.**
Next, lesson 8.6 puts chapter 8 together: the café's complete app.
