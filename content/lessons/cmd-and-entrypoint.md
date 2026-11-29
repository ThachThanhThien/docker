---
slug: cmd-and-entrypoint
title: "CMD and ENTRYPOINT"
topic: dockerfiles
kind: concept
summary: "How a container starts its program: CMD and ENTRYPOINT, exec form versus shell form, the program as PID 1, and why the café's API took ten seconds to stop."
goal: "Choose between CMD and ENTRYPOINT, write both in exec form, override them at docker run, and make a container stop quickly."
requires: [dockerfiles, container-lifecycle]
api: ["CMD", "ENTRYPOINT", "STOPSIGNAL"]
aliases: [cmd-vs-entrypoint, exec-vs-shell-form, stop-signals-and-exit-codes]
tags: [cmd, entrypoint, signals, pid-1, exec-form]
related: [dockerfiles, container-exits-at-once, restarting-containers]
---
## Why you need it

> **Key idea:** how a container **starts** its program decides how it **stops**.

In lesson 5.1, `docker stop cafe-api` took about ten seconds. During a deploy, that's ten seconds in
which the café's old API neither works properly nor makes room for the new one. And it was
ended by force, so any order it was handling in that moment was cut off.

The cause lies in two short lines of the Dockerfile: how `CMD` is written, and what the program
does with the signal Docker sends it.

## CMD

> **Key idea:** `CMD` sets the **default** command a container runs.

`CMD ["node", "server.js"]` says: when a container starts and nobody asks for anything else, run
`node server.js`. It's a setting stored in the image, not a build step, and only the last `CMD` in a
Dockerfile counts.

"Default" means you can replace it. Anything after the image name in `docker run` replaces `CMD`:

```bash
docker run --rm cafe-api node --version
```

This container runs `node --version` instead of the API, prints the Node.js version and exits.
Handy for a quick check without starting the whole app.

## Exec form and shell form

> **Key idea:** write `CMD` as a **JSON list**, so your program runs directly.

`CMD` can be written in two ways:

```docker
# Dockerfile (exec form: recommended)
CMD ["node", "server.js"]
```

```docker
# Dockerfile (shell form)
CMD node server.js
```

They look alike but start the program differently. Docker's reference: the shell form
automatically uses a command shell, whereas the exec form does not.

- **Exec form** (the JSON list, with double quotes) starts `node` directly. `node` is the
  container's main program.
- **Shell form** starts a shell, `/bin/sh -c "node server.js"`, and the shell starts `node`. The
  shell is the main program; `node` is its child.

That difference matters for signals. Docker's reference spells out the shell form's problem: the
program will not be the container's PID 1, and will not receive Unix signals. When `docker stop`
sends `SIGTERM`, it goes to the shell, which doesn't pass it on. Ten seconds later, Docker gives up
and sends `SIGKILL`.

Docker's best practices say `CMD` should almost always be used in exec form. Use it for `CMD` and
`ENTRYPOINT` alike. (In exec form, no shell runs, so shell features such as `$PORT` variables or
`&&` don't work in the list; lesson 5.4 shows how settings reach the program instead.)

## PID 1 and signals

> **Key idea:** the main program is **PID 1**, and PID 1 ignores signals it doesn't handle.

Inside a container, the main program gets process id 1: it is **PID 1**. On Linux, PID 1 is special.
As Docker's documentation puts it, a PID 1 process ignores any signal with the default action. A
normal program that has no code for `SIGTERM` simply ends when it gets one (that's the default
action). As PID 1, the same program ignores it.

That's the café's situation even in exec form: Node.js has no `SIGTERM` handling unless the code
adds it, and the Node.js Docker guide warns that Node.js was not designed to run as PID 1. So:

```sequence
@steps
actor you: docker stop | the client @neutral
actor daemon: dockerd | daemon @primary
actor api: node server.js | PID 1 @amber
you -> daemon: stop cafe-api
= You ask the daemon to stop the container.
daemon -> api: SIGTERM
= "Please end." node is PID 1 and has no SIGTERM code, so the signal is ignored.
note daemon: waits for the grace period, 10 seconds by default
= Nothing happens. The API keeps running.
daemon -> api: SIGKILL
= "End now." This can't be ignored. The program stops mid-work.
```

There are two fixes, and the café uses the second:

- **`docker run --init`** starts a tiny init program as PID 1 that forwards signals to your
  program and cleans up finished processes. Your program then isn't PID 1, and `SIGTERM` ends it.
  No code changes, but everyone who runs the image must remember the flag.
- **Handle `SIGTERM` in the program.** The café adds this to `server.js`:

```javascript
// cafe-api/server.js (added at the end)
process.on("SIGTERM", () => {
  console.log("SIGTERM received, closing the server");
  server.close(() => process.exit(0));
});
```

Now the API reacts to `docker stop` at once: it stops accepting new requests, finishes the ones in
progress, and exits with code `0`. That's a **graceful shutdown**. The project in lesson 5.6 puts it
together.

`STOPSIGNAL` in a Dockerfile changes which signal `docker stop` sends (the default is `SIGTERM`).
You need it only for programs that expect another one; the café's API doesn't.

## ENTRYPOINT

> **Key idea:** `ENTRYPOINT` is the **fixed** part; `CMD` becomes its default arguments.

`ENTRYPOINT` also sets what a container runs, but `docker run` arguments don't replace it. Instead,
they replace `CMD`, and `CMD` is added to the end of `ENTRYPOINT`. Docker's best practices say the
best use for `ENTRYPOINT` is to set the image's main command, with `CMD` as default flags.

Suppose the café made a small image whose only job is to print the menu, with a `--format` option:

```docker
# menu-tool/Dockerfile
FROM node:26-slim
WORKDIR /app
COPY menu.js ./
ENTRYPOINT ["node", "menu.js"]
CMD ["--format", "table"]
```

| You run | The container runs |
|---|---|
| `docker run menu-tool` | `node menu.js --format table` |
| `docker run menu-tool --format json` | `node menu.js --format json` |

`docker run --entrypoint` replaces the `ENTRYPOINT` itself, for example `--entrypoint sh` to look
around inside the image (lesson 5.5).

For the café's API, plain `CMD` is enough: there is one program and no options to pass.

## Common mistakes

- **Shell form for the main program.** The shell becomes PID 1 and swallows `SIGTERM`. Use the JSON
  list.
- **Single quotes in exec form.** The list is read as JSON, and JSON needs double quotes:
  `CMD ["node", "server.js"]`, never `CMD ['node', 'server.js']`.
- **Starting the API with `npm start`.** Then `npm` is PID 1 and the Node.js guide warns it
  swallows signals instead of passing them on. Run `node` directly.
- **Ignoring the ten-second stop.** It means the program is killed, not stopped. Handle `SIGTERM`
  or use `--init`.

## Recap

- `CMD` sets the default command; arguments after the image name in `docker run` replace it.
- Write `CMD` and `ENTRYPOINT` in exec form (a JSON list); shell form runs your program under
  `/bin/sh -c`, which doesn't pass signals on.
- The main program is PID 1, which ignores signals it doesn't handle.
- `docker stop` sends `SIGTERM`, then `SIGKILL` after 10 seconds; handle `SIGTERM` or use `--init`.
- `ENTRYPOINT` is the fixed command; `CMD` supplies its default arguments.

**You now know how a container starts its program and how to let it stop cleanly.** Next, lesson
5.4 shows how to pass settings such as the port into the container.
