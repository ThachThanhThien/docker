---
slug: container-orchestration
title: "Container orchestration"
topic: orchestration
kind: concept
summary: "What one server with Compose can't do, what an orchestrator adds (scheduling, healing, scaling, rollouts), and how Swarm, Kubernetes and managed services compare."
goal: "Explain what container orchestration is for, describe desired state and reconciliation, and compare Swarm, Kubernetes and managed container services."
requires: [compose-deployments, deployment-strategies, infrastructure-as-code]
api: ["desired state", "Swarm", "Kubernetes"]
aliases: [why-orchestration, docker-swarm-vs-kubernetes]
tags: [orchestration, kubernetes, swarm, scaling]
related: [kubernetes, deployment-strategies, infrastructure-as-code]
---
## Why you need it

> **Key idea:** Compose manages containers on **one** machine; orchestration manages them across **many**.

The café's single server and Compose setup from chapter 16 work well. But the chain is growing, and
some questions have no good answer on one server:

- **The server dies at lunchtime.** Every container on it is gone until someone rebuilds it.
- **One server isn't enough at peak times.** Five copies of the API would help, but where do they run,
  and who spreads the requests?
- **A rolling update** (lesson 16.1) needs several instances and something that replaces them one by
  one, checking health as it goes.

A **container orchestrator** runs containers across a group of machines, called a **cluster**, and
takes care of all three.

## What an orchestrator does

> **Key idea:** you describe what **should** run; the orchestrator keeps it that way.

You don't tell an orchestrator "start a container on server 2". You give it a declarative description
(lesson 16.3): "three instances of `cafe-api:1.4.3`, each with 256 MB of memory, reachable under the
name `cafe-api`". That's the **desired state**. The orchestrator then:

- **schedules**: picks machines with enough free resources and starts the containers there;
- **heals**: if a container crashes or a machine disappears, it starts replacements elsewhere, so there
  are three again;
- **scales**: change "three" to "five" and two more start;
- **balances**: gives the instances one stable name and spreads requests across the healthy ones;
- **rolls out**: replaces instances gradually for a new version, and rolls back if it fails.

```sequence
@steps
actor you: You | desired state @neutral
actor orch: Orchestrator | control loop @primary
actor nodes: Machines | in the cluster @amber
you -> orch: 3 instances of cafe-api:1.4.3
= You describe the result, not the steps.
orch -> nodes: start 3 containers where there is room
= Scheduling across the machines.
nodes --> orch: one machine stopped answering
= Now only 2 instances run.
orch -> nodes: start 1 replacement elsewhere
= Self-healing: actual state is brought back to the desired state.
```

That loop, comparing desired and actual state and fixing the difference, is called **reconciliation**,
the same idea as the GitOps agents in lesson 16.3.

## The options

> **Key idea:** **Swarm** is built into Docker; **Kubernetes** is the industry standard.

**Docker Swarm mode.** Docker's documentation: current versions of Docker include Swarm mode for
natively managing a cluster of Docker Engines called a swarm. It's built into Docker Engine, uses
Compose-like files, and is quick to learn. It covers the basics well, but has a much smaller ecosystem
than Kubernetes.

**Kubernetes.** A portable, extensible, open-source platform for managing containerized workloads and
services, in its own documentation's words. It provides automated rollouts and rollbacks,
self-healing, service discovery and load balancing, and horizontal scaling. It's more complex to run,
and it's what most companies and cloud providers standardise on. Lessons 17.2 and 17.3 continue
with it.

**Managed container services.** Cloud providers run the orchestration for you: you hand them an image
and settings, and they keep it running and scale it. Some are managed Kubernetes clusters; others hide
the cluster completely. Less control, much less to operate.

| Option | Good for | Effort |
|---|---|---|
| Compose on one server | small apps, like the café today | low |
| Docker Swarm | a few servers, Docker-only teams | medium |
| Kubernetes | many services, many machines | high |
| Managed service | teams that don't want to run a cluster | low to medium |

## When the café needs it

> **Key idea:** orchestration solves **scale** and **availability** problems; it also costs effort.

The café's honest answer: not yet. One server, Compose, restart policies, health checks and the
deploys from chapter 16 cover a small online shop. Orchestration becomes worth it when the café needs
more than one machine: for traffic, or so that one machine failing doesn't take the shop down. The
café's images, health checks and declarative files are all ready for that day: the same OCI images
(lesson 12.2) run on any of these options.

> **You might think:** every containerized app should run on Kubernetes.
>
> **Actually:** an orchestrator adds a lot to learn and operate. A single server with Compose is a fine
> choice until you need several machines.

## Common mistakes

- **Adopting Kubernetes for one small app.** The cluster can take more work than the app.
- **Treating an orchestrator as a server you log in to.** You change the desired state, not the
  machines.
- **Expecting orchestration to fix a broken app.** It restarts and moves containers; crashes and leaks
  still need fixing (chapter 13).
- **Forgetting state.** Databases need storage that follows them across machines; plan it before
  moving them.

## Recap

- An orchestrator runs containers across a cluster of machines from a declarative desired state.
- It schedules, heals, scales, balances traffic and rolls out new versions.
- Reconciliation keeps comparing desired and actual state and fixes the difference.
- Docker Swarm is built into Docker; Kubernetes is the widely used standard; managed services run it for you.
- One server with Compose is fine until you need several machines.

**You now know what orchestration is and when it's worth it.** Next, lesson 17.2 introduces the pieces
of Kubernetes.
