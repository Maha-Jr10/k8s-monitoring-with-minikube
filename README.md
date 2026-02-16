# 🚀 Kubernetes Monitoring Stack on Minikube

This project demonstrates how to deploy a full Kubernetes monitoring stack locally using:

- Minikube
- Helm
- kube-prometheus-stack
- Prometheus
- Grafana
- Alertmanager

---

## 📌 Project Overview

This lab sets up a complete observability stack inside a local Kubernetes cluster.

It includes:

- 📊 Prometheus – Metrics collection
- 📈 Grafana – Visualization dashboards
- 🚨 Alertmanager – Alert handling
- 🖥 Node Exporter – Node metrics
- 📦 kube-state-metrics – Kubernetes object metrics

---

## 🏗 Architecture

Minikube Cluster
- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- kube-state-metrics

---

## ⚙️ Prerequisites

Make sure you have installed:

- Docker
- Minikube
- kubectl
- Helm

Check versions:

```bash
minikube version
kubectl version --client
helm version
````

---

## 🚀 Step 1: Start Minikube

```bash
minikube start
```

Verify cluster:

```bash
kubectl get nodes
```

---

## 📦 Step 2: Add Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

---

## 📊 Step 3: Install kube-prometheus-stack

```bash
helm install my-prometheus prometheus-community/kube-prometheus-stack
```

Check pods:

```bash
kubectl get pods
```

---

## 🔑 Step 4: Get Grafana Admin Password

```bash
kubectl get secret my-prometheus-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

---

## 🌐 Access the UIs

### Grafana

```bash
kubectl port-forward svc/my-prometheus-grafana 3001:80
```

Open:

```
http://localhost:3001
```

---

### Prometheus

```bash
kubectl port-forward svc/my-prometheus-kube-prometh-prometheus 9091:9090
```

Open:

```
http://localhost:9091
```

---

### Alertmanager

```bash
kubectl port-forward svc/my-prometheus-kube-prometh-alertmanager 9093:9093
```

Open:

```
http://localhost:9093
```

---

## 🧪 Testing Monitoring (Failure Simulation)

Create a failing pod:

```bash
kubectl run killer-pod \
  --image=busybox \
  --restart=Never \
  -- /bin/sh -c "sleep 5; exit 1"
```

Check pod status:

```bash
kubectl get pod killer-pod
```

This simulates a crashing workload that Prometheus can detect.

---

## 📚 What I Learned

* Installing Helm charts
* Kubernetes monitoring architecture
* Port-forwarding services
* Debugging pod failures
* Observability fundamentals

---

## 🛠 Troubleshooting

### Port Already in Use

If you get:

```
bind: An attempt was made to access a socket
```

Use a different local port:

```bash
kubectl port-forward svc/my-prometheus-grafana 3005:80
```

---

## 🔥 Future Improvements

* Deploy sample microservice app
* Create custom Prometheus alerts
* Expose services using Ingress
* Deploy to cloud (EKS / AKS / GKE)

---

## 📌 Author

Muhammed John
Kubernetes Monitoring Lab 🚀
