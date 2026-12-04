# Kubernetes Liveness and Readiness Probes

## Project Overview

This project demonstrates how Kubernetes uses **Liveness Probes** and **Readiness Probes** to monitor container health and manage application availability.

The application is a React-based website containerized using Docker and deployed to a local Kubernetes cluster using Minikube.

Kubernetes health probes help ensure that unhealthy containers are restarted when necessary and that traffic is sent only to application instances that are ready to serve requests.

## Objectives

- Understand Kubernetes health monitoring.
- Implement Liveness and Readiness Probes in a Deployment.
- Configure HTTP health checks.
- Understand how Kubernetes handles failed health checks.
- Verify probe behavior using `kubectl` commands.

## Technologies Used

- React – Frontend application
- Docker – Containerization
- Nginx – Web server
- Kubernetes – Container orchestration
- Minikube – Local Kubernetes cluster
- kubectl – Kubernetes command-line tool
- YAML – Kubernetes configuration

## Architecture

1. React application is packaged into a Docker image.
2. Kubernetes Deployment creates application Pods.
3. Each Pod runs the application using Nginx on port 80.
4. Liveness Probe checks whether the application is alive.
5. Readiness Probe checks whether the application can receive traffic.
6. Kubernetes takes appropriate action based on probe results.

## Understanding Kubernetes Probes

### 1. Liveness Probe

A Liveness Probe checks whether a container is still functioning.

- If the health check succeeds, the container continues running.
- If the health check repeatedly fails, Kubernetes restarts the container.

**Purpose:** Detect and recover from an application that has become unhealthy or stuck.

### 2. Readiness Probe

A Readiness Probe checks whether a container is ready to handle incoming requests.

- If the health check succeeds, the Pod is marked Ready.
- If the health check fails, the Pod is marked NotReady.
- Kubernetes stops sending Service traffic to that unready Pod.
- The container is not restarted just because its Readiness Probe fails.

**Purpose:** Prevent traffic from reaching an application that is not ready to serve requests.

## Probe Configuration

The following configuration was added to the Kubernetes Deployment YAML file:

```yaml
livenessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

## Implementation Steps

### Step 1: Deploy the Application

Deploy the React application using the Kubernetes Deployment YAML file.

```powershell
kubectl apply -f deployment.yaml
```

### Step 2: Verify Pods

```powershell
kubectl get pods
```

Check that the application Pods are running.

### Step 3: Verify Probe Configuration

```powershell
kubectl describe pod <pod-name>
```

Check the Liveness and Readiness Probe configuration and their events.

### Step 4: Check Application Logs

```powershell
kubectl logs <pod-name>
```

Review the Nginx startup logs.

### Step 5: Verify Pod Readiness

```powershell
kubectl get pods
```

Check the `READY` column. For example, `1/1` indicates that the Pod's one container is ready.

## Testing and Validation

The following scenarios help validate probe behavior.

### Scenario 1: Application is Healthy

- Both probes successfully receive HTTP responses.
- The container continues running.
- The Pod remains Ready.
- The Service can route traffic to the Pod.

### Scenario 2: Readiness Probe Fails

- Kubernetes marks the Pod as NotReady.
- The Pod is removed from the ready Service endpoints.
- The container continues running.
- Kubernetes does not restart the container because of the Readiness Probe failure alone.

### Scenario 3: Liveness Probe Fails

- Kubernetes detects repeated health-check failures.
- The container is restarted.
- Kubernetes attempts to recover the application.

**Note:** The scenarios describe expected Kubernetes behavior. They should be reproduced and verified in the cluster before being marked as completed test cases.

## Conclusion

This POC demonstrates how Kubernetes health probes improve application reliability and availability.

Liveness Probes help Kubernetes recover unhealthy containers, while Readiness Probes ensure that traffic is routed only to Pods that are ready to serve requests.