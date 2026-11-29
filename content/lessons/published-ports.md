---
slug: published-ports
title: "Published ports"
topic: running-containers
kind: concept
summary: "Why the browser can't reach a container until you publish a port with -p, how to keep a port private to your own computer, and what EXPOSE really does."
goal: "Publish a container port with -p, choose between all interfaces and 127.0.0.1, and tell publishing apart from EXPOSE."
requires: [docker-run]
api: ["-p", "-P", "EXPOSE"]
aliases: [port-publishing, port-publishing-vs-expose]
tags: [ports, networking, publish, expose]
related: [docker-run, container-networks, unreachable-containers]
---
## Why you need it

> **Key idea:** a container has its **own** network, separate from your computer's.

In lesson 3.1 the café's placeholder site only worked because of `-p 8080:80`. Leave it out and
nginx still runs inside the container, listening on port 80, yet `http://localhost` shows nothing.
Later, the café's API and database will run in containers too, and the café must decide which of
them the outside world may reach. Ports are how you decide.

## Ports

> **Key idea:** a port is a **numbered door** on a network address.

> **Port:** a number from 1 to 65535 that, together with an address, picks one program on a
> computer. Web servers usually listen on port 80 (HTTP) or 443 (HTTPS).

When your browser opens `http://localhost:8080`, it asks your own computer (`localhost`) for
whatever program listens on port 8080.

Each container gets its own network connection, with its own address and its own ports. nginx in
`cafe-web` listens on port 80 **of the container**, not of your computer. From your computer's
point of view, nothing listens on 80 or 8080, so the browser finds no one there.

## Publishing a port

> **Key idea:** `-p host:container` opens a door from your **computer** into the container.

Publishing a port tells Docker: forward traffic that arrives at this port of the computer to that
port of the container.

```bash
docker run -d --name cafe-web -p 8080:80 nginx
```

`-p 8080:80` maps port 8080 on the Docker host to TCP port 80 in the container. The order is
always **computer first, container second**. You choose the computer's port freely; the
container's port must be the one the program inside really listens on.

```sequence
@steps
actor browser: Browser | on your computer @neutral
actor host: Your computer | port 8080 @primary
actor web: cafe-web | nginx on port 80 @amber
browser -> host: GET http://localhost:8080
= The browser asks your computer for port 8080.
host -> web: forwarded to port 80
= Docker sends the request on to port 80 of the container, because of -p 8080:80.
web --> browser: the welcome page
= nginx answers; the answer travels back the same way.
```

Two containers can both listen on port 80 inside, because each has its own network. But two
containers can't both be published on the same port of your computer: each computer port can be
used by only one of them. To run a second copy of the site, publish it elsewhere, for example
`-p 8081:80`.

Other forms you'll see:

- **`-p 8080:80/udp`** publishes a UDP port instead of TCP (the default).
- **`-P`** (capital P) publishes every port the image marks with `EXPOSE` (see below), each on a
  random free port of your computer. `docker ps` shows which.

## Who can reach a published port

> **Key idea:** by default a published port is open to **everyone** who can reach your computer.

Without an address, Docker publishes the port on **all** of the computer's network interfaces
(address `0.0.0.0`). Docker's documentation is blunt about it: publishing container ports is
insecure by default. On a laptop in a café's guest Wi-Fi, other guests could open your container.

To allow only your own computer, put `127.0.0.1` in front:

```bash
docker run -d --name cafe-web -p 127.0.0.1:8080:80 nginx
```

Now only the Docker host itself can reach the port. Use this form for anything you're only
testing, and for every database: the café's database will never be published to the outside at
all (chapter 7 shows how containers reach each other without it).

## EXPOSE

> **Key idea:** `EXPOSE` is a **note** in the image, not an open door.

Images often contain the instruction `EXPOSE 80` (you'll write `EXPOSE 3000` for the café's API in
lesson 5.1). It records which port the program inside listens on. Docker's reference says it
plainly: the `EXPOSE` instruction doesn't actually publish the port.

What `EXPOSE` is good for:

- **Documentation.** Whoever runs the image knows which port to publish.
- **`-P`.** Only exposed ports are published by `-P`.

What it doesn't do: make the port reachable from your computer. That always needs `-p` or `-P`.

> **You might think:** an image with `EXPOSE 80` can be reached on port 80 as soon as it runs.
>
> **Actually:** `EXPOSE` only documents the port. Without `-p` (or `-P`), nothing outside the
> container's network can reach it.

## Common mistakes

- **Swapping the numbers.** `-p 80:8080` forwards your port 80 to container port 8080, where
  nginx isn't listening. Computer first, container second.
- **Publishing on every interface by habit.** Use `127.0.0.1:` for anything only you need.
- **Two containers on one computer port.** The second one can't use a port that's already taken;
  pick another computer port.
- **A program that only listens inside on 127.0.0.1.** Some programs listen only on their own
  `localhost`. Inside a container, that means traffic forwarded by Docker can't reach them; lesson
  7.3 shows the fix.

## Recap

- A container has its own network and its own ports.
- `-p 8080:80` forwards port 8080 of your computer to port 80 of the container.
- Without an address, a published port is open on all interfaces; `127.0.0.1:` keeps it private.
- `-P` publishes every exposed port on a random free port.
- `EXPOSE` only documents a port; it publishes nothing.

**You now know how to let the browser in, and how to keep everyone else out.** Next, lesson 3.4
looks inside a running container: its logs, a shell and its settings.
