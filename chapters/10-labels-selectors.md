# Labels, Selectors & Annotations

## Labels

Key-value pairs attached to resources. Used for **selection and grouping**.

```yaml
metadata:
  labels:
    app: myapp
    env: prod
    tier: backend
```

## Working with Labels

```bash
# Filter resources by label
kubectl get pods -l app=myapp
kubectl get pods -l env=prod,tier=backend   # multiple labels (AND)

# Add a label to a running pod
kubectl label pod mypod env=prod

# Overwrite an existing label
kubectl label pod mypod env=staging --overwrite

# Remove a label (note the minus sign)
kubectl label pod mypod env-

# Show labels as columns
kubectl get pods --show-labels
```

## Selectors

How resources **find each other**. This is the glue that connects Services → Pods, Deployments → ReplicaSets, etc.

```yaml
# In a Service — routes traffic to pods with these labels
spec:
  selector:
    app: myapp
    tier: backend

# In a Deployment — manages pods with these labels
spec:
  selector:
    matchLabels:
      app: myapp
```

### Why This Matters

If the selector doesn't match the pod labels, **nothing connects**:
- Service won't route traffic to pods
- Deployment won't manage pods
- This is the #1 cause of "my service can't reach my pods"

## Annotations

Key-value pairs for **metadata that isn't used for selection**. Used by tools, controllers, and humans.

```yaml
metadata:
  annotations:
    description: "Main API server"
    git-commit: "abc123"
    prometheus.io/scrape: "true"
    prometheus.io/port: "9090"
```

### Labels vs Annotations

| | Labels | Annotations |
|---|--------|------------|
| **Purpose** | Selection & grouping | Metadata & config |
| **Used by** | K8s selectors, services | External tools, humans |
| **Constraints** | 63 chars, alphanumeric | Large values OK |
| **Example** | `app: myapp` | `description: "..."` |

## Common Patterns

```bash
# Find pods NOT in production
kubectl get pods -l 'env!=prod'

# Set-based selectors
kubectl get pods -l 'env in (prod, staging)'
kubectl get pods -l 'tier notin (frontend)'

# Check if a label exists
kubectl get pods -l 'app'
```

---

*Environment: Docker Desktop on Mac with Kubernetes enabled*
