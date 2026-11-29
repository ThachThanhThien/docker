---
slug: namespaces-and-cgroups
title: "Namespaces and cgroups"
topic: under-the-hood
kind: concept
summary: "The two Linux kernel features every container is made of: namespaces, which decide what a process can see, and cgroups, which decide how much it may use."
goal: "Explain how namespaces isolate what a container's processes see and how cgroups limit what they use, and observe both on a running container."
requires: [containers-and-virtual-machines, published-ports, logs-and-shells]
api: ["--pid=host", "docker top", "docker stats"]
aliases: []
tags: [namespaces, cgroups, kernel, isolation]
related: [containers-and-virtual-machines, resource-limits, capabilities-and-read-only]
---
## Why you need it

> **Key idea:** a container is an ordinary process with **two** kinds of kernel walls around it.

Lesson 1.1 called a container "an ordinary process on your computer", run in isolation, and lesson
1.2 said the kernel itself keeps containers apart. This lesson opens that box. Two Linux kernel
features do all the work. Docker's security documentation names them: when you start a container,
Docker creates a set of namespaces and control groups for it. Knowing them explains why a container
sees only its own processes, why its network is separate, and how a memory limit works.

## Namespaces

> **Key idea:** a namespace gives a process its **own view** of one part of the system.

> **Namespace:** a Linux kernel feature that gives a group of processes their own, separate view of
> one kind of system resource, such as the list of processes or the network.

Without namespaces, every process on a Linux computer sees the same list of processes, the same
network interfaces and the same host name. Each kind of namespace splits off one of those views.
The ones you've already met in this course:

| Namespace | The container gets its own | You saw it in |
|---|---|---|
| PID | list of processes, starting at PID 1 | lesson 5.3 |
| network | network interfaces, addresses and ports | chapter 7 |
| UTS | host name | lesson 1.1 |
| IPC | channels processes use to talk to each other | (not needed so far) |
| user | user ids, so root inside can be a normal user outside (only when switched on) | lesson 11.1 |

Together with the container's own files from its image (lesson 4.1), these walls make a process feel
like it has a computer to itself, while the kernel underneath is shared.

Docker's documentation states the result plainly: processes running within a container cannot see,
and even less affect, processes running in another container or on the host.

## Seeing the PID namespace

> **Key idea:** inside a container, the app is **PID 1**; outside, it's just another process.

Run `ps` (list processes) in a small container:

```bash
docker run --rm alpine ps
```

The list has one entry: `ps` itself, as PID 1. There's nothing else in that container's PID
namespace. Now share the host's PID namespace instead:

```bash
docker run --rm --pid=host alpine ps
```

This time the list is long: every process of the host (with Docker Desktop, of its Linux VM). The
container's image and files are the same; only the PID wall is gone. That's why `--pid=host` is a
debugging tool and not something to give an app.

From the outside, Docker shows a running container's processes with their numbers as the host sees
them:

```bash
docker run -d --rm --name cafe-web nginx
docker top cafe-web
```

The nginx processes appear with host PIDs, not 1. Same processes, two views. That's the namespace
at work.

The other namespaces behave the same way. `--network host` (lesson 7.1) removes the network wall the
same way `--pid=host` removes the PID one.

## Control groups

> **Key idea:** a **cgroup** limits and measures what a group of processes may use.

> **Control group (cgroup):** a Linux kernel feature that puts processes in a group and counts and
> limits the resources the group uses: memory, CPU time, disk input/output, number of processes.

Namespaces decide what a container can **see**. Control groups decide how much it can **use**. In
Docker's words, they implement resource accounting and limiting. Every container gets its own
cgroup, which is how Docker:

- **measures** each container's use: the CPU %, memory and PIDS columns of `docker stats` (lesson
  3.4) come from the container's cgroup;
- **limits** it: `--memory` and `--cpus` (lesson 13.2) are written into the cgroup, and the kernel
  enforces them;
- **pauses** it: `docker pause` (lesson 3.2) freezes the whole group at once, using the cgroup freezer.

Without limits, a container may use as much memory and CPU as the host has. One container with a
memory leak can then slow down or starve everything else on the server. Chapter 13 sets limits for
the café's containers.

```sequence
@steps
actor api: node server.js | in the container @amber
actor ns: Namespaces | what it can see @primary
actor cg: cgroup | what it may use @neutral
api -> ns: list all processes
= The PID namespace answers with the container's own processes only.
api -> ns: open a connection
= The network namespace gives it the container's own interfaces and address.
api -> cg: allocate more memory
= The cgroup counts it and, if a limit is set, enforces it.
```

> **You might think:** Docker adds a special isolation layer, a kind of mini hypervisor.
>
> **Actually:** Docker asks the Linux kernel for namespaces and a cgroup and starts your process in
> them. The isolation comes from the kernel itself.

## Common mistakes

- **Using `--pid=host` or `--network host` casually.** Each removes one wall; use them only for a
  reason.
- **Thinking containers are limited by default.** Without `--memory` or `--cpus`, a container can use
  everything the host has.
- **Expecting container PIDs to match host PIDs.** Inside, the app is PID 1; `docker top` shows the
  host's numbers.
- **Counting namespaces as a full security boundary.** They isolate well, but containers share one
  kernel; chapter 11's hardening still matters.

## Recap

- A container is a process in its own namespaces and cgroup, on the shared kernel.
- Namespaces give it its own view: processes (PID), network, host name (UTS), IPC, user ids.
- `--pid=host` and `--network host` remove single walls; useful for debugging only.
- Control groups measure and limit memory, CPU, disk I/O and processes; `docker stats` reads them.
- Without limits, a container may use all of the host's resources.

**You now know what a container really is, as far as the kernel is concerned.** Next, lesson 12.2
looks at the standards and programs that turn an image into such a process.
