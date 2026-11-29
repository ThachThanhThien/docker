---
slug: disk-space
title: "Disk space"
topic: images
kind: task
summary: "See what Docker keeps on disk with docker system df, and free space safely with the prune commands, knowing exactly what each one deletes."
goal: "Read docker system df, remove containers and images one by one, and choose the right prune command without deleting data by accident."
requires: [container-lifecycle, images-and-layers, tags-and-digests]
api: ["docker system df", "docker image prune", "docker system prune"]
aliases: [clean-system-prune]
tags: [disk-space, prune, cleanup, images]
related: [container-lifecycle, volumes, layer-caching]
---
## Why you need it

> **Key idea:** Docker **keeps** everything until you tell it to delete it.

A few weeks into the course, a café developer's laptop warns that the disk is almost full. Docker
never deletes anything on its own: every image pulled, every stopped container, every old version
of the café's image and every build step it might reuse stays on disk. That's what makes Docker
fast (nothing is downloaded or rebuilt twice), and it's also why the space runs out.

This lesson shows how to see where the space went and how to give it back without losing anything
you need.

## Try it

**Step 1. See what takes space.**

```bash
docker system df
```

Docker answers with one row per kind of thing it stores. The output looks something like this; your
numbers will differ:

```text
TYPE                TOTAL               ACTIVE              SIZE                RECLAIMABLE
Images              5                   2                   16.43 MB            11.63 MB (70%)
```

The rows are **Images**, **Containers**, **Local Volumes** (lesson 6.2) and **Build Cache** (steps
Docker kept to make builds faster, lesson 9.1). The columns:

- **TOTAL**: how many there are;
- **ACTIVE**: how many are in use, for example images that a container was made from;
- **SIZE**: the space they take;
- **RECLAIMABLE**: how much you could free by removing what isn't in use.

Add `-v` for a list of every single image, container and volume with its size.

**Step 2. Remove things one by one.** When you know what to delete, name it:

```bash
docker rm cafe-web
docker image rm nginx
```

`docker rm` removes a stopped container (lesson 3.2). `docker image rm` (or the short `docker
rmi`) removes an image, as long as no container, not even a stopped one, was made from it.

**Step 3. Clean up stopped containers.**

```bash
docker container prune
```

Docker lists what it's about to do and asks `Are you sure you want to continue? [y/N]`. Type `y`.
Every stopped container is removed; running ones are left alone.

**Step 4. Clean up images.**

```bash
docker image prune
```

By default this removes only **dangling** images: images without a tag that no container uses.
They appear in `docker image ls` as `<none>`, usually because you rebuilt `cafe-api:latest` and the
tag moved to the new image, leaving the old one nameless. Add `-a` to remove **every** image no
container uses, tagged or not; you'll pull or rebuild them next time you need them.

## The prune commands

> **Key idea:** each prune command removes **unused** things of one kind, and asks first.

| Command | Removes by default |
|---|---|
| `docker container prune` | all stopped containers |
| `docker image prune` | dangling images; with `-a` all unused images |
| `docker network prune` | all unused networks (chapter 7) |
| `docker volume prune` | unused anonymous volumes; with `-a` named ones too |
| `docker buildx prune` | the build cache |

All of them show a confirmation prompt. `-f` (`--force`) skips it, which is handy in scripts and
dangerous at the keyboard.

## docker system prune

> **Key idea:** `system prune` is several prunes in **one**, and volumes are left out on purpose.

```bash
docker system prune
```

This removes, in one go:

- all stopped containers;
- all unused networks;
- dangling images;
- unused build cache.

Two things it does **not** remove unless you ask:

- **Tagged images you aren't using.** Add `-a` to remove those too.
- **Volumes.** Docker's documentation is explicit: volumes aren't pruned by default. `--volumes`
  adds unused anonymous volumes.

Volumes are where the café will keep its database (chapter 6). Leaving them out by default is
Docker protecting your data from a careless clean-up.

> **You might think:** `docker system prune -a` deletes everything Docker has.
>
> **Actually:** it never touches running containers, the images they use, or volumes unless you
> add `--volumes`. It removes what nothing is using.

## A routine for the café

> **Key idea:** clean up **regularly** and gently, rather than rarely and drastically.

The café's developers agree on a simple habit:

1. Use `--rm` for short-lived containers (lesson 3.1), so they never pile up.
2. Once a week, run `docker system df` and then `docker system prune`.
3. When disk is really short, `docker system prune -a`: everything unused goes, and needed images
   come back with the next pull or build, a little slower the first time.
4. Never add `--volumes` or `-f` without reading what will be removed.

## Common mistakes

- **Adding `-f` by habit.** The prompt is your last chance to see what will be deleted.
- **Pruning volumes without thinking.** A volume may hold the only copy of a database. Check with
  `docker volume ls` first (chapter 6).
- **Expecting `docker image rm` to work while a stopped container uses the image.** Remove the
  container first, or prune containers.
- **Surprise at a slow build after pruning.** Removing the build cache means the next build runs
  every step again.

## Recap

- Docker keeps images, containers, volumes and build cache until you remove them.
- `docker system df` shows how much each kind takes and how much could be freed.
- `docker rm` and `docker image rm` remove single items; the prune commands remove unused ones.
- `docker image prune` removes dangling images; `-a` removes every unused image.
- `docker system prune` combines several prunes but leaves volumes alone unless you add `--volumes`.

**You now know how to keep Docker's disk use under control.** Next, chapter 5 builds the café's own
image, starting with lesson 5.1 on Dockerfiles.
