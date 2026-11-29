---
slug: images-and-layers
title: "Images and layers"
topic: images
kind: concept
summary: "What an image is made of: read-only layers plus settings, shared between images, with a thin writable layer on top for every container."
goal: "Explain what a layer is, why images and containers can share layers, what happens when a container changes a file, and how to list an image's layers."
requires: [docker-run, container-lifecycle]
aliases: [image-layers]
tags: [images, layers, copy-on-write, history]
related: [tags-and-digests, writable-layer, layer-caching]
---
## Why you need it

> **Key idea:** an image is not one big file but a **stack** of smaller pieces.

In chapter 3 you started the café's placeholder website from the `nginx` image, then stopped it,
removed it and started it again. Soon the café will have more: its own order API (chapter 5), a
database, and several containers running at the same time.

That raises questions that are easier to answer once you know how an image is built inside:

- If three containers run from the same image, does the image exist three times on disk?
- If you change a file inside a running container, does the image change?
- If two of the café's images are both built on Node.js, is Node.js stored twice?

The answer to all three comes from **layers**.

## Images

> **Key idea:** an image is a stack of read-only **layers** plus a few settings.

> **Image:** a read-only package that holds the files an app needs, stored as layers, together
> with settings such as the command that starts the app.

> **Layer:** one set of changes to the file system: files added, changed or removed.

Here is the café's order API image, which you'll build in lesson 5.1, from the bottom up:

1. **The layers of `node:26-slim`**, the official Node.js image: a small Debian Linux and Node.js 26.
2. **A layer with `package.json` and `package-lock.json`**, the API's list of dependencies.
3. **A layer with everything `npm ci` installed** from that list.
4. **A layer with `server.js`**, the café's own code.

On top come the settings: the folder the app runs in, the port it listens on and the command
that starts it (`node server.js`). Settings don't add files, so they don't add any size.

When a container runs, Docker shows the whole stack as **one** folder tree. The app inside sees
`/app/server.js` and Node.js itself side by side, and never knows they came from different layers.

Layers are **read-only**: once a layer is created, it never changes. To change the café's code,
you build a new image (lesson 5.1 shows how). The new image gets a new layer for `server.js` and
keeps every layer below it as it was.

## Shared layers

> **Key idea:** a layer that is the same in two images is stored only **once**.

Docker identifies every layer by its content, so two identical layers are the same layer. Say the
café later adds a second program built `FROM node:26-slim`, a small worker that prints receipts.
Both images use the very same Node.js layers; only their own layers on top are different. On disk,
the shared part exists once.

The same goes for containers. Starting a container does not copy its image: any number of
containers can use the same image layers at the same time, so ten containers from one image
don't need ten copies of it.

## The writable layer

> **Key idea:** each container writes into its **own** thin layer on top of the image.

Read-only layers raise a question: the café's website writes log files, and the API will write
temporary files. Where do they go?

When Docker creates a container, it adds a **thin writable layer** on top of the image's layers.
Everything the container writes ends up there: new files, changed files, and the note that a file
was deleted. The image layers below stay untouched, and every container has its own writable
layer, so containers from the same image don't see each other's changes.

Changing a file that came from the image works by **copy-on-write**. Watch the website container
edit its start page, which is part of the `nginx` image:

```sequence
@steps
actor web: Website | container @amber
actor top: Writable layer | this container only @primary
actor img: Image layers | read-only @neutral
web -> img: read index.html
= The file is only in an image layer, so it is read from there, in place.
web -> top: change index.html
= The first change to a file from the image starts a copy.
img --> top: copy of index.html
= Docker copies the file up into the writable layer and changes the copy there. The original stays in the image layer for every other container.
web -> top: read index.html again
= From now on this container sees only its own copy.
```

Only the first change copies the file; later changes go straight to the copy. Files the container
never changes are never copied, which is why a writable layer usually stays small.

The writable layer belongs to the container: **removing the container deletes it**. Stopping and
starting keeps it (lesson 3.2), but `docker rm` throws away everything the container wrote. Data
you want to keep, like the café's orders, must live somewhere else; chapter 6 shows where.

> **You might think:** a change made inside a container is saved in the image.
>
> **Actually:** it lives only in that container's writable layer. A new container from the same
> image starts from the original files, and `docker rm` deletes the change.

To see the two kinds of size, run `docker ps --size` (or `-s`). For each container it shows the
**size** of its writable layer and, as the **virtual size**, the read-only image data it uses.
Because containers share image layers, don't add up virtual sizes: the same layers would be
counted again for every container.

## Layer history

> **Key idea:** `docker image history` lists the **steps** that built an image, newest first.

To see an image's layers, ask for its history. Try it with the image from chapter 3:

```bash
docker image history nginx
```

Each row is one step from the file that built the image. The columns:

| Column | What it shows |
|---|---|
| IMAGE | an id for the top row; other rows usually show `<missing>` |
| CREATED | how long ago the step ran |
| CREATED BY | the instruction of that step, cut short |
| SIZE | how much the step added; 0B means it only changed settings |
| COMMENT | a note from the tool that built it |

Two things to read from it:

- **The top row is the last step**, usually the command that starts the app. The bottom rows are
  the image the builder started from. Rows with a size added files: those are the layers.
- **`<missing>` is normal.** It means the step was built on another machine or by BuildKit,
  Docker's builder (lesson 9.4). It is not an error and nothing is missing from the image.

Long instructions are cut off; add `--no-trunc` to see them in full. In lesson 5.1 you'll run the
same command on the café's own image and recognise its four layers.

## Common mistakes

- **Expecting a container's changes in the next container.** Every container starts from the
  image plus an empty writable layer. To change the starting point, build a new image.
- **Keeping data in the writable layer.** It is deleted with the container. Orders, uploads and
  database files belong in a volume (chapter 6).
- **Adding up virtual sizes.** Containers share image layers, so the total is much smaller than
  the sum. `docker system df` (lesson 4.4) shows the real disk use.

## Recap

- An image is a stack of read-only layers plus settings such as the start command.
- A layer is one set of file changes; once built, it never changes.
- Identical layers are stored once and shared between images and between containers.
- Each container gets its own thin writable layer; changing an image file copies it up first.
- `docker rm` deletes the container's writable layer, never the image.
- `docker image history` lists an image's steps, newest first; 0B rows are settings only.

**You now know what an image is made of and where a container's changes go.** Next, lesson 4.2
shows how images are named, and why the tag `latest` doesn't mean what it sounds like.
