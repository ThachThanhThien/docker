---
slug: environment-variables
title: "Environment variables and build arguments"
topic: dockerfiles
kind: concept
summary: "Pass settings such as the port into a container with ENV, -e and --env-file, set build-time values with ARG, and why neither is a place for passwords."
goal: "Give an image default settings with ENV, override them per container, use ARG for build-time values, and say what each one exposes."
requires: [dockerfiles, cmd-and-entrypoint]
api: ["ENV", "ARG", "--env-file"]
aliases: [arg-vs-env, environment-files]
tags: [environment-variables, env, arg, configuration]
related: [compose-variables, secrets, delivery-pipelines]
---
## Why you need it

> **Key idea:** build the image **once**, and change its settings per place it runs.

The café's API listens on port 3000, written into `server.js`. On the server, port 3000 is already
taken by another program. Rebuilding the image with a different number for every place it runs
would defeat the point of an image: the café wants **one** image that runs on a laptop, a test
server and the real server, each with its own settings.

The usual way to give a program its settings from outside is through environment variables.

## Environment variables

> **Key idea:** environment variables are **named settings** a program reads when it starts.

> **Environment variable:** a name with a text value, such as `PORT=3000`, that the operating
> system hands to a program when it starts. The program can read it, for example in Node.js as
> `process.env.PORT`.

The café changes one line of `server.js` to read its port from the environment, with 3000 as the
fallback:

```javascript
// cafe-api/server.js (changed line)
const port = Number(process.env.PORT ?? 3000);
```

`??` means "if `PORT` isn't set, use 3000". The `listen` call then uses `port` instead of the fixed
number.

## ENV in the Dockerfile

> **Key idea:** `ENV` gives an image **default** environment variables.

```docker
# cafe-api/Dockerfile (added lines)
ENV NODE_ENV=production
ENV PORT=3000
```

`ENV` sets an environment variable that every container from the image starts with: Docker's
reference says the value will persist when a container is run from the resulting image. It's also
visible to the `RUN` steps after it in the build.

The café sets two:

- **`PORT=3000`**, which documents the default and matches `EXPOSE 3000`;
- **`NODE_ENV=production`**, which the Node.js Docker guide recommends: many Node.js libraries,
  and `npm` itself, behave differently in production (for example, `npm ci` then leaves out the
  packages only needed during development).

## Overriding at docker run

> **Key idea:** `-e` and `--env-file` **override** the image's defaults for one container.

```bash
docker run -d --rm --name cafe-api -e PORT=4000 -p 4000:4000 cafe-api
```

`-e PORT=4000` (long form `--env`) sets `PORT` for this container only; the image still says 3000.
Note that `-p` has to match: the API now listens on 4000 inside the container.

For more than one or two settings, put them in a file:

```text
# cafe-api/test.env
# Settings for the test server
PORT=4000
NODE_ENV=production
```

```bash
docker run -d --rm --name cafe-api --env-file test.env -p 4000:4000 cafe-api
```

The file format is simple: one `NAME=value` per line, and lines beginning with `#` are comments.
One detail catches people out: a `#` in the middle of a line is part of the value, not a comment.

Run `docker exec cafe-api env` to see every variable the running container has.

## ARG

> **Key idea:** `ARG` is a variable for the **build**; it's gone when the container runs.

Sometimes a value matters while building, not while running. The café wants to try its API on
Node.js 24 as well as 26 without editing the Dockerfile:

```docker
# cafe-api/Dockerfile (first lines)
ARG NODE_VERSION=26
FROM node:${NODE_VERSION}-slim
```

```bash
docker build -t cafe-api:node24 --build-arg NODE_VERSION=24 .
```

`ARG` declares a build argument with a default; `--build-arg` overrides it for one build. Docker's
reference is clear about what it is not: an `ARG` is not embedded in the image and is not available
in the final container.

Scope rules worth knowing:

- An `ARG` before `FROM`, like `NODE_VERSION` above, can be used in `FROM` lines but not in the
  steps after `FROM`. To use it there too, repeat `ARG NODE_VERSION` (without a value) after `FROM`.
- An `ARG` has no effect unless an instruction uses it.

| | ENV | ARG |
|---|---|---|
| Set with | ENV in the Dockerfile, -e at run | ARG, --build-arg at build |
| During the build | yes, after it's set | yes |
| In the running container | yes | no |

## Not for passwords

> **Key idea:** values in `ENV` and `ARG` are **visible** to anyone with the image.

It's tempting to pass the database password the same way. Don't:

- **`ENV` values are stored in the image.** Anyone who can pull the image can read them with
  `docker image inspect`. Docker's guide calls environment variables inappropriate for passing
  secrets to a build, because they're exposed in the final image.
- **`ARG` values show up in the image's history.** Docker's reference warns that build arguments
  are visible in the `docker history` command, and doesn't recommend them for secrets.
- **`-e` at `docker run`** keeps the password out of the image, but `docker inspect` on the
  container still shows it.

Lesson 11.3 shows the safe ways: build secrets and secret files.

> **You might think:** an `ARG` disappears after the build, so it's safe for a password.
>
> **Actually:** the value isn't available in the container, but it can be read from the image's
> history. Docker warns against it.

## Common mistakes

- **Changing `PORT` without changing `-p`.** `-e PORT=4000 -p 3000:3000` publishes a port nothing
  listens on.
- **A comment at the end of an env-file line.** `PORT=4000 # test` sets `PORT` to
  `4000 # test`. Put comments on their own line.
- **Expecting an `ARG` at runtime.** `process.env.NODE_VERSION` is undefined in the container. Use
  `ENV` for anything the program needs.
- **Using `$PORT` in an exec-form `CMD`.** No shell runs, so it isn't replaced. Read the variable
  in the program instead.
- **Passwords in `ENV` or `ARG`.** Both can be read from the image.

## Recap

- Environment variables are named settings a program reads at start; Node.js uses `process.env`.
- `ENV` sets defaults stored in the image; `-e` and `--env-file` override them per container.
- `ARG` with `--build-arg` sets values for the build only; they aren't in the running container.
- An `ARG` before `FROM` works in `FROM`; repeat it after `FROM` to use it in later steps.
- Never put passwords in `ENV` or `ARG`: both can be read from the image.

**You now know how to configure one image for many places.** Next, lesson 5.5 tackles a container
that exits the moment it starts.
