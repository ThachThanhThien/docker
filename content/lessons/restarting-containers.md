---
slug: restarting-containers
title: "A container that keeps restarting"
topic: reliability
kind: troubleshoot
summary: "The café's API restarts every few minutes at lunchtime. Read its state with docker inspect, tell an out-of-memory kill from a crash, and fix the cause."
goal: "Spot a restart loop, read RestartCount, ExitCode and OOMKilled with docker inspect, and decide between a memory problem, a crash and a failing health check."
requires: [resource-limits, restart-policies, startup-order-and-health-checks]
api: ["docker inspect", "OOMKilled", "RestartCount"]
aliases: []
tags: [troubleshooting, restarts, memory, oom]
related: [resource-limits, container-exits-at-once, logging]
---
## What you see

Since the café added restart policies (lesson 13.1) and memory limits (lesson 13.2), nobody has had
to restart anything by hand. But at lunchtime, customers report that orders sometimes fail for a
few seconds. `docker compose ps` looks innocent: every service is running. Only the STATUS column
gives it away: the API has been up for "40 seconds", although the stack was started this morning.

The container is in a **restart loop**: it stops, Docker restarts it because of its policy, and some
minutes later it stops again. The restart policy hides the crash; your job is to find it.

## Why it happens

> **Key idea:** the container's **state** records how it last ended.

Docker keeps the details of each container's last run. `docker inspect` (lesson 3.4) shows them in its
`State` section, plus a restart counter:

```bash
docker inspect --format 'restarts={{.RestartCount}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}} error={{.State.Error}}' cafe-api-1
```

(Compose names containers `<project>-<service>-<number>`; `docker compose ps` shows the exact name.)

- **RestartCount**: how often Docker has restarted it. A number that grows during the day confirms
  the loop.
- **State.ExitCode**: how the last run ended (lesson 3.2).
- **State.OOMKilled**: `true` if the kernel's out-of-memory killer ended it (lesson 13.2).
- **State.Error**: a message if Docker itself couldn't start it.

Three causes cover most restart loops.

### 1. Out of memory

`oom=true` and exit code 137. The API needed more memory than its limit. Either the limit is too low
for real traffic, or the app has a **memory leak**: it keeps memory it no longer needs, so its use
grows with every order until it hits the limit. The pattern is typical: fine all morning, killed
during the rush, fine again after the restart.

Look at the trend with `docker stats`: a leak shows as memory use that only ever goes up, whatever the
traffic. Normal use rises at lunchtime and falls again afterwards.

### 2. The program crashes

`oom=false` and an exit code such as 1. The program ended itself because of an error. The logs say
why. Because the container has been restarted, ask for the logs from before the restart; `docker logs`
keeps the output of earlier runs of the same container:

```bash
docker compose logs --since 30m api
```

Look for the last lines before each "Order API listening" start message: that's where the previous
run died. A typical cause is an error nobody handles, for example the database connection dropping
while a query runs.

### 3. An unhealthy dependency

The API itself is fine, but it waits for, or depends on, something that isn't. With the café's
health checks (lesson 8.3), `docker compose ps` shows `unhealthy` next to the service whose check
fails. A database that is out of disk space, for example, can make the API's queries fail. Fix the
unhealthy service first.

> **You might think:** with `restart: unless-stopped`, crashes don't matter any more.
>
> **Actually:** every restart drops the requests in flight, and a loop usually means a real bug or a
> wrong limit. The restart policy buys time; it doesn't fix anything.

## How to fix it

1. **Confirm the loop:** `RestartCount` growing, a short uptime in `docker compose ps`.
2. **Read the evidence:** `ExitCode`, `OOMKilled` and `Error` from `docker inspect`.
3. **If `OOMKilled` is true:** compare `docker stats` with the limit. If use is steady but high, raise
   the limit (`mem_limit`) with a margin. If it keeps climbing, it's a leak: fix the code; a higher
   limit only delays the next kill.
4. **If it's a crash:** read the logs before each restart, fix the error, rebuild, and redeploy.
5. **If a dependency is unhealthy:** fix that service, then check the API again.
6. **Afterwards:** keep watching `RestartCount`. Lesson 14.2 turns numbers like these into metrics the
   café can see on a graph and get alerts for.

## Recap

- A short uptime and a growing `RestartCount` mean a restart loop hidden by the restart policy.
- `docker inspect` shows `State.ExitCode`, `State.OOMKilled`, `State.Error` and `RestartCount`.
- `OOMKilled` true with exit code 137: the memory limit was hit; check for a leak before raising it.
- A non-zero exit without OOM is a crash; read the logs from before the restart.
- An unhealthy dependency can also cause failures; fix it first.

**You now know how to find out why a container keeps coming back.** That ends chapter 13. Next,
chapter 14 makes the café's containers observable, starting with logging in lesson 14.1.
