# Declarative vs Imperative

## The Core Difference

| Style | You tell K8s... | Example |
|-------|----------------|---------|
| **Imperative** | *How* to do it (steps) | `kubectl run nginx --image=nginx` |
| **Declarative** | *What* you want (end state) | `kubectl apply -f deployment.yaml` |

## How K8s Uses This

K8s is built around the **declarative model**. You write YAML describing desired state, and the control loop (controller manager) continuously reconciles:

```
actual state → desired state
```

This happens automatically, forever.

![Reconciliation Loop](../assets/diagrams/reconciliation-loop.svg)

## Key Differences in Practice

**Imperative** (fire-and-forget):
```bash
kubectl run nginx --image=nginx
kubectl scale deployment nginx --replicas=3
```
Nothing enforces these after execution. If a pod dies, nobody brings it back.

**Declarative** (self-healing):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
```
```bash
kubectl apply -f deployment.yaml
```
If a pod dies, K8s brings it back because the desired state still says `replicas: 3`.

## The Mental Model

```
Imperative:   "Create 3 pods"         → done, forgotten
Declarative:  "There must be 3 pods"  → enforced forever
```

## Why This Matters

- **Production workloads** always use declarative YAML
- **Imperative commands** are useful for generating YAML scaffolding:
  ```bash
  kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
  ```
  Then edit and `apply`.
- **Declarative files go in Git** → enables GitOps (source of truth for cluster state)

## Related Concepts

- **Reconciliation loop** — the engine behind declarative K8s
- **Operator pattern** — extends declarative model to custom resources
- **Terraform / SQL / React** — same declarative idea in infra, databases, UI

---

*Environment: Docker Desktop on Mac with Kubernetes enabled*
