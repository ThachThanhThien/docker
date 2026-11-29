# Docker & DevOps course outline

Generated from `revamp/outline.json` by `revamp/build.py`. Status: ⬜ to write, ✅ written and checked.
"Old bites" become `aliases` (old URLs and progress move to the new lesson); "Old lessons" are the React-era lessons in `legacy.json`.

## Track: Foundations (beginner)

_From "what is a container" to the café's order API running in an image you built yourself._

### 1. Containers

_What a container is, and how it differs from a virtual machine._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 1.1 | **Containers** | `containers` | Concept | The café's "works on my machine" problem; a container = an app plus everything it needs, isolated from the rest of the computer; image vs. container. | `what-is-a-container` | L1 | ✅ |
| 1.2 | **Containers and virtual machines** | `containers-and-virtual-machines` | Concept | What a kernel is; a VM brings its own OS, a container shares the host's kernel; size and start-up measured; why Docker on Windows and macOS runs a small Linux VM. | `containers-vs-vms` | L1 | ✅ |

### 2. Docker

_The pieces Docker is made of, and getting it onto your computer._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 2.1 | **Docker Engine and Docker Desktop** | `docker-engine-and-desktop` | Concept | Client, daemon (dockerd) and API, registries; what docker run asks the daemon to do (stepped diagram); Docker Desktop = Engine in a VM plus a GUI, and its licence terms. | `docker-architecture`, `docker-desktop-vs-engine` | L1 | ✅ |
| 2.2 | **Installing Docker** | `installing-docker` | How-to | Docker Desktop on Windows (WSL 2) and macOS, Docker Engine on Linux; docker version, docker run hello-world and what its output says; the docker group warning. | *(new)* | L2 | ✅ |

### 3. Running containers

_Start, stop, reach and look inside containers._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 3.1 | **The docker run command** | `docker-run` | How-to | Serve a placeholder café page with nginx: -d, --name, --rm, -p 8080:80, docker ps; what happened step by step (pull, create, start). | `running-first-container`, `docker-run-flags` | L2 | ✅ |
| 3.2 | **The container lifecycle** | `container-lifecycle` | Concept | Created, running, paused, exited; stop, start, restart, kill, rm; files survive a stop but not rm; exit codes in brief. | `container-lifecycle-states`, `lifecycle-commands`, `removing-containers` | L4 | ✅ |
| 3.3 | **Published ports** | `published-ports` | Concept | A container has its own network; -p host:container; binding to 127.0.0.1; port already allocated; EXPOSE only documents a port. | `port-publishing`, `port-publishing-vs-expose` | L4 | ✅ |
| 3.4 | **Logs and shells** | `logs-and-shells` | How-to | docker logs -f --tail, docker exec -it ... sh, docker inspect --format, docker stats. | `container-logs`, `executing-commands`, `docker-inspect-formatting` | L4, L15 | ✅ |

### 4. Images

_What an image is made of, how it is named, where it comes from, and the disk space it takes._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 4.1 | **Images and layers** | `images-and-layers` | Concept | An image = read-only layers plus settings; layers shared between images; each container's thin writable layer (stepped diagram); docker image history. | `image-layers` | L3 | ✅ |
| 4.2 | **Tags and digests** | `tags-and-digests` | Concept | name:tag, why latest is just a name, digests pin one exact image, pulling by digest; one tag for several platforms in brief. | `tags-and-digests`, `pulling-and-inspecting-images` | L3 | ✅ |
| 4.3 | **Docker Hub** | `docker-hub` | Concept | Registries; Docker Official Images and verified publishers; pull limits; how to choose an image: official, maintained, small. | `docker-hub` | L3 | ✅ |
| 4.4 | **Disk space** | `disk-space` | How-to | What fills the disk; docker system df; each prune command and what it deletes (volumes only when asked). | `clean-system-prune` | L4 | ✅ |

### 5. Dockerfiles

