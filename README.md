# K3s Kubernetes Cluster

Self-hosted lightweight Kubernetes cluster running on Proxmox,
deploying the Flask Health Dashboard with Nginx Ingress and Helm.

## Status
🔨 In progress — actively being built.

## Planned Architecture
[ Browser ]
           |
           v
[ Nginx Ingress Controller ]
           |
           v
    [ K3s Kubernetes Cluster ]
    |
    |-- Master Node (VM)
    |
    `-- Worker Node (VM)
        |-- Flask Dashboard Pod
        |-- PostgreSQL Pod
        `-- Nginx Pod

## Planned Stack
- K3s (lightweight Kubernetes)
- Helm (package management)
- Nginx Ingress Controller
- Docker (container runtime)
- Proxmox (self-hosted VMs)

## Why K3s
K3s is production-grade Kubernetes stripped of unnecessary components,
designed to run on resource-constrained hardware. It uses ~512MB RAM
vs ~4GB for full Kubernetes — perfect for a homelab with 8GB RAM.

## Planned Steps
- [ ] Deploy K3s master node on Proxmox VM
- [ ] Add worker node and join to cluster
- [ ] Write Kubernetes manifests for Flask + PostgreSQL
- [ ] Deploy Nginx Ingress Controller
- [ ] Package app as a Helm chart
- [ ] Verify service routing via Ingress

## Part of
[Homelab DevOps Portfolio](https://github.com/yourschirs) - a hands-on Cloud/DevOps learning project built on Proxmox.
