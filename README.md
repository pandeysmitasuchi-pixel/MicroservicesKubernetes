# Microservices Kubernetes Deployment

## Overview

This project deploys four Node.js microservices on a local Minikube Kubernetes cluster using Docker images, Kubernetes Deployments and ClusterIP Services. It also implements the optional NGINX Ingress configuration with host-based routing and URL rewriting. The deployment and HTTP tests were completed on 5 December 2026.

Original application: [Microservices-Task](https://github.com/mohanDevOps-arch/Microservices-Task) (Apache-2.0).

Project repository: [Microservices-Kubernetes-Deployment](https://github.com/Drstrange1919/Microservices-Kubernetes-Deployment).

## Architecture

```mermaid
flowchart TD
    Client[Windows client] -->|Port-forward 3003| G[Gateway Service 3003]
    Client -->|Minikube tunnel port 80| I[NGINX Ingress]
    I -->|/api/users| U[User Service 3000]
    I -->|/api/products| P[Product Service 3001]
    I -->|/api/orders| O[Order Service 3002]
    I -->|Catch-all /| G
    G -->|Kubernetes DNS /users| U
    G -->|Kubernetes DNS /products| P
    G -->|Kubernetes DNS /orders| O
```

Each service is backed by a single-replica Deployment. The Gateway uses Axios and the internal Kubernetes DNS names of the three backend services. Ingress rewrites the `/api` routes before forwarding directly to the corresponding backend; the Gateway catch-all preserves the original path.

| Service | Port | Direct endpoint | Gateway endpoint |
|---|---:|---|---|
| User | 3000 | `/users` | `/api/users` |
| Product | 3001 | `/products` | `/api/products` |
| Order | 3002 | `/orders` | `/api/orders` |
| Gateway | 3003 | `/health` | `/health` |

All four services expose `/health`.

## Environment

| Component | Configuration used |
|---|---|
| Operating system | Windows 11, PowerShell 5.1 |
| Docker | 29.9.3, Linux containers |
| Minikube | v1.39.0, Docker driver |
| Kubernetes | v1.37.0 |
| kubectl client | v1.36.1 |
| Container runtime | containerd 2.3.4 |
| Base image | node:22-alpine |
| Cluster resources | 2 CPUs, 4096 MB RAM |
| Ingress | ingress-nginx add-on |
| Namespace | default (application) |

No AWS infrastructure is required.

## Repository structure

```text
submission/
├── deployments/       # Four Deployment manifests
├── services/          # Four ClusterIP Service manifests
├── dockerfiles/       # Four individual Dockerfiles
├── ingress/
│   └── ingress.yaml  # API routes and Gateway catch-all
├── screenshots/
│   ├── pods.png
│   ├── logs.png
│   ├── service-test.png
│   ├── ingress-logs.png
│   └── ...           # Additional setup and testing evidence
└── README.md
```

## 1. Prerequisites and Minikube setup

Install missing tools only:

```powershell
winget install -e --id Docker.DockerDesktop
winget install -e --id Git.Git
winget install -e --id Kubernetes.kubectl
winget install -e --id Kubernetes.minikube
```

Start Docker Desktop using Linux containers. Reopen PowerShell after installation and verify:

```powershell
docker --version
docker ps
git --version
kubectl version --client
minikube version
```

Start and verify Minikube:

```powershell
minikube start --driver=docker --cpus=2 --memory=4096
kubectl config use-context minikube
kubectl wait --for=condition=Ready node/minikube --timeout=180s
minikube status
kubectl get nodes
kubectl get pods -A
```



**Docker Desktop running and existing containers detected**

![Docker Desktop running and existing containers detected](screenshots/docker-ready.png)


**Minikube v1.39.0 verified after refreshing PATH**

![Minikube v1.39.0 verified after refreshing PATH](screenshots/minikube-installed.png)


**Minikube initialization using the Docker driver**

![Minikube initialization using the Docker driver](screenshots/minikube-start.png)


**Kubernetes node Ready and system pods Running**

![Kubernetes node Ready and system pods Running](screenshots/minikube-ready.png)

## 2. Download application source

The supplied upstream repository contains `app.js` and `package.json` for each service, but did not contain Dockerfiles in the checked-out version. The four Dockerfiles included here were created for this deployment. The original application logic was not modified.

Run from the extracted submission directory (the folder containing this README):

```powershell
$Project = (Get-Location).Path
New-Item -ItemType Directory -Path C:\Projects -Force
Set-Location C:\Projects
git clone https://github.com/mohanDevOps-arch/Microservices-Task.git
Set-Location C:\Projects\Microservices-Task\Microservices
```

If the source has already been cloned, skip the clone command.



**Original repository cloned and source files inspected**

![Original repository cloned and source files inspected](screenshots/source-tree.png)

## 3. Build and import Docker images

Use the supplied Dockerfiles with their respective application build contexts:

```powershell
docker build -t user-service:assessment -f "$Project\dockerfiles\user-service.Dockerfile" .\user-service
docker build -t product-service:assessment -f "$Project\dockerfiles\product-service.Dockerfile" .\product-service
docker build -t order-service:assessment -f "$Project\dockerfiles\order-service.Dockerfile" .\order-service
docker build -t gateway-service:assessment -f "$Project\dockerfiles\gateway-service.Dockerfile" .\gateway-service
docker images --filter "reference=*:assessment"
```

Import the four images into Minikube's container runtime:

```powershell
minikube image load user-service:assessment
minikube image load product-service:assessment
minikube image load order-service:assessment
minikube image load gateway-service:assessment
minikube image ls | Select-String "assessment"
```

### Dockerfile configuration

Each service uses the following Dockerfile pattern, with its respective port (3000, 3001, 3002 or 3003). The supplied individual Dockerfiles contain the exact port values.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY app.js ./
EXPOSE 3000
CMD ["node", "app.js"]
```

The build uses `npm install` because the checked-out source contains no package lock files. Dependency versions are therefore not fully pinned.


**Four Dockerfiles created in the original application directories**

![Four Dockerfiles created in the original application directories](screenshots/dockerfiles-created.png)


**Gateway image build completed**

![Gateway image build completed](screenshots/docker-build.png)


**All four Docker images tagged assessment**

![All four Docker images tagged assessment](screenshots/docker-images.png)


**All four application images loaded into Minikube**

![All four application images loaded into Minikube](screenshots/minikube-images.png)

## 4. Kubernetes configuration and deployment

Each Deployment has matching labels/selectors, one replica, a named HTTP container port, `imagePullPolicy: Never`, CPU request 100m and limit 500m, memory request 128Mi and limit 256Mi, and HTTP readiness and liveness probes using `/health`.

The manifests set environment variables including `PORT` and `NODE_ENV`. The Gateway manifest additionally declares the three backend URLs. The original Gateway code uses matching hardcoded DNS URLs rather than reading those environment variables; no additional proxy or source changes are needed.

Each Service uses `ClusterIP` and selects the corresponding Deployment pods.

```powershell
Set-Location $Project
kubectl apply --dry-run=server -f .\services\
kubectl apply --dry-run=server -f .\deployments\
kubectl apply -f .\services\
kubectl apply -f .\deployments\
kubectl wait --for=condition=available deployment --all --timeout=180s
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

The deployment was observed with all four application pods Ready (1/1), Running, and zero restarts at initial verification.

![Running Kubernetes pods](screenshots/pods.png)



**Original health routes, gateway DNS targets and image references verified**

![Original health routes, gateway DNS targets and image references verified](screenshots/source-verification.png)


**Gateway HTTP readiness and liveness probe configuration**

![Gateway HTTP readiness and liveness probe configuration](screenshots/health-probes.png)


**Server dry run, deployment creation and running application pods**

![Server dry run, deployment creation and running application pods](screenshots/deployment-validation.png)

## 5. Internal service communication

Check application logs and make direct HTTP requests from inside the Gateway pod using Node.js 22's built-in fetch API. This avoids downloading a separate diagnostic container.

```powershell
kubectl logs deployment/user-service
kubectl logs deployment/product-service
kubectl logs deployment/order-service
kubectl logs deployment/gateway-service
kubectl exec deployment/gateway-service -- node -e "fetch('http://user-service:3000/users').then(async r=>console.log('User Service:',r.status,await r.text()))"
kubectl exec deployment/gateway-service -- node -e "fetch('http://product-service:3001/products').then(async r=>console.log('Product Service:',r.status,await r.text()))"
kubectl exec deployment/gateway-service -- node -e "fetch('http://order-service:3002/orders').then(async r=>console.log('Order Service:',r.status,await r.text()))"
```

![Application logs and communication evidence](screenshots/logs.png)

## 6. Gateway port-forward testing

In one PowerShell terminal:

```powershell
kubectl port-forward service/gateway-service 3003:3003
```

Keep it running. In another terminal:

```powershell
curl.exe -i http://localhost:3003/health
curl.exe -i http://localhost:3003/api/users
curl.exe -i http://localhost:3003/api/products
curl.exe -i http://localhost:3003/api/orders
```

Observed responses:

| Endpoint | HTTP status | Response |
|---|---:|---|
| `/health` | 200 | Gateway Service is healthy |
| `/api/users` | 200 | John Doe, Jane Smith |
| `/api/products` | 200 | Laptop (999), Phone (699) |
| `/api/orders` | 200 | `[]` (no orders yet) |

The endpoints were also tested in a browser. Successful Gateway responses demonstrate communication with all three backends.

![Port-forward test results](screenshots/service-test.png)



**Gateway health and three backend API responses via port-forward**

![Gateway health and three backend API responses via port-forward](screenshots/gateway-curl.png)


**Browser test: Gateway health**

![Browser test: Gateway health](screenshots/gateway-health.png)


**Browser test: User API**

![Browser test: User API](screenshots/users-api.png)


**Browser test: Product API**

![Browser test: Product API](screenshots/products-api.png)


**Browser test: Order API**

![Browser test: Order API](screenshots/orders-api.png)

## 7. Bonus: NGINX Ingress

Enable and verify the controller:

```powershell
minikube addons enable ingress
kubectl rollout status deployment/ingress-nginx-controller -n ingress-nginx --timeout=180s
kubectl get pods -n ingress-nginx
kubectl apply --dry-run=server -f .\ingress\ingress.yaml
kubectl apply -f .\ingress\ingress.yaml
kubectl get ingress
kubectl describe ingress microservices-api
kubectl describe ingress microservices-gateway
```

Two Ingress resources use the same hostname, `microservices.local`. The API resource uses regex paths and the rewrite target `/$1$2$3`; the Gateway resource uses a `/` Prefix catch-all without a rewrite annotation.

| Incoming path | Backend path | Destination |
|---|---|---|
| `/api/users` | `/users` | user-service:3000 |
| `/api/products` | `/products` | product-service:3001 |
| `/api/orders` | `/orders` | order-service:3002 |
| `/` (catch-all) | Original path | gateway-service:3003 |

In a separate administrator PowerShell terminal, keep the tunnel running:

```powershell
minikube tunnel
```

Test host-based routing in another terminal:

```powershell
curl.exe -i -H "Host: microservices.local" http://127.0.0.1/api/users
curl.exe -i -H "Host: microservices.local" http://127.0.0.1/api/products
curl.exe -i -H "Host: microservices.local" http://127.0.0.1/api/orders
curl.exe -i -H "Host: microservices.local" http://127.0.0.1/health
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller --tail=30
```

All four Ingress requests returned HTTP 200. Controller access logs verified the actual user, product, order and gateway backends respectively. `/health` verifies the catch-all because the application does not need to implement a homepage at `/`.

![Ingress access logs](screenshots/ingress-logs.png)



**Ingress add-on enabled**

![Ingress add-on enabled](screenshots/ingress-addon.png)


**Ingress controller rollout successful and Ready**

![Ingress controller rollout successful and Ready](screenshots/ingress-controller.png)


**Both Ingress resources created with resolved backend endpoints**

![Both Ingress resources created with resolved backend endpoints](screenshots/ingress-rules.png)


**Minikube tunnel successfully started**

![Minikube tunnel successfully started](screenshots/minikube-tunnel.png)


**Four host-based Ingress requests returning HTTP 200**

![Four host-based Ingress requests returning HTTP 200](screenshots/ingress-test.png)


**Controller access logs confirm the actual backend for each request**

![Controller access logs confirm the actual backend for each request](screenshots/ingress-backend-evidence.png)

## 8. Troubleshooting

| Issue | Resolution |
|---|---|
| Minikube command not recognized after installation | Reopen PowerShell or refresh PATH using the command below. |
| Docker API connection failure | Open Docker Desktop and check `docker ps`. |
| Node initially NotReady | Wait for the Ready condition; inspect `kubectl describe node minikube` if it persists. |
| External registry connectivity warning | Build locally and import images with `minikube image load`; investigate network/proxy settings if add-on pulls fail. |
| ErrImageNeverPull | Ensure the exact `:assessment` tag is loaded into Minikube. |
| Pod not Ready | Check `kubectl describe pod <pod-name>` and `kubectl logs <pod-name>`. |
| Gateway returns 500 | Verify Service names, ports, pod readiness and EndpointSlices. |
| Port already in use | Stop only unused conflicting containers or select another local port, e.g. `3303:3003`. |
| Ingress inaccessible | Confirm controller readiness, tunnel process, Host header and route rules. |
| Order list is empty | `[]` is a successful empty collection, not a failure. |

Refresh PATH in PowerShell if needed:

```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [System.Environment]::GetEnvironmentVariable('Path','User')
```

Diagnostic commands:

```powershell
kubectl get pods -A
kubectl get endpointslices
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl logs deployment/gateway-service
kubectl get ingress
```

## 9. Stop the local environment

After testing, stop port-forward and tunnel terminals with Ctrl+C, then run `minikube stop` to release cluster resources without deleting the cluster. Do not delete unrelated Docker containers or images.

## Conclusion

The four microservices were deployed using Kubernetes manifests and locally built Docker images. ClusterIP service discovery, application health checks, Gateway API access and optional host-based Ingress routing were validated. The screenshots document the assessment deployment, from environment initialization to successful Ingress routing. This is a local assessment configuration rather than a production-hardened deployment; the original application's data persistence and security behavior are unchanged.