_Build your own image for the café's order API, start it the right way and configure it._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 5.1 | **Dockerfiles** | `dockerfiles` | How-to | The order API's first Dockerfile: FROM, WORKDIR, COPY, RUN npm ci, CMD; docker build -t cafe-api .; run it and call it with curl. | `dockerfile-anatomy`, `dockerfile-instruction-reference` | L5 | ✅ |
| 5.2 | **The build context** | `build-context` | Concept | What docker build . sends to the builder; COPY paths are relative to it; .dockerignore for node_modules, .env, .git. | `build-context-dockerignore` | L5 | ✅ |
| 5.3 | **CMD and ENTRYPOINT** | `cmd-and-entrypoint` | Concept | Exec form vs. shell form; the main process (PID 1) and signals; why docker stop sometimes takes 10 seconds; --init and STOPSIGNAL. | `cmd-vs-entrypoint`, `exec-vs-shell-form`, `stop-signals-and-exit-codes` | L5 | ✅ |
| 5.4 | **Environment variables and build arguments** | `environment-variables` | Concept | ENV defaults, -e, --env-file; settings live outside the image; ARG vs. ENV and their scope; why neither is a place for passwords. | `arg-vs-env`, `environment-files` | L8 | ✅ |
| 5.5 | **A container that exits at once** | `container-exits-at-once` | Fix it | The API container stops right after it starts: exit code and logs, a wrong CMD, a missing file, a process that goes to the background; a shell in the image to look. | `debugging-crashing-containers` | L15 | ✅ |
| 5.6 | **Project: the order API in a container** | `project-order-api-container` | Project | Dockerfile, .dockerignore, PORT from the environment, build, run, test, stop cleanly, rebuild after a code change. | *(new)* | L5 | ✅ |

## Track: Multi-container apps (intermediate)

_Data, networks, Docker Compose, faster and smaller builds, and registries._

### 6. Data

_Where a container's files live, and how to keep the data that matters._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 6.1 | **The writable layer** | `writable-layer` | Concept | Copy-on-write in plain words; why orders vanish after docker rm; why databases never keep data there. | `writable-layer-storage`, `storage-best-practices` | L6 | ✅ |
| 6.2 | **Volumes** | `volumes` | How-to | A named volume for PostgreSQL; docker volume commands; it survives rm; backup and restore with a helper container; volume drivers in brief. | `named-volumes`, `volume-inspection-backup`, `volume-drivers-and-plugins` | L6 | ✅ |
| 6.3 | **Bind mounts** | `bind-mounts` | How-to | Mount the café's site folder into nginx and edit live; -v vs. --mount; read-only mounts; slow mounts from the Windows file system; tmpfs for scratch files. | `bind-mounts`, `tmpfs-mounts` | L6 | ✅ |
| 6.4 | **Permission denied on a volume** | `volume-permission-denied` | Fix it | The app (not running as root) can't write to its volume: who owns the files (user ids), and three fixes. | `volume-permissions` | L6 | ✅ |

### 7. Networking

_How containers reach each other and the outside world._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 7.1 | **Container networks** | `container-networks` | Concept | The default bridge network, each container's own address, how -p fits in; host and none; macvlan and ipvlan in two sentences. | `default-bridge-network`, `host-and-none-networking`, `macvlan-and-ipvlan` | L7 | ✅ |
| 7.2 | **User-defined networks** | `user-defined-networks` | How-to | Create cafe-net, run PostgreSQL and the API on it, reach the database by name; why the default bridge has no names; keeping networks apart. | `user-defined-bridge`, `custom-networks-cli`, `network-security-isolation` | L7 | ✅ |
| 7.3 | **Containers that can't reach each other** | `unreachable-containers` | Fix it | ECONNREFUSED / ENOTFOUND: localhost inside a container, the default bridge, different networks, an app listening on 127.0.0.1, published vs. internal port. | `container-dns-troubleshooting` | L7 | ✅ |

### 8. Docker Compose

