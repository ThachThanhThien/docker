# Docker & DevOps course: revamp plan

Draft, 2026-11-29. Goal: rebuild the Docker & DevOps course in the same **guided** format as the
Angular revamp (live since 2026-11-27) and the courses that followed it (Web Performance, Claude,
Clean Architecture, Kafka): an ordered path in tracks and chapters, chapters and lessons named by
nouns, lessons that are easy to read, every command checked against the official docs, and nothing
invented.

**Approved 2026-11-29** with the defaults in §7: 59 lessons as outlined, DevOps kept but focused on containers, Node.js, Corner Café. Work happens in the worktree `docker-revamp`, branch
`revamp/topics`; the live course and the local `docker/` checkout are untouched. Later the same
day you chose **no Docker install for now**: lessons are checked against the official docs (§5).

---

## 1. Where the course is today

| | Today (live, `origin/main` = `6338e61`) | After the revamp |
|---|---|---|
| App | content-only repo on the shared shell, `bites` format | same shell, `format: "guided"`, with `tracks` and `kinds` (like Angular) |
| Structure | 12 topics, exactly 8 bites each, no tracks | 3 tracks, 18 chapters |
| Lessons | 96 bites of 374–611 words (47.8k words, about 3–4 min each) | 59 lessons of about 900–1,200 words (6–8 min) |
| Lesson frame | *In one line / The idea / See it / Go deeper* | *Why you need it* → noun sections → *Common mistakes* → *Recap* |
| Kinds | technique 34, concept 27, pattern 15, tool 10, **pitfall 8**, api 2 | Concept, How-to, Project, Fix it |
| Quiz | 162 questions (12 per topic, 18 for CI/CD, 24 for orchestration) | about 190 (at least 8 per chapter), each checked against the new text |
| Glossary | none | `content/glossary.json`, about 70 terms (used by the validator) |
| Examples | a different app in almost every bite: `my-company/api` in Node, Redis, a Go binary, a Python app, plain nginx | one running example: Corner Café's ordering app (see §3) |
| Code | nothing records that a command was run | every command, Dockerfile and Compose file run on a real Docker (see §5) |
| Diagrams | box-drawing ASCII art in 19 bites | stepped diagrams and small tables where they help |
| Currency | badge says "Docker Engine (29.x) & Compose v2"; facts checked 2026-08-09 | facts checked against Docker Engine 29.10, Compose v5.8, Desktop 4.100 (see §5) |

**Problems found (the same kind Angular had):**

- **Wording.** Bites read like reference notes, not like a teacher. The first bite a beginner
  opens, `what-is-a-container`, says a container "executes machine code natively on the host CPU
  without any hypervisor or virtualization layer translating system calls or emulating hardware
  devices", and uses *kernel*, *namespaces* and *cgroups* in its first three paragraphs.
- **The split follows a count, not the content.** Every topic has exactly 8 bites. So Kubernetes
  gets 4 bites squeezed next to Swarm and IaC, while *macvlan & ipvlan* (rarely needed by a
  beginner) gets a bite of its own, and *Docker Desktop vs Engine* sits in the concepts topic.
- **The same idea in several places.** Ports: `port-publishing` and `port-publishing-vs-expose`.
  Logs: `container-logs`, `docker-logs-and-drivers`, `structured-json-logging`. Cleanup:
  `clean-system-prune`, `removing-containers`, `image-retention-and-cleanup`. Environment
  variables: `arg-vs-env`, `environment-files`, `compose-env-interpolation`,
  `twelve-factor-containers`. BuildKit is explained in 11 bites across 4 topics. GHCR twice.
- **Order.** `compose-depends-on-health` (topic 8) relies on health checks, which are taught in
  topic 10. Restart policies are in the CLI topic, stop signals in the Dockerfile topic, resource
  limits in the debugging topic.
- **Pitfalls as lessons.** 8 *pitfall* bites (`cmd-vs-entrypoint`, `exec-vs-shell-form`,
  `volume-permissions`, `container-dns-troubleshooting`, ...) and 2 *api* reference bites belong in
  *Common mistakes* sections or in a few real *Fix it* lessons.
- **No running example.** The learner never sees one app grow from one container to a Compose
  stack to a pipeline.
