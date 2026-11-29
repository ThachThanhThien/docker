---
slug: compose-networks-and-volumes
title: "Compose networks and volumes"
topic: docker-compose
kind: concept
summary: "The network Compose creates for every project, how services reach each other by name, named volumes in Compose, and what down and down -v remove."
goal: "Explain the project network and service names, publish only what must be public, declare volumes and networks, and know what down -v deletes."
requires: [docker-compose, user-defined-networks, volumes]
api: ["networks:", "volumes:", "docker compose down -v"]
aliases: [compose-networking-dns, compose-named-volumes]
tags: [compose, networks, volumes, dns]
related: [docker-compose, user-defined-networks, project-cafe-compose]
---
## Why you need it

> **Key idea:** Compose quietly does chapter 7's **networking** for you.

In lesson 8.1 the three services ran, but the file said nothing about networks. Yet the API will
need to reach `db`, and nginx will need to reach `api`. Compose set up what chapter 7 did by hand.
Knowing exactly what it creates tells you how services find each other, what stays private, and
what `docker compose down` throws away.

## The project network

> **Key idea:** every project gets a **default network**, and every service joins it.

When you run `docker compose up`, Compose creates a network named `<project-name>_default`, so
`cafe_default` for the café, and attaches all services to it. It's a user-defined bridge network
(lesson 7.2), so it comes with name lookup: each service registers its name with Docker's internal
DNS server.

That means **the service name is the host name.** From the API, the database is simply `db`; from
nginx, the API is `api`. No container names, no IP addresses.

```sequence
@steps
actor web: web | nginx @neutral
actor api: api | order API @primary
actor db: db | PostgreSQL @amber
web -> api: http://api:3000/menu
= nginx uses the service name and the API's own port.
api -> db: connect to db:5432
= The API does the same for the database.
db --> api: the menu rows
= All three are on cafe_default; nothing here uses a published port.
```

The project name comes from the folder (`cafe`). Change it with a top-level `name:` in the file,
or with `--project-name`.

## Ports inside and outside

> **Key idea:** between services, use the **container** port; published ports are for outside.

Compose's documentation puts it precisely: networked service-to-service communication uses the
container port, and the host port is only used when accessing the service from outside the network.

```yaml
# cafe/compose.yaml (part)
services:
  db:
    image: postgres:18
    ports:
      - "5433:5432"
```

With this, a database tool on your laptop connects to `localhost:5433`, but the API still uses
`db:5432`. And if nothing outside needs the database, leave `ports` out entirely: the café's
database will have none. The rule from chapter 7 holds: **publish only what must be reached from
outside**, which for the café is just the website.

## Your own networks

> **Key idea:** a top-level `networks:` section lets you **split** the app.

The default network puts every service together. To keep the database away from nginx (lesson
7.2), declare networks and say which service joins which:

```yaml
# cafe/compose.yaml (networks)
services:
  web:
    networks: [front]
  api:
    networks: [front, back]
  db:
    networks: [back]

networks:
  front:
  back:
```

Now `web` reaches `api`, `api` reaches `db`, and `web` can't reach `db` at all. A service that lists
`networks:` joins only those networks, not the default one. Compose names them
`cafe_front` and `cafe_back`. Lesson 8.6 uses exactly this.

## Volumes in Compose

> **Key idea:** a named volume is **declared** at the top and **mounted** in a service.

```yaml
# cafe/compose.yaml (volumes)
services:
  db:
    image: postgres:18
    volumes:
      - db-data:/var/lib/postgresql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro

volumes:
  db-data:
```

- **`db-data:/var/lib/postgresql`** mounts the named volume `db-data`. It must be listed under the
  top-level `volumes:`. Compose creates it as `cafe_db-data`.
- **`./db/init.sql:...:ro`** starts with `./`, so it's a **bind mount** of a file next to the
  Compose file (lesson 6.3). Paths are relative to the Compose file's folder. Lesson 8.6 explains
  this one.

The short form is `SOURCE:TARGET[:ro]`, like `-v`. A longer form with `type:`, `source:` and
`target:` keys exists too, the Compose version of `--mount`.

## What down removes

> **Key idea:** `down` keeps your **data**; `down -v` deletes it.

By default, `docker compose down` removes only the services' containers and the networks Compose
created. Volumes stay, so the next `up` finds the database as it was.

| Command | Containers and networks | Named volumes |
|---|---|---|
| `docker compose down` | removed | kept |
| `docker compose down -v` | removed | removed |

`-v` (`--volumes`) also removes the named volumes declared in the file's `volumes` section, and
anonymous ones. That's the clean slate you want when you start over in development, and a disaster
on a server with real orders.

> **You might think:** `docker compose down` deletes the database.
>
> **Actually:** it removes containers and networks only. The data stays in the named volume until
> you add `-v`.

## Common mistakes

- **Using `localhost` between services.** Use the service name: `db`, `api`.
- **Using the published port between services.** Use the container port (5432), not 5433.
- **Publishing the database "just in case".** Leave `ports` out unless something outside needs it.
- **`down -v` by habit.** It deletes the named volumes, and with them the data.
- **A volume used but not declared.** A named volume in a service must also be listed under the
  top-level `volumes:`.

## Recap

- Compose creates a `<project>_default` network and attaches every service to it.
- Services reach each other by service name, on the container's own port.
- Top-level `networks:` split the app; a service joins only the networks it lists.
- Named volumes are declared at the top level and mounted in services; `./` paths are bind mounts.
- `down` keeps named volumes; `down -v` removes them.

**You now know how the café's services find each other and where their data lives.** Next, lesson
8.3 makes the API wait until the database is really ready.
