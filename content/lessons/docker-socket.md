---
slug: docker-socket
title: "The Docker socket"
topic: security
kind: concept
summary: "Why control of the Docker daemon means control of the host: the docker group, mounting the socket into a container, and reaching a remote daemon over SSH."
goal: "Explain why access to the daemon equals root on the host, judge requests to mount the socket, and reach a remote Docker host over SSH."
requires: [docker-engine-and-desktop, non-root-containers, bind-mounts]
api: ["/var/run/docker.sock", "DOCKER_HOST", "docker context"]
aliases: [docker-daemon-security]
tags: [security, daemon, socket, remote-access]
related: [installing-docker, capabilities-and-read-only, compose-deployments]
---
## Why you need it

> **Key idea:** whoever can talk to the **daemon** can do anything on the host.

Lessons 11.1 to 11.4 protected the café's containers. This lesson protects something more powerful:
the Docker daemon. Remember from lesson 2.1 that the `docker` client sends requests to the daemon,
on Linux through the socket `/var/run/docker.sock`. Docker's security documentation is clear: only
trusted users should be allowed to control your Docker daemon. Three everyday situations hand that
control out, often without anyone noticing.

## The daemon is root

> **Key idea:** "start a container" is a request that can **mount the host's files**.

The daemon runs as root on the host. Anyone who can send it requests can, for example, ask it to start
a container with the host's whole file system bind-mounted inside, running as root (lessons 6.3 and
11.1). From there they can read and change any file on the host. No exploit is needed: it's simply
what the daemon is for.

So access to the daemon **is** root access to the host. Every way of reaching the daemon must be
treated like the root password.

## The docker group

> **Key idea:** membership in the `docker` group is **administrator** access.

Lesson 2.2 added users to the `docker` group so they can use Docker without `sudo`. Docker's
post-install guide warns that the group grants root-level privileges to the user. On the café's
server, that means:

- **Only administrators in the group.** A developer who may deploy may also become root; decide that
  on purpose.
- **No service accounts "just for convenience".** A monitoring tool or a build user in the `docker`
  group is a root account in disguise.

Rootless mode (lesson 11.1) changes the picture: the daemon itself runs as a normal user, so control
of it is no longer control of the host's root.

## Mounting the socket into a container

> **Key idea:** `-v /var/run/docker.sock:/var/run/docker.sock` gives a container **the host**.

Some tools run in a container but need to manage other containers: dashboards, CI runners, automatic
proxies. Their instructions often say to mount the socket:

```bash
docker run -d -v /var/run/docker.sock:/var/run/docker.sock some/tool
```

Docker's reference describes what this does: it gives the container full access to create and
manipulate the host's Docker daemon. Whoever controls that container now controls the host, so a bug
in the tool, or in anything else in its image, is a bug with root power.

Before mounting the socket, ask:

- **Does the tool really need to manage containers,** or would reading logs or metrics another way do?
- **Do I trust the image completely,** and do I keep it updated (lesson 11.4)?
- **Is there a more limited option,** such as a read-only API, or a proxy that only allows specific
  requests?

The café's stack mounts the socket nowhere.

> **You might think:** a tool with the socket can only manage the containers it's meant to.
>
> **Actually:** the daemon doesn't know what the tool is meant for. Through the socket, the tool has
> full access to create and manipulate anything the daemon manages.

## Reaching a daemon on another machine

> **Key idea:** use **SSH** for remote Docker; never an open, unencrypted port.

The café's developers want to run `docker` commands against the server from their laptops. The daemon
can listen on a network port, but an open port means anyone who reaches it controls the server.
Docker's documentation says exposing the daemon API over HTTP without TLS is not permitted.

The simple, safe way is **SSH**, which the server already uses for administrator logins. The client
connects over SSH and talks to the server's socket:

```bash
docker context create --docker host=ssh://deploy@cafe-server.example.com cafe-server
docker context use cafe-server
docker ps
```

A **context** is a named connection the client remembers; `docker context use default` switches
back to your local Docker. The environment variable `DOCKER_HOST` does the same for the current
terminal:

```bash
export DOCKER_HOST=ssh://deploy@cafe-server.example.com
```

The `deploy` user must be in the server's `docker` group, so the previous section applies to it.

If a network port is really needed, Docker's guide explains how to protect it with TLS
certificates, so only clients holding a trusted certificate can connect.

## Common mistakes

- **Adding service accounts to the `docker` group.** Each one becomes a hidden root account.
- **Mounting the socket because a guide says so.** Check what the tool needs and whether you trust it.
- **Opening the daemon's TCP port without TLS.** It hands the host to anyone who finds the port.
- **Forgetting which context is active.** `docker context ls` shows it; you might be running commands
  on the server.

## Recap

- The daemon runs as root; control of the daemon is control of the host.
- The `docker` group grants root-level privileges; keep it to administrators.
- Mounting `/var/run/docker.sock` into a container gives that container control of the host.
- Reach remote daemons over SSH with `docker context` or `DOCKER_HOST=ssh://...`.
- A network port for the daemon needs TLS; plain HTTP is not permitted.

**You now know how to protect the most powerful part of a Docker host.** That ends chapter 11. Next,
chapter 12 looks under the hood: the Linux features that make containers possible.
