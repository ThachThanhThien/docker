---
slug: container-exits-at-once
title: "A container that exits at once"
topic: dockerfiles
kind: troubleshoot
summary: "The café's API container stops right after it starts. Find out why from the exit code and the logs, and fix the four usual causes."
goal: "Find why a container exits straight away using docker ps -a, the exit code and docker logs, and look inside its image with --entrypoint."
requires: [dockerfiles, cmd-and-entrypoint, logs-and-shells, container-lifecycle]
api: ["docker ps -a", "docker logs", "--entrypoint"]
aliases: [debugging-crashing-containers]
tags: [troubleshooting, exit-codes, logs, debugging]
related: [restarting-containers, cmd-and-entrypoint, logs-and-shells]
---
## What you see

A café developer renames a file, rebuilds the API image and starts it as usual:

```bash
docker build -t cafe-api .
docker run -d --name cafe-api -p 3000:3000 cafe-api
```

Docker prints a container id, as always. But the menu page doesn't load, and the container isn't in
the list:

```bash
docker ps
```

Only the column headings come back. Nothing is running.

## Why it happens

> **Key idea:** a container lives only as long as its **main program**.

A container runs exactly as long as its main program (lesson 3.2). If that program ends, for any
reason, the container exits too, even if that's half a second after it started. So the question
"why did the container stop?" is really "why did the program end?". Docker kept the evidence. Look
at it in three steps.

**Step 1. Find the container and its exit code.** `docker ps` shows running containers only; add
`-a`:

```bash
docker ps -a
```

The café's container is there, with a STATUS such as `Exited (1) 5 seconds ago`. The number in
brackets is the main program's exit code (lesson 3.2):

| Exit code | Usually means |
|---|---|
| 0 | the program finished normally; it had nothing more to do |
| 1 or another small number | the program reported an error |
| 126 | the command exists but can't be run |
| 127 | the command can't be found |

**Step 2. Read the logs.** A container that has exited still has its logs:

```bash
docker logs cafe-api
```

Whatever the program printed before it ended is here, error messages included.

**Step 3. Look inside the image if needed.** You can't `docker exec` into an exited container
(lesson 3.4). Instead, start a new container from the same image with a shell in place of its
usual start command:

```bash
docker run -it --rm --entrypoint sh cafe-api
```

`--entrypoint sh` replaces the command the image would run (lesson 5.3), so you get a prompt inside
the image's files. Check that what you expect is there with `ls /app`, then `exit`.

### The four usual causes

> **Key idea:** the exit code and the last log lines **point** to the cause.

**1. The program crashed.** Exit code 1, and the logs end with an error. In the café's case the
file was renamed to `app.js` but the Dockerfile still says `CMD ["node", "server.js"]`. Node.js
starts, can't find its file and stops. The log shows something like:

```text
Error: Cannot find module '/app/server.js'
```

followed by lines starting with `at`, which show where inside Node.js the error was noticed. Fix
the cause (here: `COPY` and `CMD` must name the new file), rebuild and run again. Other crashes look
the same: a missing setting, a typo in the code, a dependency `npm ci` didn't install.

**2. The command doesn't exist.** Exit code 127, and Docker itself reports that it can't start the
command. A typo such as `CMD ["nodee", "server.js"]`, or a program the image doesn't contain.
Check the spelling, and with `--entrypoint sh` check that the program is in the image.

**3. The program finished.** Exit code 0 and no error. The command did its job and ended: a script
that prints something, a command like `node --version`, or a `CMD` that starts something and then
returns. Containers are for programs that keep running in the **foreground** until they're
stopped. A web server or an API does that; a one-off command doesn't.

**4. The program went into the background.** Also exit code 0. Some servers, by default, start a
background copy of themselves and let the first process end. Inside a container, the first process
*is* the main program, so the container exits. The `nginx` image's page warns about exactly this
when you override its command: include `-g 'daemon off;'` so nginx stays in the foreground,
otherwise your container will stop immediately after starting. Look for a "foreground" or "no
daemon" option in the program's documentation.

> **You might think:** a container that exits with code 0 is broken.
>
> **Actually:** 0 means the program ended normally. The container did what it was told; it was
> just told to run something that finishes.

## How to fix it

Work through it in order, and change one thing at a time:

1. `docker ps -a`: note the exit code.
2. `docker logs <name>`: read the last lines. A clear error message is the fastest route to a fix.
3. Exit code 127, or a "file not found": `docker run -it --rm --entrypoint sh <image>`, then check
   paths and names with `ls`.
4. Exit code 0: check that the command keeps running in the foreground.
5. Fix the Dockerfile or the code, rebuild, and remove the old container (`docker rm cafe-api`)
   before running the new one with the same name.

While you experiment, run without `-d` (`docker run --rm -p 3000:3000 cafe-api`): the program's
output appears straight in your terminal, and `--rm` cleans up each failed attempt.

## Recap

- A container stops when its main program ends; find out why the program ended.
- `docker ps -a` shows exited containers and their exit codes.
- `docker logs` still works after the container has exited.
- `docker run -it --rm --entrypoint sh image` opens a shell in the image to check its files.
- Usual causes: a crash (1), a missing command (127), a command that simply finishes (0), a program
  that went into the background (0).

**You now know how to find out why a container won't stay up.** Next, lesson 5.6 puts chapter 5
together in a project: the café's order API, ready to run anywhere.
