---
slug: logs-and-shells
title: "Logs and shells"
topic: running-containers
kind: task
summary: "Look inside a running container: its output with docker logs, a shell with docker exec, its setup with docker inspect, its resource use with docker stats."
goal: "Read and follow a container's logs, run a shell inside it, pull one value out of docker inspect, and check its resource use."
requires: [docker-run, container-lifecycle, published-ports]
api: ["docker logs", "docker exec", "docker inspect"]
aliases: [container-logs, executing-commands, docker-inspect-formatting]
tags: [logs, exec, inspect, stats, debugging]
related: [container-exits-at-once, logging, restarting-containers]
---
## Why you need it

> **Key idea:** a container runs in the **background**, so you need tools to see into it.

A customer says the café's placeholder page sometimes doesn't load. The container runs with `-d`,
so its output never reached a terminal, and its files are inside the container. Four commands
answer almost every first question about a running container:

| Question | Command |
|---|---|
| What has it printed? | `docker logs` |
| What does it look like inside? | `docker exec` |
| How is it set up? | `docker inspect` |
| How much memory and CPU does it use? | `docker stats` |

Start the site again for this lesson:

```bash
docker run -d --name cafe-web -p 8080:80 nginx
```

## Try it

**Step 1. Read the logs.** Everything the container's main program writes to its standard output
or standard error (the text a program would normally print in a terminal) is kept by Docker:

```bash
docker logs cafe-web
```

nginx prints a few start-up lines, and then one line for every request it serves. Open
`http://localhost:8080` a couple of times and run the command again: your visits are there.

Useful options:

- **`-f`** (follow) keeps printing new lines as they arrive, until you press Ctrl+C;
- **`--tail 20`** (or `-n 20`) shows only the last 20 lines instead of everything;
- **`--since 10m`** shows only what was logged in the last ten minutes;
- **`-t`** adds a timestamp to each line.

```bash
docker logs -f --tail 20 cafe-web
```

Reload the page in the browser and watch the new lines appear. Press Ctrl+C to stop following;
the container keeps running.

**Step 2. Open a shell inside.** `docker exec` runs an extra command inside a running container.
With `-it` and `sh` (a shell), you get a prompt inside it:

```bash
docker exec -it cafe-web sh
```

The prompt changes: you're now inside the container's own files. Look around, then leave:

```bash
ls /usr/share/nginx/html
cat /etc/os-release
exit
```

The first folder holds the pages nginx serves; the second file says which Linux the image is built
on. `exit` closes the shell, not the container: nginx keeps running.

**Step 3. Read one setting.** `docker inspect` prints everything Docker knows about a container as
a long JSON document. Usually you want one value; `--format` picks it with a small template. This
one prints the container's address on its network:

```bash
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' cafe-web
```

Run `docker inspect cafe-web` without `--format` once, to see what else is there: the image, the
start command, the published ports, the state with its exit code.

**Step 4. Watch resource use.**

```bash
docker stats --no-stream
```

One line per running container with its CPU %, memory use and limit, network and disk traffic,
and the number of processes (PIDS). Without `--no-stream`, the numbers keep updating until you
press Ctrl+C.

Clean up when you're done: `docker rm -f cafe-web`.

## Logs

> **Key idea:** Docker keeps what the main program **prints**, not files it writes.

`docker logs` shows what the main program wrote to its standard output and standard error. A
program that writes its log only to a file inside the container shows nothing here. That's why
well-built images, nginx's among them, send their logs to the output, and why the café's API will
simply print with `console.log` (lesson 5.1). Chapter 14 covers where Docker stores these logs and
how to stop them filling the disk.

## exec

> **Key idea:** `exec` runs an **extra** program next to the main one.

`docker exec` starts a new process inside an existing container; it doesn't restart or replace
the main program. Two rules follow from that:

- **The container must be running.** An exec'd command only runs while the container's main
  program (PID 1) is running. For a container that has stopped, see lesson 5.5.
- **Changes are real, and temporary.** Files you create or edit through `exec` land in the
  container's writable layer (lesson 4.1). They stay until the container is removed, and are never
  part of the image.

Not every image has a shell. Very small images (lesson 9.3) may have no `sh` at all, and then
`exec ... sh` fails. Most everyday images, `nginx` and `node` included, have one.

> **You might think:** fixing a file through `docker exec` fixes the app.
>
> **Actually:** it fixes this one container until it's removed. The next container from the
> image has the old file. Real fixes go into the image (chapter 5).

## Common mistakes

- **Looking for logs in a file.** Docker's logs are the program's output. If a program writes only
  to a file, `docker logs` stays empty.
- **Running `docker logs -f` and thinking the container stopped.** Ctrl+C stops following, not the
  container.
- **Exec'ing into a stopped container.** It fails. Start the container, or debug it another way
  (lesson 5.5).
- **Making fixes by hand inside a container.** They vanish with the container. Change the image.

## Recap

- `docker logs` shows the main program's output; `-f` follows, `--tail` limits, `--since` filters.
- `docker exec -it name sh` opens a shell inside a running container; `exit` leaves it.
- What you change through `exec` lives only in that container's writable layer.
- `docker inspect` prints the full setup; `--format` picks out one value.
- `docker stats` shows CPU, memory, network and disk use per container.

**You now know how to see what a container is doing.** Next, chapter 4 looks closely at images,
starting with lesson 4.1 on layers.
