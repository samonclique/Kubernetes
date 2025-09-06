# Kubernetes
A comprehensive guide to learning Kubernetes
# Kubernetes Learning Path - 16 Week Journey 🚀

A structured, hands-on learning path to master Kubernetes from zero to production-ready skills.

## Quick Start

```bash
# Clone this guide
git clone <your-repo>
cd kubernetes-learning-path

# Track your progress
cp progress-template.md my-progress.md
```

## Learning Path Overview

| Phase | Duration | Focus | Outcome |
|-------|----------|-------|---------|
| **Foundation** | Weeks 1-2 | Containers & Architecture | Understand K8s components |
| **Core Concepts** | Weeks 3-6 | Pods, Services, Storage | Deploy basic applications |
| **Intermediate** | Weeks 7-10 | Administration & Operations | Manage production workloads |
| **Advanced** | Weeks 11-16 | Security, Scaling, Extensions | Design enterprise solutions |

---

# Phase 1: Foundation (Weeks 1-2)

## Week 1: Container Fundamentals & Setup

### Learning Objectives
- Understand containerization concepts
- Set up local Kubernetes environment
- Deploy your first pod

### Daily Tasks

#### Day 1-2: Docker Basics
```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Basic Docker commands
docker run hello-world
docker run -d -p 8080:80 nginx
docker ps
docker stop <container-id>
```

**Exercise**: Create a simple web application container
```dockerfile
# Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

#### Day 3-4: Kubernetes Setup
Choose one setup method:

**Option A: Minikube (Recommended for beginners)**
```bash
# Install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start cluster
minikube start --driver=docker
kubectl cluster-info
```

**Option B: Kind**
```bash
# Install kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# Create cluster
kind create cluster --name learning-cluster
```

#### Day 5-7: First Pod Deployment
```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-first-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
```

```bash
# Deploy and interact with pod
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod my-first-pod
kubectl logs my-first-pod
kubectl exec -it my-first-pod -- /bin/bash
```

### Week 1 Checkpoint ✅
- [ ] Docker installed and working
- [ ] Kubernetes cluster running locally
- [ ] Successfully deployed and accessed a pod
- [ ] Comfortable with basic kubectl commands

---

## Week 2: Kubernetes Architecture Deep Dive

### Learning Objectives
- Understand control plane components
- Learn about node components
- Explore cluster networking basics

### Daily Tasks

#### Day 1-2: Control Plane Components
```bash
# Explore control plane
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl describe node <node-name>

# Understand API server
kubectl api-versions
kubectl api-resources
```

**Exercise**: Create a multi-container pod
```yaml
# multi-container-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
  - name: busybox
    image: busybox:1.35
    command: ['sh', '-c', 'while true; do echo "Sidecar running"; sleep 30; done']
```

#### Day 3-4: Node Components & Networking
```bash
# Explore node components
kubectl get pods -n kube-system -o wide
kubectl logs -n kube-system <kubelet-pod>

# Basic networking
kubectl run test-pod --image=busybox --rm -it -- /bin/sh
# Inside pod: nslookup kubernetes.default
```

#### Day 5-7: YAML Deep Dive
```yaml
# complete-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: complete-example
  labels:
    app: web
    tier: frontend
  annotations:
    description: "Complete pod example"
spec:
  containers:
  - name: web
    image: nginx:1.21
    ports:
    - containerPort: 80
      name: http
    env:
    - name: ENV_VAR
      value: "production"
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 30
      periodSeconds: 10
```

### Week 2 Checkpoint ✅
- [ ] Understand all control plane components
- [ ] Can explain pod lifecycle
- [ ] Created multi-container pods
- [ ] Comfortable writing YAML manifests

---

# Phase 2: Core Concepts (Weeks 3-6)

## Week 3: Workload Resources

### Learning Objectives
- Master Deployments and ReplicaSets
- Understand rolling updates
- Learn scaling strategies

### Daily Tasks

#### Day 1-3: Deployments
```yaml
# nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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

```bash
# Deployment operations
kubectl apply -f nginx-deployment.yaml
kubectl get deployments
kubectl scale deployment nginx-deployment --replicas=5
kubectl rollout status deployment nginx-deployment

# Rolling updates
kubectl set image deployment/nginx-deployment nginx=nginx:1.22
kubectl rollout history deployment nginx-deployment
kubectl rollout undo deployment nginx-deployment
```

