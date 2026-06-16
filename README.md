# Three-Tier Kubernetes Application

A production-style three-tier web application deployed on Kubernetes using MicroK8s.

## Architecture
Browser → NGINX Frontend (NodePort 30080)

↓

Node.js Backend (NodePort 30300)

↓

MongoDB StatefulSet (ClusterIP/headless)

## Stack

- **Frontend:** NGINX serving static HTML/JS
- **Backend:** Node.js REST API
- **Database:** MongoDB StatefulSet with persistent storage (hostPath PVC)
- **Orchestration:** Kubernetes (MicroK8s v1.31)

## Features

- Persistent data across pod restarts via PVC
- Internal service discovery via Kubernetes DNS
- Namespace isolation (`project1`)
- Health check endpoint on backend

## Project Structure
├── database/mongodb.yaml      # StatefulSet, Secret, Headless Service

├── backend/backend.yaml       # ConfigMap (app.js), Deployment, NodePort Service

└── frontend/frontend.yaml     # ConfigMap (HTML+NGINX config), Deployment, NodePort Service

## Deploy

```bash
kubectl create namespace project1
kubectl apply -f database/mongodb.yaml
kubectl apply -f backend/backend.yaml
kubectl apply -f frontend/frontend.yaml
```

## Verify

```bash
kubectl get pods -n project1
curl http://<NODE_IP>:30300/health
curl http://<NODE_IP>:30300/customers
```

## Access

| Service  | URL                        |
|----------|----------------------------|
| Frontend | http://<NODE_IP>:30080     |
| Backend  | http://<NODE_IP>:30300     |

## Lessons Learned

- Use Kubernetes DNS names (not Pod IPs) for inter-service communication
- Always define NodePort in YAML, never rely on patches
- `kubectl logs --previous` is essential for CrashLoopBackOff debugging
- CoreDNS must forward to a real DNS server, not a VMware gateway
