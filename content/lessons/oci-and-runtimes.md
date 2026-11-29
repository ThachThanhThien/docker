---
slug: oci-and-runtimes
title: "OCI and container runtimes"
topic: under-the-hood
kind: concept
summary: "The open standards behind images and containers (the three OCI specifications) and the chain of programs that runs them: dockerd, containerd and runc."
goal: "Name the three OCI specifications, follow a docker run from dockerd through containerd to runc, and explain why the café's images also run outside Docker."
requires: [namespaces-and-cgroups, docker-engine-and-desktop]
api: ["dockerd", "containerd", "runc"]
aliases: [oci-standards]
tags: [oci, containerd, runc, standards]
related: [namespaces-and-cgroups, docker-engine-and-desktop, kubernetes]
---
## Why you need it

> **Key idea:** a Docker image is not a **Docker-only** thing.

The café will one day run its images somewhere other than Docker: a managed cloud service, or
Kubernetes (chapter 17). Will they still work? Yes, because images and containers follow open
standards, and Docker itself is built from parts that other tools use too. This lesson names those
standards and parts, so terms like "OCI image", "containerd" and "runc" in documentation and error
messages make sense.

## The Open Container Initiative

> **Key idea:** the **OCI** writes the standards that make images portable between tools.

The **Open Container Initiative (OCI)** is an open project under the Linux Foundation that maintains
standards for containers. Its site describes three specifications:

| Specification | What it defines |
|---|---|
| Image spec | how an image is stored: its layers, settings and index |
| Runtime spec | how to run a container from an unpacked image on disk |
| Distribution spec | how registries store and hand out images |

What that means in practice:

- **Image spec**: the layers and settings from lesson 4.1, and the manifest lists from lesson 9.5,
  follow a common format. An image built by Docker is an OCI image; other tools can read it.
- **Runtime spec**: describes how a "filesystem bundle", the image's files unpacked on disk plus a
  configuration, is turned into a running container: namespaces, cgroups, mounts, user, command.
- **Distribution spec**: the API that `docker push` and `docker pull` speak to a registry (chapter
  10). Docker Hub, ghcr.io and the `registry:3` image from lesson 10.1 all follow it.

So the café's image can be pushed with Docker, stored in any OCI registry and run by any OCI-compliant
runtime.

## From docker run to a process

> **Key idea:** **three** programs hand the work down: dockerd, containerd, runc.

Lesson 2.1 showed the client talking to the daemon. Below the daemon there are two more layers.
Docker's documentation: Docker Engine uses containerd for managing the container lifecycle, and by
default, containerd uses runc as its container runtime.

```sequence
@steps
actor dockerd: dockerd | Docker daemon @neutral
actor ctd: containerd | container lifecycle @primary
actor runc: runc | OCI runtime @amber
dockerd -> ctd: run cafe-api with these settings
= dockerd handles Docker's own features: the API, networks, volumes, builds.
ctd -> runc: create and start this bundle
= containerd prepares the image's files and the OCI configuration.
note runc: creates namespaces and a cgroup, starts node server.js
= runc follows the runtime spec, then steps aside. The process keeps running.
```

- **dockerd** is the Docker daemon you talk to. It provides everything Docker-specific: the Docker
  API, networks (chapter 7), volumes (chapter 6), Compose, builds.
- **containerd** is a separate daemon that manages containers' whole life: pulling and storing images,
  starting, stopping, removing. It's an independent project and used by other platforms too, such as
  many Kubernetes clusters.
- **runc** is a small program that implements the OCI runtime spec. It asks the kernel for the
  namespaces and cgroup from lesson 12.1, sets up the mounts and starts the process. Other runtimes
  can replace it, for example ones that add extra isolation.

## The containerd image store

> **Key idea:** since Engine 29, Docker keeps images in **containerd's** image store by default.

Docker used to store images in its own format and hand them to containerd only to run. Docker's
documentation: the containerd image store is the default storage backend for Docker Engine 29.0 and
later, on fresh installations. You've already used what it enables: multi-platform images stored
locally (lesson 9.5) and attestations (lesson 11.4). It is also why `docker image ls` on Engine 29
shows the new columns from lesson 9.3.

An installation upgraded from an older version may still use the older store; Docker's documentation
shows how to switch.

> **You might think:** Docker images only run on Docker.
>
> **Actually:** they are OCI images. Any OCI-compliant tool can store and run them, which is why the
> café can move the same image to Kubernetes in chapter 17 without rebuilding it.

## Common mistakes

- **Confusing containerd with Docker.** containerd manages containers; Docker adds the CLI, API,
  networks, volumes, Compose and builds on top.
- **Thinking runc keeps running.** It starts the container's process and exits; the process itself
  is what runs.
- **Assuming another platform needs a different image.** OCI images work across OCI-compliant tools;
  only the platform (lesson 9.5) must match.

## Recap

- The OCI maintains three specifications: image, runtime and distribution.
- Docker images are OCI images, stored in OCI registries and runnable by OCI runtimes.
- `docker run` goes from dockerd to containerd to runc, which creates namespaces and a cgroup.
- containerd manages container lifecycles and is used by other platforms too.
- Docker Engine 29 and later store images in containerd's image store by default.

**You now know what turns an image into a running process.** That ends chapter 12. Next, chapter 13
keeps the café's containers running when things go wrong, starting with lesson 13.1.
