---
slug: base-images
title: "Base images"
topic: image-builds
kind: concept
summary: "Choosing what FROM starts with: the full, slim and Alpine variants of an official image, scratch, and hardened distroless images, and what each one costs you."
goal: "Compare full, slim, Alpine, scratch and distroless base images, explain the glibc and musl difference, and choose a base image for the café's API."
requires: [multi-stage-builds, docker-hub]
api: ["FROM node:26-slim", "FROM scratch", "docker image ls"]
aliases: [minimal-base-images]
tags: [base-images, alpine, slim, distroless]
related: [multi-stage-builds, image-vulnerabilities, docker-hub]
---
## Why you need it

> **Key idea:** the base image is usually **most** of your image.

The café's API is a few kilobytes of JavaScript. Its image is far bigger, and nearly all of that is
the base image: an operating system's files and Node.js. The base image also decides which tools you
have when debugging, which software can run, and how many security problems a scanner finds
(lesson 11.4). Choosing it is one of the biggest decisions in a Dockerfile.

## Variants of one image

> **Key idea:** official images come in **variants** with the same software on different foundations.

The official `node` image's page describes its variants. For Node.js 26:

| Tag | Built on | What's inside |
|---|---|---|
| node:26 | Debian (trixie) | Node.js plus many common Debian packages |
| node:26-slim | Debian (trixie) | only the packages needed to run Node.js |
| node:26-alpine | Alpine Linux | Node.js on a much smaller distribution |

**The default image** (`node:26`) is built on a large number of extremely common Debian packages,
in the page's words. That makes it the most compatible choice, and the page recommends it when in
doubt.

**`-slim`** contains only the minimal packages needed to run `node`. The page's advice: use it when
only Node.js will be deployed and space is tight. The café's API is plain JavaScript with one pure
JavaScript dependency (`pg`), so `-slim` has everything it needs, and the café has used it since
lesson 5.1.

**`-alpine`** is built on Alpine Linux, which the page describes as much smaller than most
distribution base images, around 5 MB on its own.

To compare the variants yourself, pull them and list them:

```bash
docker pull node:26-slim
docker pull node:26-alpine
docker image ls node
```

The size columns show the difference on your machine. (On Docker Engine 29 and later the list shows
both the disk usage and the content size.)

## glibc and musl

> **Key idea:** Alpine uses **musl** instead of glibc, and some software notices.

Programs on Linux rely on a **C library**, the basic code that talks to the kernel. Debian, Ubuntu
and most distributions use **glibc**. Alpine uses **musl**, which is smaller but different. The
`node` image's page warns that because of this, some software runs into problems on Alpine,
depending on what it expects from the C library.

For the café's plain JavaScript that's no concern. It matters for Node.js packages with native
add-ons, and for programs compiled elsewhere. Rule of thumb: try Alpine if size matters, and test
properly; if something behaves oddly, suspect musl.

## scratch

> **Key idea:** `scratch` is an **empty** image.

```docker
# Dockerfile (pattern)
FROM scratch
COPY hello /
CMD ["/hello"]
```

`FROM scratch` starts with nothing at all: no shell, no system files. Docker's documentation
describes it as the base for minimal images containing only what an application needs. It suits
programs compiled into a single self-contained file, typically Go or Rust, copied in from a build
stage (lesson 9.2). It doesn't suit Node.js, which needs its runtime and system libraries.

## Distroless and hardened images

> **Key idea:** **distroless** images keep the runtime but drop the operating system's extras.

Between `-slim` and `scratch` sit **distroless** images: just the language runtime and the
libraries it needs, without a shell or package manager. Less inside means less to attack and fewer
security findings, at the cost of not being able to `docker exec ... sh` into them for debugging.

Docker's own **Docker Hardened Images (DHI)** are minimal, security-focused base images, including
distroless variants. Their core features are free to use under the Apache 2.0 licence, with paid
tiers for extra support. Lesson 11.4 comes back to them together with image scanning.

## Choosing

> **Key idea:** start from **official** images and take the smallest variant that still **works**.

| Need | Good choice |
|---|---|
| Learning, debugging, native add-ons | full official image |
| A typical app, smaller image | -slim |
| Smallest size, and you test it well | -alpine, or a distroless image |
| A single static binary | scratch |

Whatever you choose, pin it: `node:26-slim` at least, an exact version or a digest where builds must
repeat exactly (lesson 4.2). And combine it with multi-stage builds: build on a big image, run on a
small one.

> **You might think:** the smallest base image is always the best one.
>
> **Actually:** smaller images can lack tools you need or behave differently (musl). Pick the
> smallest image that runs your app reliably, and that you can still debug.

## Common mistakes

- **Switching to Alpine without testing.** musl can change how some software behaves.
- **`latest` as a base.** It can jump to a new major version without warning. Pin a version.
- **Expecting a shell in distroless or scratch images.** There is none; debug with logs instead.
- **A full image to run a small app.** Use it to build in one stage; run on `-slim`.

## Recap

- The base image is most of your image and sets your tools, compatibility and security findings.
- Official images offer variants: full, `-slim` and `-alpine`.
- Alpine uses musl instead of glibc, which some software notices.
- `scratch` is empty; distroless images keep only a runtime; DHI are Docker's hardened images.
- Choose the smallest official variant that runs reliably, and pin its version.

**You now know how to choose what the café's images start from.** Next, lesson 9.4 looks at
BuildKit, the builder doing all this work, and its build cache for `npm`.