- **Out of date.** The badge says Compose v2, but Compose is at v5.8.1. Examples pin `alpine:3.20`
  and `golang:1.23` (both likely out of support by now, confirm at step 0) and
  `actions/checkout@v4`. Some numbers have no source (a container starts in "50 to 500
  milliseconds", a VM in "20 to 120 seconds").

The local `docker/` checkout is on `main` = `origin/main` (`6338e61`), clean, and has no other
remote branches: no half-done conversion to work around. `prompts/docker-authoring-prompt.md` and
`prompts/docker-study-pathway.md` still describe the old React app.

---

## 2. Rules for every lesson (copied from the Angular revamp)

- **Chapter and lesson titles are nouns** (*Images and layers*, *Bind mounts*, *Multi-stage
  builds*), never commands, questions or "Pitfall: ..." titles.
- **One lesson covers one small topic in full, and each idea is taught once.** Later lessons link
  back instead of re-explaining (ports are taught in 3.3; 8.2 only adds what Compose changes). Each
  new lesson lists the old bite slugs it replaces in `aliases`, so every old link and every
  learner's progress keeps working.
- **Length:** 900–1,200 words (6–8 minutes). If a topic needs more, split it; never pad.
- **Frame:** *Why you need it* (a real problem at the café) → sections named by nouns, each
  starting with `> **Key idea:** ... **one bold word** ...` → *Common mistakes* (1–5) → *Recap*
  (3–6 points) → closing line "**You now know ...** Next, ...". How-to lessons have a `## Try it`;
  projects use the fixed project sections.
- **Plain language:** every term is explained in normal words the first time it appears; no lesson
  uses a term that a later lesson teaches (*kernel* is explained in 1.2; *namespaces* and *cgroups*
  wait for chapter 12). `> **You might think:** / > **Actually:**` for the classic myths: "a
  container is a small VM", "`EXPOSE` publishes a port", "`latest` means the newest version",
  "deleting a container deletes its volume", "`depends_on` waits until the database is ready",
  "an `ENV` or `ARG` is a safe place for a password", "Alpine is always the best base image".
- **Every version-dependent claim names the release** ("BuildKit has been the default builder since
  Docker Engine 23.0") and is written "as of Docker Engine 29.10 / Compose 5.8".
- **Visuals only where they help:** stepped diagrams (`@steps`, at most 3 actors) for what
  `docker run` does, a build using the cache, a request going from the browser through nginx to
  the API and the database, a rolling deploy; small tables (at most 3–4 short columns, no code spans
  in 3-column tables) instead of ASCII boxes. No screenshots.
- **Code blocks** start with the file path (`# Dockerfile`, `# compose.yaml`, `// server.js`) so
  the shell shows a file tab; at most 25 lines per block. Terminal output goes in a `text` block,
  shown only where the docs show that output, introduced as "something like this" (see §5).

---

## 3. The running example: Corner Café's ordering app

The same café as the Angular, Web Performance, Clean Architecture and Kafka courses. Here the café
wants its **online ordering app** to run the same way on every developer's laptop and on the
server, which is exactly the problem Docker solves.

- **`web`**: the café's website (a static menu page) served by **nginx**; later nginx also forwards
  `/api` to the API (a reverse proxy).
- **`api`**: the order API, a small **Node.js** program (`node:http` plus one dependency, `pg`):
  `GET /menu`, `POST /orders`, `GET /health`. One real dependency makes `npm ci`, layer caching and
  multi-stage builds meaningful.
- **`db`**: **PostgreSQL** with a named volume and a script that fills in the menu.
- **Later:** a `/metrics` endpoint and Prometheus (14.2), a GitHub Actions workflow (15.2), a
  deploy with a health gate (16.2), the same app on Kubernetes (17.3).
- **Pressure points:** a new developer's "works on my machine" (1.1), orders lost after
  `docker rm` (6.1), the API can't find the database (7.3), a 1 GB image that takes minutes to
  rebuild (9.x), a Mac with an Apple chip and an Intel server (9.5), a password baked into an image
  (11.3), a memory leak during the lunch rush (13.2, 13.3), a Friday deploy that breaks (16.x).

Track 1 puts the website and the API into containers. Track 2 joins web, API and database with
Compose and makes builds fast and small. Track 3 hardens, ships and runs the app.

---

## 4. Outline: 3 tracks, 18 chapters, 59 lessons

Kinds are the Angular course's kinds: Concept, How-to, Project, Fix it.
"From" = the old bites whose content moves into the new lesson (each of the 96 bites is used
exactly once, so it becomes one `alias`). Where a new lesson is mostly one old bite, it may keep
that bite's slug so the old URL opens it directly (decided at step 1).

### Track 1: Foundations (beginner)
*From "what is a container" to the café's order API running in an image you built yourself.*

#### 1. Containers
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 1.1 | **Containers** | Concept | The café's "works on my machine" problem; a container = an app plus everything it needs, running isolated from the rest of the computer; image vs. container (recipe vs. dish). | what-is-a-container |
| 1.2 | **Containers and virtual machines** | Concept | What a kernel is; a VM brings its own operating system, a container shares the host's kernel; size and start-up compared (in words, no invented numbers); why Docker on Windows and macOS runs a small Linux VM. | containers-vs-vms |

#### 2. Docker
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 2.1 | **Docker Engine and Docker Desktop** | Concept | The client, the daemon (`dockerd`) and its API, registries; what `docker run` asks the daemon to do (stepped diagram); Docker Desktop = Engine in a VM plus a GUI, and its licence terms. | docker-architecture, docker-desktop-vs-engine |
| 2.2 | **Installing Docker** | How-to | Docker Desktop on Windows (WSL 2) and macOS, Docker Engine on Linux; `docker version`, `docker run hello-world` and what its output says; the `docker` group warning on Linux. | *(new, from old React L2)* |

#### 3. Running containers
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 3.1 | **The docker run command** | How-to | Serve a placeholder café page with nginx: `-d`, `--name`, `--rm`, `-p 8080:80`, `docker ps`; what happened step by step (pull, create, start). | running-first-container, docker-run-flags |
| 3.2 | **The container lifecycle** | Concept | Created, running, paused, exited; `stop`, `start`, `restart`, `kill`, `rm`; files survive a stop but not `rm`; exit codes in brief. | container-lifecycle-states, lifecycle-commands, removing-containers |
| 3.3 | **Published ports** | Concept | A container has its own network; `-p host:container`; binding to `127.0.0.1`; "port is already allocated"; `EXPOSE` only documents a port. | port-publishing, port-publishing-vs-expose |
| 3.4 | **Logs and shells** | How-to | `docker logs -f --tail`, `docker exec -it ... sh`, `docker inspect --format`, `docker stats`. | container-logs, executing-commands, docker-inspect-formatting |

#### 4. Images
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 4.1 | **Images and layers** | Concept | An image = read-only layers plus settings; layers shared between images; each container's thin writable layer (stepped diagram); `docker image history`. | image-layers |
| 4.2 | **Tags and digests** | Concept | `name:tag`, why `latest` is just a name, digests pin one exact image, pulling by digest; one tag for several platforms (in brief, details in 9.5). | tags-and-digests, pulling-and-inspecting-images |
| 4.3 | **Docker Hub** | Concept | Registries; Docker Official Images and verified publishers; pull limits (checked at step 0); how to choose an image: official, maintained, small. | docker-hub |
| 4.4 | **Disk space** | How-to | What fills the disk (stopped containers, unused images, build cache, volumes); `docker system df`; each `prune` command and what it deletes (volumes only when asked). | clean-system-prune |

#### 5. Dockerfiles
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 5.1 | **Dockerfiles** | How-to | The order API's first Dockerfile: `FROM`, `WORKDIR`, `COPY`, `RUN npm ci`, `CMD`; `docker build -t cafe-api .`; run it and call it with `curl`. | dockerfile-anatomy, dockerfile-instruction-reference |
| 5.2 | **The build context** | Concept | What `docker build .` sends to the builder; `COPY` paths are relative to it; `.dockerignore` for `node_modules`, `.env`, `.git`. | build-context-dockerignore |
| 5.3 | **CMD and ENTRYPOINT** | Concept | Exec form vs. shell form; the main process (PID 1) and signals; why `docker stop` sometimes takes 10 seconds; `--init` and `STOPSIGNAL`. | cmd-vs-entrypoint, exec-vs-shell-form, stop-signals-and-exit-codes |
| 5.4 | **Environment variables and build arguments** | Concept | `ENV` defaults, `-e`, `--env-file`; settings live outside the image; `ARG` vs. `ENV` and their scope; why neither is a place for passwords (11.3). | arg-vs-env, environment-files |
| 5.5 | **A container that exits at once** | Fix it | The API container stops right after it starts: reading the exit code and logs, a wrong `CMD`, a missing file, a process that goes to the background; opening a shell in the image to look. | debugging-crashing-containers |
| 5.6 | **Project: the order API in a container** | Project | Dockerfile, `.dockerignore`, `PORT` from the environment, build, run, test, stop cleanly, rebuild after a code change. | *(new)* |

### Track 2: Multi-container apps (intermediate)
*Data, networks, Compose, faster and smaller builds, registries.*

#### 6. Data
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 6.1 | **The writable layer** | Concept | Copy-on-write in plain words; why orders vanish after `docker rm`; why databases never keep data there. | writable-layer-storage, storage-best-practices |
| 6.2 | **Volumes** | How-to | A named volume for PostgreSQL; `docker volume` commands; it survives `rm`; backup and restore with a helper container; volume drivers in brief. | named-volumes, volume-inspection-backup, volume-drivers-and-plugins |
| 6.3 | **Bind mounts** | How-to | Mount the café's site folder into nginx and edit live; `-v` vs. `--mount`; read-only mounts; slow mounts from the Windows file system; `tmpfs` for scratch files. | bind-mounts, tmpfs-mounts |
| 6.4 | **Permission denied on a volume** | Fix it | The app (not running as root) can't write to its volume: who owns the files (user ids), and three fixes. | volume-permissions |

#### 7. Networking
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 7.1 | **Container networks** | Concept | The default bridge network, each container's own address, how `-p` fits in; `host` and `none`; macvlan and ipvlan in two sentences. | default-bridge-network, host-and-none-networking, macvlan-and-ipvlan |
| 7.2 | **User-defined networks** | How-to | Create `cafe-net`, run PostgreSQL and the API on it, reach the database by its name; why the default bridge has no names; keeping networks apart. | user-defined-bridge, custom-networks-cli, network-security-isolation |
| 7.3 | **Containers that can't reach each other** | Fix it | `ECONNREFUSED` / `ENOTFOUND`: `localhost` inside a container, the default bridge, different networks, an app listening on 127.0.0.1, published vs. internal port. | container-dns-troubleshooting |

#### 8. Docker Compose
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 8.1 | **Docker Compose** | How-to | `compose.yaml` for web + api + db; `docker compose up -d`, `ps`, `logs`, `down`; the Compose Specification; `version:` is obsolete. | compose-specification, compose-services-and-build, compose-up-and-down |
| 8.2 | **Compose networks and volumes** | Concept | The project network and service names; named volumes in Compose; what `down` and `down -v` remove; publishing only the web port. | compose-networking-dns, compose-named-volumes |
| 8.3 | **Startup order and health checks** | Concept | `depends_on` starts containers in order but doesn't wait for "ready"; `healthcheck` and `condition: service_healthy`; the `HEALTHCHECK` instruction. | compose-depends-on-health, healthcheck-instruction |
| 8.4 | **Variables in Compose** | How-to | `${VAR:-default}`, the `.env` file vs. `env_file:`, `docker compose config` to see the result. | compose-env-interpolation |
| 8.5 | **Compose for development** | How-to | `compose.override.yaml`, `-f`, profiles for extra tools, `docker compose watch` for live code changes. | compose-profiles-and-overrides |
| 8.6 | **Project: the café app with Compose** | Project | nginx serving the site and forwarding `/api`, the API, PostgreSQL with a volume and health check, settings in `.env`; one command to start it all. | *(new)* |

#### 9. Image builds
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 9.1 | **Layer caching** | Concept | When a step is reused and when everything after it is rebuilt (stepped diagram); copy `package*.json` first; one `RUN` that installs and cleans up. Real build times. | layer-caching-order, combining-run-commands |
| 9.2 | **Multi-stage builds** | How-to | A build stage and a small runtime stage; `COPY --from`; `--target`; why the final image is smaller and how to check it (`docker images`). | multi-stage-builds, copy-from-stages |
| 9.3 | **Base images** | Concept | Full, `-slim`, Alpine (musl), distroless, `scratch`: what each leaves out and what that costs you (debugging, compatibility). | minimal-base-images |
| 9.4 | **BuildKit** | Concept | BuildKit is the default builder; `docker buildx`; cache mounts for `npm`; builders and build output in brief. | buildkit-features, buildkit-cache-mounts |
| 9.5 | **Multi-platform images** | How-to | `amd64` vs. `arm64`; `docker buildx build --platform`; emulation and its speed; one tag that serves both. | docker-buildx-multiarch |

#### 10. Registries
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 10.1 | **Image registries** | How-to | Tag and push to a registry, pull it elsewhere; a local registry for practice; Docker Hub and GHCR login; private repositories; credential helpers. | private-registries-auth, github-container-registry |
| 10.2 | **Tagging strategies** | Concept | Version tags, git commit tags, `latest`, immutable tags, deploying by digest; cleaning up old images in a registry. | tagging-strategies, image-retention-and-cleanup |

### Track 3: Docker in production (advanced)
*Deep dives, picked as you need them. Chapters 11–17 can be taken in any order; chapter 18 comes last.*

#### 11. Security
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 11.1 | **Non-root containers** | How-to | Containers run as root by default; `USER` (the `node` user in the official image); `--user`; rootless mode in brief. | non-root-user |
| 11.2 | **Capabilities and read-only containers** | How-to | `--cap-drop ALL`, `--cap-add`, `no-new-privileges`, `--read-only` plus `tmpfs`; why `--privileged` is dangerous. | dropping-linux-capabilities, read-only-rootfs |
| 11.3 | **Secrets** | Concept | Why `ENV`, `ARG` and `COPY` leak passwords (visible in the image history); build secrets; Compose secrets in `/run/secrets`. | secrets-hygiene, buildkit-secrets |
| 11.4 | **Image vulnerabilities** | How-to | What a CVE is; scanning the café image (tool chosen in §7); fixing by updating the base image; SBOMs and provenance in brief. | vulnerability-scanning, base-image-provenance |
| 11.5 | **The Docker socket** | Concept | Access to the daemon = root on the host; the `docker` group; mounting `/var/run/docker.sock`; the API over TCP needs TLS. | docker-daemon-security |

#### 12. Under the hood
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 12.1 | **Namespaces and cgroups** | Concept | What a container's process can see (namespaces) and use (cgroups), shown on a running container. | namespaces-and-cgroups |
| 12.2 | **OCI and container runtimes** | Concept | The three OCI specs; `dockerd` → containerd → runc; the containerd image store; other tools that run the same images. | oci-standards |

#### 13. Reliability
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 13.1 | **Restart policies** | Concept | `no`, `on-failure`, `always`, `unless-stopped`; in Compose; what they do after a reboot. | container-restart-policies |
| 13.2 | **Resource limits** | How-to | `--memory`, `--cpus`; the out-of-memory kill and exit code 137; `docker stats`; limits in Compose. | container-resource-limits |
| 13.3 | **A container that keeps restarting** | Fix it | The API restarts every few minutes at lunchtime: `docker inspect` state, `OOMKilled`, an unhealthy health check, a crash loop with a restart policy. | *(new)* |

#### 14. Observability
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 14.1 | **Logging** | Concept | Write to stdout/stderr; logging drivers (`json-file`, `local`); log rotation so the disk doesn't fill; structured JSON logs. | docker-logs-and-drivers, structured-json-logging |
| 14.2 | **Metrics** | How-to | Logs, metrics and traces in plain words; a `/metrics` endpoint on the API; Prometheus in the Compose file scraping it. | three-pillars-observability, prometheus-metrics-scraping |

#### 15. CI/CD pipelines
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 15.1 | **Delivery pipelines** | Concept | DevOps in one paragraph; build, test, scan, push, deploy for an image; build once, deploy the same image everywhere (Twelve-Factor build/release/run). Links to the CI/CD Pipelines course. | devops-pipeline-stages, twelve-factor-containers |
| 15.2 | **Image builds in GitHub Actions** | How-to | A workflow that builds the café image, tags it (`metadata-action`), pushes it to GHCR with `GITHUB_TOKEN` and the right `permissions`, and reuses the build cache (`type=gha`). | github-actions-docker-build, github-actions-cache, pushing-to-ghcr-actions |

#### 16. Deployment
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 16.1 | **Deployment strategies** | Concept | Recreate, rolling, blue-green, canary (table + a stepped diagram); health gates; rolling back to the previous tag. | recreate-vs-rolling-deployment, blue-green-deployments, canary-deployments-health-gates |
| 16.2 | **Deployments with Compose** | How-to | Update the café on one server: pull a new tag, `docker compose up -d --wait`, roll back; a blue-green switch with nginx. | *(new)* |
| 16.3 | **Infrastructure as code and GitOps** | Concept | Declarative vs. step-by-step; Terraform/OpenTofu and GitOps tools in brief; where Compose files and Kubernetes manifests fit. | declarative-iac-gitops |

#### 17. Orchestration
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 17.1 | **Container orchestration** | Concept | What one server can't do (many machines, self-healing, scaling); Swarm, Kubernetes and managed services compared; desired state. | why-orchestration, docker-swarm-vs-kubernetes |
| 17.2 | **Kubernetes** | Concept | Control plane and nodes; Pods, Deployments, ReplicaSets, Services, in plain words. Links to the Kubernetes course. | kubernetes-architecture, kubernetes-pods-and-deployments, kubernetes-services-networking |
| 17.3 | **The café on Kubernetes** | How-to | A Deployment and a Service for the API on a local cluster; `kubectl apply`, `get`, `describe`, `logs`, `scale`, a rolling update. | kubectl-basics |

#### 18. Final project
| # | Lesson | Kind | Content | From |
|---|---|---|---|---|
| 18.1 | **Project: build, ship and run the café** | Project | The whole path: a hardened multi-stage image, Compose with health checks and limits, a workflow that pushes to GHCR, a deploy with a health gate and a rollback, logs and metrics. | capstone-containerize-ship-operate |

**Totals:**

| Track | Chapters | Lessons |
|---|---|---|
| 1. Foundations | 1–5 | 18 |
| 2. Multi-container apps | 6–10 | 20 |
| 3. Docker in production | 11–18 | 21 |
| **Total** | **18** | **59** (about 7–8 hours with the hands-on parts) |

All 96 bites are used exactly once (28 in Track 1, 36 in Track 2, 32 in Track 3; checked with a
script when the outline is generated). Five lessons have no bite behind them: 2.2 (from the old
React L2), the projects 5.6 and 8.6, the Fix-it 13.3 and the how-to 16.2. The other *Fix it*
lessons are built from old pitfall bites.

### 4.1 Old React lessons and where they go (`content/legacy.json`)

The course was a React app with 24 long lessons before the bites; `legacy.json` already maps them
to bites, and is rewritten to map them to the new lessons. "→ New" lists only lessons that take over
most of the old lesson.

| Old | Slug | → New |
|---|---|---|
| L1 | `what-is-docker` | 1.1, 1.2, 2.1 |
| L2 | `installing-docker` | 2.2, 3.1 |
| L3 | `images-and-docker-hub` | 4.1, 4.2, 4.3 |
| L4 | `managing-containers` | 3.2, 3.3, 3.4, 4.4 |
| L5 | `your-first-dockerfile` | 5.1, 5.2, 5.3 |
| L6 | `volumes-and-bind-mounts` | 6.1, 6.2, 6.3 |
| L7 | `container-networking` | 7.1, 7.2 |
| L8 | `configuration-and-lifecycle` | 5.4, 13.1 |
| L9 | `dockerfile-best-practices` | 9.1 |
| L10 | `multi-stage-builds` | 9.2, 9.3 |
| L11 | `docker-compose-basics` | 8.1, 8.2 |
| L12 | `docker-compose-in-depth` | 8.3, 8.4, 8.5 |
| L13 | `registries-and-tagging` | 10.1, 10.2 |
| L14 | `container-security` | 11.1–11.5 |
| L15 | `logging-and-debugging` | 3.4, 5.5, 13.2, 14.1 |
| L16 | `buildkit-and-multi-platform` | 9.4, 9.5 |
| L17 | `devops-and-cicd` | 15.1 |
| L18 | `cicd-with-github-actions` | 15.2 |
| L19 | `deployment-strategies` | 16.1, 16.2 |
| L20 | `orchestration-concepts` | 17.1 |
| L21 | `introduction-to-kubernetes` | 17.2, 17.3 |
| L22 | `infrastructure-as-code` | 16.3 |
| L23 | `observability` | 14.1, 14.2 |
| L24 | `capstone-containerize-ship-operate` | 18.1 |

Two old slugs are both a React lesson and a bite (`multi-stage-builds`,
`capstone-containerize-ship-operate`). The build script checks that no `alias` collides with a
legacy slug unless both point to the same lesson (the Claude revamp hit this).

---

## 5. How facts and code are checked (the "no-hallucination" contract)

**Sources:** primary ones only: docs.docker.com (Engine, Build, Compose, Desktop, Scout), the
Dockerfile reference, the Compose Specification, the OCI specs, kubernetes.io, GitHub's Actions and
Packages docs and the `docker/*` actions' READMEs, 12factor.net, the official images' Docker Hub
pages, nodejs.org and postgresql.org for supported versions. A claim that cannot be checked is left
out.

**Checked today on docs.docker.com and GitHub (2026-11-29):**

| Fact | Where |
|---|---|
| Docker Engine latest is **29.10.1** (2026-11-24); 29.0.0 came out 2025-11-10 | Engine release notes |
| Docker Compose latest is **v5.8.1** (2026-11-27); the docs' Compose release notes now redirect to GitHub releases | github.com/docker/compose/releases |
| Docker Desktop latest is **4.100.1** (2026-11-23); known issue: containers and images look hidden after updating to 4.100.0/4.100.1, workaround = turn off *Use containerd for pulling and storing images* | Desktop release notes |
| Desktop's Kubernetes uses kind (images such as `desktop-cloud-provider-kind` updated in 4.98.0) | Desktop release notes |
| "BuildKit is the default builder for Docker Desktop and Docker Engine users"; Windows containers still use the legacy builder | Build docs, *BuildKit* |

**Checked at step 0 (2026-11-29):**

- Compose v5.0.0 ("Mont Blanc", Dec 2025, after v2.40.2; numbers 3 and 4 skipped to avoid confusion
  with old Compose *file* versions): the internal builder was removed and builds go through Docker
  Bake; the command is still `docker compose`; a top-level `version:` only gives an "obsolete"
  warning. v5.8.0 added scheduled `jobs:` (needs Engine 29.10 with an extension): not taught.
- Engine 29.0.0 (2025-11-10): the containerd image store is the default for fresh installs. 29.0
  raised the minimum API version to 1.44, 29.3.0 lowered it again to 1.40.
- Docker Desktop is free for personal use, education, non-commercial open source and small
  businesses (fewer than 250 employees AND less than $10 million annual revenue).
- Docker Hub pulls: 100 per 6 hours unauthenticated (per IPv4 address or IPv6 /64), 200 per 6 hours
  for a Personal account, unlimited for paid plans.
- Node.js LTS lines: 26 (latest LTS), 24, 22. Official images: postgres 19.0 latest (18, 17, 16, 15
  supported), nginx stable 1.30.8 / mainline 1.31.10, alpine 3.24.4.
- Actions majors: `actions/checkout@v7`, `docker/build-push-action@v7`, `docker/login-action@v4`,
  `docker/metadata-action@v6`, `docker/setup-buildx-action@v4`.
- `docker init` exists (Docker Desktop; Node template among others); `docker compose watch` and
  `develop.watch` (`sync`, `rebuild`, `sync+restart`) are documented.
- Still open: whether `docker scout cves` needs a sign-in, and Desktop's Kubernetes version: checked
  once Docker Desktop is installed.

**Was to check at step 0:** what Compose v3–v5 changed for learners (command name,
`version:`, builds through Bake); whether Engine 29 made the containerd image store the default and
raised the minimum API version; Docker Desktop's licence terms; Docker Hub pull limits; the current
Node.js LTS, PostgreSQL, nginx and Alpine releases and their official image tags; current major
versions of `actions/checkout` and the `docker/*` actions; whether `docker init` and
`docker compose watch` work as documented; what Docker Scout needs (account, plan); the Kubernetes
version in Docker Desktop.

**How lessons are checked (changed 2026-11-29, your decision: no Docker install for now):**
lessons are based on the **official documentation**, not on runs on this machine.

- **Docker is not installed** here and won't be for now. No command, Dockerfile or Compose file is
  run; each one is checked line by line against the reference page for that command, instruction
  or key (Docker CLI reference, Dockerfile reference, Compose file reference, the actions' READMEs,
  kubernetes.io). Every option and key used must appear on its reference page for the current
  release.
- **Output blocks:** only where the docs show the output (for example `docker image history`,
  `docker ps`, `docker compose ps`), reproduced in shape with the café's names, and introduced as
  "something like this" with the values that differ named (ids, digests, sizes, times). No output
  is invented that the docs don't describe.
- **No measured numbers:** no image sizes, build times or start-up times presented as measured.
  Where size matters (base images, multi-stage builds) the lesson explains *why* one is smaller and
  shows the command to see it yourself (`docker images`); only numbers the docs or the image's
  official page state are quoted, with the source.
- **The café's own code:** the Node.js API (`server.js`) and other non-Docker files are run with
  the local Node.js where they don't need Docker (Node 24 is installed); the rest is syntax-checked.
- **Behaviour claims** (what is cached, what survives `rm`, when `depends_on` waits, signals, exit
  codes) need a sentence in the docs that says so; if the docs don't say it, the lesson doesn't
  either.
- **Each lesson says so:** the course home and README say examples follow the official docs; a
  lesson never claims "when I ran this".
- Later, if Docker gets installed (Desktop or WSL), a pass can re-run the lessons and replace
  "something like this" blocks with real output.
- **Quiz:** the 162 old questions are a starting pool only; each kept question is checked against
  the new lesson text, and wrong or vague ones are rewritten or dropped.
- Each lesson passes `npm run validate -- ../docker-revamp --strict` (from `course-shell`) and is
  checked at 375 px width. Several other revamps are in progress and share `course-shell`, so the
  preview runs from a **private detached course-shell worktree** (as Clean Architecture needed),
  launch entry `docker-revamp-dev` on port **4209** (free today).

---

## Status (2026-11-29)

- **Changed 2026-11-29:** no Docker install; lessons are checked against the official docs (§5).
- Step 0 done: worktree `docker-revamp` (branch `revamp/topics` from `6338e61`), facts above,
  private course-shell worktree `course-shell-docker` (detached `c9ce0d7`, `node_modules` is a
  junction to `course-shell/node_modules`), launch entry `docker-revamp-dev` (4209).
- Step 1 done: `course.json` is guided (3 tracks, 4 kinds, `codeLanguages` docker, yaml, bash,
  powershell, javascript, nginx, sql, json); `revamp/outline.json` → `python revamp/build.py` →
  `content/topics.json`, `content/legacy.json`, `revamp/OUTLINE.md`. The 96 bites are removed
  (titles in `revamp/old/bites.json`, files in git history); the 162 old questions are in
  `revamp/old/old-questions.json`. Seven lessons keep their bite's slug (`tags-and-digests`,
  `docker-hub`, `bind-mounts`, `multi-stage-builds`, `tagging-strategies`,
  `namespaces-and-cgroups`, `capstone-containerize-ship-operate`); the other 89 bites are aliases.
  `validate` fails only because no lesson or quiz exists yet.
- Step 2 (samples) written, waiting for your review: 4.1 *Images and layers* and 5.1
  *Dockerfiles*, checked against the docs only (Docker storage drivers, image layers, `docker image
  history`, Dockerfile reference, `docker buildx build`, `docker run`, `docker stop`, Node's Docker
  best practices, npm ci). `server.js` and `package-lock.json` were run/generated with the local
  Node 24. Both pages have no sideways scroll at 375 px; old bite URLs redirect.
- **Track 1 written** (2026-11-29, you approved the samples): chapters 1–5, 18 lessons, 65 quiz
  questions, 51 glossary terms, one commit per chapter. `validate` passes (non-strict; `--strict`
  still lists the 41 unwritten lessons); every Track 1 page checked at 375 px. All facts from the
  docs listed in §5; the café's `server.js` was run with local Node (the `SIGTERM` handler only
  syntax-checked: Windows can't deliver `SIGTERM`). Waiting at step 4 (check-in).
- **Track 2 written** (2026-11-29, "Continue Track 2"): chapters 6–10, 38 lessons and 133 quiz
  questions in total, one commit per chapter, every page checked at 375 px (text-node check too).
  Compose files validated against the official compose-spec JSON schema (compose-go, draft
  2020-12, with ajv); the café API with `pg` 8.23.1 and its `node --test` test run with local Node.
  Corrections from the docs: PostgreSQL 18+ volume at `/var/lib/postgresql` (17 and older:
  `/var/lib/postgresql/data`); COPY cache checksum uses file metadata; the registry project is now
  "Distribution" (`registry:3`). Waiting before Track 3.
- **Track 3 written** (2026-11-29, "Continue Track 3"): chapters 11–18, **all 59 lessons, 218 quiz
  questions**, glossary ~140 terms; `validate --strict` passes (77 advisory forward-mention notes after
  renaming generic glossary terms); every Track 3 page checked at 375 px. Checks without Docker: the
  GitHub workflow validated against SchemaStore's github-workflow schema and every action input
  checked against the actions' `action.yml` (checkout@v7, setup-qemu/buildx/login@v4,
  build-push@v7, metadata@v6); Kubernetes manifests against the Kubernetes 1.35 JSON schemas; all
  Compose files (hardening, secrets, limits, logging, production stack) against compose-spec; the API
  with `pg` secret-file password, JSON logs and `@prometheus-io/client` 0.16.1 metrics run with
  local Node. Findings: `prom-client` is deprecated in favour of `@prometheus-io/client`; `pg` has no
  `*_FILE` support, so the API reads the secret file itself.