_Describe the whole café app in one file and start it with one command._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 8.1 | **Docker Compose** | `docker-compose` | How-to | compose.yaml for web + api + db; docker compose up -d, ps, logs, down; the Compose Specification; version: is obsolete. | `compose-specification`, `compose-services-and-build`, `compose-up-and-down` | L11 | ✅ |
| 8.2 | **Compose networks and volumes** | `compose-networks-and-volumes` | Concept | The project network and service names; named volumes in Compose; what down and down -v remove; publishing only the web port. | `compose-networking-dns`, `compose-named-volumes` | L11 | ✅ |
| 8.3 | **Startup order and health checks** | `startup-order-and-health-checks` | Concept | depends_on starts containers in order but doesn't wait for ready; healthcheck and condition: service_healthy; the HEALTHCHECK instruction. | `compose-depends-on-health`, `healthcheck-instruction` | L12 | ✅ |
| 8.4 | **Variables in Compose** | `compose-variables` | How-to | ${VAR:-default}, the .env file vs. env_file:, docker compose config to see the result. | `compose-env-interpolation` | L12 | ✅ |
| 8.5 | **Compose for development** | `compose-for-development` | How-to | compose.override.yaml, -f, profiles for extra tools, docker compose watch for live code changes. | `compose-profiles-and-overrides` | L12 | ✅ |
| 8.6 | **Project: the café app with Compose** | `project-cafe-compose` | Project | nginx serving the site and forwarding /api, the API, PostgreSQL with a volume and health check, settings in .env; one command to start it all. | *(new)* | L11, L12 | ✅ |

### 9. Image builds

_Faster builds and smaller images._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 9.1 | **Layer caching** | `layer-caching` | Concept | When a step is reused and when everything after it is rebuilt (stepped diagram); copy package*.json first; one RUN that installs and cleans up. | `layer-caching-order`, `combining-run-commands` | L9 | ✅ |
| 9.2 | **Multi-stage builds** | `multi-stage-builds` | How-to | A build stage and a small runtime stage; COPY --from; --target; measured image sizes before and after. | `multi-stage-builds`, `copy-from-stages` | L10 | ✅ |
| 9.3 | **Base images** | `base-images` | Concept | Full, -slim, Alpine (musl), distroless, scratch: sizes measured for the café API, and what each costs you. | `minimal-base-images` | L10 | ✅ |
| 9.4 | **BuildKit** | `buildkit` | Concept | BuildKit is the default builder; docker buildx; cache mounts for npm; builders and build output in brief. | `buildkit-features`, `buildkit-cache-mounts` | L16 | ✅ |
| 9.5 | **Multi-platform images** | `multi-platform-images` | How-to | amd64 vs. arm64; docker buildx build --platform; emulation and its speed; one tag that serves both. | `docker-buildx-multiarch` | L16 | ✅ |

### 10. Registries

_Share images between machines, and name them so you always know what runs._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 10.1 | **Image registries** | `image-registries` | How-to | Tag and push to a registry, pull it elsewhere; a local registry for practice; Docker Hub and GHCR login; private repositories; credential helpers. | `private-registries-auth`, `github-container-registry` | L13 | ✅ |
| 10.2 | **Tagging strategies** | `tagging-strategies` | Concept | Version tags, git commit tags, latest, immutable tags, deploying by digest; cleaning up old images in a registry. | `tagging-strategies`, `image-retention-and-cleanup` | L13 | ✅ |

## Track: Docker in production (advanced)

_Deep dives, picked as you need them: security, how containers work, reliability, observability, CI/CD, deployment and orchestration._

### 11. Security

