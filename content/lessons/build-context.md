---
slug: build-context
title: "The build context"
topic: dockerfiles
kind: concept
summary: "What the dot in docker build . means: the set of files a build may use, why COPY can't reach outside it, and how .dockerignore keeps secrets and clutter out."
goal: "Explain what the build context is, write COPY paths relative to it, and use a .dockerignore file to keep unwanted files out."
requires: [dockerfiles]
api: ["docker build .", ".dockerignore", "COPY"]
aliases: [build-context-dockerignore]
tags: [build-context, dockerignore, copy, build]
related: [dockerfiles, secrets, layer-caching]
---
## Why you need it

> **Key idea:** a build can only use the files you **hand** to it.

The café's API folder grows. Next to `server.js` there is now a `node_modules` folder, because a
developer ran the API locally. There is a `.git` folder with the project's history, and a `.env`
file with the database password for their laptop. The Dockerfile from lesson 5.1 only copies three files,
so none of that ends up in the image. Or does it? The answer depends on the last argument of
`docker build`, the dot.

## The build context

> **Key idea:** the build context is the **set of files** the build can access.

> **Build context:** the set of files a build can access. With `docker build .`, that's the
> current folder and everything inside it.

`docker build` doesn't read your folder while it builds. The build runs in a separate program,
the **builder** (lesson 5.1, and BuildKit in lesson 9.4), which may even run in a VM or on another
computer. So the files have to be handed to it. The last argument of `docker build` says which:

```bash
docker build -t cafe-api .
```

The `.` means "the current folder". You can also give another path, such as
`docker build -t cafe-api ./api`, and then that folder is the context.

Every `COPY` in the Dockerfile reads from the context. Docker's reference says source paths are
interpreted as relative to the root of the context. So `COPY server.js ./` means "the file
`server.js` at the top of the context", not "a file next to the Dockerfile" or "a file on my
desktop".

```sequence
@steps
actor you: Your folder | cafe-api/ @neutral
actor kit: Builder | BuildKit @primary
actor img: Image | cafe-api @amber
you -> kit: the build context, minus what .dockerignore excludes
= Only these files are available to the build.
kit -> img: COPY package.json package-lock.json ./
= Read from the context, written into the image's /app folder.
kit -> img: COPY server.js ./
= Anything not in the context can't be copied at all.
```

## Files outside the context

> **Key idea:** `COPY` can't reach **outside** the context.

A path such as `COPY ../shared/menu.json ./` doesn't climb out of the context: the builder only has
the context, so there is nothing above it to reach. Docker's reference describes what happens: the
parent part (`../`) of such a path is removed, so the builder looks for `shared/menu.json` inside
the context instead.

If the café's API needs a file from elsewhere, there are two clean fixes:

- **Move the context up.** Run the build from the parent folder, so the context includes both
  folders, and point to the Dockerfile with `-f`: `docker build -t cafe-api -f api/Dockerfile .`
  The `COPY` paths then start from the parent folder (`COPY api/server.js ./`).
- **Copy the file into the context** before building, for example in a build script.

## .dockerignore

> **Key idea:** `.dockerignore` lists files the builder should **never** see.

A context is everything in the folder, including things the image must not contain. A file called
`.dockerignore` in the root of the context lists what to leave out. Matching files are removed from
the context before it's sent to the builder: no `COPY` can reach them, not even `COPY . .`.

The café's file:

```text
# cafe-api/.dockerignore
# Installed inside the image by npm ci
node_modules

# Project history and editor settings
.git
.vscode

# Local settings and secrets
.env
*.log
```

The rules:

- **One pattern per line**, using the same wildcards as file names in a shell: `*` for any
  characters, `**` for any number of folders.
- **A line starting with `#`** is a comment.
- **A line starting with `!`** makes an exception: `*.md` followed by `!README.md` leaves out all
  Markdown files except the README.
- **The last matching line wins**, so put exceptions after the rule they make an exception to.

Three good reasons to keep a `.dockerignore` in every project:

1. **Secrets stay out.** `.env` with the database password can never end up in an image by
   accident (lesson 11.3 explains why that matters so much).
2. **No surprises from your laptop.** A local `node_modules`, built for Windows, can't overwrite
   the one `npm ci` installs inside the image, which is built for Linux.
3. **Faster builds.** Less to send, and changes to ignored files, such as a log file, can't make
   Docker rebuild steps (lesson 9.1).

If one folder holds several Dockerfiles that need different rules, a file named after the
Dockerfile, such as `Dockerfile.dev.dockerignore`, takes precedence over `.dockerignore` for that
Dockerfile.

> **You might think:** files the Dockerfile doesn't `COPY` can't affect the image.
>
> **Actually:** a single `COPY . .`, which many Dockerfiles use, copies the whole context. Without
> a `.dockerignore`, that includes `.env`, `.git` and `node_modules`.

## Common mistakes

- **`COPY ../something`.** The builder can't see outside the context. Move the context up or copy
  the file in.
- **No `.dockerignore` with `COPY . .`.** Secrets, history and a local `node_modules` end up in the
  image.
- **Building from the wrong folder.** `docker build .` in your home folder sends far too much and
  copies the wrong files. Run it in the project's folder, or give the path.
- **Naming it `dockerignore` or `.dockerignore.txt`.** The file must be called exactly
  `.dockerignore` and sit at the root of the context.

## Recap

- The build context is the set of files a build can access; `.` means the current folder.
- `COPY` source paths are relative to the root of the context.
- Nothing outside the context can be copied; move the context up and use `-f` instead.
- `.dockerignore` removes files from the context before the builder sees them.
- Keep `.env`, `.git` and `node_modules` out of every context.

**You now know exactly which files a build can see.** Next, lesson 5.3 looks at how a container
starts its program, and why `docker stop` took ten seconds in lesson 5.1.
