# K3s Kubernetes Cluster

Self-hosted lightweight Kubernetes cluster running on Proxmox,
deploying the Flask Health Dashboard with PostgreSQL and Nginx Ingress.

## Architecture
Proxmox Homelab
├── k3s-master (VM — 2 cores, 2GB RAM)  ← controls the cluster
└── k3s-worker (VM — 2 cores, 2GB RAM)  ← runs the application
├── Flask Dashboard Pod
├── PostgreSQL Pod
└── Nginx Ingress Controller
## Stack
- K3s (lightweight Kubernetes)
- Nginx Ingress Controller
- Python Flask (system metrics dashboard)
- PostgreSQL 15 (metric logging)
- Proxmox (self-hosted VMs)
- Ubuntu Server 22.04

## Why K3s
K3s is production-grade Kubernetes stripped of unnecessary components,
designed for resource-constrained hardware. It uses ~512MB RAM vs ~4GB
for full Kubernetes — ideal for a homelab running on 8GB RAM.

## Cluster Setup

### Master Node
```bash
# Install K3s
curl -sfL https://get.k3s.io | sh -

# Verify node is ready
sudo kubectl get nodes

# Get join token for worker
sudo cat /var/lib/rancher/k3s/server/node-token
```

### Worker Node
```bash
# Join the cluster
curl -sfL https://get.k3s.io | K3S_URL=https://<master-ip>:6443 K3S_TOKEN=<node-token> sh -
```

### Verify Cluster
```bash
sudo kubectl get nodes

# Expected output:
# NAME         STATUS   ROLES                  AGE   VERSION
# k3s-master   Ready    control-plane,master   5m    v1.x.x
# k3s-worker   Ready    <none>                 1m    v1.x.x
```

## Deployment

### Apply All Manifests
```bash
sudo kubectl apply -f manifests/
```

### Check Status
```bash
# Check pods
sudo kubectl get pods

# Check ingress
sudo kubectl get ingress

# Check services
sudo kubectl get services
```

### Verify Database Logging
```bash
sudo kubectl exec -it deployment/postgres -- psql -U christie -d metricsdb
```
```sql
SELECT * FROM metrics;
```

## Manifests Structure
manifests/
├── postgres.yml    ← PostgreSQL Deployment + Service
├── flask.yml       ← Flask Deployment + Service
└── ingress.yml     ← Nginx Ingress Controller
## Key Concepts Demonstrated
- **Deployments** — declarative pod management with automatic restarts
- **Services** — internal cluster networking between pods
- **Ingress** — external traffic routing via Nginx
- **ConfigMaps via env vars** — passing configuration to containers
- **Multi-node cluster** — master/worker separation

## What I Learned
- Setting up a multi-node Kubernetes cluster from scratch
- Writing Kubernetes manifests (Deployments, Services, Ingress)
- Debugging pod errors using kubectl logs and describe
- Understanding the difference between Docker Compose and Kubernetes orchestration
- How Kubernetes self-heals — pods restart automatically on failure

## Part of
[Homelab DevOps Portfolio](https://www.yourdomain.co.uk) —
a hands-on Cloud/DevOps learning project built on Proxmox.