#### Day 4-5: StatefulSets
```yaml
# web-statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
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
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

#### Day 6-7: DaemonSets & Jobs
```yaml
# daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
spec:
  selector:
    matchLabels:
      name: fluentd
  template:
    metadata:
      labels:
        name: fluentd
    spec:
      containers:
      - name: fluentd
        image: fluent/fluentd:v1.14
```

```yaml
# job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calculation
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl:5.34
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
```

### Week 3 Checkpoint ✅
- [ ] Deployed applications using Deployments
- [ ] Performed rolling updates and rollbacks
- [ ] Created StatefulSets for stateful workloads
- [ ] Understand difference between workload types

---

## Week 4: Services and Networking

### Learning Objectives
- Master Kubernetes Services
- Understand Ingress controllers
- Learn service discovery

### Daily Tasks

#### Day 1-2: ClusterIP Services
```yaml
# clusterip-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-clusterip
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

```bash
# Service operations
kubectl apply -f clusterip-service.yaml
kubectl get svc
kubectl describe svc nginx-clusterip

# Test service discovery
kubectl run test-pod --image=busybox --rm -it -- /bin/sh
# wget -qO- nginx-clusterip
```

#### Day 3-4: NodePort and LoadBalancer
```yaml
# nodeport-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort
```

```bash
# Access via NodePort
minikube service nginx-nodeport --url
# Or: kubectl port-forward svc/nginx-nodeport 8080:80
```

#### Day 5-7: Ingress
```bash
# Enable ingress on minikube
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: nginx.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-clusterip
            port:
              number: 80
```

```bash
# Test ingress
echo "$(minikube ip) nginx.local" | sudo tee -a /etc/hosts
curl http://nginx.local
```

### Week 4 Checkpoint ✅
- [ ] Created all service types
- [ ] Set up Ingress controller
- [ ] Understand service discovery mechanisms
- [ ] Can troubleshoot networking issues

---

## Week 5: Configuration and Secrets

### Learning Objectives
- Master ConfigMaps and Secrets
- Understand environment variables
- Learn configuration best practices

### Daily Tasks

#### Day 1-3: ConfigMaps
```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db:5432/myapp"
  debug_mode: "false"
  app.properties: |
    color.good=purple
    color.bad=yellow
    allow.textmode=true
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-config
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: busybox:1.35
        command: ['sh', '-c', 'while true; do echo "App running with config"; sleep 30; done']
        env:
        - name: DATABASE_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: database_url
        volumeMounts:
        - name: config
          mountPath: "/etc/config"
          readOnly: true
      volumes:
      - name: config
        configMap:
          name: app-config
```

#### Day 4-5: Secrets
```bash
# Create secrets
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secretpassword

# Or from file
echo -n 'admin' > ./username.txt
echo -n 'secretpassword' > ./password.txt
kubectl create secret generic db-secret-file \
  --from-file=./username.txt \
  --from-file=./password.txt
```

```yaml
# secret-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-secret
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secret-app
  template:
    metadata:
      labels:
        app: secret-app
    spec:
      containers:
      - name: app
        image: busybox:1.35
        command: ['sh', '-c', 'while true; do echo "Username: $DB_USERNAME"; sleep 30; done']
        env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

#### Day 6-7: Complete Application
Deploy a web app with database using ConfigMaps and Secrets:

```yaml
# wordpress-example.yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # password123 base64 encoded
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: wordpress-config
data:
  WORDPRESS_DB_HOST: mysql
  WORDPRESS_DB_NAME: wordpress
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - image: mysql:8.0
        name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        - name: MYSQL_DATABASE
          value: wordpress
        ports:
        - containerPort: 3306
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  ports:
  - port: 3306
  selector:
    app: mysql
