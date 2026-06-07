# Kubernetes DevOps Demo Project

## 📌 Description
This project demonstrates a basic Kubernetes deployment using:

- Deployment
- Service (NodePort)
- ConfigMap
- Nginx container

---

## 🧱 Architecture

User → Service → Pods (Nginx)  
Deployment manages replicas  
ConfigMap provides HTML content

---

## ⚙️ Components

### Deployment
Manages 3 replicas of Nginx Pods.

### Service
Exposes application via NodePort.

### ConfigMap
Stores custom HTML page without rebuilding image.

---

## 🚀 How to run

```bash
kubectl apply -f k8s/
minikube service nginx-service --url
