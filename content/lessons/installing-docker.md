---
slug: installing-docker
title: "Installing Docker"
topic: docker
kind: task
summary: "Install Docker Desktop on Windows or macOS, or Docker Engine on Linux, check that the client reaches the daemon, and run the hello-world image."
goal: "Install Docker on your own computer, check it with docker version, and run and read the hello-world container."
requires: [docker-engine-and-desktop]
api: ["docker version", "docker run hello-world"]
aliases: []
tags: [install, docker-desktop, docker-engine, hello-world]
related: [docker-run, docker-socket]
---
## Why you need it

> **Key idea:** every lesson from here on needs a **working** Docker.

The café's developers use Windows laptops and a Mac; its server runs Ubuntu Linux. This lesson
installs Docker on each kind of computer and checks the result the same way everywhere: the
client must reach the daemon, and the daemon must be able to pull and run an image.

Install instructions change more often than anything else in Docker, so this lesson gives the
route and the checks, and links to the official page for the exact current steps.

## Try it

**Step 1. Install Docker for your system.** Pick your section.

**Windows: Docker Desktop.** Docker's Windows install page lists the current requirements. As of
late 2026 they include:

- a recent Windows 10 (22H2) or Windows 11 (23H2 or newer), 64-bit;
- WSL 2, version 2.1.5 or later (lesson 1.2 explains what it's for);
- 8 GB of memory;
- hardware virtualization switched on in the computer's BIOS or UEFI settings.

Download the installer from docs.docker.com (*Docker Desktop for Windows*), run it, keep the
option to use WSL 2, and restart if asked. Then start **Docker Desktop** from the Start menu and
wait until it says the engine is running.

**macOS: Docker Desktop.** Download *Docker Desktop for Mac* from docs.docker.com, choosing the
version for your Mac's chip (Apple silicon or Intel). Drag it to Applications, start it and wait
until the engine is running.

**Linux (Ubuntu): Docker Engine.** On a server you install Docker Engine on its own, from
Docker's package repository. First add the repository, as step 1 of *Install Docker Engine on
Ubuntu* shows. Then install the packages:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

That is the daemon (`docker-ce`), the client (`docker-ce-cli`), containerd, and the Build and
Compose plugins used in later chapters.

**Step 2. Check that the client reaches the daemon.**

```bash
docker version
```

The answer has two parts: **Client**, with the version of the `docker` command, and **Server**,
with the version of Docker Engine reported by the daemon. If you only get the client part and an
error about connecting to the daemon, Docker isn't running: start Docker Desktop, or on Linux
check the service (`sudo systemctl status docker`).

**Step 3. Run your first container.**

```bash
docker run hello-world
```

On Linux, put `sudo` in front for now (step 4 explains why). The daemon pulls the small
`hello-world` image from Docker Hub, creates a container from it and starts it. The program inside
prints a message and exits. Something like this:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
```

The four steps are exactly the conversation from lesson 2.1. `(amd64)` names the processor type the
image was pulled for; on a computer with another kind of processor, you'll see that one instead. Before the message, Docker prints a
few lines about pulling the image; run the command again and those lines are gone, because the
image is now on your computer.

**Step 4 (Linux only). Use Docker without sudo, knowingly.** On Linux, only the root user (the
administrator) may talk to the daemon, hence `sudo`. Docker's post-install guide shows how to add
your user to the `docker` group instead:

```bash
sudo groupadd docker
sudo usermod -aG docker $USER
```

Log out and in again for it to take effect. Docker's own warning comes with it: the `docker` group
grants **root-level privileges** to the user. Anyone in that group can, through the daemon, do
anything on that computer. On a personal laptop that's usually fine; on the café's server, add only
the people who would get the administrator password anyway. Lesson 11.5 explains why.

## What you installed

> **Key idea:** whatever you installed, it is the same **client** talking to a **daemon**.

| | Docker Desktop | Docker Engine |
|---|---|---|
| Where the daemon runs | in a Linux VM | directly on Linux |
| How you start it | open the app | a system service, started at boot |
| Extra tools | window, Scout, Kubernetes | Build and Compose plugins |

From now on, commands in this course are the same on every system. When a lesson shows a command
for a terminal, use any terminal: PowerShell or Windows Terminal on Windows, Terminal on macOS, a
terminal window on Linux. Where Windows needs something different, the lesson says so.

## Common mistakes

- **Running commands before Docker has started.** Docker Desktop takes a little while to start its
  VM. Commands in that time fail with a connection error.
- **Virtualization switched off.** Docker Desktop on Windows can't start its VM without hardware
  virtualization. Switch it on in the BIOS/UEFI settings.
- **Adding everyone to the `docker` group.** It is the same as giving them administrator rights
  on that machine.
- **Following an old blog post.** Install steps change; the official install pages are the ones
  to trust.

## Recap

- Windows and macOS: install Docker Desktop; on Windows it uses WSL 2.
- Linux servers: install Docker Engine from Docker's package repository.
- `docker version` shows a Client and a Server part; no Server part means no running daemon.
- `docker run hello-world` checks everything: client, daemon, pulling and running.
- The `docker` group on Linux grants root-level privileges.

**You now have Docker running and have started your first container.** Next, lesson 3.1 runs the
café's placeholder website with `docker run`.
