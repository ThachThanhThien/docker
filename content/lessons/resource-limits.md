---
slug: resource-limits
title: "Resource limits"
topic: reliability
kind: task
summary: "Cap how much memory and CPU each café container may use with --memory and --cpus, see what happens at the limit, and set the same limits in Compose."
goal: "Set memory and CPU limits on a container, read usage against the limit in docker stats, explain the out-of-memory kill, and set limits in Compose."
requires: [namespaces-and-cgroups, restart-policies, logs-and-shells]
api: ["--memory", "--cpus", "mem_limit"]
aliases: [container-resource-limits]
tags: [reliability, memory, cpu, limits]
related: [restarting-containers, namespaces-and-cgroups, metrics]
---
## Why you need it

> **Key idea:** without limits, one container can take **everything** the server has.

Docker's documentation: by default, a container has no resource constraints. The café's server runs
nginx, the API and PostgreSQL side by side. If the API develops a memory leak during the lunch rush,
it keeps taking memory until the server itself runs short, and then the database and the website
suffer too. One faulty container brings down everything.

Limits, enforced by the container's cgroup (lesson 12.1), keep a problem in one container contained.

## Try it

**Step 1. Run the API with limits.**

```bash
docker run -d --rm --name cafe-api --memory 256m --cpus 0.5 -p 3000:3000 cafe-api:1.2
```

- **`--memory 256m`** (or `-m`): the most memory the container may use, here 256 megabytes. Docker
  calls it a hard limit: the container can use no more than that fixed amount.
- **`--cpus 0.5`**: at most half of one CPU's time. On a computer with two CPUs, `--cpus 1.5` would
  allow at most one and a half of them.

**Step 2. Watch usage against the limit.**

```bash
docker stats --no-stream cafe-api
```

The **MEM USAGE / LIMIT** column now shows the API's memory next to 256 MiB instead of the host's
total, and **MEM %** is the share of that limit. **CPU %** stays at or below 50% of one CPU. Without
`--no-stream`, watch the numbers move while you reload `http://localhost:3000/menu` many times.

**Step 3. Check the settings Docker stored.**

```bash
docker inspect --format '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}' cafe-api
```

It prints the memory limit in bytes and the CPU limit in billionths of a CPU (`500000000` for 0.5).

## What happens at the limit

> **Key idea:** CPU limits **slow** a container down; memory limits can **kill** it.

The two limits behave very differently when reached:

- **CPU:** the container simply gets no more processor time than allowed. The API answers more
  slowly under heavy load, but it keeps running.
- **Memory:** memory can't be stretched. When a container needs more than its limit, the kernel's
  **out-of-memory (OOM) killer** steps in. Docker's documentation: by default, if an out-of-memory
  error occurs, the kernel kills processes in the container. For the café's API, that is its main
  process, so the container stops.

A container ended by the OOM killer receives `SIGKILL`. By Unix convention, a process ended by a
signal reports an exit code of 128 plus the signal's number, and `SIGKILL` is signal 9: so you see
`Exited (137)` (lesson 3.2). Lesson 13.3 shows how to confirm an OOM kill.

Choose a memory limit with room to spare above the app's normal use: measure it with `docker stats`
under realistic load, then add a margin. Too tight a limit turns a busy lunchtime into a series of
crashes.

## Soft limits and swap

> **Key idea:** a **reservation** is a soft limit; swap is best kept out of the picture.

Two related options, briefly:

- **`--memory-reservation`** is a soft limit, smaller than `--memory`. When the host runs short of
  memory, Docker tries to push containers back down to their reservation. It never replaces a hard
  limit.
- **`--memory-swap`** only has meaning together with `--memory`. If it equals `--memory`, the container
  doesn't have access to swap (disk space used as slow extra memory), which keeps the limit honest.

## In Compose

> **Key idea:** `mem_limit` and `cpus` set the **same** limits per service.

```yaml
# cafe/compose.yaml (api, added)
  api:
    mem_limit: 256m
    cpus: 0.5
```

The café sets limits for all three services, based on what `docker stats` showed under load, and
leaves the database the most memory. (Compose also has a `deploy.resources.limits` section, used in
Docker's documentation for its swarm-style `deploy` settings; the two must agree if you use both.)

> **You might think:** a memory limit makes the app use less memory.
>
> **Actually:** the app uses what it needs; the limit only decides when the kernel stops it. Set it
> above normal use, or the container gets killed.

## Common mistakes

- **No limits on a shared server.** One leak or traffic spike affects every container.
- **Limits below normal use.** The container is OOM-killed again and again (lesson 13.3).
- **Confusing `--cpus 0.5` with "half the server".** It means half of **one** CPU.
- **Forgetting limits after testing.** Put them in `compose.yaml`, not just in a one-off `docker run`.

## Recap

- By default a container may use all of the host's memory and CPU.
- `--memory` sets a hard memory limit; `--cpus` caps processor time, e.g. `0.5` for half a CPU.
- Hitting the CPU limit slows the container; hitting the memory limit gets it OOM-killed (`Exited (137)`).
- `docker stats` shows usage against the limit; measure before choosing limits.
- In Compose, use `mem_limit` and `cpus` on each service.

**You now know how to keep one container from starving the others.** Next, lesson 13.3 investigates
the café's API restarting every few minutes at lunchtime.