```

### Week 5 Checkpoint ✅
- [ ] Created and used ConfigMaps
- [ ] Managed secrets securely
- [ ] Deployed multi-tier application
- [ ] Understand configuration injection methods

---

## Week 6: Storage and Persistence

### Learning Objectives
- Understand Kubernetes storage concepts
- Work with Persistent Volumes
- Learn storage classes

### Daily Tasks

#### Day 1-3: Volumes and Persistence
```yaml
# pv-pvc.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: "/mnt/data"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-with-storage
spec:
  containers:
  - name: app
    image: busybox:1.35
    command: ['sh', '-c', 'echo "Hello World" > /data/hello.txt && sleep 3600']
    volumeMounts:
    - mountPath: "/data"
      name: my-storage
  volumes:
  - name: my-storage
    persistentVolumeClaim:
      claimName: my-pvc
```

#### Day 4-5: StatefulSet with Storage
```yaml
# statefulset-with-storage.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web-with-storage
spec:
  serviceName: "nginx"
  replicas: 2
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
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

#### Day 6-7: Database with Persistent Storage
```yaml
# postgres-with-storage.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:13
        env:
        - name: POSTGRES_DB
          value: testdb
        - name: POSTGRES_USER
          value: testuser
        - name: POSTGRES_PASSWORD
          value: testpass123
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        ports:
        - containerPort: 5432
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 2Gi
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  ports:
  - port: 5432
  selector:
    app: postgres
```

### Week 6 Checkpoint ✅
- [ ] Understand PV/PVC concepts
- [ ] Created StatefulSets with storage
- [ ] Deployed database with persistence
- [ ] Can troubleshoot storage issues

---

# Phase 3: Intermediate (Weeks 7-10)

## Week 7: Security and RBAC

### Learning Objectives
- Implement Role-Based Access Control
- Understand security contexts
- Learn about service accounts

### Daily Tasks

#### Day 1-3: Service Accounts and RBAC
```yaml
# rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-service-account
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: ServiceAccount
  name: my-service-account
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
# Test RBAC
kubectl auth can-i get pods --as=system:serviceaccount:default:my-service-account
kubectl auth can-i create pods --as=system:serviceaccount:default:my-service-account
```

#### Day 4-5: Security Contexts
```yaml
# security-context.yaml
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: sec-ctx-demo
    image: busybox:1.35
    command: ['sh', '-c', 'sleep 3600']
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      runAsNonRoot: true
      capabilities:
        drop:
        - ALL
```

#### Day 6-7: Network Policies
```yaml
# network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-nginx
spec:
  podSelector:
    matchLabels:
      app: nginx
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          access: "true"
    ports:
    - protocol: TCP
      port: 80
```

### Week 7 Checkpoint ✅
- [ ] Implemented RBAC policies
- [ ] Used security contexts
- [ ] Created network policies
- [ ] Understand Kubernetes security model

---

## Week 8: Monitoring and Observability

### Learning Objectives
- Implement health checks
- Set up basic monitoring
- Learn troubleshooting techniques

### Daily Tasks

#### Day 1-3: Health Checks
```yaml
# health-checks.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-probes
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginx:1.21
        ports:
        - containerPort: 80
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          successThreshold: 1
          failureThreshold: 3
        startupProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 30
```

#### Day 4-5: Resource Monitoring
```bash
# Install metrics server (if not already installed)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Monitor resources
kubectl top nodes
kubectl top pods
kubectl describe node <node-name>
```

```yaml
# resource-limits.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resource-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: resource-demo
  template:
    metadata:
      labels:
        app: resource-demo
    spec:
      containers:
      - name: app
        image: nginx:1.21
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

#### Day 6-7: Troubleshooting
```bash
# Common debugging commands
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl exec -it <pod-name> -- /bin/bash

# Debug network issues
kubectl run debug-pod --image=busybox:1.35 --rm -it -- /bin/sh
# Inside pod: nslookup, wget, ping commands

# Debug DNS
kubectl run debug-dns --image=busybox:1.35 --rm -it -- nslookup kubernetes.default
```

### Week 8 Checkpoint ✅
- [ ] Implemented comprehensive health checks
- [ ] Set up resource monitoring
- [ ] Mastered debugging techniques
- [ ] Can troubleshoot common issues

---

## Week 9: Package Management with Helm

### Learning Objectives
- Install and configure Helm
- Create custom Helm charts
- Manage application lifecycles

### Daily Tasks

#### Day 1-2: Helm Basics
```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install applications
helm install my-nginx bitnami/nginx
helm list
helm status my-nginx
```

#### Day 3-4: Custom Helm Charts
```bash
# Create chart
helm create my-app
cd my-app

