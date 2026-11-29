---
slug: project-cafe-compose
title: "Project: the café app with Compose"
topic: docker-compose
kind: build
summary: "Put chapter 8 together: nginx serving the café's site and forwarding /api, the API reading the menu from PostgreSQL, health checks, two networks and .env."
goal: "Run a three-service app with Compose: built images, a database seeded on first start, health-checked startup order, separate networks and settings in .env."
requires: [compose-networks-and-volumes, startup-order-and-health-checks, compose-variables, compose-for-development]
tags: [project, compose, nginx, postgres]
related: [deployment-strategies, layer-caching, metrics]
---
## What you'll build

The café's ordering app, complete, started with one command:

- **web**: nginx serves the café's page and forwards everything under `/api/` to the API, so the
  browser only ever talks to one address.
- **api**: the order API now reads the menu from the database and stores orders.
- **db**: PostgreSQL with a named volume, filled with the menu on its first start.
- **Health checks and order**: db must be healthy before api starts, api before web.
- **Two networks**: web can reach api, api can reach db, web can't reach db.
- **Settings in `.env`**: the password lives in one file that isn't committed.

The folder layout:

```text
cafe/
├── compose.yaml
├── .env
├── api/        Dockerfile, .dockerignore, package.json, package-lock.json, server.js
├── db/         init.sql
└── web/        Dockerfile, default.conf, site/index.html
```

## Steps

**Step 1. Add the database driver to the API.** The API needs `pg`, the PostgreSQL client for
Node.js. You don't need Node.js on your computer: run `npm` in a throw-away container, with the
`api` folder bind-mounted (lesson 6.3). In the `cafe/api` folder:

```bash
docker run --rm -v "$(pwd)":/app -w /app node:26-slim npm install pg
```

(PowerShell: `${PWD}` instead of `$(pwd)`.) `package.json` now lists `pg` under `dependencies`,
and `package-lock.json` records its exact version and the packages it needs. The `node_modules`
folder it also created stays out of the image thanks to `.dockerignore`. On a Linux host these
files are owned by root (lesson 6.4); add `--user "$(id -u):$(id -g)"` to avoid that.

**Step 2. The API, in three parts.** `pg` reads its connection settings from the standard
PostgreSQL variables `PGHOST`, `PGUSER`, `PGPASSWORD` and `PGDATABASE`, which Compose will set.

```javascript
// cafe/api/server.js (part 1 of 3)
const http = require("node:http");
const { Pool } = require("pg");

const port = Number(process.env.PORT ?? 3000);
const pool = new Pool(); // reads PGHOST, PGUSER, PGPASSWORD, PGDATABASE

function sendJson(res, status, data) {
  res.writeHead(status, { "content-type": "application/json" });
  res.end(JSON.stringify(data));
}

async function readJson(req) {
  let body = "";
  for await (const chunk of req) body += chunk;
  return JSON.parse(body || "{}");
}
```

The routes: `/health` as before, `/menu` from the database, and `POST /orders` to store an order.
Any error is logged and answered with status 500:

```javascript
// cafe/api/server.js (part 2 of 3)
const server = http.createServer(async (req, res) => {
  try {
    if (req.method === "GET" && req.url === "/health") {
      res.writeHead(200, { "content-type": "text/plain" });
      return res.end("ok");
    }
    if (req.method === "GET" && req.url === "/menu") {
      const { rows } = await pool.query("SELECT id, name, price FROM menu ORDER BY name");
      return sendJson(res, 200, rows);
    }
    if (req.method === "POST" && req.url === "/orders") {
      const { item } = await readJson(req);
      const { rows } = await pool.query(
        "INSERT INTO orders (item) VALUES ($1) RETURNING id", [item]);
      return sendJson(res, 201, { id: rows[0].id, item });
    }
    res.writeHead(404).end();
  } catch (err) {
    console.error(err.message);
    sendJson(res, 500, { error: "Something went wrong" });
  }
});
```

Starting and stopping, now also closing the database connections:

```javascript
// cafe/api/server.js (part 3 of 3)
server.listen(port, () => console.log(`Order API listening on port ${port}`));

process.on("SIGTERM", () => {
  console.log("SIGTERM received, closing the server");
  server.close(() => pool.end().then(() => process.exit(0)));
});
```

The API's Dockerfile and `.dockerignore` from lesson 5.6 stay as they are: `npm ci` now installs
`pg`.

**Step 3. The database's first-start script.** The `postgres` image runs scripts in
`/docker-entrypoint-initdb.d` when it starts with an empty data folder, and only then:

