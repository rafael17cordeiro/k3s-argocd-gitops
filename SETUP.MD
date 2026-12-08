x# Self-Healing Verification

Kubernetes continuously reconciles the actual cluster state against the desired state declared in `k8s/deployment.yaml` (`replicas: 2`). If a Pod crashes or is deleted, the Deployment controller automatically provisions a replacement Pod with zero manual intervention.

**1. List Active Pods**

```powershell
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl get pods'
```

**2. Simulate a Pod Failure**

Delete one of the running Pods using its exact name from the previous output:

```powershell
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl delete pod <pod-name>'
```

**3. Watch Automatic Recovery**

Monitor the cluster in real time as Kubernetes terminates the deleted Pod and spins up a healthy replacement (`Ctrl + C` to exit watch mode):

```powershell
wsl sh -c 'export KUBECONFIG=~/.kube/config; kubectl get pods -w'
```

**What Happens Under the Hood**

- **K3s Deployment Controller:** Detects that only 1 of the 2 desired replicas is running and immediately creates a new Pod (`ContainerCreating` → `Running`).
- **ArgoCD Self-Heal:** If manual drift is introduced directly inside the cluster resources, ArgoCD detects the mismatch against GitHub and automatically reverts the cluster back to the declared Git state.
