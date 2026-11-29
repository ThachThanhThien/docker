# Docker & DevOps Course: Authoring Contract (guided format)

Every lesson and quiz question in this course follows this contract. Facts below were checked on
**2026-11-29** against the official documentation for **Docker Engine 29.10.1**, **Docker Compose
5.8.1**, **Docker Desktop 4.100.1** and **Kubernetes 1.37**. Re-check a fact before editing a lesson
that states it, and update the date here.

## Audience and format

- Beginners who can use a terminal and read a little JavaScript. Every term is explained the first
  time it appears; a term taught later gets a pointer to its lesson.
- Guided format of the shared course shell: `content/topics.json` (chapters with `track`), one Markdown
  file per lesson, `content/glossary.json`, `quiz/questions.json` (at least 8 per chapter),
  `content/legacy.json` (the 24 lessons of the old React app).
- **Generated files** come from `revamp/outline.json`, `revamp/quiz/<chapter>.json` and
  `revamp/glossary/<chapter>.json`; run `python revamp/build.py` after editing them. Old bite slugs
  are `aliases` in front matter and must match the outline (the build script checks).
- Front matter: `slug`, `title` (a noun), `topic`, `kind` (`concept`, `task`, `build`,
  `troubleshoot`), `summary` and `goal` (≤160 chars), `requires` (≤4), `api` (≤3, no commas inside an
  item), `aliases`, `tags`, `related`.
- Sections: concept = `## Why you need it` … noun headings … `## Common mistakes` … `## Recap`; task
  adds `## Try it`; build = `What you'll build / Steps / Check your work / Recap`; troubleshoot =
  `What you see / Why it happens / How to fix it / Recap` (use `###` inside).
- 900–1200 words. Each section opens with `> **Key idea:** … **bold word** …`; myths as
  `> **You might think:**` / `> **Actually:**`; close with "**You now know …** Next, lesson X …".
- Code blocks ≤25 lines; the first line names the file (`# Dockerfile`, `// server.js`,
  `# compose.yaml (part 1 of 3)`) and becomes a file tab (`Dockerfile` and dotfiles need course-shell
  with the extension-less file-tab change). Languages: docker, yaml, bash, powershell, javascript,
  html, nginx, sql, json, text.
- At 375 px: tables of ≤3 short columns, no code spans in 3-column tables; no long inline code at the
  end of a line; sequence diagrams ≤3 actors, no self-arrows (use `note`).

## Running example

**Corner Café's ordering app**: `web` (nginx serving the site, forwarding `/api/`), `api` (Node.js,
`node:http` + `pg`, routes `/health`, `/menu`, `POST /orders`, `/metrics`), `db` (PostgreSQL 18 with
volume `db-data` at `/var/lib/postgresql` and `init.sql`). Networks `front` and `back`; password as a
Compose secret read through `DB_PASSWORD_FILE` / `POSTGRES_PASSWORD_FILE`. Images
`ghcr.io/corner-cafe/cafe-api` and `cafe-web`, tagged by version and commit.

## Verification contract (docs only)

Docker could not be installed on the authoring machine, so:

- Every command, flag, Dockerfile instruction and Compose key is checked against its reference page.
- Output appears only where the docs show it, introduced as "something like this"; no sizes or
  timings are presented as measured.
- The café's Node.js code is run with local Node; Compose files are validated against the
  compose-spec JSON schema, workflows against SchemaStore's github-workflow schema (action inputs
  against each action's `action.yml`), Kubernetes manifests against the Kubernetes JSON schemas.
- A behaviour claim needs a sentence in the docs; if none is found, the lesson leaves it out.

## Where volatile facts live

| Fact | Lessons |
|---|---|
| Engine, Compose, Desktop versions; containerd image store default (Engine 29) | 2.1, 8.1, 9.3, 9.5, 12.2 |
| Docker Desktop licence (free under 250 employees and $10M revenue) | 2.1 |
| Docker Hub pull limits (100 / 200 per 6 hours) | 4.3 |
| Node.js 26 image tags, nginx 1.30, postgres 18 data path | 4.2, 5.1, 6.2, 8.6 |
| Action majors: checkout v7, buildx/qemu/login v4, build-push v7, metadata v6 | 15.2 |
| `@prometheus-io/client` replacing `prom-client` | 14.2 |
| Kubernetes release, kind pull-policy note | 17.2, 17.3 |
