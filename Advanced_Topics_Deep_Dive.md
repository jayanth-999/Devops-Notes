# Advanced DevOps Topics - Deep Dive

## 🚀 GitHub Actions - In-Depth

### What is GitHub Actions?
GitHub Actions is a CI/CD platform that allows you to automate your build, test, and deployment pipeline directly from your GitHub repository.

### Core Concepts

**Workflows**: Automated processes defined in YAML files in `.github/workflows/`

**Events**: Triggers that start workflows (push, pull_request, schedule, etc.)

**Jobs**: Set of steps that execute on the same runner

**Steps**: Individual tasks that run commands or actions

**Actions**: Reusable units of code

**Runners**: Servers that run your workflows (GitHub-hosted or self-hosted)

### GitHub Actions Workflow Structure

```yaml
name: CI/CD Pipeline

# Events that trigger the workflow
on:
  push:
    branches: [ main, develop ]
    paths-ignore:
      - 'docs/**'
      - '**.md'
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 2 * * 1'  # Every Monday at 2 AM
  workflow_dispatch:  # Manual trigger

# Environment variables
env:
  NODE_VERSION: '16'
  DOCKER_REGISTRY: ghcr.io

jobs:
  # Job 1: Build and Test
  build-and-test:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [14, 16, 18]
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      with:
        fetch-depth: 0  # Full history for better analysis
    
    - name: Setup Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linter
      run: npm run lint
    
    - name: Run unit tests
      run: npm test -- --coverage
    
    - name: Upload coverage reports
      uses: codecov/codecov-action@v3
      with:
        files: ./coverage/coverage-final.json
        flags: unittests
    
    - name: Build application
      run: npm run build
    
    - name: Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: build-${{ matrix.node-version }}
        path: dist/
        retention-days: 7

  # Job 2: Security Scanning
  security-scan:
    runs-on: ubuntu-latest
    needs: build-and-test
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        scan-type: 'fs'
        scan-ref: '.'
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: Upload Trivy results to GitHub Security
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'
    
    - name: Dependency Review
      uses: actions/dependency-review-action@v3

  # Job 3: Build Docker Image
  docker-build:
    runs-on: ubuntu-latest
    needs: [build-and-test, security-scan]
    
    permissions:
      contents: read
      packages: write
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Log in to GitHub Container Registry
      uses: docker/login-action@v2
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v4
      with:
        images: ghcr.io/${{ github.repository }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=semver,pattern={{version}}
          type=semver,pattern={{major}}.{{minor}}
          type=sha,prefix={{branch}}-
    
    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
        build-args: |
          NODE_ENV=production
          BUILD_DATE=${{ github.event.head_commit.timestamp }}

  # Job 4: Deploy to Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: docker-build
    if: github.ref == 'refs/heads/develop'
    environment:
      name: staging
      url: https://staging.example.com
    
    steps:
    - name: Deploy to Kubernetes
      uses: azure/k8s-deploy@v4
      with:
        manifests: |
          k8s/deployment.yaml
          k8s/service.yaml
        images: |
          ghcr.io/${{ github.repository }}:${{ github.sha }}
        namespace: staging

  # Job 5: Deploy to Production
  deploy-production:
    runs-on: ubuntu-latest
    needs: docker-build
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://example.com
    
    steps:
    - name: Deploy to Production
      uses: azure/k8s-deploy@v4
      with:
        manifests: |
          k8s/deployment.yaml
          k8s/service.yaml
        images: |
          ghcr.io/${{ github.repository }}:${{ github.sha }}
        namespace: production
    
    - name: Create GitHub Release
      uses: actions/create-release@v1
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      with:
        tag_name: v${{ github.run_number }}
        release_name: Release ${{ github.run_number }}
        draft: false
        prerelease: false
```

### Advanced GitHub Actions Features

#### 1. Reusable Workflows

**Caller Workflow** (`.github/workflows/deploy.yml`):
```yaml
name: Deploy Application

on:
  push:
    branches: [main]

jobs:
  call-reusable-workflow:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: production
      region: us-east-1
    secrets:
      deploy-token: ${{ secrets.DEPLOY_TOKEN }}
```

