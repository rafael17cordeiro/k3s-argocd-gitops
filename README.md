# GitOps Continuous Delivery Pipeline with ArgoCD & K3s

An automated, cloud-native Continuous Delivery (CD) workflow implementing **GitOps** principles. This project demonstrates how application updates are containerized, versioned, and automatically reconciled into a Kubernetes cluster without manual server intervention.

---

## Architecture & Tech Stack

| Layer                      | Technology           | Role in Architecture                                                                                                |
| :------------------------- | :------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **Containerization**       | **Docker**           | Packages the web application (`index.html`) and Nginx web server into an immutable, portable container image.       |
| **Container Registry**     | **Docker Hub**       | Hosts versioned container images (`rafael17cordeiro/cloud-project-web`) accessible by the cluster.                  |
| **Single Source of Truth** | **GitHub**           | Stores declarative Kubernetes manifests (`k8s/*.yaml`). All infrastructure changes are version-controlled.          |
| **GitOps Operator**        | **ArgoCD**           | Continuously monitors the Git repository and reconciles any drift between the desired state and live cluster state. |
| **Orchestration**          | **Kubernetes (K3s)** | Manages container lifecycle, rolling updates (zero downtime), load balancing, and self-healing inside WSL/Ubuntu.   |

---

## Repository Structure

project-gitops/
├── index.html # Web application source code
├── Dockerfile # Recipe to build the Nginx-based container image
├── README.md # Project documentation
└── k8s/
├── deployment.yaml # Declarative specification of Pods, replicas, and image tags
└── service.yaml # ClusterIP Service routing internal traffic to healthy Pods

---

## End-to-End GitOps Workflow

1. **Build & Push (Developer):** The developer updates `index.html`, builds a new tagged Docker image (e.g., `:v5`), and pushes it to Docker Hub.
2. **Declarative Commit:** The developer updates the `image:` tag in `k8s/deployment.yaml` and pushes the commit to the `main` branch on GitHub.
3. **Continuous Monitoring (ArgoCD):** ArgoCD detects the commit divergence in `project-gitops/k8s` and triggers a synchronization with the Kubernetes API.
4. **Rolling Update & Self-Healing (K3s):** K3s pulls the new image from Docker Hub, spins up updated Pods, verifies readiness, and terminates old Pods with **zero downtime**.

---

## Quick Start & Operations Guide

### 1. Environment Initialization (Windows + WSL/K3s)

Ensure **Docker Desktop** is running, grant read permissions to the K3s kubeconfig, and open local port-forwarding tunnels:

# Grant read access to K3s configuration

wsl sudo chmod 644 /etc/rancher/k3s/k3s.yaml

# Terminal 1: Expose ArgoCD UI (https://localhost:8085)

wsl kubectl port-forward svc/argocd-server -n argocd 8085:443 --address 0.0.0.0

# Terminal 2: Expose Web Application (http://localhost:8081)

wsl kubectl port-forward svc/cloud-project-service 8081:80

### 2. Deploying a New Release (e.g., `v5`)

# Build and push the new container image

docker build -t rafael17cordeiro/cloud-project-web:v5 .
docker push rafael17cordeiro/cloud-project-web:v5

# Update k8s/deployment.yaml to use :v5, then commit and push

git add k8s/deployment.yaml
git commit -m "Deploy version 5 of the web application"
git push origin main

### 3. Verification & Diagnostics

# Verify running Pods and readiness status

wsl kubectl get pods

# Verify active ClusterIP Service

wsl kubectl get svc

# Inspect deployment image version and events

wsl kubectl describe deployment cloud-project-deployment
