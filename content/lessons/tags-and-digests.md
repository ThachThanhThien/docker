---
slug: tags-and-digests
title: "Tags and digests"
topic: images
kind: concept
summary: "How an image's full name is built, why a tag such as latest can point to a different image tomorrow, and how a digest pins one exact image."
goal: "Read an image name's parts and defaults, explain why tags can move, pull an image by digest, and know that one tag can cover several platforms."
requires: [images-and-layers]
api: ["docker pull", "name:tag", "name@sha256:…"]
aliases: [pulling-and-inspecting-images]
tags: [tags, digests, latest, registries, platforms]
related: [docker-hub, tagging-strategies, multi-platform-images]
---
## Why you need it

> **Key idea:** an image **name** says less than it seems.

The café's API is built from a recipe file, its Dockerfile (lesson 5.1), which starts with
`FROM node:26-slim`. In March the build works. In June the
same Dockerfile, untouched, builds an image with a different Node.js inside, and one test fails.
Nobody changed the café's code; the image behind the name changed. To understand why, and how to
stop it when it matters, you need to know what is in an image's name.

## Image names

> **Key idea:** a full image name has **four** parts, and Docker fills in the ones you leave out.

Docker's reference gives the format of an image name:

```text
[HOST[:PORT]/]NAMESPACE/REPOSITORY[:TAG]
```

| Part | Meaning | Default |
|---|---|---|
| HOST | the registry's address | docker.io (Docker Hub) |
| NAMESPACE | the owner: a user or organisation | library, for official images |
| REPOSITORY | the name of the image | (required) |
| TAG | one version of it | latest |

So when you type `nginx`, Docker reads it as `docker.io/library/nginx:latest`: Docker Hub, the
official-images namespace `library`, repository `nginx`, tag `latest`. When the café later
publishes its own image to GitHub's registry, the name will be longer, for example
`ghcr.io/corner-cafe/cafe-api:1.0` (chapter 10).

> **Repository:** a collection of images with the same name, for example every version of `node`.
> Each version in it is labelled with one or more tags.

## Tags

> **Key idea:** a tag is a **label** that can be moved to another image.

A **tag** is a human-friendly label for one image in a repository. The official `node` image shows
how one image can carry many labels at once. As of November 2026 these are all tags of the same
image:

- `26.13.1-slim`: one exact Node.js release;
- `26.13-slim` and `26-slim`: "the newest 26.13.x" and "the newest 26.x";
- `lts-slim` and `slim`: "the newest long-term-support release" and "the newest release".

When Node.js 26.13.2 comes out, the maintainers build a new image and move the labels `26.13-slim`,
`26-slim`, `lts-slim` and `slim` to it. `26.13.1-slim` stays where it was. That's what happened to
the café in June: `node:26-slim` had moved to a newer image.

Moving tags are useful (you get updates without editing your Dockerfile) and risky (you get
updates without noticing). Docker's best practices put it in four words: image tags are mutable.

## The latest tag

> **Key idea:** `latest` is just the **default** tag, nothing more.

If you don't give a tag, Docker uses `latest`, both when you pull (`nginx` means `nginx:latest`)
and when you build (`docker build -t cafe-api .` creates `cafe-api:latest`, lesson 5.1). Docker's
guide is clear that `latest` isn't updated automatically and doesn't have to be the newest image.
It is whatever image someone last tagged `latest`.

> **You might think:** `latest` always means the newest version.
>
> **Actually:** it is only the name Docker uses when you don't give one. An image tagged
> `latest` can be older than other tags in the same repository, or missing altogether.

## Digests

> **Key idea:** a digest identifies **one** image and can never point anywhere else.

Every image also has a **digest**: a long checksum of its content, written `sha256:` followed by
64 hexadecimal characters. Change one byte of the image and the digest is different. So a digest
can't be moved the way a tag can: it **is** the content.

You can pull an image by digest instead of by tag:

```bash
docker pull node@sha256:<digest>
```

Note the `@` in place of the `:`. A digest takes the place of the tag. Pulling by digest gives you
exactly the same image every time, on every computer, today and next year. Docker prints an
image's digest when it pulls it, and the registry's web page lists it next to each tag.

| | Tag | Digest |
|---|---|---|
| Looks like | `26-slim` | `sha256:` + 64 characters |
| Can change | yes, it can be moved | never |
| Good for | reading, everyday use | repeatable builds and deploys |

Which to use where comes up again in lesson 10.2. For now, the rule of thumb: tags while you
develop, digests (or at least exact version tags) where an unexpected change would hurt.

## One tag, several platforms

> **Key idea:** a single tag can hold images for **several** kinds of processor.

The café's developers use Intel laptops and a Mac with an Apple chip; its server might run on an
ARM processor. These are different processor types, or **platforms**, and a program built for one
doesn't run on another.

Many official images solve this behind one tag. `node:26-slim` contains variants for `amd64`
(Intel and AMD), `arm64v8` (Apple chips and other ARM processors) and two more. When you pull it,
Docker picks the variant that matches your computer. The `--platform` flag asks for another one,
for example `--platform linux/arm64`. Lesson 9.5 shows how the café builds its own image for
several platforms.

## Common mistakes

- **Trusting `latest` in production.** It can change any time and says nothing about the version.
  Use a version tag or a digest.
- **Thinking an untouched Dockerfile gives the same image.** `FROM node:26-slim` can bring a
  newer Node.js tomorrow. Pin an exact version or a digest when that matters.
- **Mixing up `:` and `@`.** `name:tag` uses a tag; `name@sha256:...` uses a digest.
- **Forgetting the registry part.** Without a host, Docker always looks on Docker Hub.

## Recap

- An image name has four parts: registry, namespace, repository and tag. Docker fills in
  docker.io, `library` and `latest`.
- A tag is a movable label; one image can have many tags.
- `latest` is just the default tag, not a promise of the newest version.
- A digest (`sha256:...`) identifies one exact image and never changes; pull with `name@digest`.
- One tag can hold variants for several platforms; Docker picks yours.

**You now know what an image's name really refers to.** Next, lesson 4.3 looks at Docker Hub,
where most of these images come from, and how to choose a good one.
