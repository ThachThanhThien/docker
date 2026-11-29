---
slug: project-order-api-container
title: "Project: the order API in a container"
topic: dockerfiles
kind: build
summary: "Put chapter 5 together: the café order API with a health route, a clean shutdown, its port from the environment, a .dockerignore and a finished Dockerfile."
goal: "Build an image for a small Node.js API that is configured from outside, keeps local files out, stops at once on docker stop, and runs anywhere."
requires: [build-context, cmd-and-entrypoint, environment-variables, container-exits-at-once]
tags: [project, dockerfile, node, configuration]
related: [docker-compose, layer-caching, non-root-containers]
---
## What you'll build

The café's order API as an image that's ready for the rest of the course:

- **One image, any port.** The API reads its port from `PORT`, with 3000 as the default.
- **A health route.** `GET /health` answers `ok`, so people and tools can check it's alive
  (chapter 8 uses it).
- **A clean stop.** `docker stop` ends it at once instead of after ten seconds.
- **A clean context.** `.dockerignore` keeps `node_modules`, `.git` and `.env` out of the build.

Everything uses only what chapters 3 to 5 taught. You need Docker running and the `cafe-api` folder
from lesson 5.1.

## Steps

**Step 1. The finished server.** Replace `server.js` with this version. It has three changes from
lesson 5.1: the port from the environment (lesson 5.4), the `/health` route, and the `SIGTERM`
handler (lesson 5.3).

```javascript
// cafe-api/server.js (part 1 of 2)
const http = require("node:http");

const port = Number(process.env.PORT ?? 3000);
const menu = [
  { id: "latte", name: "Latte", price: 3.5 },
  { id: "scone", name: "Scone", price: 2.8 },
  { id: "tea", name: "Tea", price: 2.2 },
];

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/menu") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify(menu));
  } else if (req.method === "GET" && req.url === "/health") {
    res.writeHead(200, { "content-type": "text/plain" });
    res.end("ok");
  } else {
    res.writeHead(404).end();
  }
});
```

The second part starts the server and adds the clean stop:

```javascript
// cafe-api/server.js (part 2 of 2)
server.listen(port, () => console.log(`Order API listening on port ${port}`));

process.on("SIGTERM", () => {
  console.log("SIGTERM received, closing the server");
  server.close(() => process.exit(0));
});
```

`package.json` and `package-lock.json` stay as they were.

**Step 2. Keep the context clean.** Create `.dockerignore` next to the Dockerfile (lesson 5.2):

```text
# cafe-api/.dockerignore
node_modules
.git
.env
*.log
```

**Step 3. The finished Dockerfile.**

```docker
# cafe-api/Dockerfile
ARG NODE_VERSION=26
FROM node:${NODE_VERSION}-slim
ENV NODE_ENV=production
ENV PORT=3000
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY server.js ./
EXPOSE 3000
CMD ["node", "server.js"]
```

Every line is from this chapter. The Node.js version is a build argument with a default, followed by
the two default settings and the working folder. Then come the dependency files with `npm ci`, the
code and the documented port. The start command is in exec form, so `node` is PID 1 and receives
`SIGTERM`.

**Step 4. Build it.**

```bash
docker build -t cafe-api:1.0 .
```

This time the image gets a version tag, `1.0`, instead of the default `latest` (lesson 4.2).

**Step 5. Run it with its defaults.**

```bash
docker run -d --rm --name cafe-api -p 3000:3000 cafe-api:1.0
```

Open `http://localhost:3000/menu` and `http://localhost:3000/health`.

**Step 6. Stop it and time it.**

```bash
docker stop cafe-api
```

It returns straight away instead of after about ten seconds, because the API handles `SIGTERM`.
With `--rm`, the container is removed as well.

**Step 7. Run the same image on another port.** Pretend this is the test server, where 3000 is
taken:

```bash
docker run -d --rm --name cafe-api -e PORT=4000 -p 4000:4000 cafe-api:1.0
```

Open `http://localhost:4000/health`. Same image, different setting, no rebuild.

## Check your work

**The menu and the health route answer.** In the browser:

```text
[{"id":"latte","name":"Latte","price":3.5},{"id":"scone","name":"Scone","price":2.8},{"id":"tea","name":"Tea","price":2.2}]
```

and `/health` shows `ok`.

**The logs show the start and the clean stop.** Run `docker logs cafe-api` before stopping the
container from step 7; you'll see `Order API listening on port 4000`. Stop it, and the stop is
quick. (With `--rm` the container and its logs are gone afterwards; run without `--rm` if you want
to read the `SIGTERM received` line after the stop.)

**The settings are in the image.** `docker image inspect cafe-api:1.0` lists `NODE_ENV=production`
and `PORT=3000` under the image's environment variables, and the start command `node server.js`.

**The context stayed clean.** Create a file `.env` with any text in the folder and rebuild: nothing
changes in the image, and `docker run --rm --entrypoint sh cafe-api:1.0 -c "ls -a /app"` lists only
`package.json`, `package-lock.json` and `server.js` (plus `.` and `..`). The API has no dependencies
yet, so `npm ci` installs nothing.

**If something is wrong,** go through lesson 5.5: `docker ps -a` for the exit code, `docker logs`
for the message.

## Recap

- The finished Dockerfile: base image from an `ARG`, defaults with `ENV`, dependencies before
  code, `EXPOSE` for documentation and `CMD` in exec form.
- The program reads its settings from the environment, so one image serves every place.
- Handling `SIGTERM` makes `docker stop` quick and clean.
- `.dockerignore` keeps local files and secrets out of the image.
- A version tag such as `1.0` names exactly what you built.

**You've packed the café's order API into an image that runs anywhere Docker does.** That ends Track
1. Track 2 starts with chapter 6: where a container can keep data that must last, such as the
café's orders.
