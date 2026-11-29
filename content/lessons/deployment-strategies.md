---
slug: deployment-strategies
title: "Deployment strategies"
topic: deployment
kind: concept
summary: "Four ways to replace a running version (recreate, rolling, blue-green, canary), what each costs, and how health gates and rollbacks keep deploys safe."
goal: "Compare recreate, rolling, blue-green and canary deployments, choose one for a situation, and explain health gates and rollbacks by image tag."
requires: [delivery-pipelines, startup-order-and-health-checks, tagging-strategies]
api: ["recreate", "rolling update", "blue-green"]
aliases: [recreate-vs-rolling-deployment, blue-green-deployments, canary-deployments-health-gates]
tags: [deployment, rollback, blue-green, canary]
related: [compose-deployments, container-orchestration, tagging-strategies]
---
## Why you need it

> **Key idea:** the risky moment is the **switch** from the old version to the new one.

The pipeline from chapter 15 delivers a tested image, `cafe-api:1.4.3`. Now it has to replace
`1.4.2` on the server, ideally without customers noticing, and with a way back if `1.4.3` turns out
to be broken. How you make that switch is a **deployment strategy**. There are four common ones.

## Recreate

> **Key idea:** **stop** the old version, then **start** the new one.

The simplest strategy, and what `docker compose up -d` does when a service's image changes: the old
container is stopped and removed, then a new one is created. Kubernetes's documentation describes its
Recreate strategy the same way: all existing instances are killed before new ones are created.

- **Good:** simple; old and new never run at the same time, which matters if they can't share the
  same database layout.
- **Cost:** a gap while the new version starts, often a few seconds. Requests in that gap fail.

## Rolling update

> **Key idea:** replace instances **one at a time**, so some are always serving.

With several copies (instances) of the API running, a **rolling update** replaces them gradually:
start one new instance, wait until it's healthy, stop one old instance, repeat. Kubernetes uses it as
the default strategy for its Deployments, and by default allows up to a quarter of the instances to be
unavailable, and up to a quarter extra to be started, during the update (chapter 17).

- **Good:** no gap, no extra servers.
- **Cost:** for a while, old and new versions answer requests side by side, so they must be
  compatible. It needs more than one instance, which in practice means an orchestrator.

## Blue-green

> **Key idea:** run the new version **next to** the old one, then switch all traffic at once.

Two complete environments: **blue** runs the current version, **green** gets the new one. While green
starts and is tested, blue serves everyone. Then the traffic switch (for the café, nginx's upstream,
lesson 16.2) points to green. Blue stays running, unchanged.

```sequence
@steps
actor nginx: nginx | traffic switch @neutral
actor blue: api-blue | 1.4.2 @primary
actor green: api-green | 1.4.3 @amber
nginx -> blue: all requests
= Customers use 1.4.2 while green starts and is checked.
note green: starts, passes its health check
= The health gate: green must be healthy before anything changes.
nginx -> green: all requests, after the switch
= One reload of nginx's configuration. Blue keeps running.
note blue: still running, ready for a rollback
= If 1.4.3 misbehaves, switch back in seconds.
```

- **Good:** no gap, instant rollback (switch back), the new version can be checked before customers
  see it.
- **Cost:** two copies running during the deploy; both versions must work with the same database.

## Canary

> **Key idea:** send a **small share** of traffic to the new version first.

A **canary** deployment routes only a small fraction of traffic to the new version, for example one
request in ten. If error rates and response times (lesson 14.2) stay normal, the share grows until the
new version takes everything; if not, the canary is removed and only a few customers were affected.
The name comes from canaries once taken into coal mines as an early warning.

With nginx, a weighted upstream does the split: `server api-blue:3000 weight=9;` and
`server api-green:3000 weight=1;` send about one request in ten to green.

- **Good:** real traffic tests the new version with a small blast radius.
- **Cost:** needs good metrics to judge the canary, and both versions run side by side for longer.

## Health gates and rollbacks

> **Key idea:** never switch to a version that hasn't **proved** it's healthy, and always know the way back.

Two rules make every strategy safer:

- **Health gate:** the new version must pass its health check (lesson 8.3) before it gets traffic.
  `docker compose up --wait` and Kubernetes's rollouts both wait for this.
- **Rollback by tag:** because every release has an exact version tag (lesson 10.2), going back means
  deploying the previous tag, `1.4.2`, not rebuilding anything. Keep that tag in the registry.

| Strategy | Gap | Rollback | Extra resources |
|---|---|---|---|
| Recreate | short | redeploy old tag | none |
| Rolling | none | roll back | a few extra instances |
| Blue-green | none | switch back | a full second copy |
| Canary | none | remove canary | a few instances |

> **You might think:** a deploy is done when the new container is running.
>
> **Actually:** it's done when the new version is healthy, serving real traffic without errors, and
> you still know which tag to go back to.

## Common mistakes

- **Deploying without a way back.** Keep the previous version's tag and know the rollback command.
- **Switching before the health check passes.** Customers get errors from a version that isn't ready.
- **Database changes that break the old version.** With rolling, blue-green and canary, both versions
  run at once; change the database in steps that both can handle.
- **Canary without metrics.** If nobody can see the error rate, the canary tells you nothing.

## Recap

- Recreate: stop old, start new; simple, with a short gap.
- Rolling: replace instances one by one; Kubernetes's default.
- Blue-green: start the new version beside the old one, switch all traffic, keep the old for rollback.
- Canary: give the new version a small share of traffic first.
- Health gates and version tags make every strategy safe to roll forward and back.

**You now know the ways to switch the café to a new version.** Next, lesson 16.2 does it on the café's
server with Compose and nginx.
