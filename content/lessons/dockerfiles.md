---
slug: dockerfiles
title: "Dockerfiles"
topic: dockerfiles
kind: task
summary: "Write the café order API's first Dockerfile, build it into an image with docker build, and run that image as a container."
goal: "Write a Dockerfile with FROM, WORKDIR, COPY, RUN, EXPOSE and CMD, build it with a tag, run the result, and rebuild after a code change."
requires: [docker-run, published-ports, logs-and-shells, images-and-layers]
api: ["Dockerfile", "docker build", "docker run"]
aliases: [dockerfile-anatomy, dockerfile-instruction-reference]
tags: [dockerfile, build, images, node]
related: [build-context, cmd-and-entrypoint, layer-caching]
---
## Why you need it

> **Key idea:** a Dockerfile is the **recipe** Docker follows to build an image.

The café's order API is a small Node.js program. On the laptop where it was written, you start it
with `node server.js`. Everywhere else it is a problem: the server needs Node.js, the right version
of it, and the program's files in the right place. A new developer needs the same.

So far you have only run images other people made, like `nginx`. This lesson builds the café's
own image. It holds Node.js and the API together, so anyone with Docker can run it with one
command. The recipe for that image is a text file called a **Dockerfile**.

> **Dockerfile:** a text file with step-by-step instructions for building an image. Each line
> starts with an instruction, such as `FROM` or `COPY`, followed by its arguments.

## Try it

You need Docker running (lesson 2.2). You don't need Node.js on your computer: it comes inside the
image.

**Step 1. The café's code.** Make a folder called `cafe-api` with these three files. `server.js`
answers `GET /menu` with the café's menu as JSON; `package.json` describes the program; and
`package-lock.json` records its exact dependencies. The API has none yet; the database driver
joins in chapter 8.

```javascript
// cafe-api/server.js
const http = require("node:http");

const menu = [
  { id: "latte", name: "Latte", price: 3.5 },
  { id: "scone", name: "Scone", price: 2.8 },
  { id: "tea", name: "Tea", price: 2.2 },
];

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/menu") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify(menu));
  } else {
    res.writeHead(404).end();
  }
});

server.listen(3000, () => {
  console.log("Order API listening on port 3000");
});
```

```json
// cafe-api/package.json
{
  "name": "cafe-api",
  "version": "1.0.0",
  "private": true,
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  }
}
```

```json
// cafe-api/package-lock.json
{
  "name": "cafe-api",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "cafe-api",
      "version": "1.0.0"
    }
  }
}
```

**Step 2. The Dockerfile.** In the same folder, create a file called exactly `Dockerfile`, with a
capital D and no extension:

```docker
# cafe-api/Dockerfile
FROM node:26-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY server.js ./
EXPOSE 3000
CMD ["node", "server.js"]
```

Docker reads it from top to bottom. Each line is explained in the next section.

**Step 3. Build the image.** In a terminal, inside the `cafe-api` folder:

```bash
docker build -t cafe-api .
```

- `-t cafe-api` gives the image a name (a *tag*, lesson 4.2). With no `:version` after the name,
  Docker adds the tag `latest`, so the image is `cafe-api:latest`.
- `.` is the **build context**: the folder whose files the build may use. Here, the current
  folder. Docker looks for the file called `Dockerfile` in it.

Docker prints each step as it runs it. The first build also downloads `node:26-slim`, so it takes
a moment. `docker image ls` now lists `cafe-api` next to `nginx`.

**Step 4. Run it.**

```bash
docker run -d --rm --name cafe-api -p 3000:3000 cafe-api
```

These are the flags from lesson 3.1: in the background (`-d`), removed when it stops (`--rm`),
named `cafe-api`, with port 3000 of the container published on port 3000 of your computer. Open
`http://localhost:3000/menu` in a browser:

```text
[{"id":"latte","name":"Latte","price":3.5},{"id":"scone","name":"Scone","price":2.8},{"id":"tea","name":"Tea","price":2.2}]
```

`docker logs cafe-api` shows what the program printed when it started:

```text
Order API listening on port 3000
```

**Step 5. Change the code.** Add `{ id: "flat-white", name: "Flat white", price: 3.4 },` to the
menu in `server.js` and reload the page. Nothing changes: the container runs the copy of
`server.js` that was put into the image at build time. Rebuild and replace the container:

```bash
docker build -t cafe-api .
docker stop cafe-api
docker run -d --rm --name cafe-api -p 3000:3000 cafe-api
```

