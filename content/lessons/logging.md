---
slug: logging
title: "Logging"
topic: observability
kind: concept
summary: "Where Docker keeps the café's container logs, why the default never deletes them, how to turn on rotation, and why the API logs one JSON object per line."
goal: "Explain how Docker collects logs, choose and configure a logging driver with rotation, set it in Compose, and write structured JSON log lines."
requires: [logs-and-shells, project-cafe-compose]
api: ["--log-driver", "--log-opt", "logging:"]
aliases: [docker-logs-and-drivers, structured-json-logging]
tags: [logging, observability, json, rotation]
related: [logs-and-shells, metrics, restarting-containers]
---
## Why you need it

> **Key idea:** logs are your **record** of what happened, so they must be kept, and not forever.

Lesson 3.4 read logs with `docker logs`. On the café's server, logs matter more: they're how you find
out why an order failed at 12:43 yesterday. And they come with a trap. A few months after launch, the
server's disk fills up, and the culprit is a single file: the API's log, which Docker has been
appending to since day one.

## How Docker collects logs

> **Key idea:** a container should write logs to **standard output**; Docker does the rest.

Docker's documentation: by default, `docker logs` shows the command's standard output (stdout) and
standard error (stderr). The container's main program just prints, and Docker captures every line.
That's why the café's API uses `console.log` and `console.error`, and why the `nginx` image prints its
access log rather than writing a file (lesson 3.4).

Where the captured lines go is decided by the container's **logging driver**:

- **`json-file`** is Docker's default. Each line is stored in a file on the host, as JSON with the
  time and the stream (stdout or stderr).
- **`local`** stores logs in a more compact format and rotates them by default.
- Other drivers send logs straight to a central system, such as `syslog` or a cloud provider's
  logging service.

`docker logs` works with `json-file` and `local` (and a few others), so the commands from lesson 3.4
keep working.

## Rotation

> **Key idea:** the default `json-file` driver **never** deletes old logs unless you tell it to.

Docker's documentation is explicit: by default, no log-rotation is performed. With `json-file`,
`max-size` defaults to unlimited, so the file grows as long as the container exists. That's the
café's full disk.

**Rotation** means: when the log file reaches a size, start a new one, and keep only the newest few.
Two ways to switch it on:

- **Use the `local` driver.** Docker's documentation recommends it for most situations because it
  performs log-rotation by default.
- **Keep `json-file` and set limits**, here 10 MB per file and at most 3 files:

```bash
docker run -d --log-opt max-size=10m --log-opt max-file=3 nginx
```

For the whole server, set the default in the daemon's configuration file, `daemon.json`:

```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Numbers must be in quotes there. Restart the daemon afterwards. One more catch from the
documentation: existing containers don't use the new logging configuration automatically; it applies
to containers created afterwards. Recreate them (`docker compose up -d --force-recreate`).

## In Compose

> **Key idea:** the `logging:` key sets the driver and options **per service**.

```yaml
# cafe/compose.yaml (each service, added)
  api:
    logging:
      driver: local
      options:
        max-size: "10m"
        max-file: "3"
```

The café sets this on all three services, so the server's disk can never fill with logs again.

## Structured logs

> **Key idea:** one **JSON object** per line makes logs searchable.

A line such as `Order 7 placed: latte` is easy to read and hard to search: which orders failed? how
many lattes after 12:00? Log tools work much better with **structured logs**: one JSON object per line,
with fixed field names.

```javascript
// cafe/api/server.js (added near the top)
function log(level, msg, fields = {}) {
  console.log(JSON.stringify({ time: new Date().toISOString(), level, msg, ...fields }));
}
```

After storing an order, the API calls `log("info", "order placed", { orderId: rows[0].id, item })`,
which prints a line like:

```text
{"time":"2026-11-29T14:06:12.664Z","level":"info","msg":"order placed","orderId":7,"item":"latte"}
```

Still printed to standard output, so Docker collects it as before. But now a log system can filter by
`level`, count by `item` or find every line for `orderId` 7. Never put passwords or full customer
details in log fields: logs are copied to many places.

> **You might think:** Docker cleans up old logs by itself.
>
> **Actually:** with the default `json-file` driver, no rotation is performed. Use the `local`
> driver or set `max-size` and `max-file`.

## Common mistakes

- **Writing logs to a file inside the container.** `docker logs` can't see them, and they fill the
  writable layer. Print to stdout and stderr.
- **No rotation on a server.** The default keeps everything until the disk is full.
- **Changing `daemon.json` and expecting running containers to follow.** Recreate them.
- **Logging secrets.** A password in a log line ends up in every copy of the logs.

## Recap

- Containers print logs to stdout and stderr; the logging driver stores or forwards them.
- `json-file` is the default and doesn't rotate; `local` rotates by default.
- `--log-opt max-size` and `max-file`, `daemon.json` or Compose `logging:` set rotation.
- New logging settings apply only to newly created containers.
- Structured logs, one JSON object per line, make logs searchable.

**You now know how to keep the café's logs useful and under control.** Next, lesson 14.2 adds
numbers: metrics, collected by Prometheus.
