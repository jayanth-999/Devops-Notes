# Common Deployment Issues & Solutions

## 🚨 Kubernetes Deployment Issues

### 1. ImagePullBackOff / ErrImagePull

**Symptoms**:
- Pod status shows `ImagePullBackOff` or `ErrImagePull`
- Container fails to start

**Root Causes**:
- Image doesn't exist in registry
- Incorrect image name or tag
- Private registry without proper credentials
- Network connectivity issues
- Registry authentication expired

**Debugging Steps**:
```bash
# Check pod details
kubectl describe pod <pod-name>

# Look for events section
kubectl get events --field-selector involvedObject.name=<pod-name>

# Check if image exists
docker pull <image-name>:<tag>

# Verify image pull secrets
kubectl get secrets
kubectl describe secret <secret-name>
```

**Solutions**:
```bash
# Create image pull secret for private registry
kubectl create secret docker-registry regcred \
  --docker-server=<registry-url> \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>

# Add secret to deployment
spec:
  template:
    spec:
      imagePullSecrets:
      - name: regcred
      containers:
      - name: app
        image: myregistry.azurecr.io/myapp:v1

# For Azure Container Registry
az aks update -n myAKSCluster -g myResourceGroup --attach-acr myACR
```

---

### 2. CrashLoopBackOff

**Symptoms**:
- Pod repeatedly crashes and restarts
- Status shows `CrashLoopBackOff`
- Restart count keeps increasing

**Root Causes**:
- Application error on startup
- Missing environment variables
- Incorrect command or arguments
- Health check failing too quickly
- Resource limits too low
- Port already in use

**Debugging Steps**:
```bash
# Check current logs
kubectl logs <pod-name>

# Check previous container logs
kubectl logs <pod-name> --previous

# Describe pod for events
kubectl describe pod <pod-name>

# Check resource usage
kubectl top pod <pod-name>

# Get pod YAML
kubectl get pod <pod-name> -o yaml
```

**Solutions**:

**1. Fix Application Errors**:
```bash
# Check application logs
kubectl logs <pod-name> --tail=100

# Common issues:
# - Missing config files
# - Database connection failures
# - Invalid environment variables
```

**2. Adjust Health Checks**:
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 60  # Increase if app needs more startup time
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 5
```

**3. Increase Resources**:
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

**4. Fix Command/Args**:
```yaml
containers:
- name: app
  image: myapp:v1
  command: ["node"]  # Correct command
  args: ["server.js"]  # Correct arguments
```

---

### 3. Pending Pods

**Symptoms**:
- Pod stuck in `Pending` state
- Never gets scheduled to a node

**Root Causes**:
- Insufficient cluster resources (CPU/memory)
- No nodes match node selector/affinity rules
- PersistentVolumeClaim not bound
- Taints and tolerations mismatch
- Resource quotas exceeded

**Debugging Steps**:
```bash
# Check why pod is pending
kubectl describe pod <pod-name>

# Check node resources
kubectl top nodes
kubectl describe nodes

# Check PVC status
kubectl get pvc

# Check resource quotas
kubectl get resourcequota

# Check pod events
kubectl get events --sort-by='.lastTimestamp'
```

**Solutions**:

**1. Insufficient Resources**:
```bash
# Scale cluster (AKS example)
az aks scale --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 5

# Or reduce resource requests
resources:
  requests:
    memory: "128Mi"  # Reduced
    cpu: "100m"      # Reduced
```

**2. Node Selector Issues**:
```yaml
# Remove or fix node selector
spec:
  nodeSelector:
    disktype: ssd  # Ensure nodes have this label

# Check node labels
kubectl get nodes --show-labels
```

**3. PVC Issues**:
```bash
# Check PVC status
kubectl get pvc

# Check storage class
kubectl get storageclass

# Ensure PVC and PV match
kubectl describe pvc <pvc-name>
```

---

### 4. Service Not Accessible

**Symptoms**:
- Cannot access service from outside cluster
- Service endpoints are empty
- Connection timeouts

**Root Causes**:
- Selector labels don't match pod labels
- Wrong port configuration
- Network policies blocking traffic
- Ingress misconfiguration
- Firewall rules

**Debugging Steps**:
```bash
# Check service endpoints
kubectl get endpoints <service-name>

# Verify service configuration
kubectl describe service <service-name>

# Check pod labels
kubectl get pods --show-labels

# Test from within cluster
kubectl run test-pod --image=busybox -it --rm -- \
  wget -O- http://<service-name>:<port>

# Check ingress
kubectl describe ingress <ingress-name>

# Check network policies
kubectl get networkpolicies
```

**Solutions**:

**1. Fix Label Selectors**:
```yaml
# Service
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: myapp  # Must match pod labels
  ports:
  - port: 80
    targetPort: 8080

# Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  selector:
    matchLabels:
      app: myapp  # Must match
  template:
    metadata:
      labels:
        app: myapp  # Must match
```

**2. Fix Port Configuration**:
```yaml
spec:
  ports:
  - port: 80          # Service port
    targetPort: 8080  # Container port
    protocol: TCP
    name: http
```

**3. Check Network Policies**:
```bash
# List network policies
kubectl get networkpolicies

# Delete blocking policy (if needed)
kubectl delete networkpolicy <policy-name>
```

---

### 5. ConfigMap/Secret Not Updating

**Symptoms**:
- Changes to ConfigMap/Secret not reflected in pods
- Application still uses old configuration

**Root Cause**:
- Pods don't automatically restart when ConfigMap/Secret changes

**Solutions**:

**1. Manual Restart**:
```bash
# Restart deployment
kubectl rollout restart deployment/<deployment-name>

# Delete pods (they will be recreated)
kubectl delete pod -l app=myapp
```

**2. Use Reloader**:
```bash
# Install Reloader
kubectl apply -f https://raw.githubusercontent.com/stakater/Reloader/master/deployments/kubernetes/reloader.yaml

# Add annotation to deployment
metadata:
  annotations:
    reloader.stakater.com/auto: "true"
```

**3. Use Checksum Annotation**:
```yaml
spec:
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

---

### 6. OOMKilled (Out of Memory)

**Symptoms**:
- Pod status shows `OOMKilled`
- Container terminated due to memory limit
- Frequent restarts

**Root Causes**:
- Memory limit too low
- Memory leak in application
- Inefficient code
- Large data processing

**Debugging Steps**:
```bash
# Check pod status
kubectl describe pod <pod-name>

# Check memory usage
kubectl top pod <pod-name>

# Check logs for memory errors
kubectl logs <pod-name>

# Get pod events
kubectl get events --field-selector involvedObject.name=<pod-name>
```

**Solutions**:

**1. Increase Memory Limits**:
```yaml
resources:
  requests:
    memory: "512Mi"
  limits:
    memory: "1Gi"  # Increased
```

**2. Fix Memory Leaks**:
```javascript
// Node.js example - proper cleanup
let cache = new Map();

// Clear cache periodically
setInterval(() => {
  cache.clear();
}, 3600000); // Every hour

// Proper event listener cleanup
process.on('SIGTERM', () => {
  cache.clear();
  server.close();
});
```

**3. Optimize Application**:
```javascript
// Stream large files instead of loading into memory
const fs = require('fs');
const stream = fs.createReadStream('large-file.txt');

// Use pagination for large datasets
const limit = 100;
const offset = page * limit;
```

---

### 7. DNS Resolution Failures

**Symptoms**:
- Pods cannot resolve service names
- `nslookup` fails inside pods
- Connection errors to services

**Root Causes**:
- CoreDNS pods not running
- DNS configuration issues
- Network policy blocking DNS
- Incorrect service name

**Debugging Steps**:
```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns

# Test DNS from pod
kubectl run test-dns --image=busybox -it --rm -- nslookup kubernetes.default

# Check DNS config in pod
kubectl exec -it <pod-name> -- cat /etc/resolv.conf

# Check service
kubectl get svc kubernetes
```

**Solutions**:

**1. Restart CoreDNS**:
```bash
kubectl rollout restart deployment/coredns -n kube-system
```

**2. Fix DNS Configuration**:
```yaml
# Pod DNS config
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    nameservers:
      - 8.8.8.8
    searches:
      - default.svc.cluster.local
      - svc.cluster.local
```

**3. Use Fully Qualified Domain Names**:
```bash
# Instead of: http://my-service
# Use: http://my-service.default.svc.cluster.local
```

---

## 🐳 Docker Deployment Issues

### 1. Container Exits Immediately

**Symptoms**:
- Container starts and exits immediately
- `docker ps` shows no running containers

**Root Causes**:
- No foreground process
- Application crashes on startup
- Wrong CMD/ENTRYPOINT

**Debugging**:
```bash
# Check container logs
docker logs <container-id>

# Check exit code
docker inspect <container-id> --format='{{.State.ExitCode}}'

# Run interactively
docker run -it <image> /bin/sh
```

**Solutions**:

**1. Fix Dockerfile**:
```dockerfile
# ❌ BAD - runs in background
CMD nginx

# ✅ GOOD - runs in foreground
CMD ["nginx", "-g", "daemon off;"]

# ❌ BAD - exits after script
CMD ["./setup.sh"]

# ✅ GOOD - keeps running
CMD ["./setup.sh && node server.js"]
```

**2. Use Proper Entrypoint**:
```dockerfile
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["node", "server.js"]
```

