---
slug: docker-hub
title: "Docker Hub"
topic: images
kind: concept
summary: "Docker Hub as the default registry: the kinds of trusted images it marks, its pull limits, and how to choose a base image for the café you can rely on."
goal: "Tell Docker Official Images, Verified Publisher and Sponsored OSS images apart, know Docker Hub's pull limits, and choose a trustworthy image."
requires: [tags-and-digests]
aliases: []
tags: [docker-hub, registries, official-images, pull-limits]
related: [tags-and-digests, base-images, image-vulnerabilities]
---
## Why you need it

> **Key idea:** anyone can **publish** an image on Docker Hub.

The café needs images for three things: a web server, Node.js for its API, and a PostgreSQL
database. Search Docker Hub for "postgres" and you get many results: the official one, images from
companies, and images from people you've never heard of. Any of them can be pulled with one
command, and every one runs with access to the café's data. Choosing well matters, and Docker Hub
gives you the signals to do it.

## Registries and Docker Hub

> **Key idea:** a registry **stores** images; Docker Hub is the one Docker uses by default.

A **registry** is a server that stores images and hands them out (lesson 1.1). Docker Hub is
Docker's public registry and the default one: any image name without a registry address in front
is looked up there (lesson 4.2). Other registries work the same way, for example GitHub's
`ghcr.io`, which the café will use in chapter 10, or a company's own private registry.

On Docker Hub you can:

- **search** for images on hub.docker.com, or with `docker search postgres`;
- **read** each repository's page: what the image is, how to use it, and its list of tags;
- **pull** images, as you've done with `nginx` and `hello-world`;
- **push** your own images, once you have a free Docker account (chapter 10).

## Trusted content

> **Key idea:** three **badges** mark images that Docker vouches for in some way.

Docker Hub marks three kinds of trusted image:

| Badge | Who publishes it |
|---|---|
| Docker Official Image | a curated set of images, maintained with Docker |
| Verified Publisher | commercial companies that Docker has verified |
| Sponsored OSS | open-source projects that Docker sponsors |

**Docker Official Images** are the ones the café uses throughout this course: `nginx`, `node`,
`postgres`, `alpine` and others. They live in the `library` namespace, which is why their names have
no owner in front (`nginx`, not `someone/nginx`). Docker describes them as a curated set: they are
documented, follow Docker's best practices, and get regular updates, including security fixes.

**Verified Publisher** images come from companies Docker has checked are who they say they are,
for example a database vendor publishing its own product. **Sponsored OSS** images are published by
open-source projects in Docker's sponsorship programme.

An image without a badge isn't necessarily bad, but nobody has vouched for it. It could be out of
date, or contain something you don't want.

> **You might think:** an image on Docker Hub has been checked by Docker.
>
> **Actually:** anyone with an account can publish one. Only the badges say that Docker or a
> verified company stands behind it.

## Pull limits

> **Key idea:** Docker Hub **limits** how often you may pull.

Docker Hub counts pulls over six hours. As of November 2026:

| Who | Pulls per 6 hours |
|---|---|
| not signed in | 100 per IP address |
| signed in, free Personal account | 200 |
| paid plans (Pro, Team, Business) | unlimited |

"Per IP address" matters more than it looks: behind one office or café router, every computer
shares the same address, and so does every build on a shared build server. When the limit is
reached, Docker Hub refuses further pulls (with HTTP status `429`) until the six hours have moved
on. Signing in with `docker login` raises the limit; images already on your computer don't count,
because they aren't pulled again.

## Choosing an image

> **Key idea:** prefer images that are **official**, **maintained** and no bigger than you need.

When the café picks a **base image** (the image its own image starts from, with `FROM`), it asks
four questions:

1. **Who publishes it?** A Docker Official Image or a Verified Publisher first. The café uses
   `node`, `nginx` and `postgres`, all official.
2. **Is it maintained?** The repository page shows when tags were last updated. An image untouched
   for years won't have recent security fixes.
3. **Which tag?** Read the tag list on the repository page. Official images offer variants, such as
   `node:26` (full Debian), `node:26-slim` (a smaller Debian) and `node:26-alpine` (Alpine Linux).
   The café uses `-slim`: smaller, but still Debian. Lesson 9.3 compares the variants.
4. **Is it documented?** A good page says which port the program uses, which settings it reads and
   where it keeps data. The `postgres` page, for example, lists its environment variables, which
   chapter 8 relies on.

Lesson 11.4 adds a fifth question: does the image have known security problems?

## Common mistakes

- **Pulling the first search result.** Check the badge and the publisher before you run it.
- **Using an unmaintained image.** Old images collect known security holes. Prefer images that
  are updated regularly.
- **Running out of pulls on a shared network.** Everyone behind one address shares 100 pulls per 6
  hours. Sign in, or keep a copy of the images you use in your own registry (chapter 10).
- **Skipping the repository page.** It says how the image is meant to be used.

## Recap

- Docker Hub is Docker's default public registry; anyone can publish images there.
- Three badges mark trusted images: Docker Official Image, Verified Publisher, Sponsored OSS.
- Official images live in the `library` namespace, so their names have no owner part.
- Pull limits per 6 hours: 100 per IP address without signing in, 200 with a free account.
- Choose images that are official, maintained, documented and the right variant.

**You now know where the café's images come from and how to pick them.** Next, lesson 4.4 cleans
up the disk space all these images and containers take.
