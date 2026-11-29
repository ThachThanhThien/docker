---
slug: user-defined-networks
title: "User-defined networks"
topic: networking
kind: task
summary: "Create the café's own network, run the database on it without publishing its port, and reach it by name from another container."
goal: "Create a bridge network, attach containers with --network, reach a container by its name, and keep containers on separate networks apart."
requires: [container-networks, volumes]
api: ["docker network create", "docker network connect", "--network"]
aliases: [user-defined-bridge, custom-networks-cli, network-security-isolation]
tags: [networking, dns, bridge, isolation]
related: [container-networks, unreachable-containers, compose-networks-and-volumes]
---
## Why you need it

> **Key idea:** on a network you create, containers find each other **by name**.

The café's API needs one setting to reach its database: where the database is. An IP address
changes with every restart (lesson 7.1). A name like `cafe-db` doesn't. On a **user-defined
bridge network**, a network you create yourself, Docker lets containers find each other by name.
This lesson builds the café's network and connects to the database through it.

## Try it

**Step 1. Create the network.**

```bash
docker network create cafe-net
docker network ls
```

`cafe-net` appears with the driver `bridge`: it's the same kind of network as the default bridge,
but yours.

**Step 2. Run the database on it.** Use the volume from lesson 6.2, and note what's missing: there
is no `-p`.

```bash
docker run -d --name cafe-db --network cafe-net -e POSTGRES_PASSWORD=dev-only-password -v cafe-data:/var/lib/postgresql postgres:18
```

(If `cafe-db` from lesson 6.2 still exists, remove it first with `docker rm -f cafe-db`. The data
is safe in the volume.)

**Step 3. Reach it by name.** Start a second, short-lived container on the same network and use
`psql` from it, the way the API will connect later. `-h cafe-db` is the **host name** to connect to:

```bash
docker run --rm --network cafe-net -e PGPASSWORD=dev-only-password postgres:18 psql -h cafe-db -U postgres -c "SELECT * FROM orders;"
```

The orders from lesson 6.2 come back. The second container asked for `cafe-db`, and Docker
answered with the database container's current address. `PGPASSWORD` is the environment variable
`psql` reads its password from.

**Step 4. Try the same from the default bridge.**

```bash
docker run --rm alpine ping -c 1 cafe-db
```

This container is on the default bridge, not on `cafe-net`. It can't resolve the name, and
`ping` stops with an error like `ping: bad address 'cafe-db'`. Two reasons, either one enough: the
default bridge has no name lookup, and `cafe-db` isn't on that network at all.

**Step 5. Connect a running container.** A container can join a network later, and leave it:

```bash
docker run -d --rm --name cafe-web -p 8080:80 nginx
docker network connect cafe-net cafe-web
docker network disconnect cafe-net cafe-web
```

While connected, `cafe-web` is on both networks: the default bridge (where its published port
lives) and `cafe-net`.

## Name lookup

> **Key idea:** Docker runs a small **DNS** service that turns container names into addresses.

**DNS** (Domain Name System) is how computers turn names into addresses; your browser uses it to
turn `docs.docker.com` into an IP address. On a user-defined bridge network, Docker answers DNS
questions for containers itself: in its documentation's words, containers on it can resolve each
other by name or alias.

```sequence
@steps
actor client: psql | container on cafe-net @neutral
actor dns: Docker DNS | on cafe-net @primary
actor db: cafe-db | PostgreSQL @amber
client -> dns: what is the address of cafe-db?
= The container uses the name, like any host name.
dns --> client: 172.18.0.2
= Docker knows the current address of every container on this network.
client -> db: connect to port 5432
= The database's own port. No published port is involved.
```

The name to use is the container's name (`--name cafe-db`). You can add extra names with
`--network-alias`, for example a general `db` alias.

## Isolation

> **Key idea:** containers on **different** networks can't reach each other.

A user-defined bridge network blocks access from containers on other networks and from outside the
Docker host. That's a security tool, not only a convenience. The café will use it like this in
chapter 8:

| Container | Networks |
|---|---|
| web (nginx) | front, plus a published port |
| api | front and back |
| db (PostgreSQL) | back only, no published port |

nginx can reach the API, the API can reach the database, but nginx and anything that breaks into it
can't reach the database directly, and nothing outside the host can reach the API or the database
at all. Docker's documentation adds that user-defined bridges provide better isolation than the
default bridge.

`docker network rm cafe-net` deletes a network once no container is attached; `docker network
prune` removes all unused ones (lesson 4.4).

> **You might think:** the database needs a published port so the API can reach it.
>
> **Actually:** containers on the same network talk directly, on the container's own port.
> Publishing only opens the database to the outside world.

## Common mistakes

- **Leaving containers on the default bridge.** No names, no isolation from other containers on
  it. Create a network for each app.
- **Using `localhost` to reach another container.** Inside a container, `localhost` is the
  container itself. Use the other container's name (lesson 7.3).
- **Using the published port between containers.** Containers on one network use the container
  port (5432 for PostgreSQL), not the host port you published.
- **Forgetting `--network` on one container.** It joins the default bridge and can't see the
  others. Check with `docker network inspect cafe-net`.

## Recap

- `docker network create cafe-net` makes a user-defined bridge network.
- `--network cafe-net` attaches a container; `docker network connect` and `disconnect` change it later.
- On a user-defined network, containers reach each other by name through Docker's DNS.
- Containers on the same network use each other's own ports; no publishing is needed.
- Containers on different networks can't reach each other; use that to keep the database private.

**You now know how to connect the café's containers safely.** Next, lesson 7.3 works through the
usual reasons a container can't reach another.