**Reusable Workflow** (`.github/workflows/reusable-deploy.yml`):
```yaml
name: Reusable Deploy Workflow

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      region:
        required: true
        type: string
    secrets:
      deploy-token:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to ${{ inputs.environment }}
        run: |
          echo "Deploying to ${{ inputs.environment }} in ${{ inputs.region }}"
```

#### 2. Composite Actions

**Custom Action** (`.github/actions/setup-app/action.yml`):
```yaml
name: 'Setup Application'
description: 'Setup Node.js and install dependencies'

inputs:
  node-version:
    description: 'Node.js version'
    required: false
    default: '16'

runs:
  using: 'composite'
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: ${{ inputs.node-version }}
        cache: 'npm'
    
    - name: Install dependencies
      shell: bash
      run: npm ci
    
    - name: Cache build
      uses: actions/cache@v3
      with:
        path: dist
        key: build-${{ hashFiles('package-lock.json') }}
```

**Using the Custom Action**:
```yaml
steps:
  - uses: actions/checkout@v3
  - uses: ./.github/actions/setup-app
    with:
      node-version: '18'
```

#### 3. Matrix Strategy for Multi-Environment Testing

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [14, 16, 18]
        exclude:
          - os: macos-latest
            node-version: 14
      fail-fast: false
      max-parallel: 3
    
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm test
```

#### 4. Conditional Execution

```yaml
steps:
  - name: Run only on main branch
    if: github.ref == 'refs/heads/main'
    run: echo "Main branch deployment"
  
  - name: Run only on PR
    if: github.event_name == 'pull_request'
    run: echo "PR validation"
  
  - name: Run only on schedule
    if: github.event_name == 'schedule'
    run: echo "Scheduled job"
  
  - name: Run on success of previous step
    if: success()
    run: echo "Previous step succeeded"
  
  - name: Run on failure
    if: failure()
    run: echo "Something failed"
  
  - name: Always run
    if: always()
    run: echo "Cleanup tasks"
```

#### 5. Secrets and Environment Variables

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
      API_KEY: ${{ secrets.API_KEY }}
    
    steps:
      - name: Use secrets
        run: |
          echo "Database: ${DATABASE_URL}"
          # Secrets are automatically masked in logs
      
      - name: Set environment variable
        run: echo "DEPLOY_TIME=$(date)" >> $GITHUB_ENV
      
      - name: Use environment variable
        run: echo "Deployed at $DEPLOY_TIME"
```

---

## 🐳 Docker - Advanced Concepts

### Multi-Stage Builds

Multi-stage builds help create smaller, more secure production images.

```dockerfile
# Stage 1: Build stage
FROM node:16-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install ALL dependencies (including dev dependencies)
RUN npm ci

# Copy source code
COPY . .

# Build the application
RUN npm run build

# Run tests
RUN npm test

# Stage 2: Production stage
FROM node:16-alpine AS production

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install ONLY production dependencies
RUN npm ci --only=production && \
    npm cache clean --force

# Copy built application from builder stage
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist

# Switch to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js || exit 1

# Start application
CMD ["node", "dist/server.js"]
```

### Docker Best Practices

#### 1. Optimize Layer Caching

```dockerfile
# ❌ BAD: Changes in code invalidate dependency cache
FROM node:16-alpine
WORKDIR /app
COPY . .
RUN npm install

# ✅ GOOD: Dependencies cached separately
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
```

#### 2. Use .dockerignore

```
# .dockerignore
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.env.local
dist
coverage
.vscode
.idea
*.md
Dockerfile
docker-compose.yml
```

#### 3. Security Best Practices

```dockerfile
FROM node:16-alpine

# Update packages and remove cache
RUN apk update && \
    apk upgrade && \
    apk add --no-cache dumb-init && \
    rm -rf /var/cache/apk/*

# Create non-root user
RUN addgroup -g 1001 -S appuser && \
    adduser -S appuser -u 1001

WORKDIR /app

# Set proper permissions
RUN chown -R appuser:appuser /app

# Copy files as non-root user
COPY --chown=appuser:appuser package*.json ./
RUN npm ci --only=production

COPY --chown=appuser:appuser . .

# Switch to non-root user
USER appuser

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "server.js"]
```

### Docker Compose for Multi-Container Applications