# Chart structure
tree .
# my-app/
# ├── Chart.yaml
# ├── values.yaml
# ├── templates/
# │   ├── deployment.yaml
# │   ├── service.yaml
# │   └── ingress.yaml
# └── charts/
```

Edit `values.yaml`:
```yaml
replicaCount: 2

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.21"

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: "nginx"
  hosts:
    - host: myapp.local
      paths:
        - path: /
          pathType: Prefix

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi
```

#### Day 5-7: Advanced Helm
```bash
# Install with custom values
helm install my-app ./my-app --values custom-values.yaml

# Upgrade and rollback
helm upgrade my-app ./my-app --set replicaCount=3
helm rollback my-app 1

# Template debugging
helm template my-app ./my-app
helm lint ./my-app

# Package and deploy
helm package ./my-app
helm install my-app my-app-0.1.0.tgz
```

### Week 9 Checkpoint ✅
- [ ] Installed applications with Helm
- [ ] Created custom Helm charts
- [ ] Managed application upgrades
- [ ] Understand Helm templating

---

## Week 10: GitOps and CI/CD Integration

### Learning Objectives
- Implement GitOps workflows
- Set up automated deployments
- Learn rollback strategies

### Daily Tasks

#### Day 1-3: GitOps with ArgoCD
```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access ArgoCD
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Get admin password
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d
```

Create GitOps repository structure:
```
my-k8s-apps/
├── applications/
│   └── my-app/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── kustomization.yaml
└── argocd/
    └── applications/
        └── my-app.yaml
```

```yaml
# argocd/applications/my-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/my-k8s-apps
    targetRevision: main
    path: applications/my-app
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

#### Day 4-5: Kustomize
```bash
# applications/my-app/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- deployment.yaml
- service.yaml

images:
- name: nginx
  newTag: 1.22

replicas:
- name: my-app
  count: 3

commonLabels:
  app: my-app
  version: v1.2.0
```

```bash
# Test kustomize
kubectl kustomize applications/my-app
kubectl apply -k applications/my-app
```

#### Day 6-7: CI/CD Pipeline
Create GitHub Actions workflow:

```yaml
# .github/workflows/deploy.yaml
name: Deploy to Kubernetes

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Update image tag
      run: |
        cd applications/my-app
        kustomize edit set image nginx:${{ github.sha }}
        
    - name: Commit changes
      run: |
        git config --local user.email "action@github.com"
        git config --local user.name "GitHub Action"
        git add .
        git commit -m "Update image to ${{ github.sha }}"
        git push
```

### Week 10 Checkpoint ✅
- [ ] Set up ArgoCD for GitOps
- [ ] Used Kustomize for configuration management
- [ ] Implemented automated CI/CD pipeline
- [ ] Understand GitOps principles

---

# Phase 4: Advanced (Weeks 11-16)

## Week 11: Advanced Security

### Learning Objectives
- Implement Pod Security Standards
- Use admission controllers
- Secure container images

### Daily Tasks

#### Day 1-3: Pod Security Standards
```yaml
# pod-security.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: secure-namespace
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
  namespace: secure-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: app
        image: nginx:1.21
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          runAsNonRoot: true
          capabilities:
            drop:
            - ALL
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: var-cache
          mountPath: /var/cache/nginx
        - name: var-run
          mountPath: /var/run
      volumes:
      - name: tmp
        emptyDir: {}
      - name: var-cache
        emptyDir: {}
      - name: var-run
        emptyDir: {}
```

#### Day 4-5: OPA Gatekeeper
```bash
# Install OPA Gatekeeper
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml

# Wait for deployment
kubectl wait --for=condition=Ready pod -l control-plane=controller-manager -n gatekeeper-system
```

```yaml
# constraint-template.yaml
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        
        violation[{"msg": msg}] {
          required := input.parameters.labels
          provided := input.review.object.metadata.labels
          missing := required[_]
          not provided[missing]
          msg := sprintf("Missing required label: %v", [missing])
        }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: must-have-environment
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
  parameters:
    labels: ["environment", "team"]
```

