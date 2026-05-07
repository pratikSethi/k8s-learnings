# Networking Deep Dive

## 4 Levels of Connectivity

![Connectivity Layers](../assets/diagrams/connectivity-layers.svg)

### Level 1 — Outside World (your laptop, internet)

```bash
curl http://my-loadbalancer-dns:80
```

Access via: **Ingress / LoadBalancer / NodePort**

### Level 2 — Node (EC2 instance / VM / Docker Desktop)

```bash
curl http://<pod-ip>:8080          # bypasses service, hits pod directly
curl http://<cluster-ip>:8080      # hits the service ClusterIP
```

Connectivity through: **CNI network bridge (veth pairs)**

### Level 3 — Pod (10.244.x.x)

```bash
wget http://myservice:8080         # uses K8s DNS
wget http://<pod-ip>:8080          # direct pod-to-pod
```

### Level 4 — Container (shares pod's network namespace)

```bash
curl http://localhost:8080
```

All containers in the same pod share `localhost`.

## Troubleshooting: Isolate the Layer

When something is broken, test each layer to narrow down the problem:

```
Outside can't reach service
    ↓
Can node reach pod IP directly?
    YES → problem is Ingress/LB config
    NO  → problem is CNI / pod networking
            ↓
        Can pod reach other pods?
            YES → problem is Service config (selector mismatch?)
            NO  → problem is NetworkPolicy blocking traffic
```

## Key Commands for Debugging

```bash
# Check pod IPs
kubectl get pods -o wide

# Check service endpoints
kubectl get endpoints myservice

# Test from inside a pod
kubectl run debug --image=busybox --rm -it -- sh
wget -qO- http://myservice:8080

# Check DNS resolution
kubectl run debug --image=busybox --rm -it -- nslookup myservice

# Check if port is open from node
curl http://<pod-ip>:<port>
```

## Service Types Quick Reference

| Type | Scope | Use Case |
|------|-------|----------|
| **ClusterIP** | Internal only | Pod-to-pod communication |
| **NodePort** | Node IP + port | Dev/testing, direct access |
| **LoadBalancer** | External IP | Production external traffic |
| **Headless** | DNS only, no proxy | StatefulSets, direct pod discovery |

---

*Environment: Docker Desktop on Mac with Kubernetes enabled*
