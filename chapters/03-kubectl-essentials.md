# kubectl Essentials

## Core Commands

| Command | What it does |
|---------|-------------|
| `kubectl get <resource>` | List resources (pods, services, deployments, etc.) |
| `kubectl get all` | List common resources in current namespace |
| `kubectl describe <resource> <name>` | Detailed info + events (great for debugging) |
| `kubectl create <resource>` | Create from flags (imperative) |
| `kubectl apply -f <file>` | Create/update from YAML (declarative) |
| `kubectl delete <resource> <name>` | Delete a resource |
| `kubectl logs <pod>` | View container stdout/stderr |
| `kubectl exec -it <pod> -- <cmd>` | Run command inside a container |

## Getting Information

```bash
# List pods with extra info (node, IP)
kubectl get pods -o wide

# All resources in all namespaces
kubectl get all -A

# Output as YAML (useful for learning resource structure)
kubectl get deployment myapp -o yaml

# Watch for changes in real-time
kubectl get pods -w
```

## Debugging & Troubleshooting

```bash
# See why a pod isn't starting
kubectl describe pod <pod-name>
# Look at the Events section at the bottom

# View logs
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container>    # multi-container pod
kubectl logs <pod-name> --previous        # crashed container's last logs
kubectl logs <pod-name> -f                # follow/stream logs

# Shell into a running container
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -- bash

# Run a one-off debug pod
kubectl run debug --image=busybox --rm -it -- sh
```

## Generating YAML (the imperative → declarative bridge)

```bash
# Generate pod YAML without creating it
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml

# Generate deployment YAML
kubectl create deployment myapp --image=nginx --dry-run=client -o yaml > deploy.yaml

# Generate service YAML
kubectl expose deployment myapp --port=80 --dry-run=client -o yaml > svc.yaml
```

Then edit the YAML and `kubectl apply -f` it. Best of both worlds.

**Alternative: inline YAML with a heredoc**

If you want to author and apply a resource in one shot without creating a file, you can pipe YAML directly via stdin:

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
EOF
```

The `-f -` tells kubectl to read from stdin. Quick for simple resources, but for anything non-trivial the dry-run → edit → apply workflow is safer since you can review before applying.

## Discovering Resources — `kubectl api-resources`

```bash
kubectl api-resources
```

This lists **every resource type** your cluster knows about — built-in and custom (CRDs). Output includes:

```
NAME                  SHORTNAMES   APIVERSION   NAMESPACED   KIND
pods                  po           v1           true         Pod
services              svc          v1           true         Service
deployments           deploy       apps/v1      true         Deployment
replicasets           rs           apps/v1      true         ReplicaSet
configmaps            cm           v1           true         ConfigMap
namespaces            ns           v1           false        Namespace
persistentvolumes     pv           v1           false        PersistentVolume
...
```

**What you learn from it:**

| Column | Tells you |
|--------|-----------|
| NAME | The plural form to use with `kubectl get` |
| SHORTNAMES | Abbreviations (e.g., `po`, `svc`, `deploy`) |
| APIVERSION | Which API group it belongs to |
| NAMESPACED | `true` = lives in a namespace, `false` = cluster-wide |
| KIND | The value you use in YAML `kind:` field |

**Useful filters:**

```bash
# Only namespaced resources
kubectl api-resources --namespaced=true

# Only cluster-wide resources
kubectl api-resources --namespaced=false

# Resources in a specific API group
kubectl api-resources --api-group=apps
```

**Why this matters:**

- You can use any of the three forms interchangeably: `svc`, `service`, `services`
- When you see a new CRD installed (like Istio or Cert-Manager), it shows up here
- Helps you discover what's available without memorizing everything

## Exploring Resource Specs — `kubectl explain`

While `api-resources` tells you *what* resources exist, `kubectl explain` tells you *what fields* a resource accepts. It's a built-in reference for YAML structure — no browser needed.

```bash
# Top-level fields of a resource
kubectl explain pod

# Drill into nested fields with dot notation
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.resources
kubectl explain pod.spec.containers.livenessProbe
```

**The `--recursive` flag** dumps the entire field tree at once — combine it with `grep` or `less` to quickly find what you need:

```bash
# Show full field tree (can be hundreds of lines)
kubectl explain pod.spec --recursive

# Pipe to less for scrollable browsing
kubectl explain deployment.spec --recursive | less

# Find all fields mentioning "port"
kubectl explain pod.spec.containers --recursive | grep -i port

# Find volume-related fields with context
kubectl explain pod.spec --recursive | grep -i volume -A 3

# Quick check: "what's the field name for config maps in volumes?"
kubectl explain pod.spec --recursive | grep -i configmap -B 2 -A 3
```

**Why this matters for CKAD:**

- It's available during the exam (it's a cluster command, not a browser resource)
- Faster than searching docs when you just need a field name
- The `VERSION` line in the output tells you the correct `apiVersion` to use in your YAML
- Combined with `--recursive | grep`, you can find any field in seconds

## Useful Flags

```bash
-n <namespace>        # target a specific namespace
-A                    # all namespaces
-o wide              # extra columns
-o yaml              # full YAML output
-o json              # JSON output
--show-labels        # show labels column
-l app=myapp         # filter by label
-w                   # watch mode
```

---

*Environment: Docker Desktop on Mac with Kubernetes enabled*