- **Steps 6–7 done** (2026-11-29): home copy (featured lesson 5.1 with its Dockerfile, Compose quiz
  preview, new headline), README, guided authoring contract in `prompts/` (old study-pathway prompt
  removed). Checked on the dev server: all 24 old React URLs (5 open a lesson with the same slug, 19 go
  to `/lessons?from=`), all 96 bite URLs open the expected new lesson, bite progress moves to the new
  slugs keeping dates, old React progress (`docker-learning-progress`) imports. Only step 8 (publish)
  is left.
- **Was next:** step 6 (home copy in `course.json`: badge, featured lesson/code, quiz preview; README;
  guided authoring prompt replacing the React-era prompts), step 7 ⏸ (old URL and progress
  checks), step 8 ⏸ (publish, including merging the shell branch below first).
- **Shell change needed:** a code block's file tab needed a file extension, so `# Dockerfile` got
  no tab. Fixed on course-shell branch `feature/extensionless-file-tabs` (`af8112b`, in the private
  worktree `course-shell-docker`, not pushed): also `.dockerignore`, `.env`, `Containerfile`,
  `Makefile`. It must reach course-shell `main` before this course is published.

## 6. Steps (⏸ = stop for your review)

| Step | What | Result |
|---|---|---|
| 0 | Worktree `docker-revamp`, branch `revamp/topics` from `origin/main` (`6338e61`); move this plan into it. Docker ready per decision 1; check the step-0 facts in §5; private course-shell worktree + launch entry. | Clean working copy, Docker running |
| 1 ⏸ | `course.json` → `format: "guided"`, tracks, kinds, keep brand `#2496ed`, `codeLanguages` docker/yaml/bash/powershell/javascript/nginx/json; `revamp/outline.json` + `revamp/build.py` generate `content/topics.json`, `content/legacy.json`, `revamp/OUTLINE.md` (plus quiz and glossary from `revamp/quiz/`, `revamp/glossary/`); old bites removed (they stay in git history), old 162 questions kept in `revamp/old/`. | You approve the outline |
| 2 ⏸ | Write **2 sample lessons**: 4.1 *Images and layers* (a concept with a stepped diagram and real `docker image history` output) and 5.1 *Dockerfiles* (a how-to with the café API built and run). | You approve tone, length, visuals, code |
| 3 | Write Track 1 (chapters 1–5) with quiz and glossary per chapter; commit per chapter. | 18 lessons |
| 4 ⏸ | Short check-in after Track 1. | Feedback applied |
| 5 | Write Track 2 (chapters 6–10), then Track 3 (chapters 11–18); commit per chapter. | 41 more lessons |
| 6 | Quiz pass, glossary, home copy in `course.json` (badge, headline without "five-minute bites", featured lesson and code, quiz preview), README, and a guided authoring prompt in `prompts/` with a "where volatile facts live" table (replacing the two React-era prompts). | `validate --strict` passes |
| 7 ⏸ | Full check: every page at 375 px; all 96 old bite URLs and all 24 old React URLs (and their `/quiz` URLs) redirect; bite progress and old React progress carried over. | Ready to publish |
| 8 ⏸ | Publish: push to `origin/main`, check the live site; portal card (59 lessons, hours, description; edited through a temporary worktree of the portal repo, because the root `index.html` is deleted in the local working copy); fast-forward the local `docker/` checkout; remove scratch files, containers, images, volumes and the launch entry. | Live |

