# Command Reference Guide

A comprehensive guide documenting all commands used throughout the Helm-Webapp and ArgoCD setup, organized by category with detailed explanations.

---

## Table of Contents

1. [Kubernetes (kubectl) Commands](#kubernetes-kubectl-commands)
2. [Helm Commands](#helm-commands)
3. [Git Commands](#git-commands)
4. [ArgoCD Commands](#argocd-commands)
5. [Docker Commands](#docker-commands)
6. [PowerShell Utilities](#powershell-utilities)
7. [Troubleshooting Commands](#troubleshooting-commands)

---

## Kubernetes (kubectl) Commands

### Core Cluster Operations

#### `kubectl config current-context`
**Purpose**: Display the currently active Kubernetes context (cluster)

**Usage**:
```bash
kubectl config current-context
```

**Output Example**:
```
docker-desktop
```

**Explanation**: Shows which cluster kubectl is communicating with. Useful when switching between multiple clusters.

---

#### `kubectl config get-contexts`
**Purpose**: List all available Kubernetes contexts configured in kubeconfig

**Usage**:
```bash
kubectl config get-contexts
```

**Output Format**:
```
CURRENT   NAME             CLUSTER          AUTHINFO         NAMESPACE
          docker-desktop   docker-desktop   docker-desktop
*         minikube         minikube         minikube         default
```

**Explanation**: The `*` marks the current context. Use this to see all clusters you can connect to.

---

#### `kubectl config use-context <context-name>`
**Purpose**: Switch to a different Kubernetes context

**Usage**:
```bash
kubectl config use-context docker-desktop
```

**Output**:
```
Switched to context "docker-desktop".
```

**Explanation**: Changes the active cluster. Essential when managing multiple Kubernetes environments (local, staging, production).

---

#### `kubectl get nodes`
**Purpose**: List all nodes in the Kubernetes cluster

**Usage**:
```bash
kubectl get nodes
```

**Output Example**:
```
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   42d   v1.34.1
```

**Explanation**: Displays worker nodes in the cluster. `STATUS: Ready` means the node is healthy and running. Useful for capacity planning and troubleshooting.

---

### Deployment Management

#### `kubectl get pods`
**Purpose**: List all pods in the current namespace

**Usage**:
```bash
kubectl get pods
```

**Extended Usage** (with labels):
```bash
kubectl get pods -l app=mywebapp
```

**Output Example**:
```
NAME                            READY   STATUS    RESTARTS   AGE
mydeployment-669ff499b6-9kn2g   1/1     Running   0          20h
mydeployment-669ff499b6-hqg9j   1/1     Running   0          20h
```

**Explanation**: 
- `READY`: Shows container status (1/1 = 1 ready, 1 total)
- `STATUS`: Pod lifecycle state (Running, Pending, Failed, etc.)
- `-l app=mywebapp`: Filter by label (label selector)
- `-A`: Show pods across all namespaces

---

#### `kubectl get deployment`
**Purpose**: List all deployments in the current namespace

**Usage**:
```bash
kubectl get deployment
```

**Output Example**:
```
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
webapp-webapp1       5/5     5            5           3m
```

**Explanation**:
- `READY`: Number of pod replicas ready / desired
- `UP-TO-DATE`: Replicas matching the deployment spec
- `AVAILABLE`: Replicas serving requests

---

#### `kubectl get services`
**Purpose**: List all services in the current namespace

**Usage**:
```bash
kubectl get services
kubectl get svc  # Short form
```

**Output Example**:
```
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP        42d
mywebapp     NodePort    10.107.215.174   <none>        80:31690/TCP   20h
```

**Explanation**:
- `TYPE`: Service type (ClusterIP, NodePort, LoadBalancer)
- `CLUSTER-IP`: Internal IP for service discovery
- `PORT(S)`: Internal:External port mapping (80:31690 = internal 80 → external 31690)

---

#### `kubectl get services -o wide`
**Purpose**: List services with additional columns

**Usage**:
```bash
kubectl get services mywebapp -o wide
```

**Output Example**:
```
NAME       TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE   SELECTOR
mywebapp   NodePort   10.107.215.174   <none>        80:31690/TCP   20h   app=mywebapp,tier=frontend
```

**Explanation**: Shows the selector used to identify pods for this service (important for debugging connectivity).

---

#### `kubectl describe pod <pod-name>`
**Purpose**: Get detailed information about a specific pod

**Usage**:
```bash
kubectl describe pod mydeployment-669ff499b6-9kn2g
```

**Output Includes**:
```
Name:         mydeployment-669ff499b6-9kn2g
Namespace:    default
Status:       Running
IP:           10.1.1.37
Node:         docker-desktop/192.168.65.3
Start Time:   Sat, 18 Apr 2026 01:53:41 -0400
Containers:
  mycontainer:
    Image:       devopsjourney1/mywebapp:latest
    Ports:       80/TCP
```

**Explanation**: Shows pod lifecycle, resource usage, events, and any errors. Essential for debugging pod issues.

---

#### `kubectl describe deployment <deployment-name>`
**Purpose**: Get detailed information about a specific deployment

**Usage**:
```bash
kubectl describe deployment webapp-webapp1
```

**Output Includes**:
- Pod template specifications
- Replica status
- Recent events
- Conditions (Progressing, Available)

**Explanation**: Shows how the deployment is configured and any deployment-related events or errors.

---

### Resource Creation & Updates

#### `kubectl apply -f <file.yaml>`
**Purpose**: Create or update Kubernetes resources from a YAML file

**Usage**:
```bash
kubectl apply -f webapp1/deployment.yaml
kubectl apply -f webapp1/  # Apply all YAML files in directory
```

**Explanation**: 
- Creates resources if they don't exist
- Updates existing resources if they do
- Idempotent (safe to run multiple times)
- Tracks applied configuration in annotations

**Key difference from `kubectl create`**: `apply` updates existing resources; `create` fails if resource exists.

---

#### `kubectl apply -f - @"`
**Purpose**: Apply Kubernetes resources from inline YAML in PowerShell

**Usage**:
```powershell
kubectl apply -f - @"
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  ports:
  - port: 80
"@
```

**Explanation**: 
- `-f -`: Read from stdin
- `@"` ... `"@`: PowerShell here-string syntax
- No temporary file needed
- Useful for quick deployments and scripting

---

#### `kubectl delete <resource-type> <resource-name>`
**Purpose**: Delete a Kubernetes resource

**Usage**:
```bash
kubectl delete pod mydeployment-669ff499b6-9kn2g
kubectl delete deployment webapp-webapp1
kubectl delete svc webapp-webapp1
kubectl delete application webapp -n argocd
```

**Explanation**: Removes resource from cluster. Use with caution in production. For pods in a deployment, the deployment will automatically recreate them.

---

### Pod Operations

#### `kubectl exec -it <pod-name> -- <command>`
**Purpose**: Execute a command inside a running pod

**Usage**:
```bash
kubectl exec -it mydeployment-669ff499b6-9kn2g -- /bin/sh
kubectl exec -it mydeployment-669ff499b6-9kn2g -- env
```

**Flags**:
- `-i`: Keep stdin open even if not attached (interactive)
- `-t`: Allocate a pseudo-terminal
- `-it`: Combined for interactive shell access

**Explanation**: Allows debugging inside containers without SSH. Useful for:
- Checking environment variables
- Manually testing services
- Debugging application issues
- Viewing files inside container

---

#### `kubectl logs <pod-name>`
**Purpose**: View logs from a pod

**Usage**:
```bash
kubectl logs mydeployment-669ff499b6-9kn2g
kubectl logs -f deployment/webapp-webapp1  # Follow logs
kubectl logs deployment/webapp-webapp1 --all-containers=true
```

**Flags**:
- `-f`: Follow log stream (like `tail -f`)
- `--all-containers`: Show logs from all containers in pod
- `--previous`: Show logs from previous container instance

**Explanation**: Essential for debugging application issues and monitoring behavior.

---

#### `kubectl port-forward <resource> <local-port>:<remote-port>`
**Purpose**: Forward local port to a pod or service port

**Usage**:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
kubectl port-forward pod/mydeployment-669ff499b6-9kn2g 3000:80
```

**Explanation**: 
- Creates temporary tunnel from localhost to pod/service
- Useful for accessing services without exposing them externally
- Background by default (use `&` or Ctrl+C to stop)

---

#### `kubectl exec <pod-name> -- env`
**Purpose**: View environment variables inside a pod

**Usage**:
```bash
kubectl exec mydeployment-669ff499b6-hqg9j -- env
```

**Output Example**:
```
PATH=/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=mydeployment-669ff499b6-hqg9j
CUSTOM_HEADER=Customized with a configmap!
FLASK_RUN_PORT=80
```

**Explanation**: Shows all environment variables injected into the pod, including those from ConfigMaps and Secrets.

---

### Namespace Operations

#### `kubectl create namespace <namespace-name>`
**Purpose**: Create a new Kubernetes namespace

**Usage**:
```bash
kubectl create namespace argocd
```

**Explanation**: Namespaces isolate resources. ArgoCD and application can be in separate namespaces for organization and RBAC.

---

#### `kubectl get secrets -n <namespace>`
**Purpose**: List secrets in a specific namespace

**Usage**:
```bash
kubectl get secrets -n argocd
kubectl get secrets -n argocd | Select-String github  # PowerShell filter
```

**Output Example**:
```
NAME                          TYPE     DATA   AGE
argocd-initial-admin-secret   Opaque   1      65m
github-cred                   Opaque   3      9m16s
```

**Explanation**: Shows stored credentials. `DATA` column shows number of key-value pairs in the secret.

---

#### `kubectl get secret <secret-name> -n <namespace> -o jsonpath="{.data.password}"`
**Purpose**: Extract a specific secret value

**Usage**:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
```

**Output Example**:
```
ZG5VVUtnazhBZzc2QU9YMg==
```

**Explanation**: Returns base64-encoded secret value. Need to decode with `base64 -d` or PowerShell decoding.

---

#### `kubectl label secret <secret-name> -n <namespace> <label>=<value>`
**Purpose**: Add or update labels on a Kubernetes resource

**Usage**:
```bash
kubectl label secret github-cred -n argocd argocd.argoproj.io/secret-type=repository --overwrite
```

**Flags**:
- `--overwrite`: Replace existing label if it exists

**Explanation**: Labels help organize and select resources. ArgoCD looks for specific labels to identify repository credentials.

---

### Events & Monitoring

#### `kubectl get events`
**Purpose**: List Kubernetes events in the cluster

**Usage**:
```bash
kubectl get events
kubectl get events --sort-by='.lastTimestamp'
```

**Output Example**:
```
LAST SEEN   TYPE    REASON              OBJECT
47h         Normal  Scheduled           pod/mydeployment-669ff499b6-9kn2g
47h         Normal  Pulled              pod/mydeployment-669ff499b6-9kn2g
```

**Explanation**: Shows what happened in the cluster (pod creation, scaling, errors, etc.). Helps troubleshoot deployment issues.

---

#### `kubectl patch application <app-name> -n <namespace> --type merge -p '{"spec":...}'`
**Purpose**: Partially update a Kubernetes resource

**Usage**:
```bash
kubectl patch application webapp -n argocd --type merge -p '{"spec":{"syncPolicy":{"automated":{"prune":true}}}}'
```

**Explanation**: Updates specific fields without rewriting entire resource. Useful for quick tweaks.

---

### Advanced Queries

#### `kubectl get <resource> -o yaml`
**Purpose**: Get resource definition in YAML format

**Usage**:
```bash
kubectl get svc webapp-webapp1 -o yaml
```

**Explanation**: Shows complete resource configuration. Useful for understanding what was created and for backup/migration.

---

#### `kubectl get svc -A`
**Purpose**: List services across all namespaces

**Usage**:
```bash
kubectl get svc -A
```

**Explanation**: `-A` flag shows all namespaces. Useful for understanding all services in cluster.

---

#### `kubectl scale deployment <name> --replicas=<count>`
**Purpose**: Change the number of pod replicas

**Usage**:
```bash
kubectl scale deployment webapp-webapp1 --replicas=10
```

**Explanation**: Quickly scale up or down without editing deployment specification. Useful for manual scaling.

---

#### `kubectl rollout restart deployment/<name>`
**Purpose**: Force restart all pods in a deployment

**Usage**:
```bash
kubectl rollout restart deployment/webapp-webapp1
```

**Explanation**: Restarts all pods gracefully to pick up new configuration (e.g., ConfigMap changes).

---

---

## Helm Commands

### Chart Validation

#### `helm lint <chart-path>`
**Purpose**: Validate Helm chart syntax and structure

**Usage**:
```bash
helm lint webapp1
```

**Output Example**:
```
==> Linting webapp1
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

**Explanation**: 
- Checks YAML syntax
- Validates required fields
- Warns about best practices
- Should pass before deployment

---

#### `helm template <chart-path>`
**Purpose**: Render Helm chart templates locally without deploying

**Usage**:
```bash
helm template webapp1
helm template webapp1 -f values.yaml
```

**Output**: Outputs rendered YAML manifest

**Explanation**: 
- Useful for debugging template issues
- See what Kubernetes resources will be created
- No actual deployment occurs

---

### Deployment

#### `helm install <release-name> <chart-path>`
**Purpose**: Deploy a Helm chart to Kubernetes

**Usage**:
```bash
helm install webapp-release webapp1/
helm install webapp-release webapp1/ --namespace default --values webapp1/values.yaml
```

**Output**:
```
NAME: webapp-release
LAST DEPLOYED: Sat Apr 18 01:53:41 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
```

**Common Flags**:
- `--namespace <name>`: Deploy to specific namespace
- `--values <file>`: Use custom values file
- `-f`: Short for `--values`
- `--dry-run`: Preview without deploying

**Explanation**: 
- Creates a release (deployment instance)
- Can deploy same chart multiple times with different release names
- Installs all resources defined in templates

---

#### `helm upgrade <release-name> <chart-path>`
**Purpose**: Update an existing Helm release

**Usage**:
```bash
helm upgrade webapp-release webapp1/
helm upgrade webapp-release webapp1/ --values custom-values.yaml
```

**Explanation**: 
- Updates resources to new template version
- Can change values
- New revision created (tracks deployment history)

---

#### `helm uninstall <release-name>`
**Purpose**: Remove a Helm release from Kubernetes

**Usage**:
```bash
helm uninstall webapp-release
```

**Explanation**: Deletes all resources created by the release.

---

### Inspection

#### `helm list`
**Purpose**: List all Helm releases in the cluster

**Usage**:
```bash
helm list
helm list -A  # All namespaces
```

**Output Example**:
```
NAME             NAMESPACE    REVISION   UPDATED                     STATUS     CHART
webapp-release   default      1          2026-04-18 01:53:41 -0400   deployed   webapp1-0.1.0
```

**Explanation**: Shows all active Helm deployments and their status.

---

#### `helm values <release-name>`
**Purpose**: View values used for a helm release

**Usage**:
```bash
helm values webapp-release
```

**Explanation**: Shows the actual values applied to the release, useful for understanding current configuration.

---

#### `helm history <release-name>`
**Purpose**: View release history and revisions

**Usage**:
```bash
helm history webapp-release
```

**Explanation**: Shows all updates to the release. Can rollback to previous revisions if needed.

---

---

## Git Commands

### Repository Setup

#### `git init`
**Purpose**: Initialize a new Git repository

**Usage**:
```bash
git init
```

**Output**:
```
Initialized empty Git repository in C:/Users/muser/source/repos/docker_images/helm/helm-webapp/.git/
```

**Explanation**: Creates `.git` directory to track version history. Only run once per repository.

---

#### `git remote add <name> <url>`
**Purpose**: Add a remote repository reference

**Usage**:
```bash
git remote add origin https://github.com/melcol/helm-webapp.git
```

**Explanation**: Links local repo to GitHub for push/pull operations. `origin` is the default remote name.

---

#### `git remote -v`
**Purpose**: List all remote repositories

**Usage**:
```bash
git remote -v
```

**Output Example**:
```
origin  https://github.com/melcol/helm-webapp.git (fetch)
origin  https://github.com/melcol/helm-webapp.git (push)
```

**Explanation**: Shows configured remotes and their URLs (push and fetch can differ).

---

### Staging & Committing

#### `git add .`
**Purpose**: Stage all changes for commit

**Usage**:
```bash
git add .
```

**Explanation**: Adds all modified files to staging area. Use `git add <file>` for specific files.

---

#### `git commit -m "<message>"`
**Purpose**: Create a commit with staged changes

**Usage**:
```bash
git commit -m "Initial commit: Helm chart for webapp with ArgoCD support"
```

**Explanation**: Records changes with a message describing what changed and why.

---

#### `git status`
**Purpose**: Show current repository status

**Usage**:
```bash
git status
```

**Output Example**:
```
On branch main
nothing to commit, working tree clean
```

**Explanation**: Shows:
- Current branch
- Modified files
- Untracked files
- Staged changes

---

### Branching

#### `git branch --show-current`
**Purpose**: Show the current branch name

**Usage**:
```bash
git branch --show-current
```

**Output**:
```
main
```

**Explanation**: Useful in scripts to determine current branch.

---

#### `git branch -a`
**Purpose**: List all branches (local and remote)

**Usage**:
```bash
git branch -a
```

**Output Example**:
```
* feature/add-architecture-docs
  main
  remotes/origin/feature/add-architecture-docs
  remotes/origin/main
```

**Explanation**: 
- `*` shows current branch
- `remotes/origin/*` are remote tracking branches

---

#### `git checkout -b <branch-name>`
**Purpose**: Create and switch to a new branch

**Usage**:
```bash
git checkout -b feature/add-architecture-docs
```

**Output**:
```
Switched to a new branch 'feature/add-architecture-docs'
```

**Explanation**: Creates feature branch for changes before PR. Follows convention: `feature/<feature-name>`.

---

#### `git branch`
**Purpose**: List local branches

**Usage**:
```bash
git branch
```

**Explanation**: Shows only local branches (not remote).

---

### Pushing & Pulling

#### `git push origin <branch-name>`
**Purpose**: Push commits to remote repository

**Usage**:
```bash
git push origin main
git push origin feature/add-architecture-docs
```

**Output**:
```
To https://github.com/melcol/helm-webapp.git
   12a3c11..ef0bca8  main -> main
```

**Explanation**: Uploads local branch commits to GitHub.

---

#### `git push -u origin <branch-name>`
**Purpose**: Push branch and set upstream tracking

**Usage**:
```bash
git push -u origin main
```

**Explanation**: 
- `-u` flag sets upstream tracking
- Future `git push` on this branch will push to origin automatically
- Required for first push of a new branch

---

#### `git pull origin <branch-name>`
**Purpose**: Fetch and merge remote branch

**Usage**:
```bash
git pull origin main
```

**Output**:
```
From https://github.com/melcol/helm-webapp
 * branch            main       -> FETCH_HEAD
Merge made by the 'ort' strategy.
```

**Explanation**: 
- Downloads commits from remote
- Merges them into local branch
- May create merge commit if conflicts

---

#### `git pull origin <branch-name> --allow-unrelated-histories`
**Purpose**: Merge unrelated git histories

**Usage**:
```bash
git pull origin main --allow-unrelated-histories
```

**Explanation**: 
- Used when local repo wasn't created from remote
- Required to merge repo that already has commits
- Useful for merging LICENSE/README added on GitHub

---

### Logging & History

#### `git log --oneline`
**Purpose**: Show commit history in compact format

**Usage**:
```bash
git log --oneline
git log --oneline -5  # Last 5 commits
```

**Output Example**:
```
ee3acc7 Add comprehensive architecture documentation
429dab0 Update nodePort to 31691 to avoid conflict
ef0bca8 Merge branch 'main' of https://github.com/melcol/helm-webapp
2528896 Initial commit: Helm chart for webapp with ArgoCD support
```

**Explanation**: Shows commit hash, message, and branch pointers.

---

#### `git log --oneline --graph --all`
**Purpose**: Show commit history with branch relationships

**Usage**:
```bash
git log --oneline --graph --all
```

**Explanation**: Visual representation of branching and merging.

---

---

## ArgoCD Commands

### Application Management

#### `kubectl create namespace argocd`
**Purpose**: Create namespace for ArgoCD

**Usage**:
```bash
kubectl create namespace argocd
```

**Explanation**: Isolates ArgoCD components from application resources.

---

#### `kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml`
**Purpose**: Install ArgoCD into Kubernetes cluster

**Usage**:
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Explanation**: 
- Downloads and applies official ArgoCD manifest
- Creates all necessary ArgoCD components
- Namespace must exist first

---

#### `kubectl apply -f webapp1/argocd-application.yaml`
**Purpose**: Create an ArgoCD Application resource

**Usage**:
```bash
kubectl apply -f webapp1/argocd-application.yaml
```

**Explanation**: Registers application with ArgoCD for GitOps management.

---

#### `kubectl get application <app-name> -n argocd`
**Purpose**: Check ArgoCD application status

**Usage**:
```bash
kubectl get application webapp -n argocd
```

**Output Example**:
```
NAME     SYNC STATUS   HEALTH STATUS
webapp   Synced        Healthy
```

**Explanation**: 
- `SYNC STATUS`: Synced, OutOfSync, Unknown
- `HEALTH STATUS`: Healthy, Progressing, Degraded, Unknown, Missing

---

#### `kubectl describe application <app-name> -n argocd`
**Purpose**: Get detailed ArgoCD application information

**Usage**:
```bash
kubectl describe application webapp -n argocd
```

**Output Includes**:
- Spec (repository, path, destination)
- Status (sync status, resources)
- Recent events
- Error messages

**Explanation**: Shows why app is out of sync or resources are unhealthy.

---

### ArgoCD UI Access

#### `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"`
**Purpose**: Retrieve ArgoCD admin password

**Usage**:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
```

**Issue**: Returns base64-encoded password

**Decoding** (PowerShell):
```powershell
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String("ZG5VVUtnazhBZzc2QU9YMg=="))
```

**Explanation**: Password is stored as base64 in secret; decoding required for login.

---

#### `kubectl port-forward svc/argocd-server -n argocd 8081:443`
**Purpose**: Access ArgoCD web UI locally

**Usage**:
```bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
```

**Output**:
```
Forwarding from 127.0.0.1:8081 -> 8080
```

**Access**: Open `https://localhost:8081` in browser

**Explanation**: Creates tunnel from localhost:8081 to ArgoCD service on port 443 (HTTPS).

---

---

## Docker Commands

### Image Management

#### `docker version`
**Purpose**: Check Docker installation and version

**Usage**:
```bash
docker version
```

**Output Shows**:
- Client version
- Server version
- Engine version
- Containerd version

**Explanation**: Verifies Docker is running and accessible.

---

#### `docker pull <image:tag>`
**Purpose**: Download Docker image from registry

**Usage**:
```bash
docker pull devopsjourney1/mywebapp:latest
```

**Explanation**: Required before running containers (unless already cached).

---

---

## PowerShell Utilities

### Text Processing & Encoding

#### `[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String("<base64-string>"))`
**Purpose**: Decode base64-encoded strings in PowerShell

**Usage**:
```powershell
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String("ZG5VVUtnazhBZzc2QU9YMg=="))
```

**Output**:
```
dnUUKgk8Ag76AOX2
```

**Explanation**: 
- Kubernetes stores secrets as base64
- PowerShell has no native `base64` command
- This cmdlet provides decoding functionality

---

#### `Select-String <pattern>`
**Purpose**: Search for text patterns (PowerShell grep equivalent)

**Usage**:
```bash
kubectl get pods | Select-String webapp
kubectl describe pod mydeployment-669ff499b6-9kn2g | Select-String -Pattern "IP:|Node:|Start Time:"
```

**Explanation**: Filters output lines containing the pattern.

---

#### `Select-Object -Last <count>`
**Purpose**: Get last N items from output

**Usage**:
```bash
kubectl describe application webapp -n argocd | Select-Object -Last 40
```

**Explanation**: Used instead of `tail` command (not available in PowerShell).

---

#### `Start-Sleep -Seconds <count>`
**Purpose**: Pause script execution

**Usage**:
```bash
Start-Sleep -Seconds 5
```

**Explanation**: Waits for resources to initialize before checking status.

---

#### `Invoke-WebRequest -Uri <url>`
**Purpose**: Make HTTP requests (PowerShell curl equivalent)

**Usage**:
```powershell
Invoke-WebRequest -Uri "https://github.com/melcol/helm-webapp" -Method Head
```

**Explanation**: Tests if URL is accessible.

---

### Reading User Input

#### `Read-Host <prompt>`
**Purpose**: Prompt user for input

**Usage**:
```powershell
$token = Read-Host "Paste your GitHub PAT"
```

**Explanation**: Captures user input from terminal into variable.

---

---

## Troubleshooting Commands

### Connectivity Testing

#### `curl http://localhost:31691`
**Purpose**: Test HTTP endpoint

**Usage**:
```bash
curl http://localhost:31691
```

**Explanation**: Verifies web application is responding.

---

### Status Checking

#### `helm status <release-name>`
**Purpose**: Check Helm release status

**Usage**:
```bash
helm status webapp-release
```

**Explanation**: Shows current state of deployed release.

---

#### `kubectl wait --for=condition=available --timeout=300s deployment/<name>`
**Purpose**: Wait for deployment to be ready

**Usage**:
```bash
kubectl wait --for=condition=available --timeout=300s deployment/argocd-server -n argocd
```

**Explanation**: Blocks until condition is met or timeout expires.

---

### Debugging

#### `kubectl get events --sort-by='.lastTimestamp'`
**Purpose**: View cluster events sorted by time

**Usage**:
```bash
kubectl get events --sort-by='.lastTimestamp'
```

**Explanation**: Shows recent cluster activity, useful for finding error causes.

---

#### `kubectl logs deployment/<name> -f`
**Purpose**: Follow pod logs in real-time

**Usage**:
```bash
kubectl logs deployment/webapp-webapp1 -f
```

**Explanation**: `-f` flag provides real-time log streaming.

---

---

## Common Workflows

### Deploy Application via Helm

```bash
# 1. Validate chart
helm lint webapp1

# 2. Preview what will be deployed
helm template webapp1

# 3. Deploy
helm install webapp-release webapp1/ --namespace default

# 4. Check status
kubectl get pods
helm status webapp-release
```

---

### Setup ArgoCD GitOps

```bash
# 1. Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 2. Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# 3. Access UI
kubectl port-forward svc/argocd-server -n argocd 8081:443
# Open https://localhost:8081

# 4. Create application
kubectl apply -f webapp1/argocd-application.yaml

# 5. Monitor
kubectl get application webapp -n argocd
kubectl describe application webapp -n argocd
```

---

### Git PR Workflow

```bash
# 1. Create feature branch
git checkout -b feature/my-feature

# 2. Make changes and commit
git add .
git commit -m "Description of changes"

# 3. Push to GitHub
git push -u origin feature/my-feature

# 4. Create PR on GitHub
# Open link provided in git push output

# 5. Merge via GitHub UI or CLI
git checkout main
git pull origin main
```

---

### Debug Pod Issues

```bash
# 1. Check pod status
kubectl get pods
kubectl describe pod <pod-name>

# 2. View logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous  # Previous crashed pod

# 3. Access pod shell
kubectl exec -it <pod-name> -- /bin/sh

# 4. Check environment
kubectl exec <pod-name> -- env

# 5. View events
kubectl get events --sort-by='.lastTimestamp'
```

---

## Tips and Best Practices

1. **Always use labels**: Filter resources with `-l app=myapp` for clarity
2. **Use namespaces**: Isolate applications and infrastructure
3. **Check before deleting**: Always `describe` before `delete`
4. **Version control everything**: Keep all YAML files in Git
5. **Use GitOps**: Let ArgoCD manage deployments, not manual kubectl
6. **Monitor events**: Regularly check `kubectl get events`
7. **Keep logs**: Review logs when debugging issues
8. **Use short commands**: `kubectl get svc` vs `kubectl get services`
9. **Set context**: Verify `kubectl config current-context` before deploying
10. **Document configurations**: Use comments in YAML files

---

## Quick Reference Table

| Task | Command |
|------|---------|
| List pods | `kubectl get pods` |
| Describe pod | `kubectl describe pod <name>` |
| Pod shell | `kubectl exec -it <name> -- /bin/sh` |
| Pod logs | `kubectl logs <name> -f` |
| Port forward | `kubectl port-forward <svc> 8080:80` |
| Deploy Helm | `helm install <name> <chart>` |
| Update Helm | `helm upgrade <name> <chart>` |
| Check status | `kubectl get application <name> -n argocd` |
| View events | `kubectl get events --sort-by='.lastTimestamp'` |
| Switch context | `kubectl config use-context <name>` |
| Git commit | `git commit -m "<message>"` |
| Git push | `git push origin <branch>` |
| Create branch | `git checkout -b <branch>` |

---

**Last Updated**: April 20, 2026
**Repository**: https://github.com/melcol/helm-webapp
