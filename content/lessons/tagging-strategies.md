---
slug: tagging-strategies
title: "Tagging strategies"
topic: registries
kind: concept
summary: "How the café names each version of its images: version numbers, commit tags, what latest is good for, deploying by digest, and keeping a registry tidy."
goal: "Choose tags that say exactly what's inside an image, tag one build several ways, deploy by version or digest, and clean up old images in a registry."
requires: [image-registries, tags-and-digests]
api: ["docker tag", "1.2.3", "@sha256:"]
aliases: [image-retention-and-cleanup]
tags: [tags, versioning, digests, registries]
related: [image-registries, github-actions-builds, deployment-strategies]
---
## Why you need it

> **Key idea:** a tag should tell you **exactly** which code is inside.

Friday afternoon, the café's site breaks. The server runs `cafe-api:latest`. Which version is that?
Which change broke it? What do you roll back to? With only `latest`, nobody can say. A good
**tagging strategy** answers all three questions from the tag alone.

## What a tag can say

> **Key idea:** tags are **labels**; one image can carry several.

Lesson 4.2 showed that tags are movable labels and one image can have many. The café uses that on
purpose: every build gets a few tags, each answering a different question.

| Tag style | Example | Answers |
|---|---|---|
| Exact version | 1.4.2 | which release is this? |
| Shorter version | 1.4, 1 | the newest 1.4.x or 1.x? |
| Commit | sha-3f9c2e1 | which exact code was built? |
| Moving name | latest, main | the newest build of this line? |

**Versions** usually follow **semantic versioning**: `MAJOR.MINOR.PATCH`, where a new major
version means breaking changes, a new minor version new features, and a new patch version fixes.
`1.4.2` never moves; `1.4` and `1` move forward with new releases, exactly like `node:26-slim` does.

A **commit tag** is made from the Git commit the image was built from. It ties the image to the
exact code, which is invaluable when something breaks: look the commit up and you see every change.

## Tagging one build several ways

> **Key idea:** **one** image, several names, all pushed together.

When the café releases version 1.4.2 from commit `3f9c2e1`, it builds once and adds every tag:

```bash
docker build -t ghcr.io/corner-cafe/cafe-api:1.4.2 .
docker tag ghcr.io/corner-cafe/cafe-api:1.4.2 ghcr.io/corner-cafe/cafe-api:1.4
docker tag ghcr.io/corner-cafe/cafe-api:1.4.2 ghcr.io/corner-cafe/cafe-api:sha-3f9c2e1
docker push --all-tags ghcr.io/corner-cafe/cafe-api
```

`docker push --all-tags` pushes every tag of that repository in one go. Since all tags point to the
same image, the layers are uploaded only once.

In practice the café doesn't type this: its build pipeline creates the tags from the Git version and
commit automatically, with Docker's `metadata-action` (lesson 15.2), which supports exactly these
styles (semantic version, commit SHA, branch names).

## What latest is good for

> **Key idea:** `latest` is **convenient** for people and **dangerous** for deployments.

`latest` is just the default tag (lesson 4.2). It's fine for "give me something recent to try". It's
wrong for anything that must be repeatable:

- It doesn't say which version you have.
- It moves: the server that pulls `latest` tomorrow may get different code than the one that pulled
  it today, even with no deploy planned.
- Rolling back to "the previous latest" is impossible: the old one has no name any more.

The café's rule: **deploy exact versions** (`1.4.2`), never `latest`.

## Deploying by digest

> **Key idea:** a **digest** is the only reference that can never point elsewhere.

Even `1.4.2` is a tag, and tags are mutable: someone could push a different image under the same
tag by mistake. A digest can't move (lesson 4.2). For the strictest deployments, the café records
the digest the pipeline printed when it pushed, and deploys that:

```text
ghcr.io/corner-cafe/cafe-api@sha256:<digest>
```

You can also combine both, `cafe-api:1.4.2@sha256:<digest>`: the tag is for people to read, and when
a digest is given, it's what Docker uses. Docker's best practices show the same form for base images:
pinning the image version to a specific digest.

## Keeping a registry tidy

> **Key idea:** every push **stays** in the registry until someone deletes it.

A pipeline that pushes on every commit fills a registry fast. Registries let you delete old tags and
image versions: on Docker Hub in the repository's settings, on GitHub in the package's settings.
Rules the café follows:

- **Keep every released version** (`1.x.y`); they are what you roll back to.
- **Delete old commit and branch builds** after a few weeks, unless they're released versions.
- **Never delete a version something still runs.** Check before cleaning up.

> **You might think:** pushing `1.4.2` again with fixed code is a harmless correction.
>
> **Actually:** anyone who already pulled `1.4.2` has the old image under the same name. Release a
> fix as `1.4.3` and never reuse a version tag.

## Common mistakes

- **Deploying `latest`.** You can't tell what runs or roll back reliably. Deploy versions.
- **Reusing a version tag.** Two different images with one name. Bump the version instead.
- **Only commit tags.** Exact, but hard for people to read. Add a version for releases.
- **Deleting the version that's running.** The next restart can't pull it.

## Recap

- Give each build several tags: an exact version, shorter versions, and a commit tag.
- Semantic versioning: `MAJOR.MINOR.PATCH`; exact versions never move, shorter ones do.
- `docker push --all-tags` pushes every tag of a repository at once.
- Deploy exact versions or digests, never `latest`.
- Delete old non-release builds from the registry, but keep every released version.

**You now know how to name the café's images so you always know what runs.** That ends Track 2.
Track 3 starts with chapter 11: making the café's containers secure.
