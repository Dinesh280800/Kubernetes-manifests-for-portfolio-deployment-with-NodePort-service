# Kubernetes Manifests for Portfolio Deployment with NodePort Service

Deploy a portfolio website on Minikube using Kubernetes Deployment (2 replicas) and a NodePort Service.

## Architecture

- **Deployment**: 2 replicas of Nginx serving the portfolio site
- **Init Container**: Clones the portfolio repo (`Dinesh280800.github.io`) from GitHub into the Nginx html directory
- **Service**: NodePort service exposing the app on port `30080`

## Files

| File | Description |
|------|-------------|
| `portfolio-deployment.yaml` | Deployment with 2 replicas, init container for git clone, liveness/readiness probes |
| `portfolio-service.yaml` | NodePort Service on port 30080 |
| `deploy.yaml` | Nginx deployment with ConfigMap (custom config on port 90) |
| `pod.yml` | Simple Nginx pod definition |

## Prerequisites

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

## Deployment

```bash
# Start Minikube
minikube start

# Switch context to Minikube
kubectl config use-context minikube

# Deploy the portfolio app and service
kubectl apply -f portfolio-deployment.yaml -f portfolio-service.yaml

# Get the service URL
minikube service portfolio-service --url
```

## Verify

```bash
# Check pods
kubectl get pods -l app=portfolio

# Check service
kubectl get svc portfolio-service
```

## Cleanup

```bash
kubectl delete -f portfolio-deployment.yaml -f portfolio-service.yaml
```
