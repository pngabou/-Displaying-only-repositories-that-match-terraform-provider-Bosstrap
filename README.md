# Kubernetes Project

This repository contains Kubernetes manifests for deploying the application across multiple environments using [Kustomize](https://kustomize.io/).

## Project Structure

```
k8s/
├── base/                   # Base Kubernetes manifests shared across all environments
│   ├── namespace.yaml      # Namespace definition
│   ├── configmap.yaml      # Application configuration
│   ├── deployment.yaml     # Application deployment
│   ├── service.yaml        # ClusterIP service
│   ├── ingress.yaml        # Ingress resource
│   └── kustomization.yaml  # Kustomize base
└── overlays/
    ├── dev/                # Development environment overrides
    │   └── kustomization.yaml
    ├── staging/            # Staging environment overrides
    │   └── kustomization.yaml
    └── production/         # Production environment overrides
        └── kustomization.yaml
```

## Prerequisites

- [kubectl](https://kubernetes.io/docs/tasks/tools/) >= 1.24
- [kustomize](https://kustomize.io/) >= 4.0 (or `kubectl` with built-in Kustomize support)
- Access to a Kubernetes cluster

## Usage

### Apply to a specific environment

```bash
# Development
kubectl apply -k k8s/overlays/dev

# Staging
kubectl apply -k k8s/overlays/staging

# Production
kubectl apply -k k8s/overlays/production
```

### Preview manifests without applying

```bash
kubectl kustomize k8s/overlays/dev
kubectl kustomize k8s/overlays/staging
kubectl kustomize k8s/overlays/production
```

## Environments

| Environment | Namespace       | Replicas | Log Level |
|-------------|-----------------|----------|-----------|
| dev         | app-dev         | 1        | debug     |
| staging     | app-staging     | 2        | info      |
| production  | app-production  | 3        | info      |

## Resources

- **Namespace** – Isolates the application resources.
- **ConfigMap** – Stores non-sensitive configuration (environment, log level, port).
- **Deployment** – Manages the application pods with rolling update strategy, liveness/readiness probes, and resource limits.
- **Service** – Exposes the deployment internally via ClusterIP on port 80.
- **Ingress** – Routes external HTTP traffic to the service (requires an NGINX ingress controller).