#### Day 6-7: Image Security Scanning
```yaml
# secure-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      containers:
      - name: app
        image: nginx:1.21@sha256:2834dc507516af02784808c5f48b7cbe38b8ed5d0f4837f16e78d00deb7e7767
        imagePullPolicy: Always
        securityContext:
          runAsNonRoot: true
          runAsUser: 101
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
```

### Week 11 Checkpoint ✅
- [ ] Implemented Pod Security Standards
- [ ] Set up OPA Gatekeeper policies
- [ ] Used image digests for security
- [ ] Understand Kubernetes security hardening

---

## Week 12: High Availability and Scaling

### Learning Objectives
- Implement Horizontal Pod Autoscaling
- Use Vertical Pod Autoscaling
- Set up cluster autoscaling

### Daily Tasks

#### Day 1-3: Horizontal Pod Autoscaler
```yaml
# hpa-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  selector:
    matchLabels:
      run: php-apache
  replicas: 1
  template:
    metadata:
      labels:
        run: php-apache
    spec:
      containers:
      - name: php-apache
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          limits:
            cpu: 500m
          requests:
            cpu: 200m
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  ports:
  - port: 80
  selector:
    run: php-apache
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  - type: Resource
    resource:
      name: memory
      target:
        type: AverageValue
        averageValue: 100Mi
```

```bash
# Test HPA
kubectl apply -f hpa-deployment.yaml
kubectl get hpa

# Generate load
kubectl run -i --tty load-generator --rm --image=busybox:1.35 --restart=Never -- /bin/sh
# Inside the pod: while true; do wget -q -O- http://php-apache; done

# Watch scaling
kubectl get hpa php-apache --watch
```

#### Day 4-5: Vertical Pod Autoscaler
```bash
# Install VPA (if supported in your cluster)
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler/
./hack/vpa-install.sh
```

```yaml
# vpa-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vpa-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: vpa-demo
  template:
    metadata:
      labels:
        app: vpa-demo
    spec:
      containers:
      - name: app
        image: registry.k8s.io/ubuntu-slim:0.1
        resources:
          requests:
            cpu: 100m
            memory: 50Mi
        command: ["/bin/sh"]
        args: ["-c", "while true; do timeout 0.5s yes >/dev/null; sleep 0.5s; done"]
---
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: vpa-demo
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: vpa-demo
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: app
      maxAllowed:
        cpu: 1
        memory: 500Mi
      minAllowed:
        cpu: 100m
        memory: 50Mi
```

#### Day 6-7: Pod Disruption Budgets
```yaml
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 4
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: nginx:1.21
        ports:
        - containerPort: 80
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - my-app
              topologyKey: kubernetes.io/hostname
```

### Week 12 Checkpoint ✅
- [ ] Implemented HPA for CPU and memory
- [ ] Set up VPA for resource optimization
- [ ] Created Pod Disruption Budgets
- [ ] Understand cluster scaling strategies

---

## Week 13: Observability Stack

### Learning Objectives
- Deploy Prometheus and Grafana
- Set up centralized logging
- Implement distributed tracing

### Daily Tasks

#### Day 1-3: Prometheus and Grafana
```bash
# Add Prometheus Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install Prometheus stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.service.type=NodePort \
  --set grafana.service.type=NodePort
```

```yaml
# custom-metrics.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sample-app
  template:
    metadata:
      labels:
        app: sample-app
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      containers:
      - name: sample-app
        image: prom/node-exporter:latest
        ports:
        - containerPort: 9100
---
apiVersion: v1
kind: Service
metadata:
  name: sample-app
  labels:
    app: sample-app
spec:
  ports:
  - port: 9100
    name: metrics
  selector:
    app: sample-app
```

Access Grafana:
```bash
# Get Grafana password
kubectl get secret --namespace monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode

# Port forward to access
kubectl port-forward --namespace monitoring svc/prometheus-grafana 3000:80
```

#### Day 4-5: Centralized Logging with ELK
```yaml
# elasticsearch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:7.15.0
        env:
        - name: discovery.type
          value: single-node
        - name: ES_JAVA_OPTS
          value: "-Xms512m -Xmx512m"
        ports:
        - containerPort: 9200
        volumeMounts:
        - name: es-data
          mountPath: /usr/share/elasticsearch/data
      volumes:
      - name: es-data
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch
spec:
  ports:
  - port: 9200
  selector:
    app: elasticsearch
```