_Make the café's containers hard to break into and hard to misuse._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 11.1 | **Non-root containers** | `non-root-containers` | How-to | Containers run as root by default; USER (the node user in the official image); --user; rootless mode in brief. | `non-root-user` | L14 | ✅ |
| 11.2 | **Capabilities and read-only containers** | `capabilities-and-read-only` | How-to | --cap-drop ALL, --cap-add, no-new-privileges, --read-only plus tmpfs; why --privileged is dangerous. | `dropping-linux-capabilities`, `read-only-rootfs` | L14 | ✅ |
| 11.3 | **Secrets** | `secrets` | Concept | Why ENV, ARG and COPY leak passwords (image history); build secrets; Compose secrets in /run/secrets. | `secrets-hygiene`, `buildkit-secrets` | L14 | ✅ |
| 11.4 | **Image vulnerabilities** | `image-vulnerabilities` | How-to | What a CVE is; scanning the café image; fixing by updating the base image; SBOMs and provenance in brief. | `vulnerability-scanning`, `base-image-provenance` | L14 | ✅ |
| 11.5 | **The Docker socket** | `docker-socket` | Concept | Access to the daemon = root on the host; the docker group; mounting /var/run/docker.sock; the API over TCP needs TLS. | `docker-daemon-security` | L14 | ✅ |

### 12. Under the hood

_The Linux features and the standards that make containers work._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 12.1 | **Namespaces and cgroups** | `namespaces-and-cgroups` | Concept | What a container's process can see (namespaces) and use (cgroups), shown on a running container. | `namespaces-and-cgroups` | L1 | ✅ |
| 12.2 | **OCI and container runtimes** | `oci-and-runtimes` | Concept | The three OCI specs; dockerd → containerd → runc; the containerd image store; other tools that run the same images. | `oci-standards` | L1 | ✅ |

### 13. Reliability

_Keep the café running when a process crashes or runs out of memory._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 13.1 | **Restart policies** | `restart-policies` | Concept | no, on-failure, always, unless-stopped; in Compose; what they do after a reboot. | `container-restart-policies` | L8 | ✅ |
| 13.2 | **Resource limits** | `resource-limits` | How-to | --memory, --cpus; the out-of-memory kill and exit code 137; docker stats; limits in Compose. | `container-resource-limits` | L15 | ✅ |
| 13.3 | **A container that keeps restarting** | `restarting-containers` | Fix it | The API restarts every few minutes at lunchtime: docker inspect state, OOMKilled, an unhealthy health check, a crash loop with a restart policy. | *(new)* | L15 | ✅ |

### 14. Observability

_See what the café's containers are doing: logs and metrics._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 14.1 | **Logging** | `logging` | Concept | Write to stdout/stderr; logging drivers (json-file, local); log rotation; structured JSON logs. | `docker-logs-and-drivers`, `structured-json-logging` | L15, L23 | ✅ |
| 14.2 | **Metrics** | `metrics` | How-to | Logs, metrics and traces in plain words; a /metrics endpoint on the API; Prometheus in the Compose file scraping it. | `three-pillars-observability`, `prometheus-metrics-scraping` | L23 | ✅ |

### 15. CI/CD pipelines

_Build, test and publish the café image automatically on every change._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 15.1 | **Delivery pipelines** | `delivery-pipelines` | Concept | DevOps in one paragraph; build, test, scan, push, deploy for an image; build once, deploy the same image everywhere (Twelve-Factor). | `devops-pipeline-stages`, `twelve-factor-containers` | L17 | ✅ |
| 15.2 | **Image builds in GitHub Actions** | `github-actions-builds` | How-to | A workflow that builds the café image, tags it (metadata-action), pushes it to GHCR with GITHUB_TOKEN and permissions, and reuses the build cache (type=gha). | `github-actions-docker-build`, `github-actions-cache`, `pushing-to-ghcr-actions` | L18 | ✅ |

### 16. Deployment

_Ship a new version of the café without breaking it, and roll back when you must._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 16.1 | **Deployment strategies** | `deployment-strategies` | Concept | Recreate, rolling, blue-green, canary; health gates; rolling back to the previous tag. | `recreate-vs-rolling-deployment`, `blue-green-deployments`, `canary-deployments-health-gates` | L19 | ✅ |
| 16.2 | **Deployments with Compose** | `compose-deployments` | How-to | Update the café on one server: pull a new tag, docker compose up -d --wait, roll back; a blue-green switch with nginx. | *(new)* | L19 | ✅ |
| 16.3 | **Infrastructure as code and GitOps** | `infrastructure-as-code` | Concept | Declarative vs. step-by-step; Terraform/OpenTofu and GitOps tools in brief; where Compose files and Kubernetes manifests fit. | `declarative-iac-gitops` | L22 | ✅ |

