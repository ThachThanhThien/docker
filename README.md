# Docker & DevOps

A self-paced, content-only course on Docker and the DevOps practices around containers, built on the
shared [course-shell](https://github.com/learn-with-will/course-shell) in its **guided** format: three
tracks, 18 chapters and 59 lessons in a fixed order, from "what is a container?" to a hardened,
tested app shipped through a pipeline and run in production. One running example, Corner Café's
ordering app (nginx, a Node.js API and PostgreSQL), grows through the course. Facts are checked
against the official documentation as of **Docker Engine 29.10, Compose 5.8 and Docker Desktop 4.100**.

**Live:** <https://learn-with-will.github.io/docker/>

## Tracks

| Track | Chapters | Lessons |
|---|---|---|
| Foundations (beginner) | 1–5: containers, Docker, running containers, images, Dockerfiles | 18 |
| Multi-container apps (intermediate) | 6–10: data, networking, Compose, image builds, registries | 20 |
| Docker in production (advanced) | 11–18: security, internals, reliability, observability, CI/CD, deployment, orchestration, final project | 21 |

## Course layout

```text
course.json                    course metadata, tracks, lesson kinds, brand, home page copy
content/topics.json            the 18 chapters, in order, with their lessons (generated)
content/lessons/*.md           one lesson per file
content/legacy.json            old lesson URLs (the 24-lesson React app) → the new lessons (generated)
content/glossary.json          terms and where each is defined (generated)
quiz/questions.json            practice questions (generated)
revamp/                        outline.json, build.py, quiz and glossary sources, the revamp plan
prompts/                       the authoring contract for this course
```

The 96 short lessons ("bites") of the previous version are listed as `aliases` in the new lessons, so
their URLs and learners' progress carry over.

## Working on the course

```bash
git clone https://github.com/learn-with-will/course-shell.git ../course-shell
cd ../course-shell
npm ci
npm run dev -- ../docker                  # live preview
npm run validate -- ../docker --strict    # the check the deploy runs
```

After editing `revamp/outline.json`, `revamp/quiz/*.json` or `revamp/glossary/*.json`, run
`python revamp/build.py` in this folder to regenerate the generated files.

## Accuracy

Every command, Dockerfile instruction, Compose key, workflow input and Kubernetes field is checked
against its official reference page. Example output is shown only where the documentation shows it,
and no sizes or timings are presented as measured. See `prompts/docker-authoring-prompt.md`.
