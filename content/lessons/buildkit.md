---
slug: buildkit
title: "BuildKit"
topic: image-builds
kind: concept
summary: "BuildKit, the builder behind docker build: what it adds, docker buildx and builders, and cache mounts that keep npm's downloads between builds."
goal: "Explain what BuildKit adds, list and choose builders with docker buildx, and use a cache mount so dependency installs reuse earlier downloads."
requires: [multi-stage-builds, layer-caching]
api: ["docker buildx", "RUN --mount=type=cache", "docker buildx ls"]
aliases: [buildkit-features, buildkit-cache-mounts]
tags: [buildkit, buildx, cache, builders]
related: [multi-platform-images, layer-caching, secrets]
---
## Why you need it

> **Key idea:** BuildKit is the **engine** that runs every `docker build`.

Since lesson 5.1, `docker build` has been handing the work to BuildKit, Docker's builder. Most of the
time you don't notice it. But some of its features change how you write Dockerfiles: skipping
unneeded stages (lesson 9.2), cache mounts (this lesson), build secrets (lesson 11.3) and builds for
several platforms (lesson 9.5). This lesson shows what BuildKit is and how to talk to it.

## BuildKit

> **Key idea:** BuildKit is the **default** builder for Docker Engine and Docker Desktop.

Docker's documentation: BuildKit is the default builder for Docker Desktop and Docker Engine users.
(Building Windows containers still uses the older, legacy builder.) Compared with the legacy builder,
BuildKit can, among other things:

- **detect and skip** build stages the target doesn't need (lesson 9.2);
- **build independent stages in parallel**, so a multi-stage build can finish sooner;
- **mount things into a single `RUN` step** that don't end up in the image: caches, secrets, files
  from the context.

It also changed the build output: steps are shown with timing and a `CACHED` marker for cache hits,
and finished steps fold away. `--progress=plain` prints everything in full, which helps when a step
fails.

## docker buildx and builders

> **Key idea:** `docker buildx` is the command for **managing** builds and builders.

`docker build` is the everyday command; it's an alias of `docker buildx build`. The `buildx` command
also manages **builders**: the BuildKit instances that run your builds.

```bash
docker buildx ls
```

The list shows each builder with its **driver** and the platforms it can build for. Docker's
documentation explains the defaults: Docker Engine automatically creates a builder that becomes the
default backend for your builds. It uses the `docker` driver, meaning BuildKit runs inside the
Docker daemon and builds straight into Docker's image store. The selected builder is marked with `*`.

Other drivers exist for special needs: `docker-container` runs BuildKit in its own container (with
some extra features), `kubernetes` runs it in a cluster, and `remote` connects to a BuildKit running
elsewhere. The café uses the default builder on laptops; its CI pipeline sets one up for itself
(lesson 15.2).

## Cache mounts

> **Key idea:** a cache mount keeps a folder **between builds** without putting it in the image.

Layer caching (lesson 9.1) has a gap. When `package.json` changes, the `RUN npm ci` step misses and
runs from scratch: npm downloads every package again, even the ones that didn't change. npm keeps a
download cache in its cache folder, but that folder was thrown away with the last build.

A **cache mount** fixes this. It mounts a folder that BuildKit keeps from build to build, only for
that one `RUN` step:

```docker
# cafe/api/Dockerfile (runtime stage, changed line)
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
```

- `--mount=type=cache` asks BuildKit for a persistent cache folder.
- `target=/root/.npm` is where npm keeps its download cache when it runs as root.
- npm reads and writes its cache there as usual. On the next miss, packages it already downloaded
  come from the cache instead of the network.

Docker's documentation: the cache is cumulative across builds, so you can read and write to it many
times. Two things it is **not**:

- **Not part of the image.** Nothing in the cache mount ends up in a layer, so the image stays the
  same size.
- **Not a guarantee.** It's a speed-up. BuildKit may clear it (for example with `docker buildx
  prune`, lesson 4.4), and the build still works, just slower.

The same idea works for other package managers: `apt`, `pip` and Go's module cache all have
documented cache folders.

> **You might think:** a cache mount puts `node_modules` from the last build into the image.
>
> **Actually:** it only keeps npm's download cache between builds. `npm ci` still installs a fresh
> `node_modules`, and the cache folder itself never enters the image.

## Other mounts

`RUN --mount` has more types. Two you'll meet:

- **`type=bind`** makes files from the build context available to one step without copying them
  into a layer. Docker's documentation notes that mounted files are not persisted in the final
  image or in the build cache.
- **`type=secret`** makes a password or token available to one step without leaving a trace in the
  image. That's how the café will install a private package safely, in lesson 11.3.

## Common mistakes

- **Cache mounts for things the app needs at runtime.** The folder isn't in the image; copy runtime
  files normally.
- **Wrong `target` folder.** The mount must be where the tool really keeps its cache, or nothing is
  reused.
- **Debugging with the folded output.** Use `--progress=plain` to see a failing step's full log.
- **Thinking BuildKit must be switched on.** It's the default for Linux images.

## Recap

- BuildKit is the default builder; it skips unneeded stages and builds independent ones in parallel.
- `docker build` is an alias of `docker buildx build`; `docker buildx ls` lists builders.
- The default builder uses the `docker` driver and builds into Docker's image store.
- `RUN --mount=type=cache,target=...` keeps a tool's cache between builds without adding it to the image.
- `RUN --mount` also has `bind` and `secret` types.

**You now know what runs your builds and how to make dependency installs faster.** Next, lesson 9.5
builds the café's image for Intel and ARM computers at once.
