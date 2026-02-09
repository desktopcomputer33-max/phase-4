# Phase 4: Local Kubernetes Deployment

This phase focuses on deploying the Todo application locally using Kubernetes with Minikube.

## Prerequisites

- Docker
- Minikube
- kubectl
- Helm

## Folder Structure

```
phase-4/
├── frontend/
│   └── Dockerfile
├── backend/
│   └── Dockerfile
├── k8s/
│   ├── namespace.yaml
│   ├── backend.yaml
│   └── frontend.yaml
├── helm/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── _helpers.tpl
│       ├── namespace.yaml
│       ├── backend.yaml
│       └── frontend.yaml
└── README.md
```

## Getting Started

### 1. Start Minikube

```bash
minikube start
```

### 2. Build Docker Images

```bash
# Build frontend image
docker build -t todo-frontend:latest ./frontend

# Build backend image
docker build -t todo-backend:latest ./backend
```

### 3. Deploy Using Kubernetes Manifests

```bash
# Apply namespace
kubectl apply -f k8s/namespace.yaml

# Apply backend deployment and service
kubectl apply -f k8s/backend.yaml

# Apply frontend deployment and service
kubectl apply -f k8s/frontend.yaml
```

### 4. Deploy Using Helm

```bash
# Add the current context to Helm
helm install todo-release ./helm --namespace todo-app --create-namespace
```

### 5. Access the Application

To access the frontend in your browser:

```bash
minikube service frontend-service -n todo-app
```

Or get the URL without opening the browser:

```bash
minikube service frontend-service -n todo-app --url
```

### Useful Commands

- Check pods: `kubectl get pods -n todo-app`
- Check services: `kubectl get services -n todo-app`
- View logs: `kubectl logs -f deployment/frontend-deployment -n todo-app`
- Scale deployments: `kubectl scale deployment frontend-deployment --replicas=3 -n todo-app`
- Uninstall Helm release: `helm uninstall todo-release -n todo-app`

## Troubleshooting

- If images are not found, make sure to build them in the minikube Docker environment:
  ```bash
  eval $(minikube docker-env)
  docker build -t todo-frontend:latest ./frontend
  docker build -t todo-backend:latest ./backend
  ```
  
- To stop Minikube: `minikube stop`
- To delete the cluster: `minikube delete`