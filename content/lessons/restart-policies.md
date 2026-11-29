---
slug: restart-policies
title: "Restart policies"
topic: reliability
kind: concept
summary: "Let Docker restart the café's containers after a crash or reboot: the four restart policies, how they treat a manual stop, and how to set them in Compose."
goal: "Choose between no, on-failure, always and unless-stopped, predict what each does after a crash, a manual stop and a daemon restart, and set one in Compose."
requires: [container-lifecycle, project-cafe-compose]
api: ["--restart", "restart:", "unless-stopped"]
aliases: [container-restart-policies]
tags: [reliability, restart, compose, uptime]
related: [restarting-containers, resource-limits, startup-order-and-health-checks]
---
## Why you need it

> **Key idea:** by default, a container that stops **stays** stopped.

At 3 a.m. the café's API crashes on an unusual order. The container exits (lesson 5.5), and since
nobody is awake, the online shop is down until morning. A week later the server reboots for updates,
and the whole stack stays off until someone runs `docker compose up` again.

Both situations have the same answer: a **restart policy** tells the Docker daemon to start a
container again by itself.

## The four policies

> **Key idea:** each policy answers "**when** should Docker start this container again?"

| Policy | Docker restarts the container |
|---|---|
| no | never (the default) |
| on-failure | when it exits with an error (non-zero exit code) |
| always | whenever it stops, and after the daemon restarts |
| unless-stopped | like always, except after you stopped it yourself |

Set one with `--restart`:

```bash
docker run -d --name cafe-web --restart unless-stopped -p 8080:80 nginx
```

The details that matter, from Docker's documentation:

- **`on-failure`** restarts only on a non-zero exit code, and it doesn't restart the container when
  the daemon restarts. `on-failure:5` stops trying after 5 restarts, so a container that can never
  start doesn't loop forever.
- **`always`** restarts the container if it stops. If you stopped it yourself, it's restarted only
  when the Docker daemon restarts, or when you start it again.
- **`unless-stopped`** is the same, except that a container you stopped yourself isn't restarted even
  after the daemon restarts.

## Manual stops and reboots

> **Key idea:** the difference between `always` and `unless-stopped` is **after a reboot**.

```sequence
@steps
actor you: Administrator @neutral
actor daemon: dockerd | after a reboot @primary
actor web: cafe-web | restart policy @amber
you -> web: docker stop cafe-web
= A manual stop. Neither always nor unless-stopped restarts it now.
note daemon: the server reboots, the daemon starts again
= Now the policies differ.
daemon -> web: start again (always)
= With always, the container you stopped comes back.
note web: stays stopped (unless-stopped)
= With unless-stopped, your manual stop is respected.
```

That's why `unless-stopped` is the usual choice for services such as the café's: they come back
after a crash and after a reboot, but a container you deliberately stopped for maintenance stays
stopped. (The daemon itself must be set to start at boot; Docker Engine on Linux normally is, as a
system service, lesson 2.2.)

## When a restart counts

> **Key idea:** a policy only takes effect after the container **started successfully**.

Docker's documentation adds a rule that prevents useless loops: a restart policy only takes effect
after a container starts successfully, meaning it has been up for at least 10 seconds and Docker has
started monitoring it. A container that crashes immediately because of a broken setting (lesson 5.5)
isn't a temporary problem a restart would fix.

Restart policies are also not a replacement for health checks (lesson 8.3). A restart policy reacts
to a container that **stopped**. An API that is still running but no longer answers, for example
stuck on a database connection, doesn't stop, so no policy restarts it. On a single server with
Compose, that case needs monitoring (chapter 14); orchestrators like Kubernetes (chapter 17) can
restart unhealthy containers automatically.

## In Compose

> **Key idea:** the `restart:` key takes the **same** four policies.

```yaml
# cafe/compose.yaml (each service, added)
  db:
    image: postgres:18
    restart: unless-stopped
```

The café adds `restart: unless-stopped` to `web`, `api` and `db` on the server. Write the value `no`
in quotes (`restart: "no"`), because in YAML a bare `no` can be read as "false" rather than text.

`docker compose down` removes the containers, so there's nothing left to restart: restart policies
apply to containers that exist and have stopped.

> **You might think:** `restart: always` keeps my app working.
>
> **Actually:** it brings back a container that stopped. It doesn't fix the cause, and it does
> nothing for a container that runs but no longer works. Find out why it stopped (lesson 13.3).

## Common mistakes

- **No restart policy on a server.** One crash or reboot takes the site down until someone notices.
- **`always` for things you sometimes stop on purpose.** After a reboot, they come back; use
  `unless-stopped`.
- **Hiding a crash loop behind restarts.** A container that restarts every few minutes has a problem
  to fix; check its logs and exit code.
- **`restart: no` without quotes in YAML.** Write `"no"`.

## Recap

- Restart policies: `no` (default), `on-failure[:max]`, `always`, `unless-stopped`.
- `on-failure` restarts only after an error exit, and not when the daemon restarts.
- `always` brings back a manually stopped container after a daemon restart; `unless-stopped` doesn't.
- A policy only applies after the container has run for at least 10 seconds.
- Restarts react to stopped containers, not to running containers that stopped working.

**You now know how to keep the café's services coming back after a crash or a reboot.** Next, lesson
13.2 keeps one container from taking all of the server's memory and CPU.
