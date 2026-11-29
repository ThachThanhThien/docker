---
slug: containers
title: "Containers"
topic: containers
kind: concept
summary: "Why the café's app runs on one computer and fails on another, and how a container packs an app with everything it needs so it runs the same way everywhere."
goal: "Explain what problem containers solve, what a container is, and how an image and a container relate."
requires: []
aliases: [what-is-a-container]
tags: [containers, images, portability]
related: [containers-and-virtual-machines, docker-engine-and-desktop, images-and-layers]
---
## Why you need it

> **Key idea:** an app needs more than its own code to **run**.

Corner Café takes orders online. Its ordering app has three parts: a website, an order API that
the website calls, and a database that stores the orders. A developer wrote the API on their
laptop, and there it works.

Then the trouble starts:

- **A new developer joins.** They install Node.js, but a newer version, and one part of the API
  behaves differently. Setting up the database takes them a whole afternoon.
- **The café rents a server.** It runs a different operating system, with an older Node.js. The
  API starts, then crashes on the first order.
- **A fix goes out.** Someone changed a setting on their own laptop months ago and forgot. On the
  server, that setting is missing.

Every one of these is the same problem: the app depends on things **around** it (a language
version, libraries, settings, other programs) and those things are different on each computer.
"It works on my machine" is the famous sentence that comes out of it.

This course uses Docker to solve that problem for the café, step by step. This first lesson
explains the idea Docker is built on: the container.

## Containers

> **Key idea:** a container is an app **packed** together with everything it needs to run.

> **Container:** a running app, together with its own files, settings and libraries, kept
> separate from the rest of the computer.

Think of the café's order API in a container. Inside are the API's code, the exact Node.js version
it was written for, the libraries it uses and its settings. Outside the container, the computer
only needs Docker. The container brings everything else with it.

Docker's own guide describes a container in a way worth remembering: it is "an ordinary process
on your computer", run in isolation. A **process** is simply a program that is running. So a
container is not a special kind of machine: it is the café's program, running like any other, but
with walls around it. Inside those walls the program gets:

- **its own files**, so it can't see or change the files of other programs, and they can't see its
  files;
- **its own view of the computer**: its own list of running programs, its own network connection
  and its own name;
- **limits if you want them**, such as how much memory and processor time it may use.

Because the container carries its own files and settings, it runs the same way on every machine
that has Docker: the developer's laptop, the new developer's laptop and the café's server.

## Images

> **Key idea:** an image is the **recipe**, a container is the dish made from it.

The package you move from computer to computer is not the running container. It is an **image**.

> **Image:** a read-only package that holds an app's files and settings. Docker starts containers
> from images.

The café's kitchen is a good picture of it. A recipe is written once and never changes while
you cook. From one recipe you can make many plates, and each plate is its own: if one customer
adds salt, the other plates stay as they were. In the same way:

- The café builds **one image** of its order API.
- From that image it can start **many containers**: one on the developer's laptop, two on the
  server during the lunch rush.
- Each container is separate. What one container changes stays in that container; the image stays
  as it was.

Images are shared through a **registry**, an online store for images. **Docker Hub** is Docker's
public registry and the default one: when you ask Docker for `nginx` or `node`, that's where it
looks. Chapter 4 explains images and registries in detail, and chapter 5 shows how to build the
café's own image.

> **You might think:** a container is a copy of the whole computer, like a backup.
>
> **Actually:** a container holds only the app and what the app needs. It doesn't hold an operating
> system to boot, so it is much smaller than a full computer, and it starts in about a second.
> Lesson 1.2 compares it with a virtual machine, which *is* a whole computer in software.

## What containers change for the café

> **Key idea:** with containers, the café **ships** the app and its surroundings together.

Back to the three problems from the start of the lesson:

| Problem | With containers |
|---|---|
| New developer, other Node.js version | Node.js comes inside the image; their own version doesn't matter |
| Server with a different system | The server only needs Docker; the image brings the rest |
| A setting forgotten on a laptop | Settings are written down in the image's recipe, not in someone's head |

Containers don't remove every difference: the server still has its own memory, network and
data. But the part that used to break, the app's surroundings, now travels with the app.

They also help in a way the café will notice later. A container starts quickly and never changes
its image. So the café can start a second copy of the API at lunchtime, or throw a broken container
away and start a fresh one in seconds. Track 3 builds on that.

## Docker

> **Key idea:** Docker is the **tool** that builds images and runs containers.

Containers are an idea; Docker is the most widely used tool that puts the idea into practice. With
Docker you:

1. **build** an image from a recipe file (chapter 5),
2. **share** it through a registry such as Docker Hub (chapter 10),
3. **run** it as one or more containers, on any computer with Docker (chapter 3).

Chapter 2 shows the parts Docker is made of and how to install it.

## Common mistakes

- **Calling an image a container.** The image is the package; a container is one running copy
  of it. You can have one image and five containers.
- **Expecting a container to keep the café's orders forever.** A container's own files are
  thrown away when the container is removed (lesson 4.1). Data that must last goes somewhere else
  (chapter 6).
- **Thinking Docker replaces the operating system.** The computer still needs its own system to
  run Docker; containers run on top of it.

## Recap

- An app depends on its surroundings: language versions, libraries, settings, other programs.
- A container is an app running in isolation, with its own files and settings.
- An image is the read-only package a container starts from; one image, many containers.
- Registries such as Docker Hub store and share images.
- Docker builds images, shares them and runs containers.

**You now know what a container is and why the café wants one.** Next, lesson 1.2 compares
containers with virtual machines, the older way to get the same isolation.
