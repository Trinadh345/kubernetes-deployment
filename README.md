# Kubernetes Application Deployment — Docker + EKS

![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=flat&logo=kubernetes)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=flat&logo=docker)
![AWS](https://img.shields.io/badge/Cloud-AWS_EKS-FF9900?style=flat&logo=amazonaws)

## What This Project Does

Deploys and manages a containerized Flask application on a Kubernetes cluster with full production-grade configuration — health checks, auto-scaling, ingress routing, and secure secret management.

## Architecture

```
Internet → Ingress (NGINX) → Service (LoadBalancer)
                                      ↓
                           Deployment (3 Replicas)
                                      ↓
                          ConfigMap + Secrets (env vars)
                                      ↓
                      HPA (auto-scales 2–10 pods on CPU/Memory)
```

## Project Structure

```
3_kubernetes-deployment/
├── manifests/
│   ├── deployment.yaml    # 3 replicas, rolling update, health checks
│   ├── service.yaml       # LoadBalancer — exposes app externally
│   ├── ingress.yaml       # NGINX ingress with host routing
│   ├── configmap.yaml     # Non-sensitive environment config
│   ├── secret.yaml        # Sensitive credentials (base64)
│   └── hpa.yaml           # Auto-scales 2–10 pods on CPU/Memory
└── README.md
```

## Kubernetes Resources

| Resource | Purpose |
|---|---|
| Deployment | Manages 3 replicas with rolling updates |
| Service | Exposes app via LoadBalancer on port 80 |
| Ingress | Routes external traffic by hostname |
| ConfigMap | APP_ENV, APP_PORT, LOG_LEVEL |
| Secret | DB_PASSWORD, API_KEY (base64 encoded) |
| HPA | Auto-scales on CPU > 70% or Memory > 80% |

## Key Results

- **Zero-downtime deployments** — RollingUpdate with maxUnavailable: 0
- **Auto-scaling** — HPA scales from 2 to 10 pods automatically under load
- **Secure config** — no hardcoded secrets anywhere in the codebase
- **Health checks** — liveness + readiness probes on every pod

## How to Run

### Prerequisites
- kubectl configured and connected to a cluster
- Kubernetes cluster (Minikube / EKS / GKE)
- Docker image pushed to DockerHub

### Deploy All Resources

```bash
git clone https://github.com/Trinadh345/kubernetes-deployment.git
cd kubernetes-deployment

kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/secret.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
kubectl apply -f manifests/ingress.yaml
kubectl apply -f manifests/hpa.yaml
```

### Verify Deployment

```bash
# Check pods
kubectl get pods -o wide

# Check service
kubectl get service devops-app-service

# Check HPA
kubectl get hpa

# Check logs
kubectl logs -f deployment/devops-app
```

### Update Image (Rolling Update)

```bash
kubectl set image deployment/devops-app devops-app=trinadh345/devops-app:v2
kubectl rollout status deployment/devops-app
```

### Rollback

```bash
kubectl rollout undo deployment/devops-app
```

### Cleanup

```bash
kubectl delete -f manifests/
```

## Connect

**Trinadh Basva** — DevOps Engineer (Fresher)
- GitHub: [github.com/Trinadh345](https://github.com/Trinadh345)
- LinkedIn: [linkedin.com/in/trinadh-basva-9015203b4](https://linkedin.com/in/trinadh-basva-9015203b4)
- Email: trinadhabasva48@gmail.com