Now the flat white is on the menu. You'll notice two things. The second build is much quicker,
because Docker reuses the steps that didn't change (lesson 9.1). And `docker stop` may take about
ten seconds: Docker asks the program to stop, waits up to ten seconds, then forces it. Lesson 5.3
explains why this program doesn't stop at once, and fixes it.

## Dockerfile instructions

> **Key idea:** each instruction does **one** job, in the order written.

The six instructions of the café's Dockerfile:

- **`FROM node:26-slim`** picks the base image the new image starts from. Every Dockerfile begins
  with `FROM`. `node:26-slim` is the official Node.js 26 image on a small Debian Linux; lesson 9.3
  compares it with other choices.
- **`WORKDIR /app`** sets the folder the next instructions work in, and the folder the app runs
  in. If `/app` doesn't exist, Docker creates it.
- **`COPY package.json package-lock.json ./`** copies files from the build context into the image.
  The source paths are relative to the context; `./` means "into the working folder", so they land
  in `/app`. With several files, the destination must end with `/`.
- **`RUN npm ci`** runs a command **while building**, with `/bin/sh -c`. `npm ci` installs exactly
  what `package-lock.json` lists, and refuses to run without that file.
- **`EXPOSE 3000`** notes that the app listens on port 3000. It is documentation only: it does not
  publish the port. `-p` does that (lesson 3.3).
- **`CMD ["node", "server.js"]`** sets the command a container runs when it **starts**. It is a
  setting, not a build step. If a Dockerfile has several `CMD` lines, only the last one counts.

Why copy the package files and `server.js` separately, instead of everything at once? Because then
a change to `server.js` doesn't make Docker run `npm ci` again. Lesson 9.1 shows how that works.

Run `docker image history cafe-api` (lesson 4.1) and you'll recognise the steps: rows for the two
`COPY` lines and `RUN npm ci` above the rows of `node:26-slim`, and 0B rows for the settings
`EXPOSE` and `CMD`.

Other instructions you'll meet later in the course:

| Instruction | What it does | Lesson |
|---|---|---|
| ENV, ARG | settings for the app and for the build | 5.4 |
| ENTRYPOINT | a fixed start command | 5.3 |
| HEALTHCHECK | how Docker tests that the app works | 8.3 |
| USER | which user the app runs as | 11.1 |

## What docker build does

> **Key idea:** the build runs in a **builder**, which only sees the build context.

`docker build` hands the work to BuildKit, Docker's builder (lesson 9.4):

```sequence
@steps
actor you: You | docker build @neutral
actor kit: Builder | BuildKit @primary
actor store: Image store | on your computer @amber
you -> kit: the build context and the Dockerfile
= Everything the build may use. Files outside the context can't be copied (lesson 5.2).
kit -> store: base image node:26-slim
= Used from the image store, or downloaded first if it isn't there.
note kit: runs each instruction in order
= Each step that changes files becomes a new layer; the others only change settings.
kit -> store: cafe-api:latest
= The layers and settings are saved as the image, under the name you gave with -t.
```

The image is finished when the build ends. Changing a file afterwards changes nothing in the
image, which is what step 5 showed.

## Common mistakes

- **Forgetting the dot.** `docker build -t cafe-api` with no context path stops with an error.
  The last argument says which folder to build from.
- **Editing code and expecting the container to change.** The image holds a copy made at build
  time. Rebuild, then start a new container from the new image.
- **Thinking `EXPOSE` publishes the port.** Without `-p 3000:3000`, the browser can't reach the
  API, whatever the Dockerfile says.
- **Using `RUN` to start the app.** `RUN` happens once, during the build. The command that runs
  in every container belongs in `CMD`.
- **Naming the file `dockerfile.txt`.** Windows may add `.txt` when you save. Docker looks for
  `Dockerfile` with no extension.

## Recap

- A Dockerfile lists the steps that build an image, read from top to bottom.
- `FROM` picks the base image, `WORKDIR` the folder, `COPY` adds files, `RUN` runs a command
  during the build.
- `EXPOSE` only documents a port; `CMD` sets the command a container starts with.
- `docker build -t name .` builds from the current folder; without a version, the tag is `latest`.
- An image doesn't follow your code: after a change, rebuild and start a new container.

**You now know how to turn the café's code into an image of its own.** Next, lesson 5.2 looks at
the build context: what `.` sends to the builder, and how `.dockerignore` keeps files out.
