---
slug: containers-and-virtual-machines
title: "Containers and virtual machines"
topic: containers
kind: concept
summary: "How a container differs from a virtual machine (a VM brings a whole operating system, containers share the kernel) and why Docker Desktop runs a Linux VM."
goal: "Explain what a kernel is, how containers and virtual machines differ, when each fits, and why Docker Desktop runs a Linux VM."
requires: [containers]
aliases: [containers-vs-vms]
tags: [containers, virtual-machines, kernel, docker-desktop]
related: [containers, docker-engine-and-desktop, namespaces-and-cgroups]
---
## Why you need it

> **Key idea:** containers are not the **first** way to isolate an app.

Long before containers, companies already ran apps in isolation, using **virtual machines**
(VMs). The café's hosting company offers both: a small VM for a monthly fee, or a place to run
containers. Many people also describe a container as "a lightweight VM", which is close enough to
be confusing.

To choose well, and to understand what Docker does on your own laptop, you need to know what each
one really is. That starts with one word: the kernel.

## The kernel

> **Key idea:** the kernel is the **core** of an operating system that talks to the hardware.

> **Kernel:** the central part of an operating system. It starts programs, gives them memory and
> processor time, and handles the disk and the network for them.

An operating system such as Linux, Windows or macOS is a kernel plus many tools around it. Every
program you run, from a browser to the café's API, asks the kernel whenever it wants to read a
file, open a network connection or use memory. Programs never touch the hardware directly.

Keep this picture in mind: **programs on top, the kernel below them, the hardware at the bottom**.
Containers and VMs differ in where they draw their walls.

## Virtual machines

> **Key idea:** a virtual machine **pretends** to be a whole computer.

> **Virtual machine (VM):** a computer simulated in software. It has its own virtual processor,
> memory and disk, and it boots its own complete operating system, kernel included.

A program called a **hypervisor** runs the VMs and shares the real hardware between them. Inside
each VM is a full operating system, which boots just like on a real computer, and then the app.

For the café, a VM for the order API would hold: a whole Linux system with its own kernel, Node.js,
and the API. A second VM for the database would hold *another* whole Linux system. Each one needs
memory for its operating system before the app even starts, and each one has to boot.

The wall is very strong: one VM can't see another VM's programs, files or kernel at all.

## Containers

> **Key idea:** containers **share** the computer's kernel; they don't boot their own.

A container brings the app's files, libraries and settings, but **no kernel**. Every container on
a machine shares that machine's kernel. There is no operating system to boot: starting a container
is starting a program, so it starts in about a second.

The wall is drawn differently. The kernel itself keeps each container's programs apart: they get
their own files, their own list of processes and their own network, and can be limited in memory
and processor time. Chapter 12 shows the kernel features that do this.

```sequence
@steps
actor app: Café API | the program @amber
actor box: Container | its own files and view @primary
actor kernel: Host kernel | shared by all containers @neutral
app -> box: open /app/server.js
= The program asks for a file. It can only see the files inside its own container.
box -> kernel: read the file
= The request goes to the computer's own kernel. There is no second kernel in between.
kernel --> app: the file's contents
= The kernel answers directly, as it would for any program.
```

## Side by side

> **Key idea:** a VM is a whole **computer**; a container is an isolated **program**.

| | Virtual machine | Container |
|---|---|---|
| Brings its own kernel | yes, a complete operating system | no, shares the host's kernel |
| Starting | boots an operating system | starts a program, in about a second |
| Size | the app plus a whole system | the app plus what it needs |
| Isolation | separate virtual hardware | separation by the shared kernel |

Neither one is simply better:

- **Containers fit** when you want to run many small apps on one machine, start and stop them
  quickly, and ship the same package everywhere. That is the café's situation.
- **VMs fit** when you need a different operating system or kernel, or the strongest possible
  separation, for example between two customers' systems on one server.
- **They are often combined.** The café's server in the cloud is itself very likely a VM, and the
  café runs its containers inside it.

> **You might think:** a container is just a small, fast virtual machine.
>
> **Actually:** a container has no virtual hardware and no kernel of its own. It is a normal
> program that the host's kernel keeps separate from the others.

## Linux containers on Windows and macOS

> **Key idea:** Linux containers need a **Linux** kernel, so Docker Desktop runs one in a small VM.

Sharing the kernel has a consequence. The café's API image is built on Linux, so its programs
expect a Linux kernel. On a Linux computer, that's simply the computer's own kernel.

Windows and macOS have different kernels. So **Docker Desktop**, the version of Docker for
Windows and macOS, starts a small Linux VM in the background and runs your Linux containers inside
it. You don't manage that VM yourself; Docker Desktop does. On Windows it normally uses **WSL 2**
(Windows Subsystem for Linux), a feature of Windows that runs a real Linux kernel.

This is why lesson 1.1's promise holds on every laptop: whatever system a developer uses, the
café's containers always run on a Linux kernel.

There are also **Windows containers**, which run Windows programs on a Windows kernel. They need
Windows Pro or Enterprise (Home and Education can only run Linux containers), and the café doesn't
use them. This course uses Linux containers throughout.

## Common mistakes

- **Expecting a Linux image to run on a Windows kernel.** Without the Linux VM, a Linux container
  can't run on Windows. Docker Desktop handles this for you; a Windows server without it won't.
- **Choosing VMs "because they are safer" for every app.** VMs do separate more strongly, but
  containers are the usual choice for apps like the café's. Track 3 shows how to harden them.
- **Thinking containers make the server unnecessary.** Containers still run on a computer, real or
  virtual. They change how you package and run apps, not where they run.

## Recap

- The kernel is the core of an operating system; programs ask it for files, memory and network.
- A virtual machine simulates a whole computer and boots its own operating system and kernel.
- A container brings the app's files but shares the host's kernel, so it starts in about a second.
- VMs separate more strongly; containers are lighter and faster. The two are often combined.
- Docker Desktop runs Linux containers inside a small Linux VM on Windows and macOS.

**You now know how a container differs from a virtual machine.** Next, lesson 2.1 looks at the
parts Docker itself is made of.
