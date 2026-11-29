---
slug: image-registries
title: "Image registries"
topic: registries
kind: task
summary: "Share the café's image: tag it for a registry, push it, pull it elsewhere, practise with a local registry, and log in to Docker Hub and ghcr.io safely."
goal: "Name an image for a registry, push and pull it, run a local registry for practice, and log in to Docker Hub or ghcr.io without exposing your credentials."
requires: [tags-and-digests, multi-stage-builds]
api: ["docker tag", "docker push", "docker login"]
aliases: [private-registries-auth, github-container-registry]
tags: [registries, push, ghcr, docker-hub]
related: [tagging-strategies, github-actions-builds, tags-and-digests]
---
## Why you need it

> **Key idea:** an image on your laptop is useless to the **server** until it's in a registry.

The café's API image exists only in the developer's local image store. The server needs it, and so
do the other developers. Copying files around isn't the answer: images are shared through
**registries** (lesson 4.3). You **push** an image to a registry and others **pull** it from there.

## The name says where it goes

> **Key idea:** the **registry** part of an image's name decides where a push goes.

Remember from lesson 4.2 that a full image name starts with the registry's address, then the
namespace, the repository and the tag. `docker push` sends an image to the registry its name points
to:

| Image name | Pushed to |
|---|---|
| `cafe-api:1.1` | nowhere: Docker Hub's `library` namespace is only for official images |
| `corner-cafe/cafe-api:1.1` | Docker Hub, account or organisation `corner-cafe` |
| `ghcr.io/corner-cafe/cafe-api:1.1` | GitHub's container registry |
| `localhost:5000/cafe-api:1.1` | a registry on your own computer |

So before pushing, you give the image a name that includes where it goes. `docker tag` adds a name
to an existing image; it doesn't copy anything:

```bash
docker tag cafe-api:1.1 localhost:5000/cafe-api:1.1
```

Both names now point to the same image (same id in `docker image ls`).

## Try it

> **Key idea:** a registry is just a **program**, and you can run one in a container.

Docker's registry server is maintained as an open-source project called **Distribution**, with
the image `registry`. Its documentation shows how to run one locally, which is the safest place to
practise:

**Step 1. Start a registry.**

```bash
docker run -d -p 5000:5000 --name registry registry:3
```

**Step 2. Tag and push the café's image.**

```bash
docker tag cafe-api:1.1 localhost:5000/cafe-api:1.1
docker push localhost:5000/cafe-api:1.1
```

Docker uploads the image's layers. Layers the registry already has are skipped, so the next push
of a new version only sends what changed (lesson 4.1).

**Step 3. Pull it back.** Remove the local copies, then pull from the registry:

```bash
docker image rm cafe-api:1.1 localhost:5000/cafe-api:1.1
docker pull localhost:5000/cafe-api:1.1
```

That's exactly what the café's server will do with a real registry.

**Step 4. Clean up.** `docker container stop registry && docker container rm -v registry` removes
the registry and its storage.

## Docker Hub

> **Key idea:** `docker login` gives Docker the **credentials** to push and to pull private images.

To push to Docker Hub you need a free Docker account, then:

```bash
docker login
docker tag cafe-api:1.1 corner-cafe/cafe-api:1.1
docker push corner-cafe/cafe-api:1.1
```

By default, `docker login` signs in to Docker Hub with a **device code**: it shows a code and a web
address, and you confirm the sign-in in your browser, so you never type your password into the
terminal. Repositories on Docker Hub can be public or private; a private one needs a login to pull.

## GitHub's container registry

> **Key idea:** **ghcr.io** stores images next to the café's code on GitHub.

The café keeps its code on GitHub, so it publishes images to GitHub's registry, `ghcr.io`. Names
follow the pattern `ghcr.io/NAMESPACE/IMAGE_NAME:TAG`, where the namespace is your GitHub account or
organisation.

From a terminal, GitHub's documentation says to log in with a **personal access token (classic)**
rather than your password. The token needs the scope `write:packages` to push, or `read:packages`
to pull. Pass it on standard input so it never appears in your shell's history:

```bash
echo $CR_PAT | docker login ghcr.io -u USERNAME --password-stdin
docker push ghcr.io/corner-cafe/cafe-api:1.1
```

`CR_PAT` is an environment variable holding the token, and `USERNAME` your GitHub user name. When
you first publish a package, its visibility is **private**; you can change it on GitHub. From
GitHub Actions, workflows use the built-in `GITHUB_TOKEN` instead of a personal token (lesson 15.2).

## Where credentials are stored

> **Key idea:** without a **credential helper**, passwords are stored only base64-encoded.

After `docker login`, Docker remembers the credentials. Docker's reference warns: without a
credential store, Docker stores credentials in its `config.json` file in base64 encoding, which is
an encoding, not encryption, and less secure than a credential store. Configure a **credential
helper**, a small program that keeps the credentials in a proper secret store such as your
system's keychain, especially on a server. `docker logout` removes stored credentials.

> **You might think:** `docker push cafe-api:1.1` uploads the image to Docker Hub.
>
> **Actually:** the name needs your namespace (or another registry's host) first. Add it with
> `docker tag`, then push that name.

## Common mistakes

- **Pushing a name without a namespace.** Tag it as `account/cafe-api` or `ghcr.io/...` first.
- **Typing a password or token on the command line.** Use the device code flow, or
  `--password-stdin`.
- **A token with too many scopes.** For pulling, `read:packages` is enough.
- **Forgetting that new GHCR packages are private.** The server needs a login to pull, or make the
  package public.
- **Credentials in plain `config.json` on a server.** Set up a credential helper.

## Recap

- The registry part of an image's name decides where `docker push` sends it.
- `docker tag` adds a name to an image; `docker push` uploads only the layers the registry lacks.
- The `registry:3` image runs a registry locally for practice.
- `docker login` signs in; for ghcr.io use a personal access token (classic) with `--password-stdin`.
- Without a credential store, logins sit in `config.json` only base64-encoded.

**You now know how to get the café's images from a laptop to a server.** Next, lesson 10.2 decides
what to call each version.
