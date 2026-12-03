# Kubernetes Application Deployment using Docker and Minikube

## Project Overview

This project demonstrates how to containerize a sample React website using Docker and deploy it to a local Kubernetes cluster using Minikube.

The objective was to understand the fundamentals of Kubernetes, including Deployments, Pods, Services, replica management, and self-healing.

## Technologies Used

- **React** – Frontend application
- **Docker** – Containerization
- **Dockerfile** – Building the Docker image
- **Kubernetes** – Container orchestration
- **Minikube** – Local Kubernetes cluster
- **kubectl** – Kubernetes command-line tool
- **YAML** – Kubernetes resource configuration

## Project Architecture

React Application → Dockerfile → Docker Image → Kubernetes Deployment → Pods → Kubernetes Service → Browser

## Implementation Steps

### 1. Create a React Application

Created a sample website using React to use as the application for this project.

### 2. Create a Docker Image

Created a Dockerfile to package the React application into a Docker image.

Built the Docker image using:

```bash
docker build -t my-app:v1 .
```

### 3. Start Minikube

Started the local Kubernetes cluster:

```bash
minikube start
```

Verified the cluster:

```bash
kubectl get nodes
```

### 4. Load the Docker Image into Minikube

Made the locally built Docker image available to the Minikube cluster:

```bash
minikube image load my-app:v1
```

### 5. Create Kubernetes Deployment

Created a `deployment.yaml` file to deploy the application.

Configured:
- Deployment name
- Two replicas
- Container image
- Container port
- Pod labels and selectors

Applied the Deployment:

```bash
kubectl apply -f deployment.yaml
```

Verified the Deployment and Pods:

```bash
kubectl get deployments
kubectl get pods
```

### 6. Create Kubernetes Service

Created a `service.yaml` file to expose the application and provide network access to the Pods.

Applied the Service:

```bash
kubectl apply -f service.yaml
```

Verified the Service:

```bash
kubectl get services
```

### 7. Access the Application

Used the following command to access the React website:

```bash
minikube service my-app-service
```

The command opened the application in the browser through the Kubernetes Service.

## Testing and Validation

### 1. Multiple Pod Replicas

Configured two replicas in the Deployment.

Verified that Kubernetes created two Pods running the application.

### 2. Kubernetes Self-Healing

Tested Kubernetes self-healing by manually deleting one of the running Pods.

```bash
kubectl delete pod <pod-name>
```

Observed the Pods:

```bash
kubectl get pods
```
# Output
![React Application Output](screenshots/kubernetes_output.png)

**Observation:**

- Kubernetes detected that one Pod was deleted.
- The ReplicaSet identified that the actual number of replicas was below the desired count.
- A replacement Pod was automatically created.
- The Deployment returned to its desired state of two replicas.

This demonstrated Kubernetes' ability to maintain the desired state of an application.

## Key Learnings

Through this project, I gained hands-on experience with:

- Creating Docker images using Dockerfiles.
- Loading local Docker images into Minikube.
- Deploying containerized applications using Kubernetes.
- Understanding Pods, Deployments, ReplicaSets, and Services.
- Configuring replicas using Kubernetes YAML files.
- Understanding Pod labels, selectors, and metadata.
- Exposing applications through Kubernetes Services.
- Testing Kubernetes self-healing and replica management.
- Using kubectl commands to deploy, monitor, and troubleshoot applications.

## Conclusion

Successfully containerized a React application using Docker and deployed it to a local Kubernetes cluster using Minikube.

Verified application accessibility through a Kubernetes Service and tested automatic Pod replacement by deleting a running Pod.

This project provided practical experience with the fundamentals of Kubernetes container orchestration and application deployment.