# Webapp Helm Chart - Architecture Documentation

## Overview

This is a production-ready Helm chart for deploying a Flask-based web application (`devopsjourney1/mywebapp`) to Kubernetes with GitOps management via ArgoCD.

## Architecture

### Components

```
┌─────────────────────────────────────────────────────────────┐
│                     Kubernetes Cluster                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    Namespace: default                 │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │  ┌─────────────────────────────────────────────────┐ │   │
│  │  │          Service (NodePort: 31691)              │ │   │
│  │  │  - Exposes Flask app on port 80                 │ │   │
│  │  │  - Load balances across 5 pod replicas          │ │   │
│  │  └─────────────────┬───────────────────────────────┘ │   │
│  │                    │                                  │   │
│  │  ┌─────────────────┴───────────────────────────────┐ │   │
│  │  │         Deployment (webapp-webapp1)             │ │   │
│  │  │  - 5 Pod Replicas (CPU: 50m-100m, RAM: 16-128Mi)│ │   │
│  │  │  - Image: devopsjourney1/mywebapp:latest        │ │   │
│  │  ├──────────────────────────────────────────────────┤ │   │
│  │  │  ┌──────────────┬──────────────┬──────────────┐  │ │   │
│  │  │  │    Pod 1     │    Pod 2     │    Pod 3     │  │ │   │
│  │  │  │              │              │              │  │ │   │
│  │  │  │ Flask App    │ Flask App    │ Flask App    │  │ │   │
│  │  │  │ Port 80      │ Port 80      │ Port 80      │  │ │   │
│  │  │  └──────────────┴──────────────┴──────────────┘  │ │   │
│  │  │  ┌──────────────┬──────────────┐                 │ │   │
│  │  │  │    Pod 4     │    Pod 5     │                 │ │   │
│  │  │  │              │              │                 │ │   │
│  │  │  │ Flask App    │ Flask App    │                 │ │   │
│  │  │  │ Port 80      │ Port 80      │                 │ │   │
│  │  │  └──────────────┴──────────────┘                 │ │   │
│  │  └──────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  │  ┌──────────────────────────────────────────────────┐ │   │
│  │  │     ConfigMap (webapp-webapp1-config)            │ │   │
│  │  │  - BG_COLOR: #12181b                             │ │   │
│  │  │  - FONT_COLOR: #FFFFFF                           │ │   │
│  │  │  - CUSTOM_HEADER: Customized with a configmap!  │ │   │
│  │  └──────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Namespace: argocd                        │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │  ┌──────────────────────────────────────────────────┐ │   │
│  │  │      ArgoCD Controller                            │ │   │
│  │  │  - Watches GitHub repository                      │ │   │
│  │  │  - Syncs Helm chart changes                       │ │   │
│  │  │  - Manages application state                      │ │   │
│  │  └──────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
         │
         │ (Syncs from)
         ▼
┌─────────────────────────────────────────┐
│   GitHub Repository                     │
│   https://github.com/melcol/helm-webapp │
│                                         │
│   /webapp1                              │
│   ├─ Chart.yaml                         │
│   ├─ values.yaml                        │
│   ├─ templates/                         │
│   │  ├─ _helpers.tpl                    │
│   │  ├─ deployment.yaml                 │
│   │  ├─ service.yml                     │
│   │  └─ configmap.yaml                  │
│   └─ argocd-application.yaml            │
│                                         │
└─────────────────────────────────────────┘
```

## File Structure

```
helm-webapp/
├── Readme.txt                          # Build instructions
├── README.md                           # Architecture documentation (this file)
└── webapp1/                            # Helm Chart
    ├── Chart.yaml                      # Chart metadata
    ├── values.yaml                     # Default configuration values
    ├── templates/
    │   ├─ _helpers.tpl                # Template helpers & labels
    │   ├─ deployment.yaml             # Kubernetes Deployment resource
    │   ├─ service.yml                 # Kubernetes Service resource
    │   └─ configmap.yaml              # Configuration ConfigMap
    └─ argocd-application.yaml         # ArgoCD Application manifest
```

## Deployment Architecture

### Helm Chart Structure

The Helm chart uses a templated approach with reusable values:

**Chart Metadata** (`Chart.yaml`):
- API Version: v2 (Helm 3)
- Application Version: 1.16.0
- Chart Version: 0.1.0

**Configurable Values** (`values.yaml`):
```yaml
replicaCount: 5              # Number of pod replicas
image:
  repository: devopsjourney1/mywebapp
  tag: latest
  pullPolicy: IfNotPresent
service:
  type: NodePort
  port: 80                   # Internal port
  nodePort: 31691            # External port
resources:
  requests:                  # Minimum guaranteed resources
    memory: 16Mi
    cpu: 50m
  limits:                    # Maximum allowed resources
    memory: 128Mi
    cpu: 100m
config:                      # Application configuration
  BG_COLOR: '#12181b'
  FONT_COLOR: '#FFFFFF'
  CUSTOM_HEADER: 'Customized with a configmap!'
```

### Kubernetes Resources

#### 1. Deployment (`webapp-webapp1`)
- **Replicas**: 5 pods for high availability
- **Image**: `devopsjourney1/mywebapp:latest`
- **Resource Requests**:
  - CPU: 50m (0.05 cores)
  - Memory: 16Mi
- **Resource Limits**:
  - CPU: 100m (0.1 cores)
  - Memory: 128Mi
- **Configuration Source**: ConfigMap (`webapp-webapp1-config`)

#### 2. Service (`webapp-webapp1`)
- **Type**: NodePort
- **Internal Port**: 80
- **External Port**: 31691
- **Load Balancing**: Distributed across all pod replicas
- **Cluster IP**: 10.109.129.51 (internal service discovery)

#### 3. ConfigMap (`webapp-webapp1-config`)
- **Purpose**: Store application environment variables
- **Variables**:
  - `BG_COLOR`: Background color for UI
  - `FONT_COLOR`: Font color for UI
  - `CUSTOM_HEADER`: Custom header text

### Labels and Selectors

All resources use Kubernetes-standard labels for management:

```yaml
app.kubernetes.io/name: webapp1
app.kubernetes.io/instance: webapp
app.kubernetes.io/version: 1.16.0
app.kubernetes.io/managed-by: Helm
```

## GitOps with ArgoCD

### ArgoCD Application Configuration

**Location**: `webapp1/argocd-application.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/melcol/helm-webapp
    targetRevision: main
    path: webapp1
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true       # Delete resources no longer in Git
      selfHeal: true    # Revert manual changes
```

### GitOps Workflow

1. **Git Repository**: Changes pushed to GitHub
2. **ArgoCD Controller**: Watches the repository for changes
3. **Helm Templating**: ArgoCD renders Helm templates using `values.yaml`
4. **Kubernetes Sync**: ArgoCD compares desired state (Git) with actual state (Cluster)
5. **Auto Sync**: Resources are automatically created/updated/deleted

### Synchronization Options

- **Automated Sync**: Enabled - automatically syncs changes from Git
- **Prune**: Enabled - deletes resources that are removed from Git
- **Self Heal**: Enabled - reverts manual cluster changes to Git state
- **CreateNamespace**: Enabled - creates namespace if it doesn't exist

## Deployment Topology

### High Availability

- **5 Pod Replicas**: Service distributes traffic across all pods
- **Pod Disruption Budgets**: Can be added for zero-downtime updates
- **Horizontal Scaling**: Update `replicaCount` in `values.yaml` to scale

### Resource Management

- **CPU Overcommit**: Each pod requests 50m (1/20 of a core)
- **Memory Limits**: 128Mi per pod (total: 640Mi for 5 pods)
- **Memory Requests**: 16Mi per pod (guaranteed minimum)
- **Limits**: Prevent pods from consuming excess resources

### Service Discovery

**Inside Cluster**:
```
http://webapp-webapp1.default.svc.cluster.local
http://10.109.129.51:80
```

**External Access** (from host machine):
```
http://localhost:31691
```

## Installation

### Prerequisites

- Kubernetes cluster (Docker Desktop, Minikube, Kind, or cloud provider)
- kubectl CLI configured
- Helm 3.x
- Git (optional, for local testing)
- ArgoCD (optional, for GitOps deployment)

### Quick Start

#### Option 1: Direct Helm Installation

```bash
helm install webapp-release ./webapp1 \
  --namespace default \
  --values webapp1/values.yaml
```

#### Option 2: ArgoCD Deployment (Recommended)

```bash
# 1. Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 2. Create the ArgoCD Application
kubectl apply -f webapp1/argocd-application.yaml

# 3. Monitor the application
kubectl get application webapp -n argocd -w
```

## Configuration

### Customizing Deployment

#### Change Replica Count

Edit `values.yaml`:
```yaml
replicaCount: 10  # Increase to 10 pods
```

Then sync:
```bash
git add webapp1/values.yaml
git commit -m "Increase replicas to 10"
git push origin main
# ArgoCD will automatically sync
```

#### Change Application Version

```yaml
image:
  tag: "2.0.0"  # Update from 'latest'
```

#### Modify Configuration

```yaml
config:
  BG_COLOR: '#FF5733'          # Change background color
  FONT_COLOR: '#000000'        # Change font color
  CUSTOM_HEADER: 'New Header!' # Update header text
```

#### Change Service Type

```yaml
service:
  type: LoadBalancer  # For cloud providers
  # type: ClusterIP   # For internal-only access
```

## Accessing the Application

### From Localhost

```bash
curl http://localhost:31691
```

### From Inside Kubernetes

