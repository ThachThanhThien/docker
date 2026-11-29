---
slug: multi-platform-images
title: "Multi-platform images"
topic: image-builds
kind: task
summary: "Build the café's API for Intel and ARM processors at once with docker buildx build --platform, and compare emulation, native builders and cross-compiling."
goal: "Explain why an image is built for one platform, build one image reference for amd64 and arm64, and choose between emulation, native nodes and cross-compiling."
requires: [buildkit, tags-and-digests]
api: ["--platform", "docker buildx build", "linux/arm64"]
aliases: [docker-buildx-multiarch]
tags: [multi-platform, buildx, arm64, amd64]
related: [tags-and-digests, buildkit, image-registries]
---
## Why you need it

> **Key idea:** an image is built for **one** kind of processor unless you ask for more.

One café developer works on a Mac with an Apple chip, which is an ARM processor (`arm64`). The café's
server, like most servers, has an Intel or AMD processor (`amd64`). When the developer builds
`cafe-api` on the Mac and the server runs it, it fails: the image's programs were built for the
wrong processor. The reverse happens too.

Lesson 4.2 showed that official images such as `node:26-slim` solve this with one tag that holds
variants for several platforms. This lesson builds the café's own image the same way.

> **Platform:** the operating system and processor type an image is built for, written like
> `linux/amd64` or `linux/arm64`.

## One image, several platforms

> **Key idea:** a multi-platform image is **one** name that points to one image per platform.

Docker's documentation describes it as a single image that can run on multiple platforms: the image
contains a **manifest list**, a short index that points to a separate image for each platform. When
someone runs or pulls it, Docker automatically selects the variant for the host's architecture.

```sequence
@steps
actor mac: Developer's Mac | linux/arm64 @neutral
actor reg: cafe-api:1.1 | manifest list @primary
actor srv: Café server | linux/amd64 @amber
mac -> reg: pull cafe-api:1.1
= The manifest list names one image per platform.
reg --> mac: the arm64 image
= Docker picks the variant for the Mac's processor.
srv -> reg: pull cafe-api:1.1
= Same name, same tag.
reg --> srv: the amd64 image
= The server gets the variant for its own processor.
```

## Try it

**Step 1. Check what your builder supports.**

```bash
docker buildx ls
```

The PLATFORMS column lists what the builder can build for. Docker Desktop's builder lists both
`linux/amd64` and `linux/arm64` (and more), because it can emulate the other processor.

**Step 2. Build for two platforms.** In `cafe/api`:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t cafe-api:1.1 .
```

BuildKit runs the Dockerfile once per platform. Each run starts from the matching variant of
`node:26-slim` (which exists for both) and produces its own image. The result is one tag,
`cafe-api:1.1`, with a manifest list pointing to both.

Docker needs a place that can store manifest lists. Docker's documentation: multi-platform images
require an image store that supports them. The containerd image store does, and it is the default in
Docker Desktop and for fresh installations of Docker Engine 29 and later. With an older setup, use a
builder with the `docker-container` driver and push the result straight to a registry (chapter 10)
instead of keeping it locally.

**Step 3. Run one platform on purpose.**

```bash
docker run --rm --platform linux/arm64 cafe-api:1.1 node -p "process.arch"
```

`node -p "process.arch"` prints the processor type Node.js sees: `arm64` here, even on an Intel
computer, because Docker Desktop emulates it. Leave out `--platform` and Docker picks your own.

## Three ways to build for another platform

> **Key idea:** **emulation** is easiest, **native** builders are fastest, **cross-compiling** is most efficient.

Docker's documentation names three strategies:

1. **Emulation (QEMU).** The builder runs the other processor's programs through an emulator. It
   works with any Dockerfile and no extra setup in Docker Desktop, but it can be much slower than a
   native build. Fine for the café: its steps (`npm ci`, copying files) are light.
2. **Multiple native nodes.** One builder with several machines, for example an Intel and an ARM
   server, each building its own platform at full speed. More setup; worth it for heavy builds.
3. **Cross-compilation.** A multi-stage build where the build stage runs on your own platform but
   compiles for the target one. Fast, but only for languages whose compilers support it, such as
   Go.

For a Node.js app with pure JavaScript dependencies, emulation is usually enough. Packages with
native add-ons are compiled during `npm ci`, and that's where emulation gets slow.

> **You might think:** an image built on my laptop runs on any computer with Docker.
>
> **Actually:** it runs on computers with the same processor type. Build with `--platform` for
> every platform you deploy to, or build on the target platform.

## Common mistakes

- **Building only on a Mac with Apple silicon.** The image is `arm64`; an `amd64` server can't run
  it. Build both, or build in CI (chapter 15).
- **A base image without the platform.** Each platform needs a matching variant of the base image.
  Official images usually have them; check the tag's list.
- **Expecting emulated builds to be fast.** Emulation can be much slower; use native builders for
  heavy builds.
- **Running an image for the wrong platform without noticing.** `--platform` on `docker run`
  overrides the automatic choice; leave it out normally.

## Recap

- An image is built for a platform such as `linux/amd64` or `linux/arm64`.
- A multi-platform image is one name with a manifest list pointing to one image per platform.
- `docker buildx build --platform linux/amd64,linux/arm64` builds both in one go.
- Multi-platform images need the containerd image store (the default now) or a pushed result.
- Strategies: emulation (easy, slower), native nodes (fast), cross-compilation (efficient, language-dependent).

**You now know how to build the café's image for every computer it runs on.** That ends chapter 9.
Next, chapter 10 shares images through registries, starting with lesson 10.1.