```yaml
version: '3.8'

services:
  # Web Application
  web:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
      args:
        NODE_ENV: production
    image: myapp:latest
    container_name: web-app
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    volumes:
      - ./logs:/app/logs
      - uploads:/app/uploads
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  # PostgreSQL Database
  db:
    image: postgres:14-alpine
    container_name: postgres-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
      - PGDATA=/var/lib/postgresql/data/pgdata
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - app-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    ports:
      - "5432:5432"

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: redis-cache
    restart: unless-stopped
    command: redis-server --appendonly yes --requirepass redispassword
    volumes:
      - redis-data:/data
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    container_name: nginx-proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - web
    networks:
      - app-network

volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local
  uploads:
    driver: local

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

### Common Docker Commands

```bash
# Build and run with docker-compose
docker-compose up -d                    # Start in detached mode
docker-compose up --build               # Rebuild and start
docker-compose down                     # Stop and remove containers
docker-compose down -v                  # Also remove volumes
docker-compose logs -f web              # Follow logs for web service
docker-compose exec web sh              # Execute shell in web container
docker-compose ps                       # List running services
docker-compose restart web              # Restart specific service

# Docker system management
docker system df                        # Show disk usage
docker system prune -a                  # Remove all unused resources
docker volume prune                     # Remove unused volumes
docker image prune -a                   # Remove unused images

# Debugging
docker inspect <container>              # Detailed container info
docker stats                            # Live resource usage
docker top <container>                  # Running processes
docker logs --tail 100 -f <container>   # Last 100 lines, follow
docker exec -it <container> sh          # Interactive shell

# Image management
docker save myapp:latest > myapp.tar    # Export image
docker load < myapp.tar                 # Import image
docker history myapp:latest             # Show image layers
docker scan myapp:latest                # Scan for vulnerabilities
```

---

## ☸️ Kubernetes - Deep Dive

### Kubernetes Architecture

**Control Plane Components**:
- **API Server**: Frontend for Kubernetes control plane
- **etcd**: Key-value store for cluster data
- **Scheduler**: Assigns pods to nodes
- **Controller Manager**: Runs controller processes
- **Cloud Controller Manager**: Integrates with cloud providers

**Node Components**:
- **kubelet**: Agent that runs on each node
- **kube-proxy**: Network proxy
- **Container Runtime**: Docker, containerd, CRI-O

### Kubernetes Sidecar Pattern

A sidecar container runs alongside the main application container in the same pod, sharing the same network and storage.

#### Common Sidecar Use Cases

**1. Logging Sidecar**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app-with-logging
spec:
  containers:
  # Main application container
  - name: web-app
    image: myapp:latest
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/app
  
  # Logging sidecar container
  - name: log-shipper
    image: fluent/fluent-bit:latest
    volumeMounts:
    - name: shared-logs
      mountPath: /var/log/app
      readOnly: true
    - name: fluent-bit-config
      mountPath: /fluent-bit/etc/
  
  volumes:
  - name: shared-logs
    emptyDir: {}
  - name: fluent-bit-config
    configMap:
      name: fluent-bit-config
```

**2. Service Mesh Sidecar (Istio)**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  containers:
  # Main application
  - name: myapp
    image: myapp:latest
    ports:
    - containerPort: 8080
  
  # Envoy proxy sidecar (injected by Istio)
  - name: istio-proxy
    image: docker.io/istio/proxyv2:1.17.0
    args:
    - proxy
    - sidecar
    - --domain
    - $(POD_NAMESPACE).svc.cluster.local
    env:
    - name: POD_NAME
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
    - name: POD_NAMESPACE
      valueFrom:
        fieldRef:
          fieldPath: metadata.namespace
```

**3. Configuration Sync Sidecar**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-config-sync
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      # Main application
      - name: app
        image: myapp:latest
        volumeMounts:
        - name: config
          mountPath: /etc/config
      
      # Config sync sidecar
      - name: config-sync
        image: config-sync:latest
        env:
        - name: CONFIG_SOURCE
          value: "https://config-server/myapp"
        - name: SYNC_INTERVAL
          value: "60"
        volumeMounts:
        - name: config
          mountPath: /etc/config
      
      volumes:
      - name: config
        emptyDir: {}
```

