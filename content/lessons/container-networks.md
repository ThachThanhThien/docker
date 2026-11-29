---
slug: container-networks
title: "Container networks"
topic: networking
kind: concept
summary: "How containers get a network: the default bridge, each container's own address, how published ports fit in, and the host, none, macvlan and ipvlan drivers."
goal: "Describe the default bridge network, explain why containers on it can only use addresses, and say what each network driver is for."
requires: [published-ports, logs-and-shells]
api: ["docker network ls", "docker network inspect", "--network"]
aliases: [default-bridge-network, host-and-none-networking, macvlan-and-ipvlan]
tags: [networking, bridge, host, drivers]
related: [user-defined-networks, published-ports, unreachable-containers]
---
## Why you need it

> **Key idea:** containers talk to each other over **networks** that Docker creates.

So far, every container stood alone: your browser reached nginx through a published port, and
that was it. The café's app needs more. The API must reach the database, and later nginx must
reach the API. None of those connections should go through a port published to the world: the
database in particular must stay private.

Docker connects containers through **networks**. This lesson shows the network every container
joins by default, and the other kinds Docker can create.

## Networks and drivers

> **Key idea:** a **driver** decides what kind of network Docker builds.

A Docker network is a private network for containers. Each one is made by a **network driver**.
List the networks Docker sets up out of the box:

```bash
docker network ls
```

On a new installation, Docker's documentation shows these three:

```text
NETWORK ID          NAME                DRIVER              SCOPE
17e324f45964        bridge              bridge              local
6ed54d316334        host                host                local
7092879f2cc8        none                null                local
```

Your ids will differ. The drivers Docker offers on Linux:

| Driver | What it does |
|---|---|
| bridge | a private network on one host; the default |
| host | no separation: the container uses the host's network |
| none | no network at all, only the container's own loopback |
| overlay | connects containers across several Docker hosts (Swarm) |
| macvlan | containers appear as devices on the host's physical network |
| ipvlan | connects containers to outside networks (VLANs) |

The café uses **bridge** networks throughout. The others, in brief, below.

## The default bridge

> **Key idea:** every container joins the **default bridge** unless you say otherwise.

A **bridge network** is a private network inside one Docker host. Containers on it get their own
**IP address** (a number such as `172.17.0.2` that identifies them on that network) and can reach
each other. Run a container without `--network` and it joins the one called `bridge`, the
**default bridge**.

You can see who's on it and their addresses:

```bash
docker run -d --rm --name cafe-web nginx
docker network inspect bridge
```

The output lists `cafe-web` under the network's containers, with its IP address. Lesson 3.4
showed another way to read the address, with `docker inspect --format`.

Published ports fit in here. The bridge network is private to the host: from outside, nothing on
it is reachable. `-p 8080:80` (lesson 3.3) opens one door from the host into one container on it.
Containers on the same bridge don't need published ports to reach each other; they use the
container's own port directly.

The default bridge has one big limitation. Docker's documentation: containers on it can communicate,
but only by IP address. There are no names. And addresses are handed out as containers start, so
`cafe-db` might be `172.17.0.3` today and `172.17.0.5` tomorrow. Hard-coding an address in the
API's settings would break on the next restart.

That is why Docker recommends **user-defined bridge networks**, which add names. Lesson 7.2 creates
one for the café.

> **You might think:** containers on the default network find each other by name.
>
> **Actually:** on the default bridge they can only use IP addresses. Name lookup works on
> networks you create yourself (lesson 7.2) and in Compose (chapter 8).

## host and none

> **Key idea:** `host` removes the network wall; `none` removes the network.

**`--network host`** runs the container directly on the host's network: it shares the host's
networking. There's no separate address and no forwarding. nginx in such a container listens on
port 80 of the host itself, so `-p` makes no sense, and Docker ignores it with a warning that
published ports are discarded. It's sometimes used for speed or for programs that need to see the
host's network. Docker Engine on Linux supports it; Docker Desktop does from version 4.34, once you
turn it on in the settings. The café doesn't need it.

**`--network none`** gives the container no network at all: only the **loopback** device, the
container's private "talk to myself" address (`127.0.0.1`). Useful for a job that should never
reach anything, such as processing a file it was handed through a mount.

```bash
docker run --rm --network none alpine ip link show
```

This prints only the loopback device, `lo`.

## macvlan and ipvlan

> **Key idea:** macvlan and ipvlan put containers **on your physical network**.

Some older programs expect to be directly on the company network, with their own address there,
like a separate computer. **macvlan** does that: each container gets its own hardware (MAC)
address and looks like a device on the network. **ipvlan** is a lighter technique for similar
needs, without a separate MAC address per container. Both need some knowledge of the network they
join, and macvlan works only on Linux hosts. The café will never need them; they're here so the
names don't surprise you.

## Common mistakes

- **Using container IP addresses in settings.** They change. Use names on a user-defined network.
- **Publishing a database port so the API can reach it.** Containers on the same network don't
  need published ports. Publishing only exposes the database to the outside.
- **`-p` with `--network host`.** It's ignored; the program already uses the host's ports.
- **Thinking `127.0.0.1` inside a container means your computer.** Inside a container it means the
  container itself (lesson 7.3).

## Recap

- Docker networks are made by drivers; bridge is the default.
- Containers without `--network` join the default bridge, where they can only use IP addresses.
- Containers on one bridge reach each other directly; `-p` is only for traffic from outside.
- `host` shares the host's network; `none` leaves only the loopback.
- macvlan and ipvlan put containers on the physical network; the café doesn't need them.

**You now know how containers are connected by default.** Next, lesson 7.2 gives the café its own
network, where containers find each other by name.
