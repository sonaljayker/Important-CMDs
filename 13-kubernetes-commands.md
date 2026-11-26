# Kubernetes Commands (kubectl)

Essential Kubernetes commands for developers deploying and debugging containerized microservices.

| Command | Purpose |
| :--- | :--- |
| `kubectl version` | Check client and cluster Kubernetes versions |
| `kubectl cluster-info` | Display cluster master and services status |
| `kubectl get nodes` | List nodes in the cluster |
| `kubectl get pods` | List pods in default namespace |
| `kubectl get pods -A` | List pods across all namespaces |
| `kubectl get deployments` | List application deployments |
| `kubectl get services` | List exposed services and endpoints |
| `kubectl describe pod POD_NAME` | Show detailed configuration, events, and pod status |
| `kubectl logs POD_NAME` | Print pod application logs |
| `kubectl logs -f POD_NAME` | Follow streaming pod logs |
| `kubectl exec -it POD_NAME -- sh` | Open interactive shell inside running pod container |
| `kubectl apply -f deployment.yaml` | Apply deployment/service manifest |
| `kubectl delete -f deployment.yaml` | Delete resources declared in manifest |
| `kubectl get namespaces` | List all cluster namespaces |
| `kubectl config get-contexts` | List available cluster contexts |