**4. Security/Auth Proxy Sidecar**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-auth-proxy
spec:
  containers:
  # Main application (no auth logic)
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
  
  # OAuth2 Proxy sidecar
  - name: oauth2-proxy
    image: quay.io/oauth2-proxy/oauth2-proxy:latest
    args:
    - --provider=google
    - --email-domain=*
    - --upstream=http://localhost:8080
    - --http-address=0.0.0.0:4180
    ports:
    - containerPort: 4180
      name: proxy
    env:
    - name: OAUTH2_PROXY_CLIENT_ID
      valueFrom:
        secretKeyRef:
          name: oauth2-proxy
          key: client-id
    - name: OAUTH2_PROXY_CLIENT_SECRET
      valueFrom:
        secretKeyRef:
          name: oauth2-proxy
          key: client-secret
```

### Complete Kubernetes Deployment Example

```yaml
# Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: production

---
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  app.properties: |
    server.port=8080
    logging.level=INFO
  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://localhost:8080;
      }
    }

---
# Secret
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production
type: Opaque
data:
  database-password: cGFzc3dvcmQxMjM=  # base64 encoded
  api-key: YXBpa2V5MTIz

---
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-storage
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: standard

---
# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
  labels:
    app: web-app
    version: v1
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
        version: v1
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      # Init container
      initContainers:
      - name: init-db
        image: busybox:latest
        command: ['sh', '-c', 'until nc -z postgres-service 5432; do echo waiting for db; sleep 2; done;']
      
      containers:
      # Main application container
      - name: app
        image: myapp:v1.0.0
        imagePullPolicy: Always
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP
        
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-password
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        
        volumeMounts:
        - name: config
          mountPath: /etc/config
        - name: storage
          mountPath: /data
        - name: logs
          mountPath: /var/log/app
        
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        
        startupProbe:
          httpGet:
            path: /health/startup
            port: 8080
          initialDelaySeconds: 0
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 30
      
      # Logging sidecar
      - name: log-collector
        image: fluent/fluent-bit:latest
        volumeMounts:
        - name: logs
          mountPath: /var/log/app
          readOnly: true
      
      volumes:
      - name: config
        configMap:
          name: app-config
      - name: storage
        persistentVolumeClaim:
          claimName: app-storage
      - name: logs
        emptyDir: {}
      
      # Security context
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      
      # Node affinity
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
                  - web-app
              topologyKey: kubernetes.io/hostname

---
# Service
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
  namespace: production
  labels:
    app: web-app
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
    name: http
  sessionAffinity: ClientIP

---
# Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-app-service
            port:
              number: 80

---
# HorizontalPodAutoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
      - type: Pods
        value: 2
        periodSeconds: 15
      selectPolicy: Max
```

### Essential kubectl Commands

```bash
# Cluster info
kubectl cluster-info
kubectl get nodes
kubectl describe node <node-name>

# Namespace operations
kubectl get namespaces
kubectl create namespace production
kubectl config set-context --current --namespace=production

# Pod operations
kubectl get pods
kubectl get pods -o wide
kubectl get pods --all-namespaces
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> -c <container-name>  # Specific container
kubectl logs -f <pod-name>  # Follow logs
kubectl logs --previous <pod-name>  # Previous instance
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -c <container> -- /bin/bash
kubectl port-forward <pod-name> 8080:80
kubectl top pod <pod-name>

# Deployment operations
kubectl get deployments
kubectl describe deployment <deployment-name>
kubectl scale deployment <deployment-name> --replicas=5
kubectl set image deployment/<deployment-name> app=myapp:v2
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name> --to-revision=2

# Service operations
kubectl get services
kubectl describe service <service-name>
kubectl expose deployment <deployment-name> --port=80 --target-port=8080

# ConfigMap and Secret
kubectl create configmap app-config --from-file=config.properties
kubectl create secret generic app-secret --from-literal=password=secret123
kubectl get configmaps
kubectl get secrets
kubectl describe configmap <configmap-name>

# Apply and manage resources
kubectl apply -f deployment.yaml
kubectl apply -f ./k8s/
kubectl delete -f deployment.yaml
kubectl replace -f deployment.yaml
kubectl diff -f deployment.yaml

# Debugging
kubectl get events --sort-by='.lastTimestamp'
kubectl get pods --field-selector=status.phase=Failed
kubectl describe pod <pod-name> | grep -A 10 Events
kubectl logs <pod-name> --all-containers=true

