---
slug: volumes
title: "Volumes"
topic: data
kind: task
summary: "Give the café's PostgreSQL database a named volume, prove the orders survive a new container, and back the volume up and restore it."
goal: "Create and use a named volume, show that data outlives the container, manage volumes with docker volume, and back one up with a helper container."
requires: [writable-layer, environment-variables]
api: ["docker volume", "--mount type=volume", "-v name:/path"]
aliases: [named-volumes, volume-inspection-backup, volume-drivers-and-plugins]
tags: [volumes, postgres, persistence, backup]
related: [writable-layer, compose-networks-and-volumes, volume-permission-denied]
---
## Why you need it

> **Key idea:** a volume is storage that **outlives** every container that uses it.

The café's orders will live in PostgreSQL. In this lesson you run the official `postgres` image,
store a few orders, throw the container away, and get the orders back in a new container. The
piece that makes it work is a **volume**.

> **Volume:** a persistent data store for containers, created and managed by Docker. It's kept
> even when every container that used it has been removed.

## Try it

**Step 1. Create a volume.**

```bash
docker volume create cafe-data
docker volume ls
```

The list shows `cafe-data` with the driver `local`: the data is stored in a folder on the Docker
host, in Docker's own storage area.

**Step 2. Run PostgreSQL with the volume.**

```bash
docker run -d --name cafe-db -e POSTGRES_PASSWORD=dev-only-password -v cafe-data:/var/lib/postgresql postgres:18
```

- `-e POSTGRES_PASSWORD=...` is the one setting the `postgres` image requires (lesson 5.4; this is
  a throw-away password for your laptop, lesson 11.3 covers real ones).
- `-v cafe-data:/var/lib/postgresql` mounts the volume at the folder where PostgreSQL 18 keeps its
  data. Everything the database writes there goes into `cafe-data`, not the writable layer.

The folder matters: for version 18 and later, the image's documentation says to mount the volume
at `/var/lib/postgresql`. Older versions (17 and below) used `/var/lib/postgresql/data`. Always
check the image's page for the version you run.

**Step 3. Store some orders.** `psql` is PostgreSQL's own command-line client, and it's inside the
image. Run it in the container with `docker exec` (lesson 3.4):

```bash
docker exec -it cafe-db psql -U postgres
```

At the `postgres=#` prompt, type:

```sql
CREATE TABLE orders (id serial PRIMARY KEY, item text NOT NULL);
INSERT INTO orders (item) VALUES ('latte'), ('scone');
SELECT * FROM orders;
```

The `SELECT` lists the two orders. Type `\q` to leave `psql`.

**Step 4. Throw the container away.**

```bash
docker rm -f cafe-db
```

The container and its writable layer are gone. The volume isn't: `docker volume ls` still shows
`cafe-data`.

**Step 5. Start a new container on the same volume.**

```bash
docker run -d --name cafe-db -e POSTGRES_PASSWORD=dev-only-password -v cafe-data:/var/lib/postgresql postgres:18
docker exec -it cafe-db psql -U postgres -c "SELECT * FROM orders;"
```

Both orders are there. A brand-new container found the data because it lives in the volume.

## Two ways to write a mount

> **Key idea:** `-v` is short; `--mount` is **explicit**, and Docker generally prefers it.

The same mount in both forms:

```bash
docker run -v cafe-data:/var/lib/postgresql postgres:18
docker run --mount type=volume,src=cafe-data,dst=/var/lib/postgresql postgres:18
```

`--mount` spells out the type, the source (`src`) and the destination (`dst`), so it's easier to
read and harder to get wrong; Docker's documentation says that in general `--mount` is preferred.
Both create the volume if it doesn't exist yet. Add `:ro` to `-v`, or `,readonly` to `--mount`, for
a volume the container may only read.

A volume without a name (`-v /var/lib/postgresql`) is an **anonymous** volume: Docker gives it a
random name. It persists too, but it's hard to find again. Give data volumes a name.

When you mount an empty volume over a folder that already has files in the image, Docker first
copies the folder's contents into the volume. So a fresh volume starts with what the image put
there, and from then on holds whatever the container writes.

## Managing volumes

> **Key idea:** volumes have their **own** commands, separate from containers.

| Command | What it does |
|---|---|
| `docker volume ls` | lists volumes |
| `docker volume inspect cafe-data` | shows details, such as where it's stored |
| `docker volume rm cafe-data` | deletes a volume no container uses |
| `docker volume prune` | removes unused volumes (anonymous only, unless `-a`) |

`docker rm` never deletes a named volume, and neither does `docker system prune` unless you ask
(lesson 4.4). Deleting a volume deletes its data for good.

Volumes can also use **volume drivers**, plugins that store the data somewhere other than the host's
disk, for example on network storage. The default driver, `local`, is all the café needs.

## Backing up a volume

> **Key idea:** to back up a volume, mount it into a **helper container** that makes an archive.

A volume is managed by Docker, so the easy way in is another container. Docker's documentation
shows the pattern with `tar`, a standard tool that packs files into one archive. Adapted to the café
(stop the database first so its files aren't changing):

```bash
docker stop cafe-db
docker run --rm -v cafe-data:/data -v "$(pwd)":/backup ubuntu tar cvf /backup/cafe-data.tar /data
docker start cafe-db
```

The helper container mounts the volume at `/data` and your current folder at `/backup` (a bind
mount, lesson 6.3), packs `/data` into `cafe-data.tar` in your folder and removes itself.
In PowerShell, write `${PWD}` instead of `$(pwd)`.

To restore into a new, empty volume, unpack the archive the other way:

```bash
docker run --rm -v cafe-data-restored:/data -v "$(pwd)":/backup ubuntu bash -c "cd /data && tar xvf /backup/cafe-data.tar --strip 1"
```

For a database, PostgreSQL's own tool `pg_dump` makes a more portable backup; a file copy like
this is the general method for any volume.

## Common mistakes

- **Mounting at the wrong folder.** The database writes to its data folder; a volume mounted
  elsewhere stays empty and the data still goes to the writable layer. Check the image's docs.
- **Anonymous volumes for data.** They persist, but with a random name nobody recognises later.
- **Pruning volumes in a hurry.** `docker volume prune -a` deletes every unused named volume,
  including a database you stopped for the weekend.
- **Copying a running database's files.** Stop it first, or use the database's own backup tool.

## Recap

- A volume is persistent storage managed by Docker; it outlives its containers.
- `-v cafe-data:/path` or `--mount type=volume,src=cafe-data,dst=/path` mounts it.
- PostgreSQL 18 keeps its data under `/var/lib/postgresql`; mount the volume there.
- `docker volume ls`, `inspect`, `rm` and `prune` manage volumes; removing a container keeps them.
- Back up a volume by mounting it into a helper container that runs `tar`.

**You now know how to keep the café's orders safe across containers.** Next, lesson 6.3 connects
folders from your own computer into a container with bind mounts.
