---
slug: cafe-on-kubernetes
title: "The café on Kubernetes"
topic: orchestration
kind: task
summary: "Run the café's API on a local Kubernetes cluster: a Deployment with three Pods and a readiness probe, a Service, and kubectl to scale, update and roll back."
goal: "Create a local cluster, load an image into it, apply a Deployment and a Service, and use kubectl to inspect, reach, scale, update and roll back the API."
requires: [kubernetes, multi-stage-builds, startup-order-and-health-checks]
api: ["kubectl apply", "kubectl rollout", "kind load docker-image"]
aliases: [kubectl-basics]
tags: [kubernetes, kubectl, kind, deployments]
related: [kubernetes, deployment-strategies, container-orchestration]
---
## Why you need it

> **Key idea:** the café's **same image** runs on Kubernetes, described by two small files.

Lesson 17.2 named the pieces. Now you'll see them work: three copies of the café's API, kept running by
a Deployment, reachable through a Service, and updated with a rolling update. Everything runs on a
small cluster on your own computer, so nothing here touches the café's server.

The scope is deliberately small: only the API, which answers `/health` without a database. Running
PostgreSQL on Kubernetes needs storage that survives Pods moving between nodes, which the portal's
Kubernetes course covers.

## Try it

**Step 1. A local cluster.** Two options, both running Kubernetes inside Docker containers:

- **kind**, a tool for running local Kubernetes clusters using Docker container "nodes". Install it as
  described on kind.sigs.k8s.io, then run `kind create cluster`.
- **Docker Desktop**: open the Dashboard, select the **Kubernetes** view, **Create cluster**, choose
  **kind** or **Kubeadm**, and **Create**.

You also need **kubectl**, Kubernetes's command-line tool (see kubernetes.io if `kubectl version` isn't
found). `kubectl get nodes` lists the cluster's nodes once it's ready.

**Step 2. Give the cluster the image.** The cluster's nodes have their own image store, so your
`cafe-api:1.2` isn't there yet. If you created the cluster with the kind tool:

```bash
kind load docker-image cafe-api:1.2
```

With Docker Desktop's cluster, or any other, push the image to a registry the cluster can pull from
instead (lesson 10.1), and use that full name in the Deployment. The kind
documentation warns: don't use a `:latest` tag. Kubernetes's default pull policy is `IfNotPresent`
(use a local copy if there is one) unless the tag is `:latest`, in which case it always tries to pull.

**Step 3. The Deployment.**

```yaml
# k8s/api-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cafe-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cafe-api
  template:
    metadata:
      labels:
        app: cafe-api
    spec:
      containers:
        - name: api
          image: cafe-api:1.2
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            periodSeconds: 5
```

- **`replicas: 3`**: the desired state, three Pods.
- **`selector`** and the template's **`labels`** connect the Deployment to its Pods.
- **`readinessProbe`**: Kubernetes's health check (lesson 8.3). A Pod gets traffic only while `/health`
  answers.

**Step 4. The Service.**

```yaml
# k8s/api-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: cafe-api
spec:
  selector:
    app: cafe-api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
```

It selects every Pod labelled `app: cafe-api` and offers them under the name `cafe-api`, port 80,
forwarding to the containers' port 3000. Its type is ClusterIP, the default: reachable only inside the
cluster.

**Step 5. Apply and look.**

```bash
kubectl apply -f k8s/
kubectl get deployments
kubectl get pods
kubectl describe pods -l app=cafe-api
kubectl logs deployment/cafe-api
```

`apply` sends the desired state; `get pods` lists three Pods, each `Running` and ready; `describe`
shows events such as image pulls and probe results; `logs` shows the API's start-up line.

**Step 6. Reach it.** A ClusterIP Service isn't reachable from your computer, but `kubectl` can forward
a local port to it:

```bash
kubectl port-forward service/cafe-api 8080:80
```

While it runs, `http://localhost:8080/health` answers `ok`. Press Ctrl+C to stop forwarding.

**Step 7. Self-healing and scaling.** Delete one Pod with `kubectl delete pod <name>` (a name from
`kubectl get pods`) and list the Pods again: a new one has already replaced it. Then:

```bash
kubectl scale deployment/cafe-api --replicas=5
```

Two more Pods start; the Service includes them as soon as they're ready.

**Step 8. Roll out and roll back.** Make the next version available to the cluster (here with kind),
then change the image:

```bash
kind load docker-image cafe-api:1.3
kubectl set image deployment/cafe-api api=cafe-api:1.3
kubectl rollout status deployment/cafe-api
kubectl rollout undo deployment/cafe-api
```

`set image` starts a rolling update (lesson 16.1); `rollout status` follows it until every new Pod is
ready; `rollout undo` goes back to the previous version. In real use, you'd change the image in the
YAML file and `kubectl apply` it, so the file in Git stays the truth (lesson 16.3).

> **You might think:** you need a different image to run on Kubernetes.
>
> **Actually:** it's the same OCI image. What changes is the description around it: YAML for
> Kubernetes instead of `compose.yaml`.

## Common mistakes

- **Using `:latest`.** The cluster tries to pull it from a registry and may not find your local copy.
- **Forgetting to load or push the image.** Pods show an image pull error; check `kubectl describe pods`.
- **Labels that don't match.** The Deployment's selector, the Pod labels and the Service's selector
  must all agree.
- **Changing things with `kubectl` only.** The YAML in Git no longer matches; update the files.

## Recap

- kind or Docker Desktop runs a local Kubernetes cluster in containers.
- `kind load docker-image` puts a local image into the cluster; avoid `:latest`.
- A Deployment sets the Pods and their readiness probe; a Service gives them one name.
- `kubectl apply`, `get`, `describe`, `logs` and `port-forward` deploy, inspect and reach the API.
- `kubectl scale`, `set image`, `rollout status` and `rollout undo` scale, update and roll back.

**You now know how the café's API runs on Kubernetes.** That ends chapter 17. Next, chapter 18 puts
the whole course together in one final project.