# Resource usage
kubectl top nodes
kubectl top pods
kubectl top pods --containers

# Labels and selectors
kubectl get pods --selector=app=web-app
kubectl label pods <pod-name> environment=production
kubectl get pods --show-labels

# Contexts and config
kubectl config get-contexts
kubectl config use-context <context-name>
kubectl config current-context
```

---

## 🚨 Common Deployment Issues & Solutions

### 1. ImagePullBackOff / ErrImagePull

**Problem**: Kubernetes cannot pull the Docker image

**Common Causes**:
- Image doesn't exist
- Wrong image name/tag
- Private registry without credentials
- Network issues

**Solutions**:
```bash
# Check pod events
kubectl describe pod <pod-name>

# Verify image exists
docker pull <image-name>

# Create image pull secret for private registry
kubectl create secret docker-registry regcred \
  --docker-server=<registry-server> \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>

# Reference secret in deployment
spec:
  imagePullSecrets:
  - name: regcred
```

### 2. CrashLoopBackOff

**Problem**: Container starts but crashes immediately

**Common Causes**:
- Application error
- Missing environment variables
- Wrong command/entrypoint
- Resource limits too low

**Solutions**:
```bash
# Check logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous

# Check events
kubectl describe pod <pod-name>

# Increase resource limits
resources:
  limits:
    memory: "1Gi"
    cpu: "1000m"

# Check liveness/readiness probes
# Increase initialDelaySeconds if app needs more startup time
livenessProbe:
  initialDelaySeconds: 60
```

### 3. Pending Pods

**Problem**: Pods stuck in Pending state

**Common Causes**:
- Insufficient resources
- No nodes match node selector
- PersistentVolumeClaim not bound
- Pod affinity/anti-affinity rules

**Solutions**:
```bash
# Check why pod is pending
kubectl describe pod <pod-name>

# Check node resources
kubectl top nodes
kubectl describe nodes

# Check PVC status
kubectl get pvc

# Check events
kubectl get events --field-selector involvedObject.name=<pod-name>
```

### 4. Service Not Accessible

**Problem**: Cannot access service

**Common Causes**:
- Wrong selector labels
- Port mismatch
- Network policies blocking traffic
- Ingress misconfiguration

**Solutions**:
```bash
# Verify service endpoints
kubectl get endpoints <service-name>

# Check if labels match
kubectl get pods --show-labels
kubectl describe service <service-name>

# Test service from within cluster
kubectl run test-pod --image=busybox -it --rm -- wget -O- http://<service-name>

# Check ingress
kubectl describe ingress <ingress-name>
```

### 5. ConfigMap/Secret Not Updating

**Problem**: Changes to ConfigMap/Secret not reflected in pods

**Solution**: Pods don't automatically restart when ConfigMap/Secret changes

```bash
# Force pod restart
kubectl rollout restart deployment/<deployment-name>

# Or use a tool like Reloader
# https://github.com/stakater/Reloader
```

### 6. OOMKilled (Out of Memory)

**Problem**: Container killed due to memory limit

**Solutions**:
```bash
# Check pod status
kubectl describe pod <pod-name>

# Increase memory limits
resources:
  limits:
    memory: "2Gi"
  requests:
    memory: "1Gi"

# Monitor memory usage
kubectl top pod <pod-name>
```

### 7. DNS Resolution Issues

**Problem**: Pods cannot resolve service names

**Solutions**:
```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Test DNS from pod
kubectl exec -it <pod-name> -- nslookup kubernetes.default

# Check DNS config
kubectl exec -it <pod-name> -- cat /etc/resolv.conf
```

### 8. Persistent Volume Issues

**Problem**: PVC not binding or data loss

**Solutions**:
```bash
# Check PV and PVC status
kubectl get pv
kubectl get pvc

# Describe PVC for events
kubectl describe pvc <pvc-name>

# Ensure storage class exists
kubectl get storageclass

# Check access modes match
# PV and PVC must have compatible access modes
```

---

## ☁️ Azure DevOps & Services

### Azure Key Services for DevOps

#### 1. Azure Kubernetes Service (AKS)

**Create AKS Cluster**:
```bash
# Create resource group
az group create --name myResourceGroup --location eastus

