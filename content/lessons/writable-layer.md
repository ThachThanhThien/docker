---
slug: writable-layer
title: "The writable layer"
topic: data
kind: concept
summary: "Why the café's orders would vanish with docker rm: what the container's writable layer is good for, what it isn't, and the three places Docker offers instead."
goal: "Explain what happens to data written inside a container, why databases must not keep data in the writable layer, and name volumes, bind mounts and tmpfs."
requires: [images-and-layers, container-lifecycle]
aliases: [writable-layer-storage, storage-best-practices]
tags: [storage, writable-layer, data, volumes]
related: [volumes, bind-mounts, images-and-layers]
---
## Why you need it

> **Key idea:** a container's own files are as **temporary** as the container.

Track 2 adds a database to the café's ordering app: PostgreSQL, in a container. A database writes
files all the time, and those files are the café's orders. Now remember lesson 5.6: the café
replaces its API container with a new one every time it builds a new image. If the database
worked the same way, every update would start with an empty database.

This lesson shows where a container's writes go by default, why that's the wrong place for data
you want to keep, and what Docker offers instead.

## The writable layer

> **Key idea:** everything a container writes goes into **its own** writable layer.

Lesson 4.1 introduced it: on top of the image's read-only layers, every container gets a thin
**writable layer**. New files, changed files and deletions all land there, through copy-on-write.

That design is perfect for what containers usually do:

- **Each container is independent.** Two containers from the same image can't see each other's
  writes.
- **The image never changes.** A fresh container always starts from the same files.
- **Throwing a container away is clean.** Docker's documentation puts it simply: data written to
  the container layer doesn't persist when the container is destroyed.

It is a bad fit for data:

- **It's deleted with the container.** `docker stop` keeps it, but `docker rm`, `--rm`, and every
  "replace the old container with a new one" step remove it (lesson 3.2).
- **It's hard to reach from outside.** The files sit inside Docker's own storage, tied to one
  container. Backing them up or handing them to a new version of the database is awkward.
- **It's slower for heavy writing.** Writes go through the storage driver, the part of Docker that
  stacks the layers. Docker recommends volumes for write-intensive data.

> **You might think:** as long as I don't remove the container, the data is safe there.
>
> **Actually:** containers are meant to be replaced: for every new image version, every changed
> setting, every crash you clean up. Data that must outlive one container needs a place of its own.

## Three other places

> **Key idea:** a **mount** puts storage from outside the writable layer into the container.

Docker can **mount** storage into a container: a folder inside the container is then connected to
a place outside the writable layer. Writes to that folder go there instead. Docker offers three
kinds:

| Mount | Where the data lives | Typical use |
|---|---|---|
| Volume | storage that Docker creates and manages | databases, uploads, anything to keep |
| Bind mount | a folder of your choice on the host | your code while you develop |
| tmpfs | the host's memory only | temporary files you never want on disk |

- **Volumes** are Docker's answer for data. They are persistent data stores, created and managed
  by Docker, and they outlive any container that uses them. Lesson 6.2.
- **Bind mounts** connect a file or folder on the computer (the **host**) to a path in the
  container. Great while developing the café's website, because you can edit files in your editor
  and the container sees the change at once. Lesson 6.3.
- **tmpfs mounts** keep files only in memory and disappear when the container stops. Also lesson
  6.3.

> **Host:** the computer Docker runs on. With Docker Desktop, that's the small Linux VM, not
> Windows or macOS itself (lesson 1.2).

## What the café keeps where

> **Key idea:** decide for **each** kind of data where it belongs.

The café sorts its data:

- **The database's files** → a volume. They must survive every update of the database container.
- **The website's pages while a developer works on them** → a bind mount, so edits show up
  straight away. In production, the pages are copied into the image instead (lesson 8.6).
- **The API's code** → in the image. Code is part of what you ship, not data.
- **Temporary files** → the writable layer, or tmpfs if they must not touch the disk.

```sequence
@steps
actor api: cafe-db | container @amber
actor top: Writable layer | deleted with the container @neutral
actor vol: Volume cafe-data | managed by Docker @primary
api -> top: write a log file in /tmp
= Fine: nobody needs it once the container is gone.
api -> vol: write the orders table
= The database folder is a mounted volume, so the data goes there.
note top: docker rm cafe-db deletes this layer
= The temporary file is gone, as expected.
note vol: the volume is still there
= A new cafe-db container mounts the same volume and finds every order.
```

The rule of thumb: **if losing it would hurt, it doesn't belong in the writable layer.**

## Common mistakes

- **Running a database without a volume.** It works until the first `docker rm`, and then the
  data is gone.
- **Expecting data in the image.** Images hold code and settings. Data written by a running
  container never goes back into its image.
- **Fixing data by hand inside a container.** The fix disappears with the container, just like
  the code fixes in lesson 3.4.
- **Putting code in a volume to avoid rebuilding.** Then the image no longer contains what runs.
  Rebuild instead; lesson 9.1 makes rebuilds fast.

## Recap

- A container writes into its own writable layer by default.
- The writable layer is deleted with the container and is slow for heavy writing.
- A mount connects storage outside the writable layer to a folder in the container.
- Volumes keep data, bind mounts share host folders, tmpfs keeps files in memory only.
- Anything you can't afford to lose belongs in a volume.

**You now know why the café's orders need a place of their own.** Next, lesson 6.2 creates a
volume for the café's database.
