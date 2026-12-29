# Kubernetes (K8s) Architecture

Kubernetes (K8s) is an open-source container orchestration platform that automates deploying, scaling, managing, and monitoring containerized applications.

It manages multiple machines (nodes) and helps ensure that applications run reliably across them.

The architecture is divided into two major areas:

1. **Control Plane** — the management layer or “brain” of the cluster.
2. **Worker Nodes** — the machines that run application workloads in Pods.

## 1. High-level Kubernetes architecture

![Kubernetes cluster architecture](images/01-kubernetes-cluster-architecture.png)

A Kubernetes cluster consists of:

- One or more Control Plane nodes.
- One or more Worker Nodes.
- Pods running application containers.
- Networking that enables communication between Pods and external clients.

## 2. Control Plane components

The Control Plane manages the cluster. It decides what should run, where it should run, and how the cluster should maintain its desired state.

![Control plane request and reconciliation flow](images/02-control-plane-flow.png)

### A. kube-apiserver

**Role: Entry point to the Kubernetes API**

The API Server is the central communication point for Kubernetes.

Responsibilities:

- Receives requests from `kubectl`, applications, and other components.
- Authenticates and authorizes requests.
- Validates Kubernetes API objects.
- Exposes the Kubernetes API.
- Reads and writes cluster state in etcd.

Examples:

```bash
kubectl get pods
kubectl create deployment nginx --image=nginx
kubectl delete pod nginx
```

**Remember:** Almost all interactions with Kubernetes go through the API Server.

### B. etcd

**Role: Cluster database**

etcd is a distributed, consistent key-value store. It stores Kubernetes cluster data, including:

- Nodes and their status.
- Pod, Deployment, and other resource configurations.
- Secrets and ConfigMaps.
- Desired cluster state and metadata.

For example, a Deployment may declare:

```yaml
spec:
  replicas: 3
```

Kubernetes stores this desired configuration and continuously works toward that state.

**Remember:** etcd is the backing store and source of truth for Kubernetes cluster state.

### C. kube-scheduler

**Role: Pod placement**

The Scheduler decides which Worker Node should run a newly created, unscheduled Pod.

It considers:

- Available CPU and memory.
- Resource requests and node capacity.
- Node selectors and affinity.
- Taints and tolerations.
- Other scheduling constraints.

For example, if a Pod requests 6 CPU cores, a node with only 2 available cores is not a suitable candidate. The Scheduler selects a feasible node based on all applicable constraints.

**Remember:** The Scheduler decides where Pods run; it does not start containers itself.

### D. kube-controller-manager

**Role: Desired-state management**

The Controller Manager runs controllers that continuously monitor the cluster and reconcile actual state with desired state.

Examples include:

- **Node Controller** — monitors node health.
- **ReplicaSet Controller** — maintains the required number of Pod replicas.
- **Deployment Controller** — manages Deployment rollouts.
- **Job Controller** — manages Job workloads.

Example: If a Deployment requires three replicas and one Pod disappears, the ReplicaSet controller works to create a replacement.

**Remember:** Controllers continuously reconcile actual state with desired state.

## 3. Worker Node components

Worker Nodes are the machines where application workloads run.

### A. kubelet

**Role: Node agent**

Kubelet runs on each Worker Node.

Responsibilities:

- Communicates with the API Server.
- Watches for Pod specifications assigned to its node.
- Ensures the required containers are running.
- Monitors container and Pod health.
- Reports node and Pod status.

When a Pod is assigned to a node, kubelet works with the container runtime to make the Pod's containers run.

**Remember:** kubelet ensures Pods assigned to its node are running.

### B. Container Runtime

**Role: Runs containers**

The container runtime downloads images and creates and runs containers.

Common Kubernetes runtimes include:

- `containerd`
- `CRI-O`

Docker is commonly used to build container images, but Kubernetes nodes typically use a CRI-compatible runtime such as containerd or CRI-O.

### C. kube-proxy

**Role: Service networking**

kube-proxy implements Kubernetes Service networking on nodes.

Responsibilities:

- Maintains network rules for Services.
- Helps route Service traffic to backend Pods.
- Supports stable Service-based connectivity as Pod IPs change.

Some cluster networking implementations replace kube-proxy with their own data plane, so kube-proxy is common but not universal.

## 4. Important Kubernetes objects

### 1. Pod

The smallest deployable unit in Kubernetes. A Pod contains one or more containers that share networking and can share storage.

### 2. Deployment

Manages stateless application rollouts and rollbacks, typically through ReplicaSets. It declares the desired number of replicas and the Pod template.

