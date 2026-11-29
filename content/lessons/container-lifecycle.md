---
slug: container-lifecycle
title: "The container lifecycle"
topic: running-containers
kind: concept
summary: "The states a container goes through (created, running, paused, exited) and the commands that move it between them, from docker create to docker rm."
goal: "Name a container's states, choose between stop, kill, pause and rm, and read a container's exit code."
requires: [docker-run]
api: ["docker stop", "docker start", "docker rm"]
aliases: [container-lifecycle-states, lifecycle-commands, removing-containers]
tags: [lifecycle, stop, start, kill, rm, exit-codes]
related: [docker-run, cmd-and-entrypoint, restart-policies]
---
## Why you need it

> **Key idea:** a container **lives on** after its program stops, until you remove it.

The café's placeholder site has been running for a week. Now a developer wants to stop it for an
update, someone else sees `cafe-web` in a list marked `Exited (0)`, and a third person wonders
whether stopping it deleted anything. All three questions are about the same thing: the states a
container moves through, and which command moves it where.

## States

> **Key idea:** a container is always in **one** state; `docker ps -a` shows which.

Docker's documentation lists these states:

| State | Meaning |
|---|---|
| created | made from an image, never started |
| running | its main program is running |
| paused | all its processes are frozen |
| restarting | being started again by Docker (lesson 13.1) |
| exited | its main program has ended |
| removing | being deleted |
| dead | removal failed part-way; rare |

Remember one rule: **a container runs as long as its main program runs.** For `cafe-web` that
program is nginx. If nginx ends, for any reason, the container moves to *exited*. Lesson 5.5 shows
what to do when a container exits right after it starts.

`docker ps` shows only running containers. Add `-a` (all) to see the others as well; their STATUS
column says, for example, `Exited (0) 2 weeks ago`.

## Moving between states

> **Key idea:** each command does **one** move.

```sequence
@steps
actor you: You | docker commands @neutral
actor daemon: dockerd | daemon @primary
actor web: cafe-web | container @amber
you -> daemon: docker create --name cafe-web -p 8080:80 nginx
= Makes the container without starting it. State: created.
daemon -> web: docker start cafe-web
= Starts its main program. State: running.
daemon -> web: docker stop cafe-web
= Asks the program to end, then forces it after a grace period. State: exited.
daemon -> web: docker start cafe-web
= The same container runs again, with the files it had. State: running.
you -> daemon: docker rm -f cafe-web
= Forces it to stop, then deletes it with its writable layer. It's gone.
```

`docker run`, from lesson 3.1, is `docker create` and `docker start` in one go. The other commands
in detail:

- **`docker stop`** sends the main program a polite signal, `SIGTERM` ("please end"). If the program
  hasn't ended after a grace period, 10 seconds on Linux by default, Docker sends `SIGKILL`, which
  ends it at once. `-t 30` gives it 30 seconds instead.
- **`docker kill`** sends `SIGKILL` straight away, with no grace period. The program gets no chance
  to finish what it's doing, such as saving an order. Use it only when `stop` doesn't work.
- **`docker restart`** is stop followed by start, with the same grace period.
- **`docker pause`** freezes every process in the container; `docker unpause` lets them carry on.
  The processes don't notice they were frozen. Useful for a moment, not as a way to save memory:
  a paused container still holds its memory.
- **`docker rm`** deletes a container that has stopped. On a running one, use `docker rm -f`,
  which kills it first. `docker container prune` removes every stopped container at once (it asks
  first).

> **Signal:** a short message the operating system delivers to a program, such as "please end"
> (`SIGTERM`) or "end now" (`SIGKILL`). A program can react to `SIGTERM`; `SIGKILL` can't be
> caught.

## What stop keeps and rm deletes

> **Key idea:** **stop** keeps the container and its files; **rm** throws them away.

A stopped container is still there: its settings, its name and its writable layer, with every file
the program wrote. `docker start` carries on from there. Only removing the container deletes its
writable layer (lesson 4.1).

That makes `docker rm` the step to think about. Anything the café keeps inside a container's own
files, such as uploaded menu photos or a database's data, disappears with it. Chapter 6 shows how
to keep such data in a volume, which outlives the container.

> **You might think:** `docker stop` deletes the container.
>
> **Actually:** it only ends its program. The container, with its files, stays until `docker rm`.

## Exit codes

> **Key idea:** the **exit code** tells you how the main program ended.

When a program ends, it reports a number to the operating system: its exit code. `0` means
success; anything else means something went wrong. Docker shows it in the STATUS column,
`Exited (0)` or `Exited (1)`, and for most codes it is simply the code of the container's program.

Three codes are Docker's own, from `docker run`:

| Code | Meaning |
|---|---|
| 125 | the error is with the Docker daemon itself, for example a wrong flag |
| 126 | the container's command can't be run |
| 127 | the container's command can't be found |

Another code you'll see is `137`, after a container was ended by force; lesson 13.2 explains it.

## Common mistakes

- **Using `kill` by habit.** `kill` gives the program no time to finish its work. Use `stop`, and
  `kill` only as a last resort.
- **Removing a container that holds data.** `rm` deletes its writable layer for good. Keep data in
  volumes (chapter 6).
- **Expecting `docker ps` to show stopped containers.** It shows running ones only; add `-a`.
- **Letting stopped containers pile up.** Each keeps its writable layer on disk. Use `--rm` for
  short-lived containers, or clean up (lesson 4.4).

## Recap

- States: created, running, paused, restarting, exited, removing, dead.
- A container runs as long as its main program runs.
- `stop` sends `SIGTERM`, then `SIGKILL` after 10 seconds; `kill` sends `SIGKILL` at once.
- `stop` keeps the container and its files; `rm` deletes them.
- The exit code shows how the program ended: `0` is success; 125, 126 and 127 come from Docker.

**You now know how to move a container through its life without losing anything by accident.**
Next, lesson 3.3 looks at how a published port lets your browser reach a container.
