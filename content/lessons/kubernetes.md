---
slug: kubernetes
title: "Kubernetes"
topic: orchestration
kind: concept
summary: "The parts of a Kubernetes cluster in plain words: the control plane and nodes, and the objects you work with (Pods, Deployments, ReplicaSets and Services)."
goal: "Name the parts of a cluster and what each does, and explain Pods, Deployments, ReplicaSets and Services using the café's API as the example."
requires: [container-orchestration, oci-and-runtimes]
api: ["Pod", "Deployment", "Service"]
aliases: [kubernetes-architecture, kubernetes-pods-and-deployments, kubernetes-services-networking]
tags: [kubernetes, pods, deployments, services]
related: [container-orchestration, cafe-on-kubernetes, deployment-strategies]
---
## Why you need it

> **Key idea:** Kubernetes has its **own** words for things you already know from Docker.

Lesson 17.1 explained what an orchestrator does. Kubernetes does it with a vocabulary of its own:
Pods, Deployments, ReplicaSets, Services, nodes, a control plane. Each maps to something you've met in
Docker and Compose. This lesson connects them, so lesson 17.3 can run the café's API on a cluster. For
much more, the portal has a full Kubernetes course.

## The cluster

> **Key idea:** a **control plane** decides; **nodes** run the containers.

Kubernetes's documentation: a Kubernetes cluster consists of a control plane and one or more worker
nodes.

The **control plane** is the brain:

- **kube-apiserver** exposes the Kubernetes API. Every tool, including the `kubectl` command (lesson
  17.3), talks to it, much like the `docker` client talks to `dockerd`.
- **etcd** is a highly available key-value store that holds all the cluster's data: the desired state.
- **kube-scheduler** assigns each new Pod to a suitable node.
- **kube-controller-manager** runs **controllers**, the reconciliation loops from lesson 17.1.

Each **node** is a machine that runs containers:

- **kubelet** makes sure the Pods assigned to its node are running, with their containers.
- **a container runtime** actually runs them; often containerd (lesson 12.2).
- **kube-proxy** (optional) maintains network rules on the node so Services work.

## Pods

> **Key idea:** a **Pod** is the smallest thing Kubernetes runs: one or more containers together.

Kubernetes doesn't schedule single containers. Its documentation: Pods are the smallest deployable
units of computing that you can create and manage in Kubernetes. A Pod is a group of one or more
containers with shared storage and network resources. Usually a Pod holds one container, here one
instance of the café's API; extra containers in a Pod are helpers that must sit right next to it.

Pods are temporary: if one fails, or its node disappears, it isn't repaired but replaced by a new Pod,
with a new address. Like containers, they're meant to be disposable.

## Deployments and ReplicaSets

> **Key idea:** a **Deployment** keeps the right number of identical Pods running and updates them.

You rarely create Pods yourself. You create a **Deployment**, which says: this Pod template, this
many copies. The Deployment creates a **ReplicaSet**, whose only job is to keep that number of Pods
running, replacing any that disappear. In the documentation's example, the Deployment creates a
ReplicaSet that creates three replicated Pods.

When you change the image in the Deployment, it creates a new ReplicaSet for the new version and
shifts Pods from the old one to the new one gradually: a rolling update (lesson 16.1). By default at
most a quarter of the Pods may be unavailable, and at most a quarter extra may be started, during the
update. The old ReplicaSet is kept, so a rollback is quick.

| Kubernetes | Closest thing you know |
|---|---|
| Pod | one container (or a few that belong together) |
| Deployment | a Compose service with a replica count and update rules |
| ReplicaSet | the part that keeps N copies running |
| Service | the service name from Compose's network |

## Services

> **Key idea:** a **Service** gives a changing set of Pods **one** stable name and address.

Pods come and go, and their addresses change. A **Service** is a method for exposing a network
application that runs as one or more Pods: it picks its Pods by **label** (a key-value tag such as
`app: cafe-api`), gives them one name and address, and spreads requests across the ready ones. It's
the Kubernetes version of Compose's service name (lesson 8.2).

Services come in types:

- **ClusterIP**, the default, exposes the Service on an address inside the cluster only: right for the
  API, which only nginx needs.
- **NodePort** exposes it on each node's IP at a fixed port.
- **LoadBalancer** exposes it externally through a load balancer, typically provided by a cloud.

Settings and secrets have their own objects: a **ConfigMap** stores non-confidential settings, and a
**Secret** a small amount of sensitive data, both handed to Pods as environment variables or files
(compare lessons 5.4 and 11.3).

> **You might think:** Kubernetes runs Docker containers differently from Docker.
>
> **Actually:** it runs the same OCI images through a container runtime such as containerd. The
> café's `cafe-api` image runs unchanged.

## Common mistakes

- **Creating Pods directly.** Nothing replaces them when they fail. Use a Deployment.
- **Using a Pod's address.** It changes when the Pod is replaced; use the Service name.
- **Mismatched labels.** A Service whose selector doesn't match the Pods' labels sends traffic nowhere.
- **Expecting a Pod to be repaired.** Kubernetes replaces it; keep data outside the Pod.

## Recap

- A cluster has a control plane (API server, etcd, scheduler, controller manager) and worker nodes.
- Nodes run Pods with the kubelet and a container runtime.
- A Pod is the smallest deployable unit: one or more containers with shared network and storage.
- A Deployment manages ReplicaSets, which keep N Pods running; image changes roll out gradually.
- A Service gives Pods selected by label one stable name; ClusterIP is the default type.

**You now know the pieces of Kubernetes.** Next, lesson 17.3 runs the café's API on a small local cluster.
