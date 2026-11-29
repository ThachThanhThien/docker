---
slug: multi-stage-builds
title: "Multi-stage builds"
topic: image-builds
kind: task
summary: "Split the café API's Dockerfile into stages: one that runs the tests, one that installs only what production needs, and a final image without the extras."
goal: "Write a Dockerfile with named stages, copy files between them with COPY --from, build one stage with --target, and know which stages BuildKit skips."
requires: [layer-caching, project-cafe-compose]
api: ["FROM … AS name", "COPY --from", "--target"]
aliases: [copy-from-stages]
tags: [multi-stage, dockerfile, testing, image-size]
related: [layer-caching, base-images, delivery-pipelines]
---
## Why you need it

> **Key idea:** what you need to **build and test** isn't what you need to **run**.

The café's API now has a test. Running it needs things the production image shouldn't carry: the
test files, and in many projects extra development tools. Before multi-stage builds, teams kept two
Dockerfiles, or shipped everything and lived with large images.

A **multi-stage build** uses several `FROM` lines in one Dockerfile. Each `FROM` starts a new
**stage** with its own base image; the final image contains only what the last stage puts in it.

## Try it

**Step 1. Make the server testable.** Add one line to `cafe/api/server.js`, right after
`server.listen(...)`, so a test can reach the server and the database pool:

```javascript
// cafe/api/server.js (added line)
module.exports = { server, pool };
```

**Step 2. A test.** Node.js has a test runner built in (`node --test`), so no extra package is
needed. This test starts the server on port 3999 and checks `/health`:

```javascript
// cafe/api/test/health.test.js
const test = require("node:test");
const assert = require("node:assert");
const { once } = require("node:events");

process.env.PORT = "3999";
const { server, pool } = require("../server.js");

test("GET /health answers ok", async () => {
  if (!server.listening) await once(server, "listening");
  const res = await fetch("http://localhost:3999/health");
  assert.strictEqual(res.status, 200);
  assert.strictEqual(await res.text(), "ok");
});

test.after(() => {
  server.close();
  return pool.end();
});
```

**Step 3. The multi-stage Dockerfile.**

```docker
# cafe/api/Dockerfile
ARG NODE_VERSION=26
FROM node:${NODE_VERSION}-slim AS base
WORKDIR /app
COPY package.json package-lock.json ./

FROM base AS test
RUN npm ci
COPY . .
RUN node --test

FROM base AS runtime
ENV NODE_ENV=production
ENV PORT=3000
RUN npm ci --omit=dev
COPY server.js ./
EXPOSE 3000
CMD ["node", "server.js"]
```

Three stages, each named with `AS`:

- **`base`**: the Node.js image, the working folder and the package files. Both other stages start
  `FROM base`, so this part is written once.
- **`test`**: installs every dependency, copies the whole project including `test/`, and runs the
  tests. If a test fails, `node --test` exits with an error and the build stops.
- **`runtime`**: installs only production dependencies (`--omit=dev`), copies only `server.js`, and
  sets the start command. This is the image the café ships.

**Step 4. Run the tests.**

```bash
docker build --target test -t cafe-api:test .
```

`--target test` builds up to the `test` stage and stops there. Add `--progress=plain` to see every
step's full output, including the test runner's summary with `pass 1` and `fail 0`. Break the test (expect `"okay"`) and build
again: the build fails at `RUN node --test`.

**Step 5. Build the image to ship.**

```bash
docker build -t cafe-api:1.1 .
```

Without `--target`, Docker builds the last stage, `runtime`. Notice in the log that the `test` stage
doesn't run at all.

## Which stages run

> **Key idea:** BuildKit builds only the stages your **target** depends on.

Docker's documentation is explicit: BuildKit only builds the stages that the target stage depends
on. `runtime` depends on `base`, not on `test`, so a normal build skips the tests completely. That's
useful (shipping builds stay fast) and a trap (nobody runs the tests by accident).

The café makes it a rule instead: its pipeline (chapter 15) first runs
`docker build --target test .` and only builds `runtime` if that succeeds. On a laptop, developers
run the same command before pushing.

## COPY --from

> **Key idea:** `COPY --from` takes files from **another** stage, or another image.

Stages can hand results to each other. A common shape is a build stage that compiles something and
a small runtime stage that copies only the result:

```docker
# Dockerfile (pattern)
FROM node:26-slim AS build
WORKDIR /app
COPY . .
RUN npm ci && npm run build

FROM nginx:1.30
COPY --from=build /app/dist /usr/share/nginx/html
```

The website is built with Node.js and its tools, but the final image is just nginx and the built
files: no Node.js, no `node_modules`, no source. If the café's website ever gets a build step, this
is how its Dockerfile will look.

`--from` can also name an image instead of a stage, for example
`COPY --from=nginx:1.30 /etc/nginx/nginx.conf /nginx.conf` copies one file out of the nginx image.

## Smaller and safer

> **Key idea:** everything not in the final stage is simply **not shipped**.

The café's `runtime` image doesn't contain the tests, the test files, or any development
dependency. Compare its size with the `test` image using `docker image ls`: `cafe-api:test` holds
more, because it carries the full project and every dependency. In projects with compilers or large
development tools, the difference is far bigger.

It's also safer: tools that aren't in the image can't be misused if someone breaks into a container
(chapter 11).

> **You might think:** a multi-stage build runs every stage, top to bottom.
>
> **Actually:** BuildKit builds only the stages the target needs. A test stage that nothing depends
> on is skipped unless you build it with `--target`.

## Common mistakes

- **Expecting tests to run in a normal build.** The `test` stage is skipped; build it with
  `--target test`.
- **Copying the whole project into the final stage.** Copy only what runs.
- **Unnamed stages.** `COPY --from=0` works, but breaks when stages move. Name them with `AS`.
- **Installing development dependencies in the final stage.** Use `npm ci --omit=dev` there.

## Recap

- Several `FROM` lines make several stages; the last one is the image by default.
- Name stages with `FROM image AS name` and start later stages `FROM name`.
- `COPY --from=stage` copies files from another stage, or from another image.
- `--target name` builds up to one stage, for example to run tests.
- BuildKit builds only the stages the target depends on.

**You now know how to keep build and test tools out of the café's images.** Next, lesson 9.3 looks
at the base image itself: full, slim, Alpine or something even smaller.
