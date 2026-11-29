---
slug: bind-mounts
title: "Bind mounts"
topic: data
kind: task
summary: "Mount the café's website folder from your computer into nginx so edits show up at once, make it read-only, and keep temporary files in memory with tmpfs."
goal: "Use a bind mount for live editing, choose between -v and --mount, make it read-only, avoid slow Windows paths, and use tmpfs for in-memory files."
requires: [volumes, docker-run]
api: ["-v host:/path", "--mount type=bind", "--tmpfs"]
aliases: [tmpfs-mounts]
tags: [bind-mounts, tmpfs, development, nginx]
related: [volumes, compose-for-development, volume-permission-denied]
---
## Why you need it

> **Key idea:** a bind mount shows **your own** folder inside a container.

A café developer is writing the real website: an `index.html` with the menu and a `style.css`.
Building a new nginx image for every small change would be slow. What they want is nginx serving
the files straight from their project folder, so a save in the editor and a reload in the browser
is all it takes. That is a **bind mount**.

> **Bind mount:** a file or folder on the host mounted into a container. Both see the same files:
> a change on one side is visible on the other at once.

## Try it

**Step 1. A tiny site.** Make a folder `cafe-site` with an `index.html`:

```html
<!-- cafe-site/index.html -->
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8"><title>Corner Café</title></head>
  <body>
    <h1>Corner Café</h1>
    <p>Latte 3.50 · Scone 2.80 · Tea 2.20</p>
  </body>
</html>
```

**Step 2. Serve it with nginx.** In the `cafe-site` folder (on macOS or Linux, or in Git Bash):

```bash
docker run -d --rm --name cafe-web -p 8080:80 -v "$(pwd)":/usr/share/nginx/html:ro nginx
```

In PowerShell, use `${PWD}` for the current folder:

```powershell
docker run -d --rm --name cafe-web -p 8080:80 -v "${PWD}:/usr/share/nginx/html:ro" nginx
```

The `nginx` image serves the files in `/usr/share/nginx/html`. The bind mount puts your folder
there, and `:ro` makes it read-only for the container.

**Step 3. Edit and reload.** Open `http://localhost:8080`: the café's page. Change the tea price
in `index.html`, save, and reload the browser. The new price is there, with no rebuild and no
restart.

**Step 4. Clean up.** `docker stop cafe-web`. Your folder is untouched: it was only connected to
the container, never copied into it.

## How a bind mount behaves

> **Key idea:** a bind mount **covers** what the image had at that path.

- **It hides the image's files.** nginx's default welcome page is still in the image, but while
  your folder is mounted on top, the container can't see it. Docker's documentation: the
  pre-existing files are obscured by the mount. (A volume behaves differently: an empty volume is
  filled from the image first, lesson 6.2.)
- **It's two-way.** Without `:ro`, the container can create, change and delete files in your
  folder. Docker warns that processes in a container can then change the host filesystem. Use
  read-only whenever the container only needs to read.
- **Give the full path.** The commands use `$(pwd)` or `${PWD}`, which your terminal replaces with
  the full path of the current folder.

## -v and --mount

> **Key idea:** `--mount` **refuses** a missing folder; `-v` quietly creates one.

```bash
docker run -v "$(pwd)":/usr/share/nginx/html:ro nginx
docker run --mount type=bind,src="$(pwd)",dst=/usr/share/nginx/html,readonly nginx
```

Both do the same, with one difference that catches people out. If the host path doesn't exist,
`-v` creates it, always as an empty folder, and the container starts with nothing in it. `--mount`
stops with an error that the bind source path does not exist. A typo in the path is therefore
obvious with `--mount` and silent with `-v`.

## Windows and macOS

> **Key idea:** with Docker Desktop, bind-mounted files cross from your computer into the **VM**.

Remember that Docker Desktop runs containers in a Linux VM (lesson 1.2). A bind mount from your
Windows or macOS folder has to be shared into that VM, which makes it slower than a volume.

On Windows with WSL 2, Docker's best-practices page is specific: performance is much higher when
files are bind-mounted from the Linux filesystem. Keep projects you bind-mount inside your WSL
Linux distribution (for example `~/cafe-site` in Ubuntu), not under `C:\` (seen from Linux as
`/mnt/c/...`). Containers also only notice file changes immediately when the files are stored in
the Linux filesystem, which matters for tools that reload on save (lesson 8.5).

## tmpfs mounts

> **Key idea:** a tmpfs mount keeps files in **memory** only.

Sometimes a container needs scratch space that should never touch the disk: temporary files with
personal data, for example. A **tmpfs mount** stores files directly in the host machine's memory.

```bash
docker run -d --rm --name cafe-web -p 8080:80 --tmpfs /tmp nginx
```

What to know about tmpfs:

- **It disappears when the container stops.** Nothing is written to disk, ever.
- **It can't be shared** between containers, unlike volumes and bind mounts.
- **It uses the container's memory**, so it counts against a memory limit (lesson 13.2).
- **It's a Linux feature.** Docker's documentation says it's only available when Docker runs on
  Linux.

The `--mount` form is `--mount type=tmpfs,dst=/tmp`. Lesson 11.2 uses tmpfs to give a read-only
container a small place to write.

> **You might think:** a bind mount copies my folder into the container.
>
> **Actually:** nothing is copied. The container sees your folder itself, so changes go both ways
> instantly, and removing the container leaves your folder exactly as it is.

## Common mistakes

- **Mounting over a folder the app needs.** Mount your site over `/app` of the API image and the
  API's own files are hidden. Mount exactly the folder you mean.
- **A typo with `-v`.** Docker creates an empty folder and the container runs with no files. Use
  `--mount` to get an error instead.
- **Forgetting `:ro`.** The container can delete files in your project.
- **Bind-mounting from `C:\` with WSL 2.** It works, but slowly. Keep the project in the Linux
  filesystem.
- **Using bind mounts in production.** They tie a container to one computer's folders. In
  production, the site goes into the image (lesson 8.6) and data into volumes.

## Recap

- A bind mount shows a host file or folder inside a container; changes appear on both sides.
- It hides whatever the image had at that path.
- `-v` creates a missing host folder silently; `--mount` reports an error.
- Use `:ro` or `readonly` when the container only reads; with WSL 2, keep files in Linux.
- tmpfs mounts keep files in memory only and vanish when the container stops.

**You now know how to work on files live inside a container.** Next, lesson 6.4 fixes a classic
problem with mounts: "permission denied".