```yaml
# fluentd-daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
spec:
  selector:
    matchLabels:
      name: fluentd
  template:
    metadata:
      labels:
        name: fluentd
    spec:
      containers:
      - name: fluentd
        image: fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch
        env:
        - name: FLUENT_ELASTICSEARCH_HOST
          value: "elasticsearch"
        - name: FLUENT_ELASTICSEARCH_PORT
          value: "9200"
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

#### Day 6-7: Application Performance Monitoring
```yaml
# jaeger.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
    spec:
      containers:
      - name: jaeger
        image: jaegertracing/all-in-one:1.35
        ports:
        - containerPort: 16686
        - containerPort: 14268
        env:
        - name: COLLECTOR_OTLP_ENABLED
          value: "true"
---
apiVersion: v1
kind: Service
metadata:
  name: jaeger
spec:
  ports:
  - port: 16686
    name: ui
  - port: 14268
    name: collector
  selector:
    app: jaeger
```

### Week 13 Checkpoint ✅
- [ ] Deployed Prometheus and Grafana
- [ ] Set up centralized logging
- [ ] Implemented distributed tracing
- [ ] Created custom monitoring dashboards

---

## Week 14: Service Mesh with Istio

### Learning Objectives
- Install and configure Istio
- Implement traffic management
- Set up security policies

### Daily Tasks

#### Day 1-2: Istio Installation
```bash
# Install Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install Istio in cluster
istioctl install --set values.defaultRevision=default

# Enable sidecar injection
kubectl label namespace default istio-injection=enabled
```

#### Day 3-4: Traffic Management
```yaml
# bookinfo-app.yaml
apiVersion: v1
kind: Service
metadata:
  name: productpage
  labels:
    app: productpage
    service: productpage
spec:
  ports:
  - port: 9080
    name: http
  selector:
    app: productpage
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: productpage-v1
  labels:
    app: productpage
    version: v1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: productpage
      version: v1
  template:
    metadata:
      labels:
        app: productpage
        version: v1
    spec:
      containers:
      - name: productpage
        image: docker.io/istio/examples-bookinfo-productpage-v1:1.16.2
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 9080
```

```yaml
# virtual-service.yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: productpage
spec:
  hosts:
  - productpage
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: productpage
        subset: v2
  - route:
    - destination:
        host: productpage
        subset: v1
---
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: productpage
spec:
  host: productpage
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

#### Day 5-7: Security with Istio
```yaml
# peer-authentication.yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-nothing
  namespace: default
spec:
  {}
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: productpage-viewer
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/bookinfo-reviews"]
    to:
    - operation:
        methods: ["GET"]
```

### Week 14 Checkpoint ✅
- [ ] Installed and configured Istio
- [ ] Implemented traffic routing rules
- [ ] Set up mTLS and authorization policies
- [ ] Understand service mesh concepts

---

## Week 15: Custom Resources and Operators

### Learning Objectives
- Create Custom Resource Definitions
- Build a simple operator
- Understand the operator pattern

### Daily Tasks

#### Day 1-3: Custom Resource Definitions
```yaml
# crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: webapps.example.com
spec:
  group: example.com
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              replicas:
                type: integer
                minimum: 1
                maximum: 10
              image:
                type: string
              port:
                type: integer
          status:
            type: object
            properties:
              availableReplicas:
                type: integer
  scope: Namespaced
  names:
    plural: webapps
    singular: webapp
    kind: WebApp
```

```yaml
# webapp-cr.yaml
apiVersion: example.com/v1
kind: WebApp
metadata:
  name: my-webapp
spec:
  replicas: 3
  image: nginx:1.21
  port: 80
```

