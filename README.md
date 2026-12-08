# k3s-argocd-gitops

Automated GitOps Continuous Delivery pipeline using **ArgoCD**, **K3s**, **Docker**, and **GitHub**.

---

## Why This Project & Problems Solved

Traditional server deployments—such as logging into a machine manually, copying files, or running ad-hoc commands—are slow, hard to audit, error-prone, and prone to environment drift. This project applies **GitOps** principles so infrastructure and application releases are declarative, versioned in Git, and automatically reconciled into Kubernetes.

| Layer                      | Technology              | Problem Solved                                                                                                  |
| :------------------------- | :---------------------- | :-------------------------------------------------------------------------------------------------------------- |
| **Packaging**              | Docker (`nginx:alpine`) | Eliminates environment mismatches by bundling the app and web server into an immutable image.                   |
| **Registry**               | Docker Hub              | Centralizes versioned images (`rafael17cordeiro/cloud-project-web`) so the cluster can pull them independently. |
| **Source of Truth**        | GitHub                  | Tracks every change in version history with full auditability and easy rollback via Git commits.                |
| **GitOps & Orchestration** | ArgoCD + K3s            | Automates continuous delivery, zero-downtime rolling updates, and self-healing without manual cluster edits     |

---

## Architecture

```text
Developer ──▶ Docker Hub (Container Registry)
    │
    └──▶ GitHub (Single Source of Truth) ◀── ArgoCD (Reconciliation Loop) ──▶ K3s Cluster
```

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

**Environment Setup (Windows + WSL/K3s)**

Ensure **Docker Desktop** is running, configure kubeconfig permissions, and open local port-forwarding tunnels:

```powershell
# Configure user kubeconfig access in WSL
wsl sh -c 'sudo service k3s start || sudo systemctl start k3s; mkdir -p ~/.kube && sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown "$(id -u):$(id -g)" ~/.kube/config && chmod 600 ~/.kube/config'

# Terminal 1: ArgoCD UI (https://localhost:8085)
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl port-forward svc/argocd-server -n argocd 8085:443 --address 0.0.0.0'

# Terminal 2: Web Application (http://localhost:8081)
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl port-forward svc/cloud-project-service 8081:80'
```

**Release & Deployment Workflow**

```powershell
# 1. Build and push a new versioned image
docker build -t rafael17cordeiro/cloud-project-web:vX .
docker push rafael17cordeiro/cloud-project-web:vX

# 2. Update the image tag in k8s/deployment.yaml, then commit and push
git add .
git commit -m "Release version x"
git push origin main
```

**Cluster Verification**

```powershell
# Check pod health and rollout status
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl get pods'

# Inspect active deployment image and events
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl describe deployment cloud-project-deployment'
```