# Create AKS cluster
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --enable-addons monitoring \
  --generate-ssh-keys \
  --node-vm-size Standard_DS2_v2

# Get credentials
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster

# Verify connection
kubectl get nodes
```

**AKS with Azure DevOps Pipeline**:
```yaml
trigger:
  branches:
    include:
    - main

pool:
  vmImage: 'ubuntu-latest'

variables:
  azureSubscription: 'MyAzureSubscription'
  aksCluster: 'myAKSCluster'
  resourceGroup: 'myResourceGroup'
  containerRegistry: 'myacr.azurecr.io'
  imageName: 'myapp'
  imageTag: '$(Build.BuildId)'

stages:
- stage: Build
  jobs:
  - job: BuildAndPush
    steps:
    - task: Docker@2
      displayName: Build and push image
      inputs:
        containerRegistry: 'MyACR'
        repository: '$(imageName)'
        command: 'buildAndPush'
        Dockerfile: '**/Dockerfile'
        tags: |
          $(imageTag)
          latest

- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: DeployToAKS
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@0
            displayName: Deploy to AKS
            inputs:
              action: 'deploy'
              kubernetesServiceConnection: 'MyAKS'
              namespace: 'production'
              manifests: |
                $(Pipeline.Workspace)/manifests/deployment.yml
                $(Pipeline.Workspace)/manifests/service.yml
              containers: |
                $(containerRegistry)/$(imageName):$(imageTag)
```

#### 2. Azure Container Registry (ACR)

```bash
# Create ACR
az acr create --resource-group myResourceGroup \
  --name mycontainerregistry \
  --sku Standard

# Login to ACR
az acr login --name mycontainerregistry

# Build and push image
az acr build --registry mycontainerregistry \
  --image myapp:v1 .

# List images
az acr repository list --name mycontainerregistry --output table

# Attach ACR to AKS
az aks update \
  --name myAKSCluster \
  --resource-group myResourceGroup \
  --attach-acr mycontainerregistry
```

#### 3. Azure Functions (Serverless)

**Function App Deployment with Azure DevOps**:
```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  azureSubscription: 'MyAzureSubscription'
  functionAppName: 'myfunctionapp'

steps:
- task: NodeTool@0
  inputs:
    versionSpec: '16.x'
  displayName: 'Install Node.js'

- script: |
    npm install
    npm run build
  displayName: 'Build project'

- task: ArchiveFiles@2
  displayName: 'Archive files'
  inputs:
    rootFolderOrFile: '$(System.DefaultWorkingDirectory)'
    includeRootFolder: false
    archiveType: 'zip'
    archiveFile: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
    replaceExistingArchive: true

- task: AzureFunctionApp@1
  displayName: 'Deploy to Azure Functions'
  inputs:
    azureSubscription: '$(azureSubscription)'
    appType: 'functionAppLinux'
    appName: '$(functionAppName)'
    package: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
    runtimeStack: 'NODE|16'
    deploymentMethod: 'zipDeploy'
```

#### 4. Azure App Service

**Deploy Web App**:
```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  azureSubscription: 'MyAzureSubscription'
  webAppName: 'mywebapp'

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '16.x'
    
    - script: |
        npm install
        npm run build
      displayName: 'npm install and build'
    
    - task: ArchiveFiles@2
      inputs:
        rootFolderOrFile: '$(System.DefaultWorkingDirectory)/dist'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
    
    - publish: '$(Build.ArtifactStagingDirectory)/$(Build.BuildId).zip'
      artifact: drop

- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: DeployWeb
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureWebApp@1
            inputs:
              azureSubscription: '$(azureSubscription)'
              appType: 'webAppLinux'
              appName: '$(webAppName)'
              package: '$(Pipeline.Workspace)/drop/$(Build.BuildId).zip'
              runtimeStack: 'NODE|16-lts'
```

#### 5. Azure Container Instances (ACI)

```bash
# Create container instance
az container create \
  --resource-group myResourceGroup \
  --name mycontainer \
  --image myacr.azurecr.io/myapp:latest \
  --cpu 1 \
  --memory 1 \
  --registry-login-server myacr.azurecr.io \
  --registry-username <username> \
  --registry-password <password> \
  --dns-name-label myapp-aci \
  --ports 80

