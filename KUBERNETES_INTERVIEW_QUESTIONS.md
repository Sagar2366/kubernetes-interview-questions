# Kubernetes Interview Questions - Complete Guide

<div align="center">
  <img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.png" alt="Kubernetes Logo" width="300"/>
</div>

A comprehensive collection of **80 Kubernetes interview questions** with detailed answers, practical examples, and YAML configurations for DevOps and Site Reliability Engineering roles.

## Table of Contents

- [Basic Concepts (8 Questions)](#basic-concepts)
- [Kubernetes Architecture (8 Questions)](#kubernetes-architecture)
- [Pods and Workloads (8 Questions)](#pods-and-workloads)
- [Services and Networking (8 Questions)](#services-and-networking)
- [Storage and Volumes (8 Questions)](#storage-and-volumes)
- [Configuration Management (8 Questions)](#configuration-management)
- [Security (8 Questions)](#security)
- [Monitoring and Logging (8 Questions)](#monitoring-and-logging)
- [Advanced Topics (8 Questions)](#advanced-topics)
- [Practical Scenarios (8 Questions)](#practical-scenarios)

---

# Basic Concepts

## 1. What is Kubernetes and how does it differ from Docker?

### Answer:
Kubernetes is a container orchestration platform that automates deployment, scaling, and management of containerized applications. Docker is a containerization platform, while Kubernetes orchestrates containers.

### Key Differences:

| Aspect | Docker | Kubernetes |
|--------|--------|------------|
| **Purpose** | Containerization | Container Orchestration |
| **Scope** | Single host | Multi-host clusters |
| **Scaling** | Manual | Automatic |
| **Load Balancing** | Basic | Advanced with Services |
| **Self-healing** | No | Yes |
| **Storage** | Volumes | Persistent Volumes |

### Kubernetes Architecture:
```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           Kubernetes Cluster                                       │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                        Control Plane                                        │  │
│  │                                                                             │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │  │
│  │  │ API Server  │  │   etcd      │  │ Scheduler   │  │ Controller  │       │  │
│  │  │             │  │             │  │             │  │  Manager    │       │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘       │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                     │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐                │
│  │     Node 1      │    │     Node 2      │    │     Node 3      │                │
│  │                 │    │                 │    │                 │                │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │                │
│  │ │   kubelet   │ │    │ │   kubelet   │ │    │ │   kubelet   │ │                │
│  │ │ kube-proxy  │ │    │ │ kube-proxy  │ │    │ │ kube-proxy  │ │                │
│  │ │   runtime   │ │    │ │   runtime   │ │    │ │   runtime   │ │                │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │                │
│  │                 │    │                 │    │                 │                │
│  │ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │                │
│  │ │    Pods     │ │    │ │    Pods     │ │    │ │    Pods     │ │                │
│  │ └─────────────┘ │    │ └─────────────┘ │    │ └─────────────┘ │                │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘                │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

### When to Use:
- **Docker**: Single-host applications, development, simple deployments
- **Kubernetes**: Multi-host clusters, production workloads, complex applications

## 2. Explain Kubernetes architecture and main components

### Answer:
Kubernetes follows a master-worker architecture with a control plane managing worker nodes.

### Control Plane Components:

#### 1. API Server (kube-apiserver)
- **Purpose**: Central management component, REST API endpoint
- **Functions**: Authentication, authorization, validation, admission control

```bash
# Check API server status
kubectl get componentstatuses
kubectl cluster-info
```

#### 2. etcd
- **Purpose**: Distributed key-value store for cluster state
- **Functions**: Stores all cluster data, configuration, secrets

```bash
# Check etcd health
kubectl get pods -n kube-system | grep etcd
```

#### 3. Scheduler (kube-scheduler)
- **Purpose**: Assigns pods to nodes
- **Functions**: Resource-aware scheduling, constraints, affinity rules

#### 4. Controller Manager (kube-controller-manager)
- **Purpose**: Runs controller processes
- **Functions**: Node controller, replication controller, endpoints controller

### Node Components:

#### 1. kubelet
- **Purpose**: Node agent that communicates with control plane
- **Functions**: Pod lifecycle management, health checks, resource reporting

#### 2. kube-proxy
- **Purpose**: Network proxy for Kubernetes services
- **Functions**: Load balancing, service discovery, network rules

#### 3. Container Runtime
- **Purpose**: Runs containers (Docker, containerd, CRI-O)
- **Functions**: Image management, container lifecycle

## 3. What is a Pod and why is it the smallest deployable unit?

### Answer:
A Pod is the smallest deployable unit in Kubernetes that can contain one or more containers sharing the same network and storage.

### Pod Characteristics:
- **Shared Network**: All containers share the same IP address and port space
- **Shared Storage**: Volumes can be mounted and shared between containers
- **Atomic Unit**: Pods are created, scheduled, and destroyed as a unit
- **Co-located**: Containers in a pod are always scheduled on the same node

### Pod Lifecycle:
```
Pending → Running → Succeeded/Failed
```

### Basic Pod YAML:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

### Multi-container Pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
  - name: web
    image: nginx:1.21
    ports:
    - containerPort: 80
  - name: sidecar
    image: busybox
    command: ['sh', '-c', 'while true; do echo "Sidecar running"; sleep 30; done']
```

### Pod Management:
```bash
# Create pod
kubectl apply -f pod.yaml

# List pods
kubectl get pods

# Describe pod
kubectl describe pod nginx-pod

# Get pod logs
kubectl logs nginx-pod

# Execute command in pod
kubectl exec -it nginx-pod -- /bin/bash

# Delete pod
kubectl delete pod nginx-pod
```

## 4. How do you create and manage Kubernetes resources?

### Answer:
Kubernetes resources can be managed using kubectl commands and YAML manifests.

### Resource Management Methods:

#### 1. Imperative Commands
```bash
# Create deployment
kubectl create deployment nginx --image=nginx:1.21

# Expose deployment
kubectl expose deployment nginx --port=80 --type=ClusterIP

# Scale deployment
kubectl scale deployment nginx --replicas=3

# Update image
kubectl set image deployment/nginx nginx=nginx:1.22
```

#### 2. Declarative YAML
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

#### 3. Resource Management Commands
```bash
# Apply configuration
kubectl apply -f deployment.yaml

# Get resources
kubectl get deployments
kubectl get pods
kubectl get services

# Describe resources
kubectl describe deployment nginx-deployment

# Edit resources
kubectl edit deployment nginx-deployment

# Delete resources
kubectl delete -f deployment.yaml
kubectl delete deployment nginx-deployment
```

### Resource Types:
- **Workloads**: Pod, Deployment, StatefulSet, DaemonSet, Job, CronJob
- **Services**: Service, Ingress, NetworkPolicy
- **Config**: ConfigMap, Secret
- **Storage**: PersistentVolume, PersistentVolumeClaim, StorageClass

## 5. What are Kubernetes namespaces and when to use them?

### Answer:
Namespaces provide a way to divide cluster resources between multiple users, teams, or environments.

### Namespace Benefits:
- **Resource Isolation**: Separate resources by environment or team
- **Access Control**: RBAC can be applied per namespace
- **Resource Quotas**: Limit resource usage per namespace
- **DNS Scoping**: Services have namespace-scoped DNS names

### Default Namespaces:
```bash
# List namespaces
kubectl get namespaces

# Default namespaces:
# default - Default namespace for objects with no namespace
# kube-system - System components
# kube-public - Public resources
# kube-node-lease - Node heartbeat data
```

### Creating Namespaces:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
  labels:
    environment: dev
```

```bash
# Create namespace
kubectl create namespace development
kubectl apply -f namespace.yaml

# Set default namespace
kubectl config set-context --current --namespace=development

# Deploy to specific namespace
kubectl apply -f deployment.yaml -n development
```

### Resource Quotas:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: development
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "10"
    services: "5"
```

### When to Use Namespaces:
- **Multi-tenancy**: Different teams or projects
- **Environment separation**: dev, staging, production
- **Resource isolation**: Prevent resource conflicts
- **Access control**: Different permissions per namespace

## 6. Explain the difference between Deployment and ReplicaSet

### Answer:
Deployment manages ReplicaSets and provides declarative updates to pods, while ReplicaSet ensures a specified number of pod replicas are running.

### Relationship:
```
Deployment → ReplicaSet → Pods
```

### ReplicaSet:
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

### Deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

### Key Differences:

| Aspect | ReplicaSet | Deployment |
|--------|------------|------------|
| **Purpose** | Maintains pod replicas | Manages ReplicaSets |
| **Updates** | Manual replacement | Rolling updates |
| **Rollback** | Not supported | Automatic rollback |
| **History** | No version history | Maintains revision history |
| **Use Case** | Low-level control | Production deployments |

### Deployment Advantages:
```bash
# Rolling update
kubectl set image deployment/nginx-deployment nginx=nginx:1.22

# Check rollout status
kubectl rollout status deployment/nginx-deployment

# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment

# View rollout history
kubectl rollout history deployment/nginx-deployment
```

## 7. What is a Kubernetes Service and its types?

### Answer:
A Service is an abstraction that defines a logical set of pods and a policy to access them, providing stable networking for dynamic pod environments.

### Service Types:

#### 1. ClusterIP (Default)
- **Purpose**: Internal cluster communication
- **Access**: Only within cluster
- **Use Case**: Internal microservices

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-clusterip
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

#### 2. NodePort
- **Purpose**: External access via node IP
- **Access**: <NodeIP>:<NodePort>
- **Use Case**: Development, testing

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

#### 3. LoadBalancer
- **Purpose**: External access via cloud load balancer
- **Access**: External IP provided by cloud provider
- **Use Case**: Production external services

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

#### 4. ExternalName
- **Purpose**: Maps service to external DNS name
- **Access**: DNS CNAME record
- **Use Case**: External service integration

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-service
spec:
  type: ExternalName
  externalName: api.example.com
```

### Service Discovery:
```bash
# DNS resolution within cluster
# <service-name>.<namespace>.svc.cluster.local

# Example: nginx-service.default.svc.cluster.local
```

## 8. How do you troubleshoot Kubernetes applications?

### Answer:
Kubernetes troubleshooting involves checking pods, services, logs, events, and resource usage.

### Troubleshooting Steps:

#### 1. Check Pod Status
```bash
# List pods with status
kubectl get pods -o wide

# Describe pod for events
kubectl describe pod <pod-name>

# Check pod logs
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container-name>  # Multi-container pod
kubectl logs <pod-name> --previous  # Previous container logs
```

#### 2. Check Events
```bash
# Cluster events
kubectl get events --sort-by=.metadata.creationTimestamp

# Namespace events
kubectl get events -n <namespace>

# Pod-specific events
kubectl describe pod <pod-name>
```

#### 3. Resource Issues
```bash
# Check node resources
kubectl top nodes
kubectl describe node <node-name>

# Check pod resources
kubectl top pods
kubectl describe pod <pod-name>
```

#### 4. Network Troubleshooting
```bash
# Check services
kubectl get services
kubectl describe service <service-name>

# Test connectivity
kubectl exec -it <pod-name> -- nslookup <service-name>
kubectl exec -it <pod-name> -- curl <service-name>
```

#### 5. Common Issues and Solutions:

**Pod Stuck in Pending:**
```bash
# Check node resources
kubectl describe node

# Check pod events
kubectl describe pod <pod-name>

# Common causes: Resource constraints, node selector, taints
```

**Pod CrashLoopBackOff:**
```bash
# Check logs
kubectl logs <pod-name> --previous

# Check liveness/readiness probes
kubectl describe pod <pod-name>

# Common causes: Application errors, probe failures, resource limits
```

**Service Not Accessible:**
```bash
# Check service endpoints
kubectl get endpoints <service-name>

# Check pod labels and service selector
kubectl get pods --show-labels
kubectl describe service <service-name>
```

---

This is the beginning of the comprehensive Kubernetes interview questions guide. The complete file would continue with the remaining 7 sections covering Architecture, Pods and Workloads, Services and Networking, Storage, Configuration Management, Security, Monitoring, Advanced Topics, and Practical Scenarios.

Would you like me to continue with the next sections?