# EX280 — Red Hat Certified Specialist in OpenShift Administration
## Complete Study Guide | Based on DO280 v4.18 | Murugesan Samikkannu

---

## Exam Overview

| Detail | Info |
|---|---|
| Exam | EX280 — Red Hat Certified Specialist in OpenShift Administration |
| Based on | OpenShift Container Platform 4.x |
| Format | Hands-on performance-based (no multiple choice) |
| Duration | 4 hours |
| Passing Score | 210 / 300 |
| Cluster access | `oc` CLI + Web Console |

### Exam Objectives Summary
1. Manage OpenShift Container Platform
2. Deploy and manage applications
3. Configure authentication and authorization
4. Configure networking components
5. Configure pod scheduling
6. Configure cluster scaling
7. Manage operators

---

## CHAPTER 1 — Declarative Resource Management

### 1.1 Resource Manifests

**Key Concepts:**
- `oc apply -f <file>` — create or update resources declaratively
- `oc create -f <file>` — create only (fails if exists)
- `oc diff -f <file>` — show diff between live and file
- `oc delete -f <file>` — delete resources defined in file

**Essential Commands:**
```bash
# Apply a manifest
oc apply -f deployment.yaml

# Export existing resource to YAML
oc get deployment myapp -o yaml > myapp.yaml

# Dry run before applying
oc apply -f deployment.yaml --dry-run=client

# Apply all files in a directory
oc apply -f ./manifests/

# Patch a resource
oc patch deployment myapp --patch '{"spec":{"replicas":3}}'
```

**Sample Deployment Manifest:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: myproject
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: registry.ocp4.example.com:8443/redhattraining/famous-quotes:2.1
        ports:
        - containerPort: 8080
```

---

### 1.2 Kustomize Overlays

**Key Concepts:**
- Kustomize is built into `kubectl` and `oc`
- Base = shared config; Overlay = environment-specific patch
- No templates, no variable substitution — uses patches

**Directory Structure:**
```
base/
├── kustomization.yaml
├── deployment.yaml
└── service.yaml

overlays/
├── production/
│   ├── kustomization.yaml
│   └── replica-patch.yaml
└── development/
    ├── kustomization.yaml
    └── replica-patch.yaml
```

**base/kustomization.yaml:**
```yaml
resources:
  - deployment.yaml
  - service.yaml
```

**overlays/production/kustomization.yaml:**
```yaml
bases:
  - ../../base
patches:
  - path: replica-patch.yaml
    target:
      kind: Deployment
      name: myapp
```

**Essential Commands:**
```bash
# Preview what kustomize will generate
oc kustomize overlays/production

# Apply kustomize overlay
oc apply -k overlays/production

# Apply base directly
oc apply -k base/
```

**Exam Tips:**
- Know how to add namespace, labels, and image transformations in kustomization.yaml
- Patches can be strategic merge patches or JSON patches
- `commonLabels` adds labels to all resources

---

## CHAPTER 2 — Deploying Packaged Applications

### 2.1 OpenShift Templates

**Key Concepts:**
- Templates define parameterized sets of objects
- `oc process` renders a template with parameter values
- Stored in `openshift` namespace (available to all) or per-project

**Essential Commands:**
```bash
# List available templates
oc get templates -n openshift

# Describe a template and its parameters
oc describe template mysql-persistent -n openshift

# Process template with parameters
oc process -n openshift mysql-persistent \
  -p MYSQL_USER=myuser \
  -p MYSQL_PASSWORD=mypass \
  -p MYSQL_DATABASE=mydb | oc apply -f -

# Export template to file
oc get template mysql-persistent -n openshift -o yaml > mysql-template.yaml

# Process from file
oc process -f mysql-template.yaml -p MYSQL_USER=user | oc apply -f -
```

**Sample Template Structure:**
```yaml
apiVersion: template.openshift.io/v1
kind: Template
metadata:
  name: myapp-template
objects:
  - apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: ${APP_NAME}
    spec:
      replicas: ${{REPLICAS}}
parameters:
  - name: APP_NAME
    required: true
  - name: REPLICAS
    value: "1"
```

---

### 2.2 Helm Charts

**Key Concepts:**
- Helm manages Kubernetes application lifecycle
- Chart = collection of files (Chart.yaml, values.yaml, templates/)
- Release = deployed instance of a chart

**Helm Chart Structure:**
```
mychart/
├── Chart.yaml        # Chart metadata
├── values.yaml       # Default values
└── templates/        # Resource templates
    ├── deployment.yaml
    └── service.yaml
```

**Essential Commands:**
```bash
# Add a Helm repository
helm repo add do280-repo http://helm.ocp4.example.com/charts
helm repo update

# List repositories
helm repo list

# Search charts in repo
helm search repo do280-repo
helm search repo --versions        # all versions

# Inspect chart info and values
helm show chart do280-repo/etherpad
helm show values do280-repo/etherpad

# Install a chart
helm install my-release do280-repo/etherpad \
  --namespace myproject \
  --values custom-values.yaml

# Dry run install
helm install my-release do280-repo/etherpad --dry-run

# List releases
helm list
helm list --all-namespaces

# Upgrade a release
helm upgrade my-release do280-repo/etherpad \
  --version 0.0.7 \
  --values updated-values.yaml

# View release history
helm history my-release

# Rollback to previous revision
helm rollback my-release 1

# Uninstall a release
helm uninstall my-release

# Override values at install time
helm install my-release do280-repo/etherpad \
  --set image.tag=2.0 \
  --set replicaCount=3
```

**Exam Tips:**
- Know difference between `--values` (file) vs `--set` (CLI override)
- `helm list` shows only current namespace; use `--all-namespaces` for all
- Rollback creates a new revision (doesn't delete existing ones)

---

## CHAPTER 3 — Authentication and Authorization

### 3.1 HTPasswd Identity Provider

**Key Concepts:**
- OCP uses OAuth server for authentication
- HTPasswd is the simplest identity provider for labs/exams
- Credentials stored in a Secret, referenced by OAuth config

**Step-by-Step: Configure HTPasswd IdP**

```bash
# Step 1: Create htpasswd file
htpasswd -c -B -b /tmp/htpasswd admin redhatocp
htpasswd -B -b /tmp/htpasswd developer developer
htpasswd -B -b /tmp/htpasswd tester tester

# Step 2: Create Secret from htpasswd file
oc create secret generic htpasswd-secret \
  --from-file=htpasswd=/tmp/htpasswd \
  -n openshift-config

# Step 3: Configure OAuth to use HTPasswd
oc edit oauth cluster
```

**OAuth CR (oauth cluster):**
```yaml
apiVersion: config.openshift.io/v1
kind: OAuth
metadata:
  name: cluster
spec:
  identityProviders:
  - name: my_htpasswd_provider
    mappingMethod: claim
    type: HTPasswd
    htpasswd:
      fileData:
        name: htpasswd-secret
```

**Managing HTPasswd Users:**
```bash
# Update existing user password
htpasswd -B -b /tmp/htpasswd developer newpassword

# Add new user to existing file
htpasswd -B -b /tmp/htpasswd newuser newpass

# Delete user from file
htpasswd -D /tmp/htpasswd username

# Update secret after changes
oc set data secret/htpasswd-secret \
  --from-file=htpasswd=/tmp/htpasswd \
  -n openshift-config

# Delete user identity and user objects after removing from htpasswd
oc delete identity "my_htpasswd_provider:username"
oc delete user username
```

---

### 3.2 RBAC — Roles and Bindings

**Key Concepts:**
- **ClusterRole** — cluster-wide permissions
- **Role** — namespace-scoped permissions
- **ClusterRoleBinding** — binds ClusterRole to user/group cluster-wide
- **RoleBinding** — binds Role (or ClusterRole) to user/group in a namespace

**Built-in Cluster Roles:**
| Role | Description |
|---|---|
| `cluster-admin` | Full control of everything |
| `admin` | Full control within a project |
| `edit` | Can modify resources in a project |
| `view` | Read-only access to a project |
| `self-provisioner` | Can create new projects |

**Essential Commands:**
```bash
# Grant role within a project
oc adm policy add-role-to-user edit alice -n myproject
oc adm policy add-role-to-user view bob -n myproject
oc adm policy add-role-to-user admin charlie -n myproject

# Remove role from user
oc adm policy remove-role-from-user edit alice -n myproject

# Grant cluster-wide role
oc adm policy add-cluster-role-to-user cluster-admin alice
oc adm policy add-cluster-role-to-user self-provisioner alice

# Remove cluster role
oc adm policy remove-cluster-role-from-user self-provisioner alice

# Check user permissions
oc auth can-i create pods --as alice -n myproject
oc auth can-i --list --as alice -n myproject

# View role bindings in a project
oc get rolebindings -n myproject
oc describe rolebinding admin -n myproject

# View cluster role bindings
oc get clusterrolebindings | grep alice
```

**Create Custom Role:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: myproject
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
```

```bash
# Apply and bind
oc apply -f pod-reader-role.yaml
oc adm policy add-role-to-user pod-reader alice \
  --role-namespace=myproject -n myproject
```

**Disable Self-Provisioning (important exam topic):**
```bash
# Remove self-provisioner from system:authenticated:oauth
oc adm policy remove-cluster-role-from-group \
  self-provisioner system:authenticated:oauth

# Re-enable
oc adm policy add-cluster-role-to-group \
  self-provisioner system:authenticated:oauth
```

---

### 3.3 Security Context Constraints (SCCs)

**Key Concepts:**
- SCCs control what pods can do (run as root, privileged, etc.)
- Default SCC is `restricted-v2`
- Service accounts are the bridge between pods and SCCs

**Common SCCs:**
| SCC | Use Case |
|---|---|
| `restricted-v2` | Default — no privilege escalation |
| `nonroot` | Containers must not run as root |
| `anyuid` | Any UID including root |
| `privileged` | Full host access (use sparingly) |
| `hostnetwork` | Can use host network |

**Essential Commands:**
```bash
# List SCCs
oc get scc
oc describe scc restricted-v2

# Check which SCC a pod is using
oc get pod mypod -o yaml | grep scc

# Grant SCC to a service account
oc adm policy add-scc-to-user anyuid \
  -z myserviceaccount -n myproject

# Remove SCC from service account
oc adm policy remove-scc-from-user anyuid \
  -z myserviceaccount -n myproject

# Check what SCC would be assigned
oc adm policy who-can use scc/anyuid

# Create service account and assign SCC
oc create serviceaccount mysa -n myproject
oc adm policy add-scc-to-user anyuid -z mysa -n myproject

# Apply service account to deployment
oc set serviceaccount deployment/myapp mysa
```

---

## CHAPTER 4 — Network Security (TLS & Network Policies)

### 4.1 Network Policies

**Key Concepts:**
- By default, all pods can communicate with each other
- NetworkPolicy is namespace-scoped
- An empty podSelector `{}` selects ALL pods in the namespace
- Policies are additive (allow rules stack)

**Deny All Ingress (default deny):**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: myproject
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

**Allow specific traffic:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: myproject
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - port: 8080
      protocol: TCP
```

**Allow from a different namespace:**
```yaml
spec:
  podSelector:
    matchLabels:
      app: myapp
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: frontend-ns
```

**Essential Commands:**
```bash
# Apply network policy
oc apply -f network-policy.yaml

# List network policies
oc get networkpolicies -n myproject

# Describe a network policy
oc describe networkpolicy deny-all -n myproject

# Delete a network policy
oc delete networkpolicy deny-all -n myproject

# Label a namespace (for namespace selectors)
oc label namespace myproject env=production
```

---

### 4.2 TLS and HTTPS Routes

**Route Types:**
| Type | Description |
|---|---|
| `edge` | TLS terminated at router; backend HTTP |
| `passthrough` | TLS passes through to pod (pod handles TLS) |
| `reencrypt` | TLS terminated at router, re-encrypted to pod |

**Create Edge TLS Route:**
```bash
# Create route with edge TLS (using default cert)
oc create route edge \
  --service=myapp \
  --hostname=myapp.apps.ocp4.example.com

# Create route with custom cert
oc create route edge \
  --service=myapp \
  --cert=tls.crt \
  --key=tls.key \
  --ca-cert=ca.crt \
  --hostname=myapp.apps.ocp4.example.com
```

**Generate Self-Signed Cert:**
```bash
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=myapp.apps.ocp4.example.com"
```

**Create TLS Secret:**
```bash
oc create secret tls myapp-tls \
  --cert=tls.crt \
  --key=tls.key \
  -n myproject
```

---

## CHAPTER 5 — Exposing non-HTTP/SNI Applications

### 5.1 Load Balancer Services (MetalLB)

**Key Concepts:**
- `LoadBalancer` service type provisions external IP
- MetalLB provides LB for bare-metal / self-hosted clusters
- Requires IPAddressPool and L2Advertisement CRs

**MetalLB CRs:**
```bash
# Check MetalLB components
oc get metallb -n metallb-system
oc get ipaddresspool -n metallb-system
oc get l2advertisement -n metallb-system
```

**Create LoadBalancer Service:**
```bash
# Expose deployment as LoadBalancer
oc expose deployment/myapp \
  --type=LoadBalancer \
  --port=8080 \
  --target-port=8080

# Check external IP assignment
oc get services myapp
# NAME    TYPE           CLUSTER-IP     EXTERNAL-IP     PORT(S)
# myapp   LoadBalancer   172.30.21.79   192.168.50.20   8080:31265/TCP

# Get external IP via jsonpath
oc get service myapp \
  -o jsonpath="{.status.loadBalancer.ingress}"
```

---

### 5.2 Multus Secondary Networks

**Key Concepts:**
- Multus CNI allows pods to have multiple network interfaces
- Network Attachment Definition (NAD) defines secondary networks
- Types: host-device, bridge, IPVLAN, MACVLAN
- User-Defined Networks (UDN) — simplified approach for non-admins

**Network Attachment Definition Example:**
```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: my-secondary-net
  namespace: myproject
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "name": "my-secondary-net",
      "type": "macvlan",
      "master": "ens4",
      "ipam": {
        "type": "static",
        "addresses": [
          {"address": "192.168.100.10/24"}
        ]
      }
    }
```

**Annotate Pod to Use NAD:**
```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: my-secondary-net
```

---

## CHAPTER 6 — Enabling Developer Self-Service

### 6.1 Resource Quotas

**Key Concepts:**
- `ResourceQuota` limits total resources in a namespace
- `ClusterResourceQuota` applies across multiple namespaces

**Create ResourceQuota:**
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: myproject-quota
  namespace: myproject
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 4Gi
    limits.cpu: "8"
    limits.memory: 8Gi
    persistentvolumeclaims: "5"
    services: "5"
    secrets: "20"
    configmaps: "20"
```

```bash
# Apply quota
oc apply -f quota.yaml

# View quota status (used vs limits)
oc describe quota myproject-quota -n myproject
oc get quota -n myproject

# Create via CLI
oc create quota myquota \
  --hard=pods=10,requests.cpu=4,requests.memory=4Gi \
  -n myproject
```

**ClusterResourceQuota:**
```yaml
apiVersion: quota.openshift.io/v1
kind: ClusterResourceQuota
metadata:
  name: dev-team-quota
spec:
  quota:
    hard:
      pods: "50"
      requests.cpu: "20"
  selector:
    labels:
      matchLabels:
        team: dev
```

---

### 6.2 LimitRanges

**Key Concepts:**
- `LimitRange` sets default and max/min resource per container/pod
- Pods without requests/limits get defaults from LimitRange
- Prevents runaway pods from consuming all cluster resources

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: myproject-limits
  namespace: myproject
spec:
  limits:
  - type: Container
    default:
      cpu: 500m
      memory: 256Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    max:
      cpu: "2"
      memory: 2Gi
    min:
      cpu: 50m
      memory: 64Mi
  - type: Pod
    max:
      cpu: "4"
      memory: 4Gi
```

```bash
# Apply limit range
oc apply -f limitrange.yaml

# View limit ranges
oc describe limitrange myproject-limits -n myproject
oc get limitrange -n myproject
```

---

### 6.3 Project Templates and Self-Provisioner

**Create Custom Project Template:**
```bash
# Export default project template
oc adm create-bootstrap-project-template \
  -o yaml > project-template.yaml

# Edit to add default quotas, network policies, etc.
# Then apply it
oc apply -f project-template.yaml -n openshift-config

# Configure cluster to use this template
oc edit project.config cluster
```

**project.config cluster:**
```yaml
apiVersion: config.openshift.io/v1
kind: Project
metadata:
  name: cluster
spec:
  projectRequestTemplate:
    name: project-request
```

**Self-Provisioner Control:**
```bash
# Prevent all users from creating projects
oc adm policy remove-cluster-role-from-group \
  self-provisioner \
  system:authenticated:oauth

# Allow specific group to create projects
oc adm policy add-cluster-role-to-group \
  self-provisioner \
  developers-group

# Re-enable for all
oc adm policy add-cluster-role-to-group \
  self-provisioner \
  system:authenticated:oauth
```

---

## CHAPTER 7 — Managing Kubernetes Operators

### 7.1 Operators and OLM Concepts

**Key Concepts:**
- Operator Lifecycle Manager (OLM) manages operator installation
- **CatalogSource** — source of operator packages (OperatorHub)
- **Subscription** — declares intent to install an operator
- **InstallPlan** — generated plan to install operator
- **ClusterServiceVersion (CSV)** — operator version metadata
- **OperatorGroup** — defines which namespaces operator watches

**Operator Installation Scopes:**
| Scope | OperatorGroup | Watches |
|---|---|---|
| Cluster-wide | `AllNamespaces` | All namespaces |
| Single namespace | `OwnNamespace` | Namespace only |
| Multi-namespace | `MultiNamespace` | Selected namespaces |

**Essential Commands:**
```bash
# List available operators in OperatorHub
oc get packagemanifests -n openshift-marketplace
oc get packagemanifests | grep -i elasticsearch

# Describe an operator package
oc describe packagemanifest elasticsearch-operator \
  -n openshift-marketplace

# List installed operators
oc get operators
oc get csv -n openshift-operators

# Check operator subscription
oc get subscriptions -n openshift-operators
oc describe subscription elasticsearch-operator \
  -n openshift-operators

# Check install plan
oc get installplan -n openshift-operators

# Approve a manual install plan
oc patch installplan <name> \
  --type merge \
  --patch '{"spec":{"approved":true}}' \
  -n openshift-operators

# Check operator status
oc get csv -n openshift-operators
# STATUS column should show: Succeeded

# Delete an operator subscription
oc delete subscription elasticsearch-operator \
  -n openshift-operators

# Delete the CSV
oc delete csv elasticsearch-operator.v5.x.x \
  -n openshift-operators
```

**Install Operator via YAML:**
```yaml
# OperatorGroup
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: myproject-og
  namespace: myproject
spec:
  targetNamespaces:
  - myproject
---
# Subscription
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: elasticsearch-operator
  namespace: myproject
spec:
  channel: stable
  name: elasticsearch-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
```

---

## CHAPTER 8 — Pod Scheduling

### 8.1 Resource Requests and Limits

```yaml
spec:
  containers:
  - name: myapp
    image: myimage
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
      limits:
        cpu: 500m
        memory: 512Mi
```

### 8.2 Node Selectors and Affinity

```bash
# Label a node
oc label node worker01 disk=ssd

# Add nodeSelector to deployment
oc patch deployment myapp \
  --patch '{"spec":{"template":{"spec":{"nodeSelector":{"disk":"ssd"}}}}}'
```

**Node Affinity (preferred):**
```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disk
            operator: In
            values:
            - ssd
```

### 8.3 Taints and Tolerations

```bash
# Taint a node (no scheduling unless tolerated)
oc adm taint nodes worker01 key=value:NoSchedule

# Remove taint
oc adm taint nodes worker01 key=value:NoSchedule-
```

```yaml
# Toleration in pod spec
spec:
  tolerations:
  - key: "key"
    operator: "Equal"
    value: "value"
    effect: "NoSchedule"
```

---

## CHAPTER 9 — OpenShift Updates

### 9.1 Cluster Update Process

**Key Concepts:**
- OCP uses the Cluster Version Operator (CVO) to manage updates
- Update graph defines available update paths
- Updates are applied rolling — control plane first, then workers
- MachineConfigPool (MCP) controls node update rollout

**Essential Commands:**
```bash
# Check current cluster version
oc get clusterversion

# Check available updates
oc adm upgrade

# Apply a specific update
oc adm upgrade --to=4.18.x

# Check update status
oc get clusteroperators
oc get clusterversion -o yaml

# Watch update progress
watch oc get clusteroperators

# Check MachineConfigPools
oc get machineconfigpool

# Pause a MachineConfigPool (delay worker node updates)
oc patch machineconfigpool worker \
  --type merge \
  --patch '{"spec":{"paused":true}}'

# Resume
oc patch machineconfigpool worker \
  --type merge \
  --patch '{"spec":{"paused":false}}'
```

### 9.2 Operator Updates

```bash
# Check operator update channels
oc describe subscription my-operator -n my-namespace

# Change update channel
oc patch subscription my-operator \
  --type merge \
  --patch '{"spec":{"channel":"stable-5.x"}}' \
  -n my-namespace

# Manual approval flow
oc get installplan -n my-namespace
oc patch installplan <name> \
  --type merge \
  --patch '{"spec":{"approved":true}}' \
  -n my-namespace
```

---

## ESSENTIAL DAILY COMMANDS CHEATSHEET

### Authentication
```bash
# Login
oc login -u admin -p redhatocp https://api.ocp4.example.com:6443

# Check current user
oc whoami

# Switch context/project
oc project myproject

# Impersonate a user (troubleshooting)
oc get pods --as alice -n myproject
```

### Project Management
```bash
# Create project
oc new-project myproject --description="My Project"

# List projects
oc get projects
oc projects

# Delete project
oc delete project myproject
```

### Pod Operations
```bash
# Get pods with wide output
oc get pods -o wide

# Describe a pod
oc describe pod mypod

# Execute command in pod
oc exec mypod -- ls /app

# Interactive shell
oc exec -it mypod -- /bin/bash

# View logs
oc logs mypod
oc logs mypod --previous
oc logs -f mypod    # follow

# Copy files
oc cp mypod:/app/file.txt ./local-file.txt
oc cp ./local-file.txt mypod:/tmp/
```

### Deployment Operations
```bash
# Scale deployment
oc scale deployment myapp --replicas=3

# Rollout status
oc rollout status deployment/myapp

# Rollout history
oc rollout history deployment/myapp

# Rollback
oc rollout undo deployment/myapp
oc rollout undo deployment/myapp --to-revision=2

# Pause/resume rollout
oc rollout pause deployment/myapp
oc rollout resume deployment/myapp

# Trigger rolling restart
oc rollout restart deployment/myapp
```

### Service and Route
```bash
# Expose a service
oc expose service myapp --hostname=myapp.apps.ocp4.example.com

# Create service
oc expose deployment myapp --port=8080

# Get route URL
oc get route myapp -o jsonpath='{.spec.host}'
```

### ConfigMaps and Secrets
```bash
# Create ConfigMap
oc create configmap myconfig \
  --from-literal=key1=value1 \
  --from-file=config.properties

# Create Secret
oc create secret generic mysecret \
  --from-literal=password=mypassword \
  --from-file=tls.crt=cert.pem

# Mount ConfigMap as env var
oc set env deployment/myapp \
  --from=configmap/myconfig

# Mount Secret as env var
oc set env deployment/myapp \
  --from=secret/mysecret
```

### Troubleshooting
```bash
# Get events (sorted by time)
oc get events --sort-by='.lastTimestamp' -n myproject

# Describe node
oc describe node worker01

# Node resource usage
oc adm top nodes
oc adm top pods -n myproject

# Check cluster operators
oc get co     # clusteroperators shorthand

# Debug a node
oc debug node/worker01

# Debug a pod (creates copy with debugging tools)
oc debug pod/mypod

# Check pending pods reason
oc get pods --field-selector=status.phase=Pending -A

# Port forward for local testing
oc port-forward pod/mypod 8080:8080
oc port-forward service/myapp 8080:8080
```

---

## INTERVIEW PREPARATION — Q&A

### Beginner Level

**Q: What is the difference between a Pod and a Deployment?**
> A Pod is the smallest deployable unit in Kubernetes — one or more containers sharing network/storage. A Deployment manages a ReplicaSet which ensures the desired number of Pod replicas are running. Deployments provide rolling updates and rollback capabilities.

**Q: What is the difference between a ConfigMap and a Secret?**
> Both store configuration data, but Secrets are base64-encoded and intended for sensitive data (passwords, tokens, certs). ConfigMaps are plaintext. Secrets can be encrypted at rest with etcd encryption. You reference both the same way — as env vars or volume mounts.

**Q: What is a Service and why do we need it?**
> Pods are ephemeral — their IPs change when recreated. A Service provides a stable virtual IP (ClusterIP) and DNS name that load-balances traffic to matching pods (via label selectors). Types: ClusterIP (internal), NodePort (external via node IP), LoadBalancer (external via LB), ExternalName.

**Q: What is a Route in OpenShift?**
> A Route is an OpenShift extension to Kubernetes Ingress. It exposes a Service externally via a hostname managed by the HAProxy ingress controller (Router). Supports edge, passthrough, and reencrypt TLS termination modes.

**Q: What is RBAC in OpenShift?**
> Role-Based Access Control — controls who can do what on which resources. Roles define permissions (verbs on resources). RoleBindings grant those roles to users/groups in a namespace. ClusterRoles and ClusterRoleBindings work cluster-wide.

---

### Intermediate Level

**Q: Explain SCCs and how they differ from Kubernetes PodSecurityAdmission.**
> SCCs (Security Context Constraints) are OpenShift's admission control for pod security. They define what a pod is allowed to do — run as root, use privileged mode, access host network, etc. Kubernetes uses Pod Security Admission (PSA) with levels: privileged, baseline, restricted. SCCs are more granular and are assigned to service accounts via RBAC. A pod's SCC is selected based on the service account's allowed SCCs and the pod's requirements.

**Q: What happens when a ResourceQuota is exceeded?**
> New resource creation fails with a `forbidden: exceeded quota` error. Existing resources are not affected. You must either increase the quota or delete existing resources. Quotas are tracked per namespace.

**Q: How does OpenShift handle rolling updates?**
> A Deployment's rolling update strategy (default) creates new pods before terminating old ones. `maxUnavailable` controls how many old pods can be down simultaneously; `maxSurge` controls how many extra pods can exist during the update. The rollout controller monitors pod readiness before proceeding.

**Q: What is Kustomize and when would you use it over Helm?**
> Kustomize is a template-free overlay system built into kubectl/oc. It works by patching YAML files rather than using templating. Use Kustomize when you want pure YAML without a templating engine — good for GitOps workflows. Use Helm when managing complex application lifecycles with versioned releases, rollback, and community charts.

**Q: How do Network Policies work? What is the default behavior?**
> By default, all pods can communicate with all other pods (no network policies = allow all). When you create a NetworkPolicy that selects a pod, only traffic explicitly allowed by that policy is permitted to/from those pods. Policies are additive (OR logic) — multiple policies matching the same pod combine their allow rules. There is no explicit deny rule; absence of an allow = deny.

**Q: What is an Operator and how does OLM manage it?**
> An Operator is a Kubernetes controller that automates application lifecycle using Custom Resources. OLM (Operator Lifecycle Manager) handles installing, upgrading, and managing operators. The flow: CatalogSource (operator registry) → PackageManifest (available operators) → Subscription (install intent) → InstallPlan (generated plan) → CSV (operator version) → operator pod deployed.

---

### Advanced Level

**Q: How would you migrate an application from VMware to OpenShift Virtualization using MTV?**
> Migration Toolkit for Virtualization (MTV) orchestrates VM migrations. Steps: 1) Install MTV operator, 2) Create Provider CRs for source (VMware vCenter) and destination (OCP), 3) Create NetworkMap and StorageMap CRs mapping source networks/datastores to OCP equivalents, 4) Create Migration Plan selecting VMs, 5) Execute migration — MTV uses virt-v2v internally to convert VMDK to QCOW2 and imports into OpenShift Virtualization. Post-migration: validate VM boots, network connectivity, application function.

**Q: How do you design a multi-tenant OpenShift cluster?**
> Key elements: 1) Namespace per team/application, 2) RBAC — project admin, edit, view roles per team, 3) ResourceQuotas per namespace to prevent resource monopoly, 4) LimitRanges to enforce default resource requests/limits, 5) NetworkPolicies to isolate namespaces (deny-all + selective allow), 6) Custom project template to auto-apply quotas/policies on project creation, 7) Disable self-provisioner for controlled project creation, 8) SCCs to restrict privileged workloads.

**Q: What is the difference between MetalLB L2 mode and BGP mode?**
> L2 mode: MetalLB announces the service IP via ARP/NDP on layer 2. Simple setup, but one node handles all traffic (no true load balancing at L3). Failover takes ARP timeout (~10s). BGP mode: MetalLB peers with routers and advertises routes via BGP. True ECMP load balancing across nodes. Faster failover. Requires BGP-capable network infrastructure.

**Q: How do you troubleshoot a pod stuck in Pending state?**
> 1) `oc describe pod <pod>` — look at Events section. Common causes: a) Insufficient CPU/memory — check `oc adm top nodes` and node capacity, b) PVC not bound — `oc get pvc`, c) Node selector/affinity mismatch — check node labels vs pod spec, d) Taint/toleration mismatch — `oc describe node`, e) ResourceQuota exceeded — `oc describe quota`, f) Image pull failure — check imagePullSecrets and registry access.

**Q: Explain the OpenShift update process and how to minimize disruption.**
> OCP updates are managed by CVO (Cluster Version Operator). Process: CVO downloads update payload → updates control plane operators → drains and updates worker nodes via MachineConfig/MCD. To minimize disruption: 1) Pause worker MachineConfigPool during off-hours, 2) Update control plane first, verify stability, 3) Resume worker MCP in waves using node selectors, 4) Use PodDisruptionBudgets on critical workloads so drain respects availability, 5) Maintain multiple replicas and anti-affinity so pods reschedule during drain.

**Q: How does HTPasswd identity provider work internally?**
> When a user logs in, OCP OAuth server receives credentials → routes to HTPasswd identity provider → reads the Secret (htpasswd file) → validates bcrypt hash → on success, creates/updates User and Identity objects → issues OAuth token stored as OAuthAccessToken CR → client uses token for subsequent API calls. The token expires per OAuth config (default: 24h for access, 30d for refresh).

---

## LAB EXERCISES — Hands-On Practice

### Lab 1: Setup Authentication
```bash
# Create admin and developer users
htpasswd -c -B -b /tmp/htpasswd admin redhatocp
htpasswd -B -b /tmp/htpasswd developer developer

oc create secret generic htpasswd-secret \
  --from-file=htpasswd=/tmp/htpasswd \
  -n openshift-config

oc patch oauth cluster --type merge --patch '
spec:
  identityProviders:
  - name: htpasswd
    type: HTPasswd
    htpasswd:
      fileData:
        name: htpasswd-secret'

# Grant admin cluster-admin
oc adm policy add-cluster-role-to-user cluster-admin admin

# Verify
oc login -u admin -p redhatocp
oc whoami
```

### Lab 2: RBAC Multi-Tenant Setup
```bash
# Create projects
oc new-project team-alpha
oc new-project team-beta

# Create users
htpasswd -B -b /tmp/htpasswd alice password
htpasswd -B -b /tmp/htpasswd bob password
oc set data secret/htpasswd-secret \
  --from-file=htpasswd=/tmp/htpasswd -n openshift-config

# Assign roles
oc adm policy add-role-to-user admin alice -n team-alpha
oc adm policy add-role-to-user view alice -n team-beta
oc adm policy add-role-to-user edit bob -n team-beta

# Test
oc auth can-i create deployments --as alice -n team-alpha  # yes
oc auth can-i create deployments --as alice -n team-beta   # no
oc auth can-i create deployments --as bob -n team-beta     # yes
```

### Lab 3: Resource Quotas and LimitRanges
```bash
# Apply quota to team-alpha
oc create quota team-alpha-quota \
  --hard=pods=10,requests.cpu=2,requests.memory=2Gi,limits.cpu=4 \
  -n team-alpha

# Apply limitrange
cat <<EOF | oc apply -n team-alpha -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: team-alpha-limits
spec:
  limits:
  - type: Container
    default:
      cpu: 200m
      memory: 256Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    max:
      cpu: "1"
      memory: 1Gi
EOF

# Test quota enforcement
oc describe quota team-alpha-quota -n team-alpha
```

### Lab 4: Network Policy Isolation
```bash
# Create projects
oc new-project frontend
oc new-project backend

# Deploy test apps
oc new-app --image=registry.ocp4.example.com:8443/ubi8/httpd-24:latest \
  -n frontend
oc new-app --image=registry.ocp4.example.com:8443/ubi8/httpd-24:latest \
  -n backend

# Apply deny-all to backend
cat <<EOF | oc apply -n backend -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
EOF

# Allow only from frontend
cat <<EOF | oc apply -n backend -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-frontend
spec:
  podSelector: {}
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: frontend
EOF
```

### Lab 5: Install Operator via CLI
```bash
# Create namespace and OperatorGroup
oc new-project my-operator-ns

cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: my-og
  namespace: my-operator-ns
spec:
  targetNamespaces:
  - my-operator-ns
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: my-operator
  namespace: my-operator-ns
spec:
  channel: stable
  name: my-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

# Monitor installation
watch oc get csv -n my-operator-ns
```

### Lab 6: Helm Deployment
```bash
# Add repo
helm repo add do280-repo http://helm.ocp4.example.com/charts
helm repo update

# Inspect
helm show values do280-repo/etherpad

# Create custom values
cat <<EOF > my-values.yaml
replicaCount: 2
image:
  tag: "latest"
EOF

# Install
helm install mypad do280-repo/etherpad \
  --namespace myproject \
  --values my-values.yaml

# Verify
helm list -n myproject
oc get pods -n myproject

# Upgrade
helm upgrade mypad do280-repo/etherpad \
  --version 0.0.7 \
  --set replicaCount=3 \
  -n myproject

# Rollback
helm rollback mypad 1 -n myproject
```

---

## EXAM DAY TIPS

1. **Read tasks carefully** — the exam specifies exact names, namespaces, and resource types. Copy them exactly.
2. **Use `oc explain`** to look up resource fields without internet: `oc explain deployment.spec.template.spec`
3. **Use `--dry-run=client -o yaml`** to generate YAML templates: `oc create deployment myapp --image=nginx --dry-run=client -o yaml`
4. **Tab completion** — ensure `oc completion bash` is sourced in your shell
5. **`oc whoami` and `oc project`** — always verify your current user and project before applying changes
6. **Don't leave broken resources** — a half-configured resource can fail silently. Verify with `oc get` and `oc describe`
7. **Watch events**: `oc get events --sort-by='.lastTimestamp'` when something isn't working
8. **Time management** — skip and return. Don't get stuck on one task for 30 minutes.
9. **Verify every task** after completing it — exam grading is automated, it checks state not steps
10. **Know your `oc adm` commands** — most authentication/RBAC tasks use `oc adm policy`

---

*Guide compiled from DO280-RHOCP4.18-en-1-20251205 | EX280 Exam Prep | Murugesan Samikkannu*
