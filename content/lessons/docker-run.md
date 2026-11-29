---
slug: docker-run
title: "The docker run command"
topic: running-containers
kind: task
summary: "Start the café's placeholder website with docker run: in the background, with a name, a published port and automatic clean-up, and see what Docker did."
goal: "Run a container from an image with -d, --name, --rm and -p, list it with docker ps, and explain the steps docker run takes."
requires: [installing-docker]
api: ["docker run", "docker ps"]
aliases: [running-first-container, docker-run-flags]
tags: [docker-run, containers, nginx, flags]
related: [container-lifecycle, published-ports, logs-and-shells]
---
## Why you need it

> **Key idea:** `docker run` is the **one** command that turns an image into a running container.

The café's website isn't built yet, but the café wants a placeholder online today. A web server
called **nginx** (say "engine-x") can serve one, and there is an official `nginx` image on Docker
Hub. Without Docker you would install nginx, configure it and start it as a service. With Docker,
it is one command.

This lesson runs it, then looks at the handful of flags you'll use with `docker run` all the time.

## Try it

**Step 1. Run nginx.**

```bash
docker run -d --name cafe-web -p 8080:80 nginx
```

Docker prints a long string of letters and digits and gives you your prompt back. That string is
the new container's **id**. The first time, Docker first prints a few lines while it pulls the
`nginx` image from Docker Hub.

**Step 2. Open the site.** Go to `http://localhost:8080` in your browser. You'll see nginx's
default welcome page, served from inside the container. `-p 8080:80` made that possible: it
**publishes** the container's port 80 on port 8080 of your computer. A **port** is a numbered
door through which a program on a computer is reached; lesson 3.3 explains them.

**Step 3. List running containers.**

```bash
docker ps
```

The list has one row per running container, with these columns:

- **CONTAINER ID**: the start of the id Docker printed in step 1;
- **IMAGE**: `nginx`;
- **COMMAND**: the command the container runs (set in the image, lesson 5.3);
- **CREATED** and **STATUS**: when it was created, and `Up` with how long it has been running;
- **PORTS**: the published port, 8080 on your computer to 80 in the container;
- **NAMES**: `cafe-web`.

**Step 4. Stop and remove it.**

```bash
docker stop cafe-web
docker rm cafe-web
```

The page in the browser no longer loads. Lesson 3.2 explains what `stop` and `rm` each do.

**Step 5. Run it the short-lived way.** For a container you only need for a while, let Docker
clean up for you:

```bash
docker run -d --rm --name cafe-web -p 8080:80 nginx
docker stop cafe-web
```

With `--rm`, stopping the container also removes it: `docker ps -a`, which lists stopped
containers too, doesn't show it.

## What docker run does

> **Key idea:** `docker run` = **pull** if needed, **create**, **start**.

`docker run` is really three steps in one:

1. **Pull, if needed.** If the image isn't on your computer, the daemon downloads it from the
   registry. If it is, it uses the stored copy and skips this step. (That is the default; the
   `--pull` flag changes it.)
2. **Create.** The daemon makes a new container from the image: a writable layer on top of the
   image (lesson 4.1), its own network connection, and the settings you gave as flags.
3. **Start.** The daemon starts the image's command inside the container: here, nginx.

Every `docker run` creates a **new** container. Running the command from step 1 twice gives you
two containers from one image, not one container started twice. That's also why a name can only
be used once: the second `docker run --name cafe-web` fails while the first `cafe-web` still
exists, even stopped.

## Everyday flags

> **Key idea:** flags go **between** `docker run` and the image name.

The order matters: `docker run [flags] image [command]`. Flags after the image name are passed to
the program inside the container, not to Docker.

| Flag | What it does |
|---|---|
| `-d` | runs in the background and prints the container id |
| `--name cafe-web` | gives the container a name to use in other commands |
| `-p 8080:80` | publishes container port 80 on port 8080 of your computer |
| `--rm` | removes the container when it stops |
| `-it` | interactive with a terminal, for programs you type into |
| `-e KEY=value` | sets an environment variable (lesson 5.4) |

A few notes:

- **Without `-d`**, the container runs in the foreground: its output streams into your terminal
  and the terminal stays busy until it ends. Handy for a quick look, annoying for a web server.
- **Without `--name`**, the daemon makes up a random name. You can always use the id instead,
  either the full one or the short one that `docker ps` shows.
- **`-it`** is two flags: `-i` keeps input open, `-t` gives the program a terminal. Together they
  let you use a **shell** (a program that reads the commands you type) inside a container, for
  example `docker run -it --rm alpine sh` (type `exit`
  to leave).

> **You might think:** `docker run` restarts my container if it already exists.
>
> **Actually:** it always creates a new one. To start an existing, stopped container again, use
> `docker start` (lesson 3.2).

## Common mistakes

- **Putting flags after the image name.** `docker run nginx -p 8080:80` passes `-p 8080:80` to
  nginx, not to Docker, and no port is published.
- **Reusing a name.** A second container named `cafe-web` can't be created while the first one
  exists. Remove the old one, or use `--rm` so it removes itself.
- **Forgetting `-d` for a server.** The terminal stays attached to nginx. Press Ctrl+C, and run it
  again with `-d`.
- **Expecting changes to survive `--rm`.** Everything the container wrote is removed with it.

## Recap

- `docker run` pulls the image if needed, creates a new container and starts it.
- `-d` runs in the background, `--name` names it, `-p` publishes a port, `--rm` cleans up.
- Flags go before the image name; anything after it goes to the program inside.
- `docker ps` lists running containers; `docker ps -a` includes stopped ones.
- Every `docker run` makes a new container; a name can be used only once.

**You now know how to start a container and what `docker run` does for you.** Next, lesson 3.2
follows a container through its life: stopped, started, paused and removed.