#### Day 4-5: Simple Operator with Shell Script
```bash
#!/bin/bash
# simple-operator.sh

NAMESPACE=${NAMESPACE:-default}

while true; do
  # Get all WebApp resources
  webapps=$(kubectl get webapps -n $NAMESPACE -o json)
  
  # Process each WebApp
  echo "$webapps" | jq -r '.items[] | @base64' | while read -r webapp; do
    webapp_json=$(echo "$webapp" | base64 -d)
    
    name=$(echo "$webapp_json" | jq -r '.metadata.name')
    replicas=$(echo "$webapp_json" | jq -r '.spec.replicas')
    image=$(echo "$webapp_json" | jq -r '.spec.image')
    port=$(echo "$webapp_json" | jq -r '.spec.port')
    
    # Create/update deployment
    kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $name
  namespace: $NAMESPACE
  ownerReferences:
  - apiVersion: example.com/v1
    kind: WebApp
    name: $name
    uid: $(echo "$webapp_json" | jq -r '.metadata.uid')
    controller: true
spec:
  replicas: $replicas
  selector:
    matchLabels:
      app: $name
  template:
    metadata:
      labels:
        app: $name
    spec:
      containers:
      - name: webapp
        image: $image
        ports:
        - containerPort: $port
EOF

    # Create/update service
    kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: $name
  namespace: $NAMESPACE
  ownerReferences:
  - apiVersion: example.com/v1
    kind: WebApp
    name: $name
    uid: $(echo "$webapp_json" | jq -r '.metadata.uid')
    controller: true
spec:
  selector:
    app: $name
  ports:
  - port: 80
    targetPort: $port
EOF
  done
  
  sleep 30
done
```

#### Day 6-7: Operator with Kubebuilder
```bash
# Install kubebuilder
curl -L -o kubebuilder https://go.kubebuilder.io/dl/latest/$(go env GOOS)/$(go env GOARCH)
chmod +x kubebuilder && sudo mv kubebuilder /usr/local/bin/

# Create operator project
mkdir webapp-operator && cd webapp-operator
kubebuilder init --domain example.com --repo github.com/myuser/webapp-operator

# Create API
kubebuilder create api --group apps --version v1 --kind WebApp

# Build and deploy
make install
make run
```

### Week 15 Checkpoint ✅
- [ ] Created Custom Resource Definitions
- [ ] Built a simple shell-based operator
- [ ] Used Kubebuilder for operator development
- [ ] Understand operator patterns and best practices

---

## Week 16: Production Readiness

### Learning Objectives
- Implement backup and disaster recovery
- Performance tuning and optimization
- Production deployment strategies

### Daily Tasks

#### Day 1-2: Backup and Disaster Recovery
```bash
# Install Velero
curl -fsSL -o velero-v1.9.0-linux-amd64.tar.gz https://github.com/vmware-tanzu/velero/releases/download/v1.9.0/velero-v1.9.0-linux-amd64.tar.gz
tar -xvf velero-v1.9.0-linux-amd64.tar.gz
sudo mv velero-v1.9.0-linux-amd64/velero /usr/local/bin/

# Configure backup location (example with MinIO)
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.5.0 \
  --bucket velero-backups \
  --secret-file ./credentials-velero \
  --use-volume-snapshots=false \
  --backup-location-config region=minio,s3ForcePathStyle="true",s3Url=http://minio.velero.svc:9000
```

```yaml
# backup-schedule.yaml
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: daily-backup
  namespace: velero
spec:
  schedule: "0 2 * * *"
  template:
    includedNamespaces:
    - default
    - production
    storageLocation: default
    ttl: 720h0m0s
```

#### Day 3-4: Performance Tuning
```yaml
# resource-quotas.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "20"
    persistentvolumeclaims: "10"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: production-limits
  namespace: production
spec:
  limits:
  - default:
      cpu: 500m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    type: Container
```

```yaml
# priority-classes.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
description: "High priority class for critical applications"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
globalDefault: true
description: "Low priority class for non-critical applications"
```

#### Day 5-6: Production Deployment Strategies
```yaml
# blue-green-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
  labels:
    app: myapp
    version: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: app
        image: myapp:v1.0
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
  labels:
    app: myapp
    version: green
spec:
  replicas: 0  # Start with 0, scale up during deployment
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: app
        image: myapp:v2.0
        ports:
        - containerPort: 8080
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: app-service
spec:
  selector:
    app: myapp
    version: blue  # Switch to green during deployment
  ports:
  - port: 80
    targetPort: 8080
```

