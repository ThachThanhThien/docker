---
slug: image-vulnerabilities
title: "Image vulnerabilities"
topic: security
kind: task
summary: "Check the café's images for known security holes with Docker Scout, fix most of them with newer or smaller bases, and record what's inside with attestations."
goal: "Explain what a CVE is, scan an image with docker scout cves, reduce findings with fresh, smaller or hardened bases, and add SBOM and provenance."
requires: [base-images, layer-caching, tagging-strategies]
api: ["docker scout cves", "--sbom", "--provenance"]
aliases: [vulnerability-scanning, base-image-provenance]
tags: [security, scanning, cve, sbom]
related: [base-images, secrets, delivery-pipelines]
---
## Why you need it

> **Key idea:** most of an image's code was written by **someone else**, and some of it has known holes.

The café wrote a few dozen lines of JavaScript. Its image also contains a Linux distribution's
libraries and tools, Node.js and the `pg` package with its dependencies. Security researchers keep
finding flaws in that kind of software, and each one gets published. An image built in March can be
full of known holes by June without anyone changing a line. Scanning tells you which ones, and
rebuilding usually fixes most of them.

## CVEs

> **Key idea:** a **CVE** is a public, numbered record of one known security flaw.

> **CVE (Common Vulnerabilities and Exposures):** an identifier of the form `CVE-YEAR-NUMBER` for one
> publicly known security flaw in one piece of software, with the affected versions and a severity.

A scanner works out which software and versions an image contains, then looks them up in databases
of known vulnerabilities. The result is a list: which package, which CVE, how severe (critical, high,
medium, low), and in which version it's fixed, if a fix exists.

## Try it

Docker's scanner is **Docker Scout**, a service and command-line tool that comes with Docker Desktop.
It builds a list of what the image contains and matches it against a vulnerability database.

**Step 1. Scan the café's API image.**

```bash
docker scout cves cafe-api:1.2
```

`docker scout cves` analyzes an image for vulnerabilities. Without an image name it uses the most
recently built one. The output groups the findings by package and severity. Depending on your setup,
Scout may ask you to sign in with a Docker account first.

**Step 2. Read where the findings come from.** Nearly all of them will be in the base image's
packages: the Debian libraries of `node:26-slim`, and Node.js itself. Few, if any, will be in the
café's own code or in `pg`.

**Step 3. Rebuild on a fresh base.**

```bash
docker build --pull -t cafe-api:1.3 .
docker scout cves cafe-api:1.3
```

`--pull` fetches the newest `node:26-slim` (lesson 9.1). Official images are rebuilt regularly with
security fixes, so a rebuild alone often removes many findings. Compare the two lists.

## Reducing findings

> **Key idea:** the best fix is **less** software and **newer** software.

In order of effort:

1. **Rebuild regularly with `--pull`.** Fixes in the base image only reach you when you rebuild. The
   café's pipeline rebuilds on every change and once a week (lesson 15.2).
2. **Update your own dependencies.** `npm` reports and updates vulnerable packages in
   `package-lock.json`; then rebuild.
3. **Use a smaller base.** Every package not in the image is a package that can't have a CVE. `-slim`
   instead of the full image, or a distroless image (lesson 9.3).
4. **Use a hardened base.** Docker Hardened Images are continuously scanned and patched to keep known
   vulnerabilities to a minimum, and their core features are free (lesson 9.3).
5. **Judge what's left.** Not every finding affects you: a flaw in a tool your app never runs is less
   urgent than one in Node.js itself. Fix critical and high findings first.

> **You might think:** an image with zero findings is secure.
>
> **Actually:** a scanner only knows published flaws in software it recognises. It says nothing
> about your own code, your settings or flaws nobody has reported yet. Scanning is one layer of
> protection among several.

## What's inside: SBOM and provenance

> **Key idea:** **attestations** record what an image contains and how it was built.

Two records make images easier to trust and to check later. BuildKit can attach them to an image as
**attestations**:

- An **SBOM** (software bill of materials) is a list of software artifacts an image contains: every
  package and version. Scanners use it, and you can check it when a new CVE is announced.
- **Provenance** records how an image was built: from which source, with which build steps and
  options.

```bash
docker buildx build --sbom=true --provenance=mode=max -t cafe-api:1.3 .
```

Attestations are stored next to the image and travel with it when it's pushed to a registry. With the
default builder, they need the containerd image store (the default since Docker Engine 29, lesson
9.5). The café's pipeline adds both when it publishes images (lesson 15.2).

## Common mistakes

- **Scanning once and never again.** New CVEs are published every day. Scan and rebuild regularly.
- **Fixing findings by hand inside containers.** Changes vanish with the container; rebuild the image.
- **Ignoring the base image.** Most findings come from it; update it or pick a smaller one.
- **Treating every finding as equally urgent.** Start with critical and high findings in software
  the app actually uses.

## Recap

- A CVE is a public record of one known security flaw in one piece of software.
- `docker scout cves image` lists an image's known vulnerabilities by package and severity.
- Most findings come from the base image; `docker build --pull` and regular rebuilds fix many.
- Fewer and newer packages mean fewer findings: slim, distroless or hardened bases.
- SBOM and provenance attestations record what an image contains and how it was built.

**You now know how to find and reduce known holes in the café's images.** Next, lesson 11.5 protects
the most powerful thing on a Docker host: the daemon's socket.
