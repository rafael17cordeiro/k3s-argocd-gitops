# k3s-argocd-gitops

Automated GitOps Continuous Delivery pipeline using **ArgoCD**, **K3s**, **Docker**, and **GitHub**.

---

## Overview

This project implements a declarative **GitOps** workflow where Git acts as the single source of truth for both application source code and Kubernetes infrastructure manifests. Any version update pushed to the container registry and declared in `k8s/deployment.yaml` is automatically detected and reconciled into the cluster with zero downtime.

---

## Architecture

```text
Developer ──▶ Docker Hub (Container Registry)
    │
    └──▶ GitHub (Single Source of Truth) ◀── ArgoCD (Reconciliation Loop) ──▶ K3s Cluster
```

| Component               | Technology              | Responsibility                                                            |
| :---------------------- | :---------------------- | :------------------------------------------------------------------------ |
| **Runtime & Packaging** | Docker (`nginx:alpine`) | Packages static web assets into immutable container images.               |
| **Image Registry**      | Docker Hub              | Stores versioned images (`rafael17cordeiro/cloud-project-web`).           |
| **Source of Truth**     | GitHub                  | Hosts application code and declarative Kubernetes manifests.              |
| **GitOps Operator**     | ArgoCD                  | Monitors Git state and reconciles cluster drift automatically.            |
| **Orchestration**       | Kubernetes (K3s)        | Handles pod lifecycle, rolling updates, load balancing, and self-healing. |

---

## Repository Structure

```text
k3s-argocd-gitops/
├── index.html          # Web application UI
├── Dockerfile          # Nginx container build definition
├── README.md           # Project documentation
└── k8s/
    ├── deployment.yaml # Pod replicas, container image tag, and rollout spec
    └── service.yaml    # ClusterIP internal service definition
```

---

## Operations Guide

### 1. Environment Setup (Windows + WSL/K3s)

Ensure **Docker Desktop** is running, configure kubeconfig permissions, and open local port-forwarding tunnels:

```powershell
# Configure user kubeconfig access in WSL
wsl sh -c 'sudo service k3s start || sudo systemctl start k3s; mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown "$(id -u):$(id -g)" ~/.kube/config && chmod 600 ~/.kube/config'

# Terminal 1: ArgoCD UI (https://localhost:8085)
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl port-forward svc/argocd-server -n argocd 8085:443 --address 0.0.0.0'

# Terminal 2: Web Application (http://localhost:8081)
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl port-forward svc/cloud-project-service 8081:80'
```

### 2. Release & Deployment Workflow

```powershell
# 1. Build and push a new versioned image
docker build -t rafael17cordeiro/cloud-project-web:v5 .
docker push rafael17cordeiro/cloud-project-web:v5

# 2. Update the image tag in k8s/deployment.yaml, then commit and push
git add .
git commit -m "Release version 5"
git push origin main
```

### 3. Cluster Verification

```powershell
# Check pod health and rollout status
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl get pods'

# Inspect active deployment image and events
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl describe deployment cloud-project-deployment'
```
