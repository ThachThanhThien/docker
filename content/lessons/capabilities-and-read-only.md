---
slug: capabilities-and-read-only
title: "Capabilities and read-only containers"
topic: security
kind: task
summary: "Take away powers the café's API never uses: drop Linux capabilities, block privilege escalation, make its files read-only, and avoid --privileged."
goal: "Drop all capabilities and add back only what's needed, block privilege escalation, run a container read-only, and know why --privileged is dangerous."
requires: [non-root-containers, bind-mounts]
api: ["--cap-drop", "--read-only", "--security-opt"]
aliases: [dropping-linux-capabilities, read-only-rootfs]
tags: [security, capabilities, read-only, hardening]
related: [non-root-containers, namespaces-and-cgroups, docker-socket]
---
## Why you need it

> **Key idea:** **hardening** means removing every power the app doesn't use.

After lesson 11.1, the café's API runs as a normal user. A container still allows more than the API
needs: it can write anywhere in its own file system, and the kernel grants it a set of special
permissions. If an attacker takes over the API, each of those is something they can use. Docker
lets you switch them off, one flag each, usually without the app noticing.

## Capabilities

> **Key idea:** Linux splits root's power into **capabilities** that can be granted one by one.

On Linux, the power of root is divided into dozens of **capabilities**: changing file owners,
binding to ports below 1024, changing network settings, and so on. A process can hold some of them
without being root.

Docker's documentation: by default, Docker starts containers with a restricted set of capabilities.
That default set is already much smaller than full root, but it still includes capabilities that most
apps never use. The safest pattern is to drop them all and add back only what's needed:

```bash
docker run -d --rm --name cafe-api --cap-drop ALL -p 3000:3000 cafe-api:1.2
```

- **`--cap-drop ALL`** removes every capability.
- **`--cap-add NAME`** gives one back, for example `--cap-add NET_BIND_SERVICE` for a program that
  must listen on a port below 1024 as a normal user.

The café's API listens on 3000, runs as `node` and changes no system settings: it needs no
capabilities at all. Test the app after dropping them; if something fails with "operation not
permitted", add back the one capability it really needs.

## No new privileges

> **Key idea:** `no-new-privileges` stops a process from **gaining** powers later.

Some programs on Linux are marked to run with more rights than the user who starts them. An attacker
inside a container may try to use one to become root again. The option
`--security-opt no-new-privileges` prevents processes in the container from gaining new privileges
that way:

```bash
docker run -d --rm --name cafe-api --cap-drop ALL --security-opt no-new-privileges -p 3000:3000 cafe-api:1.2
```

It costs nothing for an app like the café's API and closes a whole class of attacks.

## Read-only file system

> **Key idea:** a container that **can't write** files can't be changed by an attacker either.

The API writes only to `/app/uploads` (a volume) and perhaps temporary files. Everything else, its
code included, never needs to change. `--read-only` mounts the container's root file system as read
only:

```bash
docker run -d --rm --name cafe-api --read-only --tmpfs /tmp -v cafe-photos:/app/uploads --cap-drop ALL --security-opt no-new-privileges -p 3000:3000 cafe-api:1.2
```

- **`--read-only`**: the image's files can't be changed, and nothing can be added to them.
- **`--tmpfs /tmp`**: programs often expect a writable `/tmp`; a tmpfs mount gives it one in memory
  (lesson 6.3).
- **`-v cafe-photos:/app/uploads`**: mounts are still writable, so the uploads folder keeps working.

If an attacker gets in, they can't drop a tool into the file system or change the API's code.
Docker's own example shows the idea: with `--read-only`, only the mounted volume can be written to.

## In Compose

> **Key idea:** every flag has a **Compose** key.

```yaml
# cafe/compose.yaml (api, added)
  api:
    user: node
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges
```

(`user: node` repeats what the image already says; it's harmless and makes the intent visible.) The
café adds these to its API. It tries the same for the website and database one by one, testing each:
images like `nginx` and `postgres` write to several folders at start-up and need those as volumes or
tmpfs mounts first.

## --privileged

> **Key idea:** `--privileged` turns **off** almost all of the protection.

`docker run --privileged` gives a container nearly every power of the host: all capabilities and
access to the host's devices. Docker's reference warns to use it with caution, and that a container
with `--privileged` is not a securely sandboxed process. It exists for special cases such as running
Docker inside Docker. An app like the café's never needs it; if a guide tells you to add it "to make
it work", find out which single capability is missing instead.

> **You might think:** a container is a secure box no matter how it's started.
>
> **Actually:** how secure it is depends on the flags. Running as root with all default capabilities
> is weaker than it needs to be, and `--privileged` removes the box almost entirely.

## Try it

With the café's stack running (lesson 8.6, API image from lesson 11.1):

1. Add the five keys from *In Compose* to the `api` service and run `docker compose up -d --wait`.
   The API comes up healthy: it needs none of what was removed.
2. Try to write outside the allowed places:
   `docker compose exec api touch /home/node/hack.txt` fails with a "Read-only file system" error,
   even though the `node` user owns its home folder, while `docker compose exec api touch /tmp/ok.txt`
   works.
3. Check the user: `docker compose exec api id` shows `uid=1000(node)`.



- **Adding `--privileged` to fix an error.** Find the missing capability or mount instead.
- **`--read-only` without a writable `/tmp`.** Many programs fail; add `--tmpfs /tmp`.
- **Dropping capabilities without testing.** Run the app and its checks after each change.
- **Hardening only one service.** Apply the same steps to every container you run, testing as you go.

## Recap

- Capabilities split root's power; Docker gives containers a restricted set by default.
- `--cap-drop ALL` then `--cap-add` for each needed capability; the café's API needs none.
- `--security-opt no-new-privileges` stops processes from gaining privileges later.
- `--read-only` plus `--tmpfs /tmp` and volumes for data make the container's own files unchangeable.
- `--privileged` removes most protection; avoid it.

**You now know how to strip the café's containers down to the powers they use.** Next, lesson 11.3
keeps passwords out of images and settings.
