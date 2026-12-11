# Campus Portal: Docker & Kubernetes Deployment

A small static web page ("Campus Info Portal") used to practise the full container workflow: package an app with **Docker**, serve it with **Nginx**, and run it on **Kubernetes** with multiple replicas and a NodePort Service.

## What this project demonstrates

- Building a container image with a `Dockerfile` (`nginx:alpine` base image)
- Deploying to Kubernetes with a **Deployment** running **2 replicas**
- Exposing the app outside the cluster with a **NodePort Service** (port 80)
- **Scaling** the app up and down with one command
- **Self-healing**: Kubernetes automatically replaces a deleted pod

## Tech stack

Docker, Kubernetes (kubectl), Nginx, HTML, YAML

## Project structure

```text
campus-portal/
├── index.html         # the web page served by Nginx
├── Dockerfile         # builds the image from nginx:alpine
├── deployment.yaml    # Kubernetes Deployment (2 replicas)
├── service.yaml       # Kubernetes Service (NodePort, port 80)
└── README.md
```

## Prerequisites

- Docker
- A local Kubernetes cluster (for example Minikube or Docker Desktop) and `kubectl`

## How to run

**1. Build the image**

```bash
docker build -t campus-portal:v1 .
```

If you use Minikube, build inside its Docker daemon so the cluster can see the image:

```bash
eval $(minikube docker-env)
docker build -t campus-portal:v1 .
```

**2. Deploy to Kubernetes**

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

**3. Check that it is running**

```bash
kubectl get pods
kubectl get svc campus-portal
```

**4. Open the app**

```bash
minikube service campus-portal      # Minikube
# or open http://localhost:<NodePort> from `kubectl get svc campus-portal`
```

## Try scaling and self-healing

```bash
# Scale to 4 replicas
kubectl scale deployment campus-portal --replicas=4
kubectl get pods

# Delete one pod and watch Kubernetes create a replacement
kubectl delete pod <pod-name>
kubectl get pods -w
```

## Clean up

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```

## Author

Vaishnavi Kelkar MCA, MIT Manipal .

Vaishnavi Kelkar, MCA, Manipal Institute of Technology
