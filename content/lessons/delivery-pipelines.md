---
slug: delivery-pipelines
title: "Delivery pipelines"
topic: ci-cd
kind: concept
summary: "How a change to the café's code becomes a running container: DevOps in brief, the stages of an image pipeline, and why an image is built once."
goal: "Describe CI and CD, name the stages of an image pipeline, explain build once, deploy everywhere, and place config outside the image."
requires: [multi-stage-builds, tagging-strategies, image-vulnerabilities]
api: ["CI", "CD", "Twelve-Factor"]
aliases: [devops-pipeline-stages, twelve-factor-containers]
tags: [ci-cd, devops, pipelines, twelve-factor]
related: [github-actions-builds, deployment-strategies, tagging-strategies]
---
## Why you need it

> **Key idea:** every step a person repeats by hand will one day be **skipped** or done wrong.

Today a café developer ships a change like this: run the tests on the laptop (sometimes), build the
image, tag it, push it, log in to the server, pull, restart. Ten steps, done from memory, on whichever
laptop is at hand. One day the tests are skipped; another day the image is built from a branch with
unfinished work. A **delivery pipeline** does those steps automatically, the same way every time.

## DevOps, CI and CD

> **Key idea:** **CI** checks every change; **CD** delivers it.

**DevOps** is a way of working where the people who build software and the people who run it work as
one team, and automate the path between "code written" and "code running" as much as possible. Two
terms describe that path:

- **Continuous integration (CI):** every change is merged often and checked automatically: built and
  tested, so problems show up within minutes, not at release time.
- **Continuous delivery / deployment (CD):** every change that passes is turned into something ready to
  release (delivery), or released automatically (deployment).

The portal's **CI/CD Pipelines** course covers this in depth. This chapter covers the part that's
specific to containers: building, checking and publishing images.

## The stages of an image pipeline

> **Key idea:** a pipeline is a **fixed** list of stages; a failure stops it.

The café's pipeline, run on every push to its Git repository:

| Stage | What happens | Taught in |
|---|---|---|
| Build | build the image's test stage | lesson 9.2 |
| Test | run the tests inside it | lesson 9.2 |
| Scan | check for known vulnerabilities | lesson 11.4 |
| Publish | build the runtime image, tag it, push it | lessons 10.1 and 10.2 |
| Deploy | run the new version on the server | chapter 16 |

```sequence
@steps
actor dev: Developer | git push @neutral
actor ci: Pipeline | build, test, publish @primary
actor reg: ghcr.io | the café's images @amber
dev -> ci: a new commit
= The pipeline starts by itself.
note ci: builds the test stage and runs the tests
= A failing test stops everything here. Nothing broken gets published.
ci -> reg: push cafe-api with its tags
= Version and commit tags, with SBOM and provenance attached.
reg --> dev: deploy this exact image
= Chapter 16 takes it from the registry to the server.
```

Each stage runs only if the one before succeeded. That's the whole point: a failure stops the
pipeline before a broken image reaches anyone.

## Build once, deploy everywhere

> **Key idea:** the image you **tested** is the image you **run**, unchanged.

A rule the café follows strictly: an image is built **once**, by the pipeline, and that very image (by
tag or digest, lesson 10.2) is deployed to the test server and later to the real one. Nobody rebuilds
it for production: a rebuild could pull a newer base image or different dependencies, and then the
tested image is not the one that runs.

The **Twelve-Factor App**, a widely quoted set of principles for building services, states the same
idea as strict separation between the **build**, **release** and **run** stages:

- **build** turns code into something runnable: for the café, the image;
- **release** combines that build with the settings for one place: the image plus that server's
  environment variables and secrets;
- **run** starts it.

## Config outside the image

> **Key idea:** **one** image, different settings per place.

Build once only works if nothing place-specific is baked in. The Twelve-Factor App says the app stores
config in environment variables. The café has done that since lesson 5.4: the port, the database host
and the password file location come from the environment or Compose, never from the image. The same
`cafe-api:1.4.2` runs on a laptop, the test server and the real server; only the settings differ.

Other Twelve-Factor ideas the café's containers already follow:

- **logs as a stream** to standard output (lesson 14.1);
- **disposability**: quick start and a clean shutdown on `SIGTERM` (lesson 5.3);
- **backing services**, such as the database, reached through settings, so they can be swapped.

> **You might think:** rebuilding the image on the server is the same as deploying the tested one.
>
> **Actually:** a rebuild can pick up a newer base image or other dependencies. Deploy the exact
> image the pipeline built and tested, by tag or digest.

## Common mistakes

- **Building on a developer's laptop for production.** Results depend on that laptop. Let the
  pipeline build.
- **Rebuilding per environment.** Build once; vary the settings, not the image.
- **Settings baked into the image.** A different password per server would need a different image.
- **A pipeline that publishes even when tests fail.** Order the stages so a failure stops publishing.

## Recap

- CI builds and tests every change automatically; CD delivers or deploys what passes.
- An image pipeline: build, test, scan, publish, deploy; a failing stage stops it.
- Build an image once and deploy that exact image everywhere.
- Twelve-Factor: separate build, release and run; keep config in the environment.
- The CI/CD Pipelines course covers pipelines beyond images.

**You now know what the café's pipeline must do.** Next, lesson 15.2 builds it with GitHub Actions.
