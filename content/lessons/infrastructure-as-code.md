---
slug: infrastructure-as-code
title: "Infrastructure as code and GitOps"
topic: deployment
kind: concept
summary: "Describing servers, networks and deployments in versioned files: declarative versus step-by-step, Terraform and OpenTofu, and the GitOps principles."
goal: "Explain infrastructure as code and the declarative approach, say what Terraform and OpenTofu do, and describe the four GitOps principles."
requires: [compose-deployments, delivery-pipelines]
api: ["Terraform", "OpenTofu", "GitOps"]
aliases: [declarative-iac-gitops]
tags: [infrastructure-as-code, gitops, terraform, declarative]
related: [compose-deployments, container-orchestration, kubernetes]
---
## Why you need it

> **Key idea:** a server set up **by hand** can't be rebuilt reliably.

The café's server was set up by one developer a year ago: an Ubuntu machine rented from a cloud
provider, Docker installed, a firewall opened for port 80, a DNS name pointing at it. Now the café
wants a second server for testing, exactly like the first. Nobody remembers every step, and the notes
are out of date.

Its containers don't have this problem: the Dockerfile and `compose.yaml` describe them, in Git, and
can be rebuilt any time. **Infrastructure as code (IaC)** applies the same idea to everything around
them: servers, networks, firewalls, DNS.

## Declarative and step-by-step

> **Key idea:** **declarative** files say what should exist; the tool works out the steps.

There are two ways to describe a setup:

- **Step-by-step (imperative):** a script of commands. "Create a server. Install Docker. Open port 80."
  Run it twice and you may get two servers, or an error.
- **Declarative:** a description of the end state. "There is one server of this size, with port 80
  open." A tool compares it with what exists and makes only the changes needed. Run it twice and
  nothing changes the second time.

You've been writing declarative files all along. `compose.yaml` describes services, networks and
volumes; `docker compose up` works out what to create, recreate or leave alone (lesson 8.1). A
Kubernetes manifest (chapter 17) works the same way.

```sequence
@steps
actor file: The file | desired state, in Git @neutral
actor tool: The tool | compares and acts @primary
actor real: What exists | servers, containers @amber
file -> tool: one server, port 80 open
= The file says what should exist, not how to get there.
tool -> real: what is there now?
= The tool reads the current state.
tool -> real: create or change only the difference
= Nothing exists yet, so it creates the server. Next run: nothing to do.
```

## Terraform and OpenTofu

> **Key idea:** Terraform and OpenTofu **create** the infrastructure your containers run on.

**Terraform**, by HashiCorp, is an infrastructure as code tool that lets you build, change and version
cloud and on-premises resources. You describe resources (a virtual server, a firewall rule, a DNS
record, a managed database) in its configuration language; `plan` shows what would change and
`apply` makes the changes through the providers' APIs. **OpenTofu** is an infrastructure as code tool
of the same kind, developed as an open project, that works the same way.

For the café, that means: one set of files describes "a server, its firewall and its DNS name". The
test server is the same files with a different name; rebuilding a broken server takes minutes. The
files live in Git, so every change is reviewed and recorded like code.

Docker's files and IaC tools complement each other: Terraform creates the server; Docker and Compose
decide what runs on it.

## GitOps

> **Key idea:** with **GitOps**, Git holds the desired state and an agent keeps the system matching it.

**GitOps** takes declarative descriptions one step further. The OpenGitOps project lists four
principles:

1. **Declarative:** the system's desired state is expressed declaratively.
2. **Versioned and immutable:** that state is stored in a way that keeps every version and its full
   history, such as Git.
3. **Pulled automatically:** software agents automatically pull the desired state from that source.
4. **Continuously reconciled:** the agents continuously observe the actual state and correct any
   difference from the desired one.

In practice: to deploy `cafe-api:1.4.3`, you don't run commands on a server. You change the version in
a file in Git (through a reviewed pull request), and an agent running next to the system notices the
change and applies it. If someone changes something by hand, the agent puts it back. Rolling back is
reverting a commit.

The best-known GitOps tools work with Kubernetes: **Argo CD**, a declarative GitOps continuous
delivery tool for Kubernetes, and **Flux**, an open and extensible continuous delivery solution for
Kubernetes. Chapter 17 introduces Kubernetes; the portal's Kubernetes course goes further.

> **You might think:** infrastructure as code is only for big companies with many servers.
>
> **Actually:** it pays off from the second server, or the first time a server must be rebuilt. A
> small café gains the same thing as a large company: a setup anyone can recreate exactly.

## Common mistakes

- **Changing servers by hand after describing them in code.** The files no longer match reality.
  Change the files and apply them.
- **Secrets in IaC files in Git.** Use the tools' secret handling, never plain passwords in files.
- **One giant file for everything.** Split by purpose: network, servers, DNS.
- **Thinking Compose replaces Terraform.** Compose runs containers on a machine; IaC tools create the
  machine.

## Recap

- Infrastructure as code describes servers, networks and more in versioned files.
- Declarative files state the desired result; the tool works out and applies the difference.
- Terraform and OpenTofu create and change cloud and on-premises resources from configuration files.
- GitOps: declarative, versioned, pulled automatically, continuously reconciled.
- Argo CD and Flux apply GitOps to Kubernetes.

**You now know how the café's whole setup, not just its containers, can live in Git.** That ends
chapter 16. Next, chapter 17 looks at running containers on many machines, starting with lesson 17.1.
