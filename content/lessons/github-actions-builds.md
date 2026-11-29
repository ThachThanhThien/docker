---
slug: github-actions-builds
title: "Image builds in GitHub Actions"
topic: ci-cd
kind: task
summary: "A GitHub Actions workflow that tests the café's API, tags the image with metadata-action, and pushes it to ghcr.io for two platforms, with a build cache."
goal: "Write a workflow that runs the test stage, logs in with GITHUB_TOKEN, generates tags, and builds and pushes a cached multi-platform image to ghcr.io."
requires: [delivery-pipelines, image-registries, multi-platform-images]
api: ["docker/build-push-action", "docker/metadata-action", "GITHUB_TOKEN"]
aliases: [github-actions-docker-build, github-actions-cache, pushing-to-ghcr-actions]
tags: [ci-cd, github-actions, ghcr, buildx]
related: [delivery-pipelines, tagging-strategies, compose-deployments]
---
## Why you need it

> **Key idea:** a **workflow** file makes GitHub run the café's pipeline on every push.

The café's code lives on GitHub, so **GitHub Actions**, GitHub's built-in automation, is the natural
place for its pipeline (lesson 15.1). A workflow is a YAML file in the repository, under
`.github/workflows/`. GitHub reads it and, when the trigger happens, runs its steps on a fresh
virtual machine called a **runner**. Docker maintains a set of actions, ready-made steps, for logging
in, building and pushing images. This lesson puts them together.

## Try it

**Step 1. When the workflow runs.** Create `.github/workflows/image.yml` in the café's repository:

```yaml
# .github/workflows/image.yml (part 1 of 3)
name: cafe-api image

on:
  push:
    branches: [main]
    tags: ["v*"]
  schedule:
    - cron: "0 5 * * 1"

permissions:
  contents: read
  packages: write
```

- **`on`**: run on every push to `main`, on every version tag such as `v1.4.2`, and every Monday at
  05:00 (UTC), so the image is rebuilt on a fresh base image weekly even without code changes
  (lesson 11.4).
- **`permissions`**: what the workflow's built-in token may do: read the code, and write packages,
  which is what pushing to ghcr.io needs.

**Step 2. Prepare the runner, then run the tests.**

```yaml
# .github/workflows/image.yml (part 2 of 3)
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: docker/setup-qemu-action@v4
      - uses: docker/setup-buildx-action@v4

      - name: Run the tests
        uses: docker/build-push-action@v7
        with:
          context: ./api
          target: test
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Log in to ghcr.io
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

- **`checkout`** fetches the repository's code onto the runner.
- **`setup-qemu-action`** adds emulation for other processors (lesson 9.5); **`setup-buildx-action`**
  creates a BuildKit builder (lesson 9.4).
- **"Run the tests"** builds only the `test` stage (lesson 9.2). If a test fails, this step fails and
  the job stops: nothing is pushed.
- **`cache-from` / `cache-to: type=gha`** store BuildKit's layer cache in GitHub's own cache between
  runs, so unchanged steps are reused like on a laptop (lesson 9.1). `mode=max` keeps the cache of
  every stage, not just the final one.
- **`login-action`** logs in to ghcr.io with `GITHUB_TOKEN`, a token GitHub creates for each run. No
  personal token is needed (lesson 10.1).

**Step 3. Tag and push.**

```yaml
# .github/workflows/image.yml (part 3 of 3)
      - name: Work out the tags
        id: meta
        uses: docker/metadata-action@v6
        with:
          images: ghcr.io/${{ github.repository_owner }}/cafe-api
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=ref,event=branch
            type=sha

      - name: Build and push
        uses: docker/build-push-action@v7
        with:
          context: ./api
          pull: true
          push: true
          platforms: linux/amd64,linux/arm64
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          sbom: true
          provenance: mode=max
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

- **`metadata-action`** works out the tags from the event, as planned in lesson 10.2. A push of the
  Git tag `v1.4.2` produces `1.4.2` and `1.4`; a push to `main` produces `main`; every run adds a
  `sha-...` commit tag.
- **"Build and push"** builds the `runtime` stage (the last one) with `pull: true` (a fresh base image,
  lesson 9.1), for two platforms, pushes it with all the tags, and attaches an SBOM and provenance
  (lesson 11.4). The test stage's cached layers make this step quick.

**Step 4. Push and watch.** Commit the file and push. The repository's **Actions** tab shows the run,
step by step, with the full build output. When it's green, the package appears under the
organisation's **Packages** on GitHub, private by default (lesson 10.1).

## Versions of the actions

> **Key idea:** `@v7` pins an action's **major** version; GitHub recommends pinning to a commit.

`docker/build-push-action@v7` means "the newest release of version 7". As of November 2026 Docker's
documentation uses `login-action@v4`, `setup-qemu-action@v4`, `setup-buildx-action@v4`,
`build-push-action@v7` and `metadata-action@v6`. GitHub's own guide goes further and recommends
pinning actions to a full commit SHA, which can't move, for the same reason as image digests (lesson
10.2). Docker's documentation also offers ready-made reusable workflows that bundle these steps.

> **You might think:** `secrets.GITHUB_TOKEN` is a password I have to create and store.
>
> **Actually:** GitHub creates it automatically for each run, limited to the repository and to the
> `permissions` the workflow asks for. Nothing to create or store.

## Common mistakes

- **No `packages: write` permission.** The push to ghcr.io is refused.
- **Pushing before testing.** Keep the test step first, so a failing test stops the job.
- **No cache.** Every run rebuilds every step from scratch; add `cache-from` and `cache-to`.
- **Building only for the runner's platform.** If the server or a developer's Mac is ARM, add
  `platforms`.
- **Scanning forgotten.** Add a scanning step (Docker Scout's documentation shows how) before the push.

## Recap

- A workflow in `.github/workflows/` runs on events such as pushes, tags and a schedule.
- `setup-buildx-action` creates a builder; `build-push-action` builds, tests via `target`, and pushes.
- `login-action` with `GITHUB_TOKEN` and `packages: write` logs in to ghcr.io.
- `metadata-action` turns Git events into version, branch and commit tags.
- `cache-from`/`cache-to: type=gha` reuse layers between runs; pin actions by version or commit.

**You now have a pipeline that publishes a tested image on every change.** That ends chapter 15.
Next, chapter 16 deploys it, starting with deployment strategies in lesson 16.1.
