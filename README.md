# Node.js Hello World with Docker & Kubernetes

A simple Node.js Hello World app, containerized with Docker and ready for Kubernetes deployment.

## Usage

### Local
```sh
npm install
npm start
```

### Docker
```sh
docker build -t nodejs-hello-docker-k8s .
docker run -p 3000:3000 nodejs-hello-docker-k8s
```

### Kubernetes
1. Push your Docker image to Docker Hub (update the image name in `k8s-deployment.yaml`).
2. Deploy to your cluster:
```sh
kubectl apply -f k8s-deployment.yaml
```