```sql
/* cafe/db/init.sql */
CREATE TABLE menu (id text PRIMARY KEY, name text NOT NULL, price numeric(5, 2) NOT NULL);
CREATE TABLE orders (id serial PRIMARY KEY, item text NOT NULL REFERENCES menu (id),
                     placed_at timestamptz NOT NULL DEFAULT now());
INSERT INTO menu VALUES ('latte', 'Latte', 3.50), ('scone', 'Scone', 2.80), ('tea', 'Tea', 2.20);
```

**Step 4. The website image.** nginx serves the page and forwards `/api/` to the `api` service:

```nginx
# cafe/web/default.conf
server {
  listen 80;

  location / {
    root /usr/share/nginx/html;
  }

  location /api/ {
    proxy_pass http://api:3000/;
  }
}
```

`proxy_pass http://api:3000/` uses the service name and the container port (lesson 8.2). The
trailing `/` makes nginx drop the `/api` prefix, so `/api/menu` reaches the API as `/menu`. The page
and its Dockerfile, which copies both into the image (no bind mount: this is what ships):

```html
<!-- cafe/web/site/index.html -->
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>Corner Café</title></head>
  <body>
    <h1>Corner Café</h1>
    <ul id="menu"></ul>
    <script>
      fetch("/api/menu").then((r) => r.json()).then((items) => {
        document.getElementById("menu").innerHTML =
          items.map((i) => `<li>${i.name}: ${i.price}</li>`).join("");
      });
    </script>
  </body>
</html>
```

```docker
# cafe/web/Dockerfile
FROM nginx:1.30
COPY default.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
```

**Step 5. The Compose file, in three parts.** First the website, the only service with a published
port:

```yaml
# cafe/compose.yaml (part 1 of 3)
services:
  web:
    build: ./web
    ports:
      - "8080:80"
    depends_on:
      api:
        condition: service_healthy
    networks: [front]
```

The API, with its database settings, health check and both networks:

```yaml
# cafe/compose.yaml (part 2 of 3)
  api:
    build: ./api
    environment:
      PGHOST: db
      PGUSER: postgres
      PGPASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      PGDATABASE: cafe
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 10s
      timeout: 5s
      retries: 3
    depends_on:
      db:
        condition: service_healthy
    networks: [front, back]
```

The database, then the volume and the networks:

```yaml
# cafe/compose.yaml (part 3 of 3)
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      POSTGRES_DB: cafe
    volumes:
      - db-data:/var/lib/postgresql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d cafe"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    networks: [back]

volumes:
  db-data:

networks:
  front:
  back:
```

`POSTGRES_DB: cafe` makes the image create a database called `cafe`, which the API uses.

**Step 6. Settings.** Create `cafe/.env` with a password of your choice, and add `.env` to
`.gitignore`:

```text
# cafe/.env
DB_PASSWORD=choose-a-local-password
```

**Step 7. Start it.**

```bash
docker compose config --quiet
docker compose up -d --build --wait
```

`config --quiet` checks the file and the variables without printing it all. `up --wait` returns
once every service is running and healthy: db first, then api, then web.

## Check your work

**Everything is healthy.** `docker compose ps` lists three services, with `db` and `api` marked
healthy.

**The page shows the menu from the database.** Open `http://localhost:8080`: Latte, Scone and Tea
with their prices. `http://localhost:8080/api/menu` shows the raw JSON, something like:

```text
[{"id":"latte","name":"Latte","price":"3.50"},{"id":"scone","name":"Scone","price":"2.80"},{"id":"tea","name":"Tea","price":"2.20"}]
```

(`pg` returns `numeric` values as text, hence the quotes around prices.)

**Orders are stored.** On macOS, Linux or Git Bash:

```bash
curl -X POST -H "content-type: application/json" -d '{"item":"latte"}' http://localhost:8080/api/orders
```

In PowerShell:

```powershell
Invoke-RestMethod -Method Post -ContentType "application/json" -Body '{"item":"latte"}' http://localhost:8080/api/orders
```

The answer is the new order, `{"id":1,"item":"latte"}` on a fresh database.

**The data survives.** `docker compose down`, then `docker compose up -d --wait`: the menu and the
order are still there, and `init.sql` didn't run again because the data folder wasn't empty.

**The database is private.** No port is published for `db` or `api`; only `8080` for `web`.

**If something fails,** `docker compose logs api` and `docker compose logs db`, then lessons 5.5
and 7.3.

## Recap

- One `compose.yaml` builds two images and runs three services with one command.
- nginx forwards `/api/` to the API by service name; only the website publishes a port.
- The database is seeded by a script that runs only on its first start, and keeps data in a volume.
- Health checks with `condition: service_healthy` start db, api and web in order.
- Two networks keep the database away from the website; the password comes from `.env`.

**You've built the café's complete app with Compose.** Next, chapter 9 makes its images faster to
build and smaller, starting with lesson 9.1 on layer caching.