---

### 2. Port Binding Errors

**Symptoms**:
- "port is already allocated" error
- Cannot access container from host

**Solutions**:
```bash
# Check what's using the port
netstat -ano | findstr :8080  # Windows
lsof -i :8080                 # Linux/Mac

# Use different port
docker run -p 8081:8080 myapp

# Stop conflicting container
docker stop <container-id>

# Remove port binding
docker rm <container-id>
```

---

### 3. Volume Mount Issues

**Symptoms**:
- Files not accessible in container
- Permission denied errors
- Changes not persisting

**Solutions**:
```bash
# Use absolute paths
docker run -v /absolute/path:/container/path myapp

# Fix permissions
docker run --user $(id -u):$(id -g) -v /path:/container/path myapp

# Named volumes
docker volume create mydata
docker run -v mydata:/data myapp

# Check volume
docker volume inspect mydata
```

---

### 4. Network Connectivity Issues

**Symptoms**:
- Containers cannot communicate
- Cannot access external services

**Solutions**:
```bash
# Create custom network
docker network create mynetwork

# Run containers on same network
docker run --network mynetwork --name app1 myapp
docker run --network mynetwork --name app2 myapp

# Containers can now communicate using names
# app1 can reach app2 at http://app2:8080

# Check network
docker network inspect mynetwork

# Connect existing container to network
docker network connect mynetwork <container-id>
```

---

## 🔄 CI/CD Pipeline Issues

### 1. Build Failures

**Common Issues**:

**Dependency Installation Fails**:
```yaml
# Solution: Use caching
- name: Cache dependencies
  uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

- name: Install dependencies
  run: npm ci  # Use ci instead of install
```

**Tests Fail in CI but Pass Locally**:
```yaml
# Solution: Match environments
- name: Setup Node.js
  uses: actions/setup-node@v3
  with:
    node-version: '16'  # Match local version

# Set same environment variables
env:
  NODE_ENV: test
  CI: true
```

---

### 2. Deployment Failures

**Timeout Issues**:
```yaml
# Increase timeout
- name: Deploy
  timeout-minutes: 30  # Default is 360
  run: ./deploy.sh
```

**Authentication Failures**:
```yaml
# Use proper secrets
- name: Azure Login
  uses: azure/login@v1
  with:
    creds: ${{ secrets.AZURE_CREDENTIALS }}

# Verify secrets are set
# GitHub: Settings → Secrets → Actions
```

---

### 3. Docker Build Issues in CI

**Build Context Too Large**:
```dockerfile
# Use .dockerignore
node_modules
.git
*.log
dist
coverage
.env
```

**Multi-platform Builds**:
```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v2

- name: Build and push
  uses: docker/build-push-action@v4
  with:
    platforms: linux/amd64,linux/arm64
    push: true
    tags: myapp:latest
```

---

## 🎯 Quick Troubleshooting Checklist

### Kubernetes Issues
- [ ] Check pod status: `kubectl get pods`
- [ ] Check pod logs: `kubectl logs <pod>`
- [ ] Check pod events: `kubectl describe pod <pod>`
- [ ] Check service endpoints: `kubectl get endpoints`
- [ ] Check node resources: `kubectl top nodes`
- [ ] Check recent events: `kubectl get events --sort-by='.lastTimestamp'`

### Docker Issues
- [ ] Check container logs: `docker logs <container>`
- [ ] Check container status: `docker ps -a`
- [ ] Check image exists: `docker images`
- [ ] Check port availability: `netstat -ano | findstr :<port>`
- [ ] Check network: `docker network ls`
- [ ] Check volumes: `docker volume ls`

### CI/CD Issues
- [ ] Check workflow logs
- [ ] Verify secrets are set
- [ ] Check environment variables
- [ ] Verify branch/tag triggers
- [ ] Check runner availability
- [ ] Verify permissions

---

## 💡 Best Practices to Avoid Issues

### 1. Always Use Health Checks
```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

### 2. Set Proper Resource Limits
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

### 3. Use Structured Logging
```javascript
console.log(JSON.stringify({
  level: 'INFO',
  message: 'Request processed',
  requestId: req.id,
  duration: Date.now() - startTime
}));
```

### 4. Implement Graceful Shutdown
```javascript
process.on('SIGTERM', async () => {
  console.log('SIGTERM received, shutting down gracefully');
  
  // Stop accepting new requests
  server.close(() => {
    console.log('HTTP server closed');
  });
  
  // Close database connections
  await db.close();
  
  process.exit(0);
});
```

### 5. Use Readiness Gates
```yaml
spec:
  readinessGates:
  - conditionType: "www.example.com/feature-1"
```

Good luck with your interview! 🚀
