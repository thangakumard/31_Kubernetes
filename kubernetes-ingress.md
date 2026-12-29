# What is Ingress in Kubernetes (K8s)?

**Ingress in Kubernetes is an API object that manages external HTTP and HTTPS access to services running inside a Kubernetes cluster.**

In simple terms, Ingress acts as an **entry point** that allows users outside the Kubernetes cluster to access applications running inside it.

Instead of exposing every application individually, Ingress provides a centralized way to route incoming traffic to different services based on:

- Domain name (host-based routing).
- URL path (path-based routing).
- HTTPS/TLS configuration.

## 1. Why do we need Ingress?

Imagine you have three applications running inside your Kubernetes cluster:

- Application 1: `myapp.com`
- Application 2: `api.myapp.com`
- Application 3: `myapp.com/admin`

Without Ingress, you might expose each application using a separate LoadBalancer service.

With Ingress, you can use a single external entry point to route traffic to multiple services.

## 2. Kubernetes Ingress architecture

The request flow looks like this:

```text
External User / Browser
        |
        v
External Load Balancer
        |
        v
Ingress Controller
(NGINX / Traefik / HAProxy)
        |
        +-------------------+
        |                   |
        v                   v
    Service A            Service B
        |                   |
        v                   v
  Application Pods    Application Pods
```

### Components explained

| Component | Responsibility |
|---|---|
| Ingress | Defines HTTP/HTTPS routing rules |
| Ingress Controller | Implements those routing rules |
| Service | Provides stable access to application Pods |
| Pods | Run your application containers |
| LoadBalancer | Exposes the entry point externally |

**Important:** Creating an Ingress resource alone does not make it work. You need an Ingress Controller installed in your cluster.

## 3. Example: Ingress YAML configuration

Suppose you have two applications:

- Frontend application: `frontend-service`
- Backend API: `backend-service`

You want the following routing:

| URL | Destination |
|---|---|
| `myapp.com/` | Frontend |
| `myapp.com/api` | Backend API |

Here is an example Ingress configuration:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: myapp-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: myapp.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 8080
```

### How does it work?

1. User accesses `https://myapp.com/`.
2. Ingress Controller receives the request.
3. It checks the routing rules.
4. The `/` path matches the frontend service.
5. Traffic is forwarded to `frontend-service`.
6. The service forwards traffic to one of its Pods.

Similarly, requests to `/api` are routed to `backend-service`.

## 4. What is an Ingress Controller?

An Ingress Controller is the actual component that watches Ingress resources and implements their routing rules.

Popular implementations include:

### NGINX Ingress Controller

Commonly used for HTTP routing, reverse proxying and TLS termination.

### Traefik

Provides dynamic routing and automatic service discovery.

### HAProxy

Provides high-performance load balancing and traffic management.

### Gateway API implementations

Modern Kubernetes traffic-management architecture, supported by several controllers.

## 5. Ingress vs NodePort vs LoadBalancer

These are different ways of exposing Kubernetes applications.

| Feature | NodePort | LoadBalancer | Ingress |
|---|---|---|---|
| External access | Yes | Yes | Yes, through controller |
| HTTP routing | No | No, by itself | Yes |
| URL path routing | No | No, by itself | Yes |
| Host-based routing | No | No, by itself | Yes |
| TLS termination | No, by itself | No, by itself | Yes, when configured |
| Multiple applications | Possible, separate ports | Possible, separate load balancers | Yes, shared entry point |

## 6. Ingress vs Gateway API

Kubernetes Ingress is still widely deployed, but it has an important evolution.

The Kubernetes project has frozen the Ingress API and recommends Gateway API for new development.

| Feature | Ingress | Gateway API |
|---|---|---|
| API complexity | Simple | More expressive |
| HTTP routing | Yes | Yes |
| TCP/UDP routing | Limited/not supported by Ingress | Supported by implementations |
| Traffic management | Basic | Advanced |
| Extensibility | Limited | Greater flexibility |
| Future direction | Frozen API | Active development |

## 7. Important CKA exam commands

These commands are useful when learning and troubleshooting Ingress.

```bash
# List Ingress resources
kubectl get ingress

# Describe an Ingress
kubectl describe ingress myapp-ingress

# Create an Ingress resource from YAML
kubectl apply -f ingress.yaml

# Check Ingress Controller Pods
kubectl get pods -A

# Check services
kubectl get svc -A

# Check Ingress classes
kubectl get ingressclass
```

## 8. Key takeaways

- **Ingress** defines how external HTTP/HTTPS traffic reaches Kubernetes services.
- **Ingress Controller** implements the routing configuration.
- **Service** routes traffic to the appropriate Pods.
- Ingress supports domain-based and path-based routing.
- TLS certificates can be configured for HTTPS.
- Gateway API is the recommended direction for new Kubernetes networking development.

**For CKA preparation:** Understand the difference between Ingress, Ingress Controller, Service, NodePort and LoadBalancer. These concepts are important for Kubernetes networking and troubleshooting.

## 9. Suggested hands-on lab

Practice the following workflow:

1. Deploy two sample applications.
2. Create a ClusterIP Service for each application.
3. Install an Ingress Controller.
4. Create an Ingress resource with path-based routing.
5. Test requests to `/` and `/api`.
6. Inspect the Ingress and troubleshoot routing using `kubectl describe`, Pod logs and Service endpoints.