# Check status
az container show --resource-group myResourceGroup --name mycontainer --query instanceView.state

# View logs
az container logs --resource-group myResourceGroup --name mycontainer

# Delete container
az container delete --resource-group myResourceGroup --name mycontainer
```

---

## 🏗️ Terraform - Infrastructure as Code

### Terraform Basics

**Project Structure**:
```
terraform/
├── main.tf           # Main configuration
├── variables.tf      # Input variables
├── outputs.tf        # Output values
├── terraform.tfvars  # Variable values
├── providers.tf      # Provider configuration
└── modules/          # Reusable modules
    ├── networking/
    ├── compute/
    └── database/
```

### Azure Infrastructure with Terraform

**providers.tf**:
```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
  
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "tfstatestorage"
    container_name       = "tfstate"
    key                  = "production.terraform.tfstate"
  }
}

provider "azurerm" {
  features {}
}
```

**variables.tf**:
```hcl
variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "East US"
}

variable "aks_node_count" {
  description = "Number of AKS nodes"
  type        = number
  default     = 3
}

variable "vm_size" {
  description = "VM size for AKS nodes"
  type        = string
  default     = "Standard_DS2_v2"
}

variable "tags" {
  description = "Resource tags"
  type        = map(string)
  default = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

**main.tf**:
```hcl
# Resource Group
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.environment}"
  location = var.location
  tags     = var.tags
}

# Virtual Network
resource "azurerm_virtual_network" "main" {
  name                = "vnet-${var.environment}"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  tags                = var.tags
}

# Subnet for AKS
resource "azurerm_subnet" "aks" {
  name                 = "subnet-aks"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
}

# Container Registry
resource "azurerm_container_registry" "acr" {
  name                = "acr${var.environment}"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = "Standard"
  admin_enabled       = true
  tags                = var.tags
}

# AKS Cluster
resource "azurerm_kubernetes_cluster" "aks" {
  name                = "aks-${var.environment}"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  dns_prefix          = "aks-${var.environment}"
  
  default_node_pool {
    name                = "default"
    node_count          = var.aks_node_count
    vm_size             = var.vm_size
    vnet_subnet_id      = azurerm_subnet.aks.id
    enable_auto_scaling = true
    min_count           = 2
    max_count           = 10
  }
  
  identity {
    type = "SystemAssigned"
  }
  
  network_profile {
    network_plugin    = "azure"
    load_balancer_sku = "standard"
  }
  
  tags = var.tags
}

# Attach ACR to AKS
resource "azurerm_role_assignment" "aks_acr" {
  principal_id                     = azurerm_kubernetes_cluster.aks.kubelet_identity[0].object_id
  role_definition_name             = "AcrPull"
  scope                            = azurerm_container_registry.acr.id
  skip_service_principal_aad_check = true
}

# Azure SQL Database
resource "azurerm_mssql_server" "sql" {
  name                         = "sql-${var.environment}"
  resource_group_name          = azurerm_resource_group.main.name
  location                     = azurerm_resource_group.main.location
  version                      = "12.0"
  administrator_login          = "sqladmin"
  administrator_login_password = var.sql_admin_password
  
  tags = var.tags
}

resource "azurerm_mssql_database" "db" {
  name           = "db-${var.environment}"
  server_id      = azurerm_mssql_server.sql.id
  collation      = "SQL_Latin1_General_CP1_CI_AS"
  max_size_gb    = 10
  sku_name       = "S0"
  
  tags = var.tags
}

# Storage Account
resource "azurerm_storage_account" "storage" {
  name                     = "st${var.environment}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
  
  tags = var.tags
}

# Application Insights
resource "azurerm_application_insights" "appinsights" {
  name                = "appi-${var.environment}"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  application_type    = "web"
  
  tags = var.tags
}
```

**outputs.tf**:
```hcl
output "resource_group_name" {
  value = azurerm_resource_group.main.name
}

output "aks_cluster_name" {
  value = azurerm_kubernetes_cluster.aks.name
}

output "aks_cluster_id" {
  value = azurerm_kubernetes_cluster.aks.id
}

output "acr_login_server" {
  value = azurerm_container_registry.acr.login_server
}

output "acr_admin_username" {
  value     = azurerm_container_registry.acr.admin_username
  sensitive = true
}

output "sql_server_fqdn" {
  value = azurerm_mssql_server.sql.fully_qualified_domain_name
}

output "storage_account_name" {
  value = azurerm_storage_account.storage.name
}

output "app_insights_instrumentation_key" {
  value     = azurerm_application_insights.appinsights.instrumentation_key
  sensitive = true
}
```

### Essential Terraform Commands

```bash
# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Format code
terraform fmt -recursive

# Plan changes
terraform plan
terraform plan -out=tfplan

# Apply changes
terraform apply
terraform apply tfplan
terraform apply -auto-approve

# Destroy resources
terraform destroy
terraform destroy -target=azurerm_kubernetes_cluster.aks

# Show current state
terraform show

# List resources
terraform state list

# Show specific resource
terraform state show azurerm_kubernetes_cluster.aks

# Import existing resource
terraform import azurerm_resource_group.main /subscriptions/{subscription-id}/resourceGroups/mygroup

# Refresh state
terraform refresh

# Output values
terraform output
terraform output -json

# Workspace management
terraform workspace list
terraform workspace new production
terraform workspace select production
```

### Terraform Best Practices

1. **Use Remote State**:
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state"
    storage_account_name = "tfstate"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

2. **Use Modules**:
```hcl
module "networking" {
  source = "./modules/networking"
  
  environment = var.environment
  location    = var.location
}

module "aks" {
  source = "./modules/aks"
  
  subnet_id   = module.networking.subnet_id
  environment = var.environment
}
```

3. **Use Variables and Locals**:
```hcl
locals {
  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
    Project     = "MyApp"
  }
  
  resource_prefix = "${var.project}-${var.environment}"
}
```

4. **Use Data Sources**:
```hcl
data "azurerm_client_config" "current" {}

data "azurerm_subscription" "current" {}
```

---

## 🎤 Interview Questions - Advanced Topics

### GitHub Actions

**Q: How do you secure secrets in GitHub Actions?**
**A**: 
- Store secrets in repository/organization/environment secrets
- Use encrypted secrets with `${{ secrets.SECRET_NAME }}`
- Secrets are automatically masked in logs
- Use environment protection rules for sensitive deployments
- Consider using Azure Key Vault or HashiCorp Vault for external secret management

**Q: Explain the difference between jobs and steps in GitHub Actions.**
**A**:
- **Steps**: Individual tasks within a job (run commands or actions)
- **Jobs**: Collection of steps that run on the same runner
- Jobs run in parallel by default unless dependencies are specified
- Each job runs in a fresh virtual environment

### Docker

**Q: What is the difference between CMD and ENTRYPOINT?**
**A**:
- **CMD**: Provides default arguments, can be overridden
- **ENTRYPOINT**: Defines the executable, harder to override
- Best practice: Use ENTRYPOINT for the executable and CMD for default arguments
```dockerfile
ENTRYPOINT ["node"]
CMD ["server.js"]
```

**Q: How do you reduce Docker image size?**
**A**:
- Use multi-stage builds
- Use minimal base images (Alpine)
- Combine RUN commands to reduce layers
- Remove unnecessary files in the same layer
- Use .dockerignore
- Don't install dev dependencies in production

### Kubernetes

**Q: What is the difference between Deployment and StatefulSet?**
**A**:
- **Deployment**: For stateless applications, pods are interchangeable
- **StatefulSet**: For stateful applications, maintains pod identity and order
- StatefulSet provides stable network identifiers and persistent storage
- Use Deployment for web apps, StatefulSet for databases

**Q: Explain Kubernetes networking.**
**A**:
- Each pod gets its own IP address
- Pods can communicate without NAT
- Services provide stable endpoints
- Ingress manages external access
- Network policies control traffic between pods

### Terraform

**Q: What is Terraform state and why is it important?**
**A**:
- State file tracks resource mappings and metadata
- Used to determine what changes to make
- Should be stored remotely (Azure Storage, S3)
- Enables collaboration and locking
- Contains sensitive data, should be encrypted

**Q: Explain Terraform lifecycle.**
**A**:
1. `terraform init`: Initialize working directory
2. `terraform plan`: Preview changes
3. `terraform apply`: Apply changes
4. `terraform destroy`: Remove resources
- State is updated after each apply

Good luck with your interview! 🚀
