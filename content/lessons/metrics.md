---
slug: metrics
title: "Metrics"
topic: observability
kind: task
summary: "Logs, metrics and traces in plain words, a /metrics endpoint for the café's API with the Prometheus client, and Prometheus in the Compose file collecting it."
goal: "Tell logs, metrics and traces apart, expose metrics from a Node.js API, and run Prometheus in Compose to scrape them over the project network."
requires: [logging, project-cafe-compose, resource-limits]
api: ["/metrics", "prom/prometheus", "scrape_configs"]
aliases: [three-pillars-observability, prometheus-metrics-scraping]
tags: [metrics, prometheus, observability, monitoring]
related: [logging, restarting-containers, deployment-strategies]
---
## Why you need it

> **Key idea:** logs tell you **what** happened; metrics tell you **how much** and **how often**.

Lesson 13.3 found a memory leak by watching `docker stats` by hand. The café wants to see such things
on a graph, for every hour of every day, without anyone watching a terminal: orders per minute, memory
of the API, error rates. That's what **metrics** are for.

## Logs, metrics and traces

> **Key idea:** **observability** rests on three kinds of data, each answering different questions.

The industry's common description, used by the OpenTelemetry project too, names three kinds of
telemetry data: logs, metrics and traces.

| Kind | What it is | Café example |
|---|---|---|
| Logs | one record per event | order 7 placed: latte |
| Metrics | numbers measured over time | 42 orders in the last minute |
| Traces | one request's path through services | web, then api, then db, with timings |

- **Logs** (lesson 14.1) are detailed but bulky: good for "what exactly happened to order 7?".
- **Metrics** are small numbers sampled regularly: good for graphs, trends and alerts ("memory has
  grown for six hours").
- **Traces** follow one request across services: good for "why was this request slow?". They need
  more setup; OpenTelemetry is the common standard for them, and this course stops at metrics.

## Prometheus

> **Key idea:** Prometheus **pulls** metrics from your services over HTTP.

**Prometheus** is a widely used open-source monitoring system. It collects and stores metrics as time
series: values with a timestamp. Its documentation describes the model: collection happens via a pull
model over HTTP. Every few seconds, Prometheus **scrapes** each **target**: it requests the target's
metrics endpoint, usually `/metrics`, and stores the numbers.

For the café that means: the API offers `/metrics`, and a Prometheus container on the same network
scrapes it.

## Try it

**Step 1. Add the Prometheus client to the API.** The Node.js client is published as
`@prometheus-io/client` (it replaced the older `prom-client` package). As in lesson 8.6, install it
with a throw-away container, in `cafe/api`:

```bash
docker run --rm -v "$(pwd)":/app -w /app node:26-slim npm install @prometheus-io/client
```

**Step 2. Count orders and expose `/metrics`.** In `server.js`:

```javascript
// cafe/api/server.js (added near the top)
const client = require("@prometheus-io/client");

client.collectDefaultMetrics();
const ordersPlaced = new client.Counter({
  name: "cafe_orders_placed_total",
  help: "Orders stored by the API",
});
```

`collectDefaultMetrics()` adds standard numbers about the Node.js process: memory, CPU time, event
loop delay. The **counter** is the café's own metric: a number that only goes up. In the `POST
/orders` route, after the insert, add `ordersPlaced.inc();`. Then a new route:

```javascript
// cafe/api/server.js (new route, inside the request handler)
    if (req.method === "GET" && req.url === "/metrics") {
      res.writeHead(200, { "content-type": client.register.contentType });
      return res.end(await client.register.metrics());
    }
```

`register.metrics()` returns every metric in Prometheus's text format. After one order, part of it
reads:

```text
# HELP cafe_orders_placed_total Orders stored by the API
# TYPE cafe_orders_placed_total counter
cafe_orders_placed_total 1
```

**Step 3. Configure Prometheus.** Create `cafe/prometheus.yml`:

```yaml
# cafe/prometheus.yml
scrape_configs:
  - job_name: cafe-api
    scrape_interval: 15s
    static_configs:
      - targets: ["api:3000"]
```

The target is the service name and container port (lesson 8.2), not a published port.

**Step 4. Add Prometheus to the Compose file.**

```yaml
# cafe/compose.yaml (new service)
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "127.0.0.1:9090:9090"
    networks: [front]
    restart: unless-stopped
```

It joins `front`, where the API is; its own web page is published only to the server itself. (Pin a
version tag from the image's Docker Hub page, lesson 4.2; and give its data a volume if the history
must survive a re-creation.)

**Step 5. Look at it.** `docker compose up -d --build`, place a few orders, then open
`http://localhost:9090`. Enter `cafe_orders_placed_total` and look at the graph, or
`nodejs_heap_size_used_bytes` for the API's memory. The **Status** menu lists the scrape targets
and whether `api:3000` is up.

## What to watch

> **Key idea:** a few well-chosen numbers beat **hundreds** nobody looks at.

The café starts with:

- **orders per minute**: from `cafe_orders_placed_total`; a sudden drop at lunchtime means trouble;
- **API memory**: steadily rising means a leak (lesson 13.3);
- **errors**: a second counter for answers with status 500;
- **scrape health**: whether Prometheus can reach the API at all.

Prometheus can also send **alerts** when a rule is broken, and tools like Grafana draw dashboards from
its data. Docker's daemon itself can expose metrics to Prometheus too (`metrics-addr` in
`daemon.json`), for numbers about Docker rather than the app.

> **You might think:** with good logs, metrics are unnecessary.
>
> **Actually:** logs describe single events. Trends such as "memory up 5% every hour" or "orders down
> by half" only show when you measure the same numbers over time.

## Common mistakes

- **Publishing `/metrics` to the internet.** nginx forwards `/api/` to the API, which now includes
  `/api/metrics`. Block it in nginx (`location /api/metrics { return 404; }`) or serve metrics on a
  separate internal port.
- **Using the published port as the target.** Prometheus is on the project network: `api:3000`.
- **A counter that goes down.** Counters only increase; use a **gauge** for values that rise and fall.
- **Too many labels.** One label value per customer creates thousands of series. Keep labels few.

## Recap

- Logs record events, metrics measure numbers over time, traces follow one request.
- Prometheus pulls metrics over HTTP by scraping each target's `/metrics` endpoint.
- `@prometheus-io/client` exposes Node.js metrics and custom counters with `register.metrics()`.
- In Compose, Prometheus scrapes services by name and container port.
- Watch a few key numbers: orders, memory, errors, scrape health.

**You now know how to see the café's health on a graph.** That ends chapter 14. Next, chapter 15
builds and publishes the café's images automatically, starting with lesson 15.1.
