# Kubernetes MongoDB & Mongo Express Secure Deployment

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Minikube-F7931E?style=flat&logo=kubernetes&logoColor=white)

A secure, production-style Kubernetes deployment of MongoDB and Mongo Express using Secrets for credential management and ConfigMaps for dynamic configuration.

---

## Architecture Overview

```
External Access (Browser)
          |
          v
mongo-express-service (LoadBalancer - NodePort 30001)
          |
          v
Mongo Express Pod (port 8081)
          |
          v
mongodb-service (ClusterIP - Internal Only)
          |
          v
MongoDB Pod (port 27017)
```

---

## Tech Stack

| Category | Tool |
|---|---|
| Orchestration | Kubernetes (Minikube) |
| Database | MongoDB |
| DB Admin UI | Mongo Express |
| Credential Management | Kubernetes Secrets |
| Configuration Management | Kubernetes ConfigMaps |
| Service Types | ClusterIP, LoadBalancer |

---

## Project Structure

```
k8s-mongodb-mongoexpress-secure-deployment/
├── mongodb-secret.yaml
├── mongodb-configmap.yaml
├── mongodb-deployment.yaml
└── mongo-express-deployment.yaml
```

---

## Kubernetes Components

### Secret
Stores MongoDB credentials securely as base64 encoded values. Credentials are injected into pods as environment variables at runtime - never hardcoded in deployment files.

### ConfigMap
Stores the MongoDB service URL. Decouples configuration from application code - if the service name changes, only the ConfigMap needs to be updated.

### MongoDB Deployment & Service
- Deploys MongoDB container with credentials from Secret
- ClusterIP service - accessible only within the cluster
- Port 27017

### Mongo Express Deployment & Service
- Deploys Mongo Express UI with credentials from Secret and URL from ConfigMap
- LoadBalancer service with NodePort 30001 - accessible externally
- Port 8081

---

## Prerequisites

- Minikube installed
- kubectl installed

---

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/devaasirvathamsj/k8s-mongodb-mongoexpress-secure-deployment.git
cd k8s-mongodb-mongoexpress-secure-deployment
```

### 2. Start Minikube

```bash
minikube start
```

### 3. Apply Secret

Secret must be applied first - MongoDB and Mongo Express pods depend on it.

```bash
kubectl apply -f mongodb-secret.yaml
```

### 4. Apply ConfigMap

```bash
kubectl apply -f mongodb-configmap.yaml
```

### 5. Deploy MongoDB

```bash
kubectl apply -f mongodb-deployment.yaml
```

### 6. Deploy Mongo Express

```bash
kubectl apply -f mongo-express-deployment.yaml
```

### 7. Verify Deployments

```bash
kubectl get pods
kubectl get services
```

Both pods should be in `Running` state.

### 8. Access Mongo Express UI

```bash
minikube service mongo-express-service
```

Browser automatically opens with Mongo Express UI.

---

## Security Design

| Component | Access Type | Reason |
|---|---|---|
| MongoDB | ClusterIP (Internal) | Database should never be exposed externally |
| Mongo Express | LoadBalancer (External) | UI needs to be accessible from browser |
| Credentials | Kubernetes Secrets | Never hardcoded in deployment files |
| DB URL | ConfigMap | Decoupled from application code |

---

## Useful Commands

```bash
# Check all pods
kubectl get pods

# Check all services
kubectl get services

# Check pod logs
kubectl logs <pod-name>

# Check pod details
kubectl describe pod <pod-name>

# Check secret
kubectl get secret mongodb-secret

# Check configmap
kubectl get configmap mongodb-configmap

# Delete all resources
kubectl delete -f .
```

---

## Key Concepts Demonstrated

- Kubernetes Secrets for secure credential management
- Kubernetes ConfigMaps for dynamic configuration
- ClusterIP vs LoadBalancer service types
- Multi-tier application deployment on Kubernetes
- Environment variable injection from Secrets and ConfigMaps

---

## Author

Deva Asirvatham SJ
- GitHub: [devaasirvathamsj](https://github.com/devaasirvathamsj)
- Email: devaasirvathamsj@gmail.com