```bash
# Port forward
kubectl port-forward svc/webapp-webapp1 8080:80

curl http://localhost:8080
```

### Inside a Pod

```bash
kubectl exec -it <pod-name> -- /bin/sh
curl http://webapp-webapp1:80
```

## Monitoring & Debugging

### Check Deployment Status

```bash
kubectl get deployment webapp-webapp1
kubectl describe deployment webapp-webapp1
```

### View Pod Logs

```bash
kubectl logs -f deployment/webapp-webapp1 --all-containers=true
```

### Access Pod Shell

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

### Check Service & Endpoints

```bash
kubectl get svc webapp-webapp1
kubectl get endpoints webapp-webapp1
```

### View Events

```bash
kubectl get events --sort-by='.lastTimestamp'
```

### ArgoCD Application Status

```bash
kubectl get application webapp -n argocd
kubectl describe application webapp -n argocd
```

## Troubleshooting

### Issue: Pod stuck in ImagePullBackOff

**Cause**: Docker image cannot be pulled

**Solution**:
```bash
# Check pod events
kubectl describe pod <pod-name>

# Verify image exists
docker pull devopsjourney1/mywebapp:latest
```

### Issue: Service cannot bind to NodePort

**Cause**: Port already in use

**Solution**: Change `nodePort` in `values.yaml` to unused port (e.g., 31692)

### Issue: Pods not receiving ConfigMap updates

**Cause**: Pods need to be restarted to read new ConfigMap

**Solution**:
```bash
kubectl rollout restart deployment/webapp-webapp1
```

### Issue: ArgoCD not syncing changes

**Cause**: Repository credentials missing or Git branch mismatch

**Solution**:
```bash
# Check ArgoCD application status
kubectl describe application webapp -n argocd

# Verify repository credentials
kubectl get secrets -n argocd | grep repository
```

## Performance Considerations

### Resource Recommendations

| Environment | Replicas | CPU/Pod | Memory/Pod | Total |
|-------------|----------|---------|-----------|--------|
| Development | 1 | 50m | 16Mi | 50m CPU, 16Mi RAM |
| Staging | 3 | 50m | 32Mi | 150m CPU, 96Mi RAM |
| Production | 5+ | 100m | 128Mi | 500m+ CPU, 640Mi+ RAM |

### Scaling

```bash
# Manually scale
kubectl scale deployment webapp-webapp1 --replicas=10

# Update values and sync via ArgoCD
# Edit values.yaml: replicaCount: 10
git push origin main
```

### Network

- Service discovery via DNS: `webapp-webapp1.default.svc.cluster.local`
- Load balancing: Round-robin across pod IPs
- Session affinity: Not configured (stateless application)

## Security Considerations

### Current Setup (Development)

- **Image Pull Policy**: IfNotPresent (uses cached images)
- **Repository**: Public (accessible without credentials)
- **Security Context**: Not enforced
- **Network Policies**: None configured

### Production Recommendations

1. **Use Image Registry Authentication**
   ```yaml
   imagePullSecrets:
   - name: regcred
   ```

2. **Add Security Context**
   ```yaml
   securityContext:
     runAsNonRoot: true
     runAsUser: 1000
     readOnlyRootFilesystem: true
   ```

3. **Add Network Policies**
   - Restrict ingress/egress traffic
   - Implement pod-to-pod networking rules

4. **Enable Pod Security Policies**
   - Enforce resource limits
   - Restrict privileged containers

5. **Use Private Registry**
   - Store images in private Docker registry
   - Use image pull secrets

## Version Management

- **Chart Version**: 0.1.0
- **Application Version**: 1.16.0
- **Kubernetes Support**: v1.24+
- **Helm Version**: v3+

## Contributing

To contribute changes:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make changes and commit: `git commit -am "Add my feature"`
4. Push to branch: `git push origin feature/my-feature`
5. Create a Pull Request on GitHub

## License

See [LICENSE](LICENSE) file in the repository.

## Support

For issues and questions:
- GitHub Issues: https://github.com/melcol/helm-webapp/issues
- ArgoCD Docs: https://argocd.readthedocs.io/
- Kubernetes Docs: https://kubernetes.io/docs/

## Glossary

| Term | Definition |
|------|-----------|
| **ConfigMap** | Kubernetes object for storing non-secret configuration data |
| **Deployment** | Kubernetes object that manages pod replicas |
| **Helm Chart** | Package containing Kubernetes templates and values |
| **NodePort** | Service type that exposes a port on each node |
| **Pod** | Smallest deployable Kubernetes unit (container wrapper) |
| **Service** | Kubernetes object that creates stable networks endpoint |
| **GitOps** | Approach to deployment using Git as single source of truth |
| **ArgoCD** | Kubernetes-native continuous deployment tool |

---

**Last Updated**: April 20, 2026
**Repository**: https://github.com/melcol/helm-webapp
