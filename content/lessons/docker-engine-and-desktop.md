---
slug: docker-engine-and-desktop
title: "Docker Engine and Docker Desktop"
topic: docker
kind: concept
summary: "The parts Docker is made of: the docker command, the daemon that does the work, the API between them and registries. And what Docker Desktop adds."
goal: "Name Docker's parts and what each does, follow what happens when you run a container, and choose between Docker Engine and Docker Desktop."
requires: [containers, containers-and-virtual-machines]
aliases: [docker-architecture, docker-desktop-vs-engine]
tags: [docker-engine, daemon, cli, docker-desktop]
related: [installing-docker, docker-run, docker-socket]
---
## Why you need it

> **Key idea:** the `docker` command doesn't run containers **itself**.

In this course you'll type commands such as `docker run` and `docker build`. It feels as if the
`docker` command does the work. It doesn't: it asks another program, which runs in the
background, to do it. Knowing that explains an error you'll meet early ("can't connect to the
daemon") and why Docker on Windows behaves slightly differently from Docker on Linux. It also
tells you which Docker to install on the café's laptops and on its server.

## Docker Engine

> **Key idea:** Docker Engine is a **client** that you talk to and a **daemon** that does the work.

Docker's documentation describes **Docker Engine** as three parts working together:

- **The daemon, `dockerd`.** A **daemon** is a program that keeps running in the background,
  waiting for work. Docker's daemon creates and manages Docker's objects: images, containers,
  networks and volumes. It pulls images, starts and stops containers, and keeps track of all of
  them.
- **The API.** The set of requests that programs can send to the daemon: "start this
  container", "list the images" and so on.
- **The client, `docker`.** The command you type. It turns your command into API requests, sends
  them to the daemon and prints the answer.

On Linux, the client and the daemon normally talk through a special file, a **socket**, at
`/var/run/docker.sock`. The daemon can also listen on the network so a client on another computer
can control it; that needs care, as lesson 11.5 explains. Other tools, such as editor plugins or
Docker Compose (chapter 8), use the same API.

> **Daemon:** a program that runs in the background and waits for requests. Docker's daemon,
> `dockerd`, does all the work of building images and running containers.

## Registries

> **Key idea:** images come from a **registry**; Docker Hub is the default one.

The third piece is outside your computer. A registry stores images so they can be shared (lesson
1.1). **Docker Hub** is Docker's public registry and the default one: when an image name has no
registry address in front of it, the daemon looks there. Companies often run their own private
registries too (chapter 10).

## What happens when you run a container

> **Key idea:** `docker run` is a **conversation** between the client, the daemon and a registry.

Docker's `hello-world` image prints the steps Docker took to run it. Here they are as a diagram,
for the café's website image:

```sequence
@steps
actor cli: docker | client @neutral
actor daemon: dockerd | daemon @primary
actor hub: Docker Hub | registry @amber
cli -> daemon: run the nginx image
= You type docker run nginx. The client sends the request to the daemon through its API.
daemon -> hub: send me nginx
= The image isn't on this computer yet, so the daemon pulls it from the registry.
hub --> daemon: the image's layers
= Stored on your computer. Next time, this step is skipped.
note daemon: creates a container from the image and starts it
= A thin writable layer on top of the image (lesson 4.1), and its own network connection.
daemon --> cli: the container's output
= The client shows it in your terminal, or just the container's id if it runs in the background.
```

Since Docker Engine 29.0, a fresh installation stores images through **containerd**, a separate
program the daemon hands lower-level work to. You rarely deal with it directly; lesson 12.2 shows
how the pieces fit.

## Docker Desktop

> **Key idea:** Docker Desktop is Docker Engine **plus** a Linux VM, a window and extra tools.

On Linux servers, people install Docker Engine on its own. On a laptop with Windows or macOS, most
people install **Docker Desktop**. It includes:

- **Docker Engine and the `docker` client**, running inside a small Linux VM that Docker Desktop
  manages for you (lesson 1.2 explains why it needs one);
- **Docker Build and Docker Compose**, which chapters 5 and 8 use;
- **Docker Scout** for checking images for known security problems (lesson 11.4);
- **Kubernetes**, which you can switch on to run a small cluster (chapter 17);
- **a window (dashboard)** that lists your containers, images and volumes, so you can see and stop
  them without typing commands.

| | Docker Engine | Docker Desktop |
|---|---|---|
| Runs on | Linux | Windows, macOS, Linux |
| Comes with | daemon, client, plugins | Engine in a VM, a window, extra tools |
| Typical use | servers | developers' laptops |

Docker Desktop has licence terms that Docker Engine doesn't. It is free for personal use,
education, non-commercial open-source projects and small businesses: fewer than 250 employees
**and** less than $10 million in yearly revenue. Larger companies need a paid Docker subscription.
Corner Café is a small business, so its developers can use it for free. The terms can change, so
check Docker's licence page before rolling it out at work.

For this course either one works: every command is the same `docker` command, talking to a
daemon. Lesson 2.2 shows how to install each.

> **You might think:** Docker Desktop is just a nicer window for Docker.
>
> **Actually:** on Windows and macOS it also provides the Linux VM that Linux containers need.
> Without it (or a Linux VM you set up yourself), there is no daemon to run them.

## Common mistakes

- **Thinking the client failed when the daemon isn't running.** If Docker Desktop isn't started,
  or the daemon is stopped on Linux, every command fails with a message about connecting to the
  daemon. Start Docker, then try again.
- **Assuming paths on your laptop are paths inside the daemon.** With Docker Desktop, the daemon
  runs in a VM. That is why sharing your folders with containers needs some care (lesson 6.3).
- **Ignoring the licence at work.** Docker Desktop is free for the café, but not for every company.

## Recap

- Docker Engine has three parts: the `dockerd` daemon, its API and the `docker` client.
- The client sends requests; the daemon builds images and runs containers.
- Images come from registries; Docker Hub is the default one.
- `docker run` pulls a missing image, creates a container and starts it.
- Docker Desktop bundles Engine in a Linux VM with a window and extra tools; it has licence terms.

**You now know which program really runs your containers.** Next, lesson 2.2 installs Docker and
runs a first container.