### 3. Service

Provides a stable network endpoint for accessing a group of Pods, even when individual Pod IP addresses change.

Common Service types:

- `ClusterIP` — internal cluster access.
- `NodePort` — exposes a Service on a port on each node.
- `LoadBalancer` — requests an external load balancer from a supported environment.

### 4. ConfigMap and Secret

- **ConfigMap** stores non-sensitive configuration.
- **Secret** stores sensitive configuration data, such as credentials and tokens. Secrets should be protected with appropriate access controls and encryption-at-rest configuration.

### 5. Ingress

Defines HTTP/HTTPS routing rules for external traffic entering the cluster and reaching Services. An Ingress resource requires an Ingress Controller to implement those rules.

## 5. How Kubernetes works — end-to-end example

Suppose you want to deploy a Java Spring Boot microservice with three replicas.

![Kubernetes deployment lifecycle](images/03-deployment-lifecycle.png)

### Step 1: Create a Deployment

```bash
kubectl create deployment spring-app \
  --image=spring-app:v1 \
  --replicas=3
```

### Step 2: API Server

- Receives the Deployment request.
- Authenticates, authorizes, and validates it.
- Persists the desired state through etcd.

### Step 3: Controller Manager

- The Deployment controller creates a ReplicaSet.
- The ReplicaSet controller works to create three Pods.

### Step 4: Scheduler

- Finds suitable Worker Nodes for the unscheduled Pods.
- Assigns each Pod to a node.

### Step 5: kubelet

- Detects Pods assigned to its node.
- Requests the container runtime to create and start their containers.

### Step 6: Container Runtime

- Pulls the application image if it is not already available.
- Creates and starts the containers.

### Step 7: Networking

- The cluster network implementation enables Pod-to-Pod communication.
- A Kubernetes Service provides a stable endpoint for accessing the application Pods.

**Final result:** The application runs with three replicas, subject to available cluster capacity and scheduling constraints.

## 6. Kubernetes architecture — quick reference

| Component | Responsibility |
|---|---|
| API Server | Entry point for Kubernetes API requests |
| etcd | Stores cluster state |
| Scheduler | Decides where Pods run |
| Controller Manager | Maintains desired state |
| kubelet | Manages Pods on each node |
| Container Runtime | Runs containers |
| kube-proxy | Implements Service networking (when used) |
| Pod | Smallest deployable unit |
| Deployment | Manages application rollout and replicas |
| Service | Stable networking endpoint |

## 7. Important CKA / CKAD questions

| Question | Key concept |
|---|---|
| What happens when a Pod crashes? | ReplicaSet controller recreates a replacement when needed |
| What happens when a Worker Node fails? | Node health monitoring, eviction, and workload reconciliation |
| Who decides where a Pod runs? | kube-scheduler |
| Where is cluster state stored? | etcd |
| Who works with the container runtime? | kubelet |
| How do Pods communicate? | CNI / cluster networking |
| How does a Service route traffic? | Service networking, commonly kube-proxy or an alternative data plane |
| What happens when you execute `kubectl`? | Request is sent to the API Server |
| What is the difference between Pod and Deployment? | Pod is a workload unit; Deployment manages rollout and replicas |
| What happens if etcd becomes unavailable? | Control Plane state reads/writes and management are severely affected |

## 8. Recommended learning sequence

1. **Kubernetes fundamentals** — Cluster architecture, Pods, Nodes, Namespaces, Labels, and Selectors.
2. **Workload management** — Deployments, ReplicaSets, StatefulSets, DaemonSets, and Jobs.
3. **Networking** — Services, ClusterIP, NodePort, LoadBalancer, Ingress, and CNI.
4. **Storage** — Volumes, PersistentVolumes, PersistentVolumeClaims, and StorageClasses.
5. **Security** — RBAC, ServiceAccounts, Secrets, Security Contexts, and Network Policies.
6. **Troubleshooting** — `kubectl logs`, `describe`, `events`, `exec`, node troubleshooting, and debugging.

### CKA vs. CKAD focus

- **CKA:** Spend additional time on cluster administration, cluster architecture, networking, storage, and troubleshooting.
- **CKAD:** Focus more on application deployment, configuration, observability, and application design.

**Study recommendation:** Understand the architecture first, then practice deploying and troubleshooting applications using `kubectl`. A useful next exercise is to deploy a small Spring Boot application with a Deployment and Service, then inspect its Pods, events, logs, and networking.

---

*Note: The diagrams in this document are original explanatory diagrams. Kubernetes component behavior can vary slightly by distribution and networking implementation.*
