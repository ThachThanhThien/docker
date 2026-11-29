---
slug: unreachable-containers
title: "Containers that can't reach each other"
topic: networking
kind: troubleshoot
summary: "The café's API can't reach its database: ECONNREFUSED or ENOTFOUND. Find which of five usual causes it is, and fix it."
goal: "Tell a refused connection from a name that can't be found, and fix localhost mistakes, missing networks, wrong ports and programs listening only on 127.0.0.1."
requires: [user-defined-networks, published-ports, logs-and-shells]
api: ["docker network inspect", "getent hosts", "--network"]
aliases: [container-dns-troubleshooting]
tags: [networking, troubleshooting, dns, localhost]
related: [user-defined-networks, container-networks, startup-order-and-health-checks]
---
## What you see

The café's API now reads its database address from settings (lesson 5.4). A developer starts the
database and the API, and the API's log (`docker logs cafe-api`) shows one of two errors when it
tries to connect:

```text
connect ECONNREFUSED 127.0.0.1:5432
```

or

```text
getaddrinfo ENOTFOUND cafe-db
```

They look alike but mean different things, and that is the first clue.

## Why it happens

> **Key idea:** **ENOTFOUND** means the name wasn't found; **ECONNREFUSED** means nobody answered at that address.

- **`ENOTFOUND`**: the program asked for the address of `cafe-db` and got no answer. The name
  lookup failed, so it never even tried to connect.
- **`ECONNREFUSED`**: the program had an address and port, tried to connect, and nothing was
  listening there.

Five causes cover almost every case.

### 1. localhost inside a container

The settings say the database is at `localhost` (or `127.0.0.1`). On a developer's laptop that's
where PostgreSQL used to run. But inside a container, `localhost` is the container itself, its own
loopback. The API asks its own container for port 5432, where nothing listens: `ECONNREFUSED
127.0.0.1:5432`.

**Fix:** use the database container's name, `cafe-db`, as the host.

### 2. Not on the same network

The settings say `cafe-db`, but `ENOTFOUND`. Usually one container was started without
`--network cafe-net` and sits on the default bridge, where there's no name lookup and no `cafe-db`
(lesson 7.1). Check which containers are on the café's network:

```bash
docker network inspect cafe-net
```

The `Containers` section lists every container on it. If `cafe-api` isn't there:

**Fix:** `docker network connect cafe-net cafe-api`, or start it again with `--network cafe-net`.

### 3. A typo or the wrong name

Names are exact. `cafe_db`, `cafedb` or the image name `postgres` aren't `cafe-db`. To see what a
container can resolve, ask from inside it. `getent hosts` prints the address a name resolves to,
or nothing:

```bash
docker exec cafe-api getent hosts cafe-db
```

**Fix:** use the name exactly as in `--name` or `--network-alias`.

### 4. The published port instead of the container port

The database was started with `-p 5433:5432` for a desktop tool, and the API's settings say port
5433. Between containers, the published port means nothing: containers on one network use the
container's own port, 5432. Result: `ECONNREFUSED` on 5433.

**Fix:** use the container port between containers; the published port is only for traffic from
outside the host.

### 5. A program that listens only on 127.0.0.1

The reverse problem. Some programs, by default or by setting, listen only on `127.0.0.1`. Inside a
container that means "only to myself": other containers and published ports can't reach it, even
with everything else correct. A Node.js server started with `server.listen(3000, "127.0.0.1")`
behaves like this; `server.listen(3000)` listens on every address, which is what the café's API
does.

**Fix:** make the program listen on all addresses (`0.0.0.0`), usually through its settings.

> **You might think:** `localhost` always means my computer.
>
> **Actually:** it means "this machine", and inside a container the machine is the container.
> To reach another container, use its name.

## How to fix it

Work from the error:

1. **Read the error.** `ENOTFOUND` → causes 2 and 3 (names). `ECONNREFUSED` → causes 1, 4 and 5
   (address or port).
2. **Check the settings** the container really got: `docker exec cafe-api env` (lesson 5.4).
3. **Check the network:** `docker network inspect cafe-net` lists who's on it.
4. **Check the name from inside:** `docker exec cafe-api getent hosts cafe-db`.
5. **Check the target is running:** `docker ps`. A database that crashed (lesson 5.5) or is still
   starting refuses connections too. Lesson 8.3 makes the café's API wait until the database is
   ready.

If the image has no `getent` or shell, run the checks from a helper container on the same network,
as in lesson 7.2: `docker run --rm --network cafe-net alpine ping -c 1 cafe-db`.

## Recap

- `ENOTFOUND`: the name couldn't be resolved. `ECONNREFUSED`: nothing listened at that address
  and port.
- Inside a container, `localhost` is the container itself; use the other container's name.
- Both containers must be on the same user-defined network; check with `docker network inspect`.
- Between containers, use the container's own port, not the published one.
- The program must listen on all addresses, not only on `127.0.0.1`.

**You now know how to get the café's containers talking.** That ends chapter 7. Next, chapter 8
replaces all these `docker run` commands with one file, starting with lesson 8.1 on Docker Compose.
