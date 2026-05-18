# Secure MongoDB + Mongo Express Deployment on Kubernetes

# Project Overview
This repository demonstrates a secure deployment of MongoDB and Mongo Express on Kubernetes.  
It covers:
- Deploying MongoDB with persistent storage
- Exposing Mongo Express for external access
- Managing credentials securely using Kubernetes Secrets
- Service types (NodePort for Minikube)

---

# Tech Stack
- Kubernetes (Minikube)  
- MongoDB (Database)  
- Mongo Express (Web GUI)  
- Secrets (for secure credentials)  
- Services (ClusterIP, NodePort, LoadBalancer)  

---

# Repository Structure
- `mongodb-deployment.yaml` → MongoDB Deployment + PVC  
- `mongo-express-deployment.yaml` → Mongo Express Deployment  
- `secret.yaml` → Secure storage of MongoDB credentials  
- `service.yaml` → Service definitions (internal + external)  


