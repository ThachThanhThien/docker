---
slug: volume-permission-denied
title: "Permission denied on a volume"
topic: data
kind: troubleshoot
summary: "A program that doesn't run as root can't write to its volume. Find out who owns the files, and fix it without giving everyone full access."
goal: "Explain how user ids and file owners decide who may write to a mount, read the evidence with ls -ln and id, and choose a safe fix."
requires: [volumes, bind-mounts, logs-and-shells]
api: ["--user", "ls -ln", "chown"]
aliases: [volume-permissions]
tags: [permissions, volumes, users, troubleshooting]
related: [volumes, non-root-containers, bind-mounts]
---
## What you see

The café's API gets a new feature: staff can upload photos for the menu. The photos must survive
updates, so they go into a volume, `cafe-uploads`. The café's security review also asked that the
API no longer run as the all-powerful root user, but as the `node` user that the official Node.js
image provides (lesson 11.1 explains why).

Right away, every upload fails. You can see the same thing with one command:

```bash
docker run --rm --user node -v cafe-uploads:/uploads node:26-slim touch /uploads/menu.jpg
```

`touch` creates an empty file. It stops with an error like this, and the container exits with
code 1:

```text
touch: cannot touch '/uploads/menu.jpg': Permission denied
```

Run the same command without `--user node` and it works. So the volume is fine; the question is
who may write to it.

## Why it happens

> **Key idea:** Linux decides by **numbers**: the process's user id against the file's owner.

Every file and folder on Linux has an **owner**, stored as a number, the **user id (UID)**, plus a
group id and permissions that say what the owner, the group and everyone else may do. Every
running program also runs as a UID. When a program writes, Linux compares the two.

Inside containers:

- **By default a container runs as root**, UID 0. Root may write anywhere, which is why the
  command works without `--user`.
- **`--user node`** runs the program as the image's `node` user. The Node.js image documentation
  says it has UID 1000.
- **The volume's folder belongs to root.** `/uploads` doesn't exist in the image, so Docker
  created the mount point, owned by root and writable only by root. UID 1000 may read it but not
  write.

You can check both sides yourself. `id` prints the UID a container runs as, and `ls -ln` lists
owners as numbers:

```bash
docker run --rm --user node node:26-slim id
docker run --rm -v cafe-uploads:/uploads node:26-slim ls -ln /
```

The first shows `uid=1000(node)`; in the second, the line for `uploads` shows owner `0`.

Bind mounts on a Linux host add a twist: the files are your own files, owned by **your** UID on
the host. A container user with another UID may be refused, and files the container creates as
root end up owned by root in your project folder. (Docker Desktop shares folders into its VM in
its own way, so the details differ there.)

> **You might think:** "permission denied" means the volume is broken or read-only.
>
> **Actually:** the volume works; the program's user id doesn't own the folder. Compare the UID
> from `id` with the owner from `ls -ln`.

## How to fix it

**Fix 1. Give the folder to the right user, once.** Use a short-lived container that runs as root
to change the owner of the volume's contents to UID 1000, the `node` user:

```bash
docker run --rm -v cafe-uploads:/uploads node:26-slim chown -R 1000:1000 /uploads
```

`chown` changes the owner; `-R` does it for everything inside too; `1000:1000` is user and group.
The ownership is stored in the volume, so every later container that runs as `node` can write.
Try the `touch` command from the start again: it succeeds.

**Fix 2. Run as the user who owns the files.** For a bind mount on Linux, run the container as
your own UID and group, so it reads and writes your files as you:

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$(pwd)":/work -w /work node:26-slim touch hello.txt
```

`--user` accepts a name or a number, optionally with a group after `:`. `id -u` and `id -g` print
your own numbers. `hello.txt` is created in your folder, owned by you.

**Fix 3. Prepare the folder in the image.** When the café switches its API to the `node` user for
good, its Dockerfile will create `/app/uploads` and hand it to `node` before switching. Lesson 11.1
shows how.

**Avoid two tempting "fixes":**

- **Going back to root.** It works, and undoes the security review. Fix the ownership instead.
- **`chmod 777`.** It lets every user write to the folder. It hides the problem and opens the
  folder to everything else that runs in the container.

## Recap

- Linux allows a write when the program's UID matches the owner or the permissions allow it.
- Containers run as root (UID 0) by default; the `node` user in the Node.js image has UID 1000.
- A mount point Docker creates for a new volume belongs to root.
- Check with `id` and `ls -ln`, then fix the owner with `chown` or run with `--user` as the owner.
- Never fix it by going back to root or opening the folder with `chmod 777`.

**You now know how to fix "permission denied" on a mount without weakening security.** That ends
chapter 6. Next, chapter 7 connects the café's containers to each other, starting with lesson 7.1.