### 17. Orchestration

_When one server is not enough: orchestrators and a first look at Kubernetes._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 17.1 | **Container orchestration** | `container-orchestration` | Concept | What one server can't do; Swarm, Kubernetes and managed services compared; desired state. | `why-orchestration`, `docker-swarm-vs-kubernetes` | L20 | ✅ |
| 17.2 | **Kubernetes** | `kubernetes` | Concept | Control plane and nodes; Pods, Deployments, ReplicaSets, Services, in plain words. | `kubernetes-architecture`, `kubernetes-pods-and-deployments`, `kubernetes-services-networking` | L21 | ✅ |
| 17.3 | **The café on Kubernetes** | `cafe-on-kubernetes` | How-to | A Deployment and a Service for the API on a local cluster; kubectl apply, get, describe, logs, scale, a rolling update. | `kubectl-basics` | L21 | ✅ |

### 18. Final project

_Everything together: build, ship and run the café._

| # | Lesson | Slug | Kind | Content | Old bites | Old lessons | Status |
|---|---|---|---|---|---|---|---|
| 18.1 | **Project: build, ship and run the café** | `capstone-containerize-ship-operate` | Project | A hardened multi-stage image, Compose with health checks and limits, a workflow that pushes to GHCR, a deploy with a health gate and a rollback, logs and metrics. | `capstone-containerize-ship-operate` | L24 | ✅ |

## Old React lessons

| Old | Slug | New lessons |
|---|---|---|
| L1 | `what-is-docker` | containers, containers-and-virtual-machines, docker-engine-and-desktop |
| L2 | `installing-docker` | installing-docker, docker-run |
| L3 | `images-and-docker-hub` | images-and-layers, tags-and-digests, docker-hub |
| L4 | `managing-containers` | container-lifecycle, published-ports, logs-and-shells, disk-space |
| L5 | `your-first-dockerfile` | dockerfiles, build-context, cmd-and-entrypoint |
| L6 | `volumes-and-bind-mounts` | writable-layer, volumes, bind-mounts |
| L7 | `container-networking` | container-networks, user-defined-networks |
| L8 | `configuration-and-lifecycle` | environment-variables, restart-policies |
| L9 | `dockerfile-best-practices` | layer-caching |
| L10 | `multi-stage-builds` | multi-stage-builds, base-images |
| L11 | `docker-compose-basics` | docker-compose, compose-networks-and-volumes |
| L12 | `docker-compose-in-depth` | startup-order-and-health-checks, compose-variables, compose-for-development |
| L13 | `registries-and-tagging` | image-registries, tagging-strategies |
| L14 | `container-security` | non-root-containers, capabilities-and-read-only, secrets, image-vulnerabilities, docker-socket |
| L15 | `logging-and-debugging` | logs-and-shells, container-exits-at-once, resource-limits, logging |
| L16 | `buildkit-and-multi-platform` | buildkit, multi-platform-images |
| L17 | `devops-and-cicd` | delivery-pipelines |
| L18 | `cicd-with-github-actions` | github-actions-builds |
| L19 | `deployment-strategies` | deployment-strategies, compose-deployments |
| L20 | `orchestration-concepts` | container-orchestration |
| L21 | `introduction-to-kubernetes` | kubernetes, cafe-on-kubernetes |
| L22 | `infrastructure-as-code` | infrastructure-as-code |
| L23 | `observability` | logging, metrics |
| L24 | `capstone-containerize-ship-operate` | capstone-containerize-ship-operate |

**18 chapters, 59 lessons**, 59 written.
