---
slug: non-root-containers
title: "Non-root containers"
topic: security
kind: task
summary: "Stop running the café's API as root: switch to the node user with USER, prepare the folders it writes to, override it with --user, and meet rootless mode."
goal: "Explain why root in a container is risky, add USER to a Dockerfile, give the app's user the folders it writes to, and check which user a container runs as."
requires: [multi-stage-builds, volume-permission-denied]
api: ["USER", "--user", "id"]
aliases: [non-root-user]
tags: [security, users, dockerfile, root]
related: [capabilities-and-read-only, volume-permission-denied, docker-socket]
---
## Why you need it

> **Key idea:** a program should run with **no more power** than it needs.

Unless an image says otherwise, the program in a container runs as **root**, the all-powerful Linux
user with user id 0 (lesson 6.4). Inside its container, root may change any file, install software,
and use more of the kernel's features than a normal user.

The café's API doesn't need any of that: it reads its code, talks to the database and writes uploaded
photos to one folder. If someone finds a bug in it and takes control of the process, they get
whatever power the process has. As root, that's a lot, and every other weakness (lessons 11.2 and
11.5) becomes worse. Docker's best practices are direct: if a service can run without privileges,
use `USER` to change to a non-root user.

## Try it

**Step 1. See who the API runs as now.**

```bash
docker run --rm cafe-api:1.1 id
```

`id` prints the user and groups. You'll see `uid=0(root)`.

**Step 2. Switch to a normal user in the Dockerfile.** The official Node.js image already contains a
user for this: the image's documentation says the `node` user has UID 1000. Change the end of the
`runtime` stage from lesson 9.2:

```docker
# cafe/api/Dockerfile (runtime stage)
FROM base AS runtime
ENV NODE_ENV=production
ENV PORT=3000
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev
COPY server.js ./
RUN mkdir -p /app/uploads && chown node:node /app/uploads
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

- **`npm ci` still runs as root**, before `USER`, because installing needs to write into `/app`.
- **`RUN mkdir ... && chown node:node /app/uploads`** creates the one folder the API writes to and
  gives it to the `node` user. This is the "prepare the folder in the image" fix promised in lesson
  6.4.
- **`USER node`** switches the user for every instruction after it in this stage, and for the
  command a container runs: `CMD` now starts as `node`.

**Step 3. Build and check again.**

```bash
docker build -t cafe-api:1.2 .
docker run --rm cafe-api:1.2 id
```

Now it's `uid=1000(node)`. Run the café's stack with the new image and everything works as before:
the API only reads its code, and it writes only to `/app/uploads`.

**Step 4. Mount a volume on the prepared folder.**

```bash
docker run --rm -v cafe-photos:/app/uploads cafe-api:1.2 touch /app/uploads/menu.jpg
```

It works where lesson 6.4's attempt failed. When a new, empty volume is mounted over a folder that
exists in the image, Docker fills it with that folder's contents first (lesson 6.2), and the folder
here already belongs to `node`.

## The USER instruction

> **Key idea:** `USER` changes **who** runs everything that comes after it.

`USER` takes a user name or UID, optionally with a group: `USER node`, `USER 1000:1000`. It applies to
the rest of the stage: later `RUN` steps, and the container's `CMD` and `ENTRYPOINT`. That's why the
order matters: install as root first, then switch.

If an image has no suitable user, create one. Docker's best practices show it with Debian's tools:

```docker
# Dockerfile (pattern)
RUN groupadd -r cafe && useradd --no-log-init -r -g cafe cafe
USER cafe
```

`-r` makes a system account without a login; files the app needs must still be owned by it or be
readable by everyone.

## Choosing the user at run time

> **Key idea:** `--user` **overrides** the image's user for one container.

`docker run --user 1000:1000 ...` (or `user:` in Compose) runs the container as that user, whatever
the image says. Lesson 6.4 used it to match a bind mount's owner. It can also make an image that
defaults to root run as a normal user, as long as the program doesn't actually need root.

Going the other way, `--user root`, undoes the protection. Use it only for one-off maintenance, never
for the running app.

## Rootless mode

> **Key idea:** rootless mode removes root from the **daemon** too.

`USER` protects you inside the container. The Docker daemon itself still runs as root on the host
(lesson 2.2). Docker's **rootless mode** goes further: it lets you run the Docker daemon and containers
as a non-root user. Then even an escape from a container lands as an ordinary user on the host. It
has limits and needs extra setup, so it's mostly for servers where that matters; Docker's
documentation describes the steps.

> **You might think:** root inside a container is harmless because the container is isolated.
>
> **Actually:** isolation has limits, and every weakness is worse when the process is root. Give the
> app a normal user unless it truly needs root.

## Common mistakes

- **`USER` before the install steps.** `npm ci` then can't write to `/app`. Switch user after
  installing.
- **A folder the app writes to, owned by root.** The app gets "permission denied". Create it and
  `chown` it before `USER`.
- **`chmod 777` instead of a proper owner.** It opens the folder to every user (lesson 6.4).
- **Running the app with `--user root` "to make it work".** Fix the ownership instead.

## Recap

- Containers run as root (UID 0) unless the image or `--user` says otherwise.
- `USER` switches the user for later instructions and for the container's command.
- Install as root, prepare the folders the app writes to with `chown`, then `USER`.
- The official Node.js image provides the `node` user, UID 1000.
- `--user` overrides the image's user; rootless mode runs the daemon itself without root.

**You now know how to keep the café's API from running as root.** Next, lesson 11.2 takes away the
powers that even a normal user in a container doesn't need.