#### Day 7: Final Production Checklist
```bash
# Production readiness checklist script
#!/bin/bash

echo "=== Kubernetes Production Readiness Checklist ==="

echo "✓ Security:"
echo "  - RBAC policies implemented"
echo "  - Pod Security Standards enforced"
echo "  - Network policies configured"
echo "  - Secrets managed securely"

echo "✓ Monitoring:"
echo "  - Prometheus and Grafana deployed"
echo "  - Custom metrics exposed"
echo "  - Alerting rules configured"
echo "  - Logging centralized"

echo "✓ High Availability:"
echo "  - Multi-node cluster"
echo "  - Pod disruption budgets set"
echo "  - Anti-affinity rules configured"
echo "  - Load balancing implemented"

echo "✓ Backup & Recovery:"
echo "  - Backup strategy implemented"
echo "  - Disaster recovery tested"
echo "  - Data persistence configured"

echo "✓ Resource Management:"
echo "  - Resource quotas set"
echo "  - Limit ranges configured"
echo "  - HPA/VPA implemented"

echo "✓ CI/CD:"
echo "  - GitOps workflow established"
echo "  - Automated testing"
echo "  - Progressive delivery"

echo "=== Ready for Production! ==="
```

### Week 16 Checkpoint ✅
- [ ] Implemented backup and disaster recovery
- [ ] Configured performance optimization
- [ ] Set up production deployment strategies
- [ ] Completed production readiness checklist

---

## Progress Tracking

### Weekly Checklist Template
```markdown
## Week X Progress

### Goals Achieved
- [ ] Goal 1
- [ ] Goal 2
- [ ] Goal 3

### Key Commands Learned
```bash
command1
command2
```

### YAML Files Created
- file1.yaml
- file2.yaml

### Challenges Faced
- Challenge 1 and how you solved it
- Challenge 2 and resources used

### Next Week Preparation
- [ ] Review week X+1 objectives
- [ ] Set up required tools
```

## Certification Preparation

### CKA (Certified Kubernetes Administrator)
**Focus Areas:**
- Cluster Architecture (25%)
- Workloads & Scheduling (15%)
- Services & Networking (20%)
- Storage (10%)
- Troubleshooting (30%)

### CKAD (Certified Kubernetes Application Developer)
**Focus Areas:**
- Application Design and Build (20%)
- Application Deployment (20%)
- Application Observability and Maintenance (15%)
- Application Environment, Configuration and Security (25%)
- Services & Networking (20%)

### Practice Exam Commands
```bash
# Time management
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--grace-period=0 --force"

# Quick pod creation
k run pod1 --image=nginx $do > pod.yaml
k create deploy nginx --image=nginx --replicas=3 $do > deploy.yaml

# Quick service exposure
k expose pod pod1 --port=80 --target-port=8080 $do > svc.yaml
```

## Final Project: Complete Application Stack

Deploy a complete application stack demonstrating all learned concepts:

```yaml
# final-project/
├── namespace.yaml
├── rbac.yaml
├── secrets.yaml
├── configmaps.yaml
├── database/
│   ├── statefulset.yaml
│   ├── service.yaml
│   └── pvc.yaml
├── backend/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
├── frontend/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── monitoring/
│   ├── servicemonitor.yaml
│   └── grafana-dashboard.yaml
└── security/
    ├── network-policy.yaml
    └── pod-security-policy.yaml
```

## Congratulations! 🎉

You've completed the 16-week Kubernetes learning journey! You now have:

- **Solid foundation** in Kubernetes concepts and architecture
- **Hands-on experience** with real-world deployments
- **Production-ready skills** for enterprise environments
- **Security awareness** and best practices
- **Monitoring and observability** expertise
- **GitOps and automation** knowledge
- **Advanced topics** like service mesh and operators

## Next Steps

1. **Take the certification exam** (CKA, CKAD, or CKS)
2. **Contribute to open source** Kubernetes projects
3. **Join the community** and help others learn
4. **Stay updated** with new Kubernetes features and best practices
5. **Explore cloud-native ecosystem** (CNCF projects)

## Resources Quick Reference

- **Official Docs**: https://kubernetes.io/docs/
- **kubectl Cheatsheet**: https://kubernetes.io/docs/reference/kubectl/cheatsheet/
- **Community Slack**: https://slack.k8s.io/
- **CNCF Landscape**: https://landscape.cncf.io/

Happy Kubernetes journey! 🚀
