---
slug: layer-caching
title: "Layer caching"
topic: image-builds
kind: concept
summary: "How Docker reuses build steps that didn't change, why one changed step rebuilds everything after it, and how to order a Dockerfile so rebuilds take seconds."
goal: "Predict which steps a rebuild reuses, order instructions from least to most often changed, and write RUN steps that install and clean up in one go."
requires: [project-cafe-compose, images-and-layers, build-context]
api: ["COPY", "RUN", "--no-cache"]
aliases: [layer-caching-order, combining-run-commands]
tags: [build-cache, layers, dockerfile, performance]
related: [multi-stage-builds, buildkit, github-actions-builds]
---
## Why you need it

> **Key idea:** Docker skips build steps whose **inputs** didn't change.

The café's developers rebuild the API image many times a day. With the Dockerfile from lesson 5.6,
a change to `server.js` rebuilds in moments. A developer "tidies up" the Dockerfile by copying
everything in one line, and suddenly every rebuild reinstalls every dependency. Nothing else
changed. The difference is the **build cache**, and the order of the lines decides how much of it
you keep.

## The build cache

> **Key idea:** each step is **reused** if Docker can tell its result would be the same.

Every instruction in a Dockerfile is a step, and steps that change files produce layers (lesson
4.1). Docker keeps the result of each step. On the next build it goes through the Dockerfile from
the top, and for each step asks: *has anything that goes into this step changed?*

- **No:** it reuses the stored result. This is a **cache hit**, and it costs almost nothing.
- **Yes:** it runs the step again, a **cache miss**.

What counts as "changed" depends on the instruction:

- **`COPY` and `ADD`**: the files being copied. Docker computes a checksum from the files'
  metadata (it ignores modification times alone). Edit `server.js` and the step that copies it
  misses.
- **`RUN`**: just the command text. `RUN npm ci` stays a hit as long as the text is the same and the
  steps before it were hits. Docker doesn't run the command to see whether its result would differ.
- **Every step**: the step before it. Which brings us to the most important rule.

## One miss rebuilds the rest

> **Key idea:** after the first cache miss, **every** later step runs again.

Docker's documentation: if a layer changes, all other layers that come after it are also affected.
Each step builds on the result of the one before; once one result is new, nothing after it can be
reused.

Compare two ways to write the café's API Dockerfile:

```docker
# cafe/api/Dockerfile (slow to rebuild)
FROM node:26-slim
WORKDIR /app
COPY . .
RUN npm ci
CMD ["node", "server.js"]
```

```docker
# cafe/api/Dockerfile (fast to rebuild)
FROM node:26-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
CMD ["node", "server.js"]
```

Now a developer edits `server.js` and rebuilds:

```sequence
@steps
actor df: Dockerfile | fast version @neutral
actor cache: Build cache | earlier results @primary
actor out: New image | cafe-api @amber
df -> cache: FROM and WORKDIR
= Unchanged: reused.
df -> cache: COPY package.json package-lock.json
= The package files didn't change: reused.
df -> cache: RUN npm ci
= Same command after a reused step: reused. No reinstall.
df -> out: COPY . . runs again
= server.js changed, so this step misses, and only CMD comes after it.
```

In the slow version, `COPY . .` comes first and misses on every code change, so `npm ci` runs every
time. Docker's documentation shows the same pattern with a Node.js example: copy the package
management files, install dependencies, and only then copy the project files.

The general rule, in the documentation's words: order the instructions from less frequently
changed to more frequently changed. For the café: base image, then dependency lists, then
dependency install, then code.

## RUN steps that install and clean up

> **Key idea:** put an update, the install and the clean-up in **one** `RUN`.

Images based on Debian (like `node:26-slim`) install system packages with `apt-get`. Suppose the
café wanted `curl` in an image. The obvious way has a trap:

```docker
# Dockerfile (trap)
RUN apt-get update
RUN apt-get install -y curl
```

`RUN apt-get update` is cached by its text. Months later, when someone adds another package to
the second line, the first is still a hit: Docker reuses the old package list, and the install can
fetch outdated versions or fail. Docker's best practices say to always combine `RUN apt-get update`
with `apt-get install` in the same `RUN`:

```docker
# Dockerfile (recommended)
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
  && rm -rf /var/lib/apt/lists/*
```

- `&&` runs the next command only if the previous one succeeded.
- Changing the package list changes the command text, so the update runs again too. Docker calls
  this **cache busting**.
- `rm -rf /var/lib/apt/lists/*` deletes the downloaded package lists in the **same** step. A file
  deleted in a later step still takes space in the earlier layer, because layers never change
  (lesson 4.1).
- `--no-install-recommends` skips optional extras, keeping the layer small.

## Forcing a fresh build

> **Key idea:** `--no-cache` and `--pull` **ignore** what Docker already has.

Sometimes you want a build that reuses nothing, for example to pick up security fixes:

- **`docker build --no-cache .`** disables the build cache and rebuilds every layer from scratch.
- **`docker build --pull .`** checks for and downloads a newer version of the base image, instead of
  using the copy you already have (lesson 4.2 explained why tags move).

The café's build pipeline uses `--pull` (chapter 15), so released images always start from the
latest `node:26-slim`.

> **You might think:** a cached `RUN` step checks whether its command would give a different result.
>
> **Actually:** Docker only compares the command text and the steps before it. That's why the
> update and the install belong in one `RUN`.

## Common mistakes

- **`COPY . .` before installing dependencies.** Every code change reinstalls everything.
- **`apt-get update` in its own `RUN`.** Later installs reuse an old package list.
- **Cleaning up in a later step.** The files are gone from view but still stored in the earlier layer.
- **No `.dockerignore`.** A changed log file or `node_modules` makes `COPY . .` miss (lesson 5.2).

## Recap

- Docker reuses a step's stored result when nothing that goes into it has changed.
- `COPY` checks the copied files; `RUN` checks only its command text.
- After the first cache miss, every later step runs again.
- Order instructions from least to most often changed: dependencies before code.
- Update, install and clean up in one `RUN`; use `--no-cache` or `--pull` for a fresh build.

**You now know how to make the café's rebuilds fast.** Next, lesson 9.2 makes its images smaller and
adds tests to the build with multi-stage builds.