No course-shell changes are expected: guided format, tracks, glossary, aliases, legacy redirects,
stepped diagrams, file tabs and myth/fact quotes are on shell `main`. Prism languages come from
`codeLanguages`; if `nginx` or `powershell` is missing, it goes to the shell on its own branch
first.

---

## 7. Decisions for you

1. **Where Docker runs for checking** (the big one). **Decided 2026-11-29: (d) docs only for now**,
   with the rules in §5 (no invented output or numbers). Options were:
   (a) **you install Docker Desktop** (Windows, WSL 2 backend), recommended: it is what most
   learners will use, and brings Compose, Buildx, Scout and a local Kubernetes;
   (b) you install a WSL Ubuntu distribution and I install Docker Engine inside it (Linux
   behaviour, no Desktop licence question, no Desktop-only features);
   (c) both, so Desktop and Linux-host behaviour are both run;
   (d) docs only.
2. **How much DevOps:** (a) keep the name *Docker & DevOps* and keep Track 3's DevOps chapters
   (15–17, 8 lessons) **focused on containers**, linking to the portal's CI/CD Pipelines and
   Kubernetes courses for the rest (recommended); (b) drop the DevOps part and rename the course
   *Docker*; (c) keep a broader DevOps part.
3. **Outline size:** 18 chapters / 59 lessons as above, or about 50 (fold 4.4 into 3.2, 9.5 into
   9.4, 12.1 and 12.2 into one, 16.3 into 15.1, 13.3 and 6.4 into their neighbours' *Common
   mistakes*).
4. **GitHub Actions and accounts:** with docs only, (b) applies: workflows are checked against
   the actions' READMEs and GitHub's docs, no scratch repository; Docker Scout is taught from its
   docs. Options were: (a) a private scratch repository (created after your OK,
   deleted at the end) where the 15.2 workflow really runs and pushes to GHCR, recommended;
   (b) check the workflow file only (syntax and action versions) and say so in the lesson.
   For scanning (11.4): Docker Scout (needs you to sign in with a Docker account) or Trivy run as a
   container (no account).
5. **The app's language:** Node.js (recommended: official `node` image, JavaScript without a build
   step, matches the Clean Architecture course) or Python.
6. **Running example:** Corner Café's ordering app (matches the other revamped courses), or
   something else?
