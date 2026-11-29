---
slug: secrets
title: "Secrets"
topic: security
kind: concept
summary: "Why passwords in ENV, ARG or copied files leak from images, how build secrets reach one RUN step, and how Compose secrets pass the café's password safely."
goal: "Explain how secrets leak into images and settings, use a build secret in a RUN step, and pass the database password to containers as a Compose secret file."
requires: [environment-variables, compose-variables, buildkit]
api: ["RUN --mount=type=secret", "--secret", "secrets:"]
aliases: [secrets-hygiene, buildkit-secrets]
tags: [security, secrets, passwords, compose]
related: [environment-variables, compose-variables, image-vulnerabilities]
---
## Why you need it

> **Key idea:** anything written into an image can be **read** by anyone who has the image.

The café's database password has travelled a long way: an environment variable in lesson 6.2, a
`.env` file in lesson 8.4. That's fine on a laptop. On the server, the password protects every
order and customer, and images get pushed to registries, pulled onto other machines and inspected.
This lesson shows where secrets leak and the two Docker features that keep them safe: **build
secrets** and **Compose secrets**.

> **Secret:** any value that gives access: passwords, API keys, tokens, private keys.

## How secrets leak

> **Key idea:** **ENV**, **ARG** and **COPY** all leave the value inside the image.

- **`ENV DB_PASSWORD=...`** stores the value in the image's settings. `docker image inspect` shows it to
  anyone with the image.
- **`ARG`** with `--build-arg`: Docker's reference warns that build arguments are visible in the
  `docker history` command (lesson 5.4).
- **`COPY .env ./`** puts the file in a layer. Deleting it in a later step doesn't help: the earlier
  layer still contains it (lesson 9.1).
- **`docker run -e` or Compose `environment:`** keeps it out of the image, but `docker inspect` on the
  container shows it, and so does every process inside that can read the environment.

Docker's build documentation sums it up: build arguments and environment variables are inappropriate
for passing secrets, because they persist in the final image.

## Build secrets

> **Key idea:** a build secret is available to **one** `RUN` step, then it's gone.

Sometimes the **build** needs a secret, for example a token to install a package from the café's
private npm registry. BuildKit (lesson 9.4) can mount a secret into a single step. Docker's
documentation: secret mounts are temporarily available inside the build container, for the duration
of the build instruction.

Pass the secret to the build, from a file or an environment variable:

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t cafe-api:1.3 .
```

and mount it in the step that needs it:

```docker
# cafe/api/Dockerfile (runtime stage, changed line)
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci --omit=dev
```

During that one step, npm finds its configuration with the token at `/root/.npmrc`. The file is not
written into any layer, so `docker history` and the finished image show nothing of it. Without `target`, a secret is mounted at `/run/secrets/<id>`. Instead of `src=` you can
use `env=NAME` to take the value from an environment variable.

## Compose secrets

> **Key idea:** a Compose secret arrives as a **file**, not as an environment variable.

For the running app, Compose offers secrets: a value from a file on the host, mounted read-only into
the containers that ask for it. Compose's documentation: secrets are mounted as a file in
`/run/secrets/<secret_name>` inside the container.

```yaml
# cafe/compose.yaml (secrets)
services:
  api:
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

- The top-level `secrets:` declares the secret and where its value comes from.
- Each service lists the secrets it may read; other services don't get them.
- **The `postgres` image reads it directly.** Its documentation says `_FILE` may be appended to some
  of its variables: `POSTGRES_PASSWORD_FILE` points to a file holding the password, instead of the
  password itself.

The café's API needs one change to read the file. The other settings still come from `PGHOST`,
`PGUSER` and `PGDATABASE`, which `pg` reads by itself:

```javascript
// cafe/api/server.js (changed lines)
const fs = require("node:fs");
const pool = new Pool({
  password: fs.readFileSync(process.env.DB_PASSWORD_FILE, "utf8").trim(),
});
```

`trim()` removes the line break at the end of the file. The password is now in exactly one place on
the server, a file only the administrator can read, and in no image, no Compose file and no
environment variable. Keep `secrets/` out of Git and out of every build context.

> **You might think:** an `ARG` is safe for a password because it isn't in the running container.
>
> **Actually:** it is visible in the image's history. Use a build secret (`--secret`) for anything
> the build needs.

## Common mistakes

- **Passwords in `ENV`, `ARG` or a copied file.** All three end up readable in the image.
- **Deleting a secret in a later step.** The earlier layer still has it.
- **Secrets in the Git repository.** Keep secret files out of Git, and commit an example file instead.
- **Logging settings at start-up.** Printing the configuration can print the password into the logs.
- **Assuming a secret file is encrypted.** It's protected by who can read it on the host and in the
  container, nothing more. Limit access to the file.

## Recap

- `ENV`, `ARG` and copied files leave secrets readable in the image.
- `--secret` with `RUN --mount=type=secret` gives one build step a secret without storing it.
- Compose secrets come from a file and are mounted at `/run/secrets/<name>` in the services that list them.
- Images such as `postgres` accept `_FILE` variables that point to a secret file.
- Apps should read secrets from files, not from environment variables, on servers.

**You now know how to keep the café's passwords out of images and settings.** Next, lesson 11.4
checks the café's images for known security holes.
