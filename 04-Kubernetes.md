# Kubernetes Interview Handbook

> **Target Audience:** 5+ Years Experience
> **Role:** Senior DevOps / Platform Engineer
> **Interview Weightage:** ⭐⭐⭐⭐⭐

---

## Table of Contents

- [1. What is Kubernetes?](#1-what-is-kubernetes)
- [2. Kubernetes Architecture & Mental Models](#2-kubernetes-architecture--mental-models)
- [3. Core Workloads & Controllers](#3-core-workloads--controllers)
- [4. Services & Networking](#4-services--networking)
- [5. Configuration & Storage](#5-configuration--storage)
- [6. Scaling, Updates & Zero-Downtime](#6-scaling-updates--zero-downtime)
- [7. Scheduling & Placement](#7-scheduling--placement)
- [8. Production Security & Senior Deep-Dives](#8-production-security--senior-deep-dives)
- [9. Helm Charts, Operators & CNI Plugins](#9-helm-charts--operators--cni-plugins)
- [10. Production Troubleshooting Scenarios](#10-production-troubleshooting-scenarios)
- [11. kubectl Diagnostic Commands](#11-kubectl-diagnostic-commands)
- [12. Curated Interview Q&A](#12-curated-interview-qa)
- [13. Oracle DevOps Experience Positioning](#13-oracle-devops-experience-positioning)
- [14. 5-Minute Quick Revision Table](#14-5-minute-quick-revision-table)

---

## 1. What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform for deploying, scaling, and managing containerized applications at production scale.

### Why Kubernetes?

| Problem | Kubernetes Solution |
| ------- | ------------------- |
| Manual container management | Automated orchestration via Declarative API |
| No self-healing | Automatic pod restarts via ReplicaSet/Deployment |
| Manual scaling | Auto-scaling via Horizontal Pod Autoscaler (HPA) |
| No load balancing | Built-in Service discovery and kube-proxy |
| Difficult rolling updates | Rolling updates with zero downtime (maxSurge/maxUnavailable) |
| No service discovery | DNS-based service resolution (ClusterDNS) |

### Senior Mental Model: Cattle vs Pets

```text
Pets (VMs)                          Cattle (Containers/Pods)
├── Named individually              ├── Ephemeral, replaceable
├── Hand-fed, manually patched      ├── Managed by controllers
├── Long uptime expected            ├── Auto-healed on failure
├── SSH into for debugging          ├── kubectl debug / logs only
└── Snowflake configurations        └── Immutable infrastructure
```

**Senior mindset:** Treat Kubernetes workloads as cattle — never SSH into a production pod to fix it manually. Fix the manifest, redeploy, and let the controller reconcile.

---

## 2. Kubernetes Architecture & Mental Models

### Cluster Architecture Diagram

```text
                    +---------------------------------------------------+
                    |              CONTROL PLANE                        |
                    |                                                   |
                    |  kube-apiserver  —  Front door, validates REST    |
                    |  kube-scheduler  —  Assigns pods to nodes         |
                    |  kube-cm         —  Maintains desired state       |
                    |  etcd            —  Distributed KV store (source) |
                    +---------------------------------------------------+
                                  |
                                  | (kubectl / API calls)
                                  v
        +-------------------------+-------------------------+
        |                                                     |
  Worker Node 1                                         Worker Node 2
  +------------------+                                +------------------+
  | kubelet          |                                | kubelet          |
  | kube-proxy       |                                | kube-proxy       |
  | containerd/CRI-O |                                | containerd/CRI-O |
  | Pods (containers)|                                | Pods (containers)|
  +------------------+                                +------------------+

etcd is the single source of truth. If etcd is lost and not backed up,
the cluster state is unrecoverable — always back up etcd.
```

### Component Responsibilities

| Component | Role | Senior Responsibility |
| --------- | ---- | --------------------- |
| kube-apiserver | Front door; authenticates, authorizes, validates | Enable audit logging, RBAC, API priority/fairness |
| etcd | Distributed key-value store (cluster state) | Regular etcd snapshots, encryption at rest, quorum (3/5 nodes) |
| kube-scheduler | Assigns pods to nodes based on resources | Taints/tolerations, node affinity, pod topology spread |
| kube-controller-manager | Reconciles desired vs actual state | Monitor controller health, custom controllers |
| kubelet | Node agent; ensures pods run | Node problem detector, kubelet config, node draining |
| kube-proxy | Network rules / service LB | IPVS mode vs iptables, conntrack tuning |
| Container Runtime | Runs containers (containerd, CRI-O) | CRI compliance, image pull security, runtime class |

### Request Flow (Mental Model)

```text
kubectl get pods
    │
    ▼
kube-apiserver (authN/authZ → admission control → etcd read)
    │
    ▼
etcd (consistent read of stored state)
    │
    └──► Response to client

kubectl run nginx (write path)
    │
    ▼
kube-apiserver → validate → write to etcd
    │
    ▼
kube-scheduler → selects node → writes binding to etcd
    │
    ▼
kubelet (on selected node) → pulls image → starts container via CRI
    │
    ▼
kube-proxy → programs iptables/IPVS rules for service
    │
    ▼
Pod running and receiving traffic
```

---

## 3. Core Workloads & Controllers

### Pod

Smallest deployable unit. One or more containers sharing network namespace, storage, and IP.

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- bash
```

**Senior note:** Never create bare Pods in production. Use Deployments, StatefulSets, or DaemonSets so the cluster self-heals.

### ReplicaSet

Maintains a stable set of replica Pods. Ensures that a specified number of pod replicas are running at any given time. Rarely used directly — Deployments manage ReplicaSets.

**Key Purpose:** Provides pod replication and ensures high availability by maintaining the desired number of pod replicas.

| Feature | Description |
| ------- | ----------- |
| Purpose | Maintain stable set of replica Pods |
| Typical Use | Managed by Deployments, not used directly |
| Guarantee | Ensures `desired state` of pod count |
| Replaces | Bare Pods for resilience |

### Deployment

Manages ReplicaSets and provides rolling updates, rollbacks, scaling, and revision history.

```bash
kubectl get deployments
kubectl scale deployment <app> --replicas=5
kubectl rollout status deployment <app>
kubectl rollout undo deployment <app>
kubectl rollout history deployment <app>
```

**Rollout strategy key fields:**
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1      # Max pods unavailable during rollout
    maxSurge: 1            # Max extra pods created above desired
```

### StatefulSet

For stateful applications requiring stable network identities and persistent storage (databases, Kafka, etc.).

**Key Features:**
- Stable unique network identifiers (hostname)
- Stable persistent storage via PVCs
- Ordered deployment and scaling
- Ordered rolling updates
- Pod management policies (OrderedReady, Parallel)

**Use Cases:** Databases (MySQL, PostgreSQL), Kafka, Elasticsearch, any application requiring stable storage and network identity.

### DaemonSet

Runs one Pod on every node (use cases: node-exporter, Fluentd, CNI plugins). Ensures all (or some) nodes run a copy of a particular pod.

**Key Purpose:** Cluster-level services such as monitoring, logging, and network plugins. Useful for running system daemons on all nodes.

| Feature | Description |
| ------- | ----------- |
| Purpose | Run pod on every (or selected) nodes |
| Update Strategy | New pod created before old one is removed |
| Typical Use | Monitoring agents, log collectors, CNI |
| Guarantee | One pod per node (or specified fraction) |

### Job / CronJob

One-off or scheduled batch workloads.

**Job:**
- Runs one or more Pods to completion
- Suitable for batch processing, image processing, database migrations
- Pods are guaranteed to terminate and the Job completes
- Tracks completions and failures

**CronJob:**
- Creates Jobs on a time schedule (similar to cron)
- Suitable for scheduled tasks (backups, report generation, cleanup)
- Supports concurrency policies and starting deadlines

| Type | Purpose | Schedule | Use Case |
| ---- | ------- | -------- | -------- |
| Job | Run-to-completion task | On-demand | Batch processing, database migration |
| CronJob | Scheduled recurring task | Cron-style | Backups, report generation, cleanup |

---

## 4. Services & Networking

### Service Types

| Type | Access Scope | Use Case |
| ---- | ------------ | -------- |
| ClusterIP | Internal cluster only | Default; backend-to-backend communication |
| NodePort | Node IP + static port | Testing, legacy external access |
| LoadBalancer | Cloud LB provisioned | Production external internet-facing traffic |
| ExternalName | Maps to external CNAME | Legacy external service integration |

### Service Selection

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend       # Must match pod labels
  ports:
    - port: 80         # Service port
      targetPort: 8080 # Container port
```

**Key Points:**
- `selector` must match pod labels
- `port` is the service port (cluster-internal)
- `targetPort` is the container port the app listens on
- Services provide stable DNS entry and load balancing

### Ingress (HTTP/HTTPS Layer 7)

Single entry point for external HTTP/HTTPS traffic. Routes based on host/path, handles SSL termination.

```text
Internet → Ingress Controller → Service → Pod
```

**Senior depth:** Ingress Controller (NGINX, Traefik, ALB) is separate from Ingress resource. Configure rate limiting, WAF rules, and custom headers at the ingress layer.

### NetworkPolicy (CoreDNS Rules Example)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: coredns-access
  namespace: kube-system
spec:
  podSelector:
    matchLabels:
      k8s-app: kube-dns
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

**Senior note:** Default deny-all NetworkPolicy then explicitly allow required traffic — zero-trust networking within the cluster.

---

## 5. Configuration & Storage

### ConfigMap vs Secret

| Feature | ConfigMap | Secret |
| ------- | --------- | ------ |
| Purpose | Non-sensitive configuration | Sensitive data (passwords, API keys, certificates) |
| Data Format | Plain text | Base64-encoded (obfuscation, not encryption) |
| Use Case | URLs, feature flags, app config | DB passwords, TLS certs, OAuth tokens |
| Encoding | Not encoded | Base64 encoded by default |
| Security | Anyone with cluster access can read | Requires additional setup for encryption at rest |
| Mounting | Volumes, environment variables | Volumes, environment variables |
| Example | Database connection string | SSL certificate, API token |

**Senior depth:** For production, enable etcd encryption at rest for Secrets. Consider external secret management (Vault, OCI Vault, AWS Secrets Manager) for highly sensitive data.

### Storage

| Resource | Purpose | Key Points |
| -------- | ------- | ---------- |
| PersistentVolume (PV) | Cluster-level storage resource | Persisted beyond pod lifecycle; provisioned by admin |
| PersistentVolumeClaim (PVC) | Pod's request for storage | Requested by user; binds to PV; abstracts storage details |
| StorageClass | Dynamic provisioning | Defines storage types (gp3, standard, SSD); enables dynamic PV creation |
| Volume | Pod-level ephemeral storage | Temporary; tied to pod lifecycle; disappears on pod termination |
| EmptyDir | Temporary per-pod storage | Created when pod assigned to node; deleted when pod removed |

**Senior depth:** For databases, use StatefulSet + PVC + StorageClass with `retain` reclaim policy. Never use emptyDir for production data.

| Storage Type | Use Case | Multi-AZ | Performance |
| ------------ | -------- | -------- | ----------- |
| EBS (Block) | Single EC2, databases | Single AZ | High, low latency |
| EFS (File) | Shared storage across nodes | Multi-AZ | Moderate |
| S3 (Object) | Backups, static files | Region-wide | Variable, eventual consistency |

---

## 6. Scaling, Updates & Zero-Downtime

### Horizontal Pod Autoscaler (HPA)

```bash
kubectl autoscale deployment <app> --min=3 --max=10 --cpu-percent=70
```

Metrics: CPU, memory, custom metrics (Prometheus adapter).

### Rolling Update (Zero Downtime)

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0   # Zero pods unavailable — true zero downtime
    maxSurge: 1
```

### Vertical Pod Autoscaler (VPA)

Adjusts CPU/memory requests automatically. Use with caution — can cause pod restarts.

### Disruption Budgets (PDB)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app
```

Ensures minimum replicas during voluntary disruptions (node drains, cluster upgrades).

---

## 7. Scheduling & Placement

| Feature | Purpose | Senior Use Case |
| ------- | ------- | --------------- |
| Taints & Tolerations | Repel pods from nodes | Dedicated node pools (ingress, monitoring) |
| Node Affinity | Attract pods to nodes | GPU nodes, zone-aware scheduling |
| Pod Anti-Affinity | Spread pods across nodes | HA — avoid same-zone co-location |
| Resource Requests/Limits | QoS class assignment | Guaranteed/Burstable/BestEffort |
| PriorityClass | Preemption | Critical system pods (CoreDNS, metrics-server) |

### QoS Classes

| Class | Requirements | OOM Behavior |
| ----- | ------------ | ------------ |
| Guaranteed | requests == limits for all containers | Last to be killed |
| Burstable | requests < limits | Killed after BestEffort |
| BestEffort | No requests/limits | First to be killed |

**Senior depth:** Production workloads should run as Guaranteed QoS (set requests == limits) to avoid unpredictable OOM kills and node pressure evictions.

---

## 8. Production Security & Senior Deep-Dives

### RBAC (Role-Based Access Control)

### AWS EKS IRSA (IAM Roles for Service Accounts)
- **How IRSA works:** EKS exposes an OIDC issuer URL. An IAM Role trust policy allows `sts:AssumeRoleWithWebIdentity` from a specific Kubernetes `ServiceAccount` (`system:serviceaccount:<ns>:<sa>`).
- When a Pod starts with that `ServiceAccount`, EKS injects a projected OIDC JWT token and `AWS_ROLE_ARN`, allowing the AWS SDK to exchange the JWT with AWS STS for temporary, auto-rotating IAM credentials without static AWS keys.
```text
Role (namespace-scoped)     →  RoleBinding (user/SA → Role)
ClusterRole (cluster-wide)  →  ClusterRoleBinding (user/SA → ClusterRole)
```

Principle of least privilege: service accounts should only have permissions they need. Avoid mounting the default service account token unless required:
```yaml
automountServiceAccountToken: false
```

### Image Security & Distroless Debugging

- Use minimal/distroless base images (no shell, no package manager)
- Run as non-root user (`runAsNonRoot: true`, `runAsUser: 1000`)
- Read-only root filesystem (`readOnlyRootFilesystem: true`)
- Drop all Linux capabilities, add only required ones
- Scan images with Trivy/Snyk/Docker Scout

### kubectl debug (Ephemeral Containers)

For Distroless images without a shell, use `kubectl debug` to attach a debug container:

```bash
kubectl debug <pod-name> -it --image=nicolaka/netshoot --target=<container-name>
kubectl debug node/<node-name> -it --image=ubuntu
```

**Exit codes to know:** 137 (OOM kill, SIGKILL), 143 (SIGTERM graceful shutdown), 127 (command not found), 1 (generic application error).

### BuildKit Secrets (Docker)

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=mysecret cat /run/secrets/mysecret
```
Build-time secrets never land in the final image layer.

---

## 9. Helm Charts, Operators & CNI Plugins

### Helm (Kubernetes Package Manager)

| Concept | Description |
| ------- | ----------- |
| Chart | Collection of YAML templates for an application |
| Release | Installed instance of a chart |
| Values | Configuration overrides (`values.yaml`) |
| Hooks | Pre/post-install jobs (backup, migration) |

**Helm vs Raw YAML:** Helm enables templating, versioning, rollback (`helm rollback`), and reuse across environments. Use Helm for production applications; raw manifests for simple one-off resources.

```bash
helm repo add bitnami https://charts.bitnami.com
helm install nginx bitnami/nginx
helm upgrade --install my-app ./my-chart
helm rollback my-app 1
```

### Kubernetes Operators

An Operator is a custom controller that extends Kubernetes with Custom Resources (CRDs) to manage complex applications (databases, Kafka, Elasticsearch).

```text
Operator Pattern:
Custom Resource (CR) → Operator watches CR → Reconciles → Creates/Updates native K8s resources
```

**Examples:** etcd-operator, Prometheus-Operator, AWS RDS Operator, Kafka Operator (Strimzi).

**Senior depth:** Use Operators when you need day-2 operations (backup, failover, scaling, upgrades) automated. Prefer Helm for simple stateless deployments.

### CNI Plugins (Container Network Interface)

CNI plugins provide pod networking. Common options:

| Plugin | Best For | Key Feature |
| ------ | -------- | ----------- |
| Calico | Enterprise, network policy | Rich NetworkPolicy support, BGP routing |
| Flannel | Simple clusters | Overlay networks, easy setup |
| Cilium | Security, observability | eBPF-based, L4/L7 policy, hubble |
| Amazon VPC CNI | EKS | Native VPC networking, ENI per pod |
| Azure CNI | AKS | Native VNET integration |

**Senior depth:** CNI choice affects NetworkPolicy support, performance, and IP address management. For production with strict security, choose Calico or Cilium.

---

## 10. Production Troubleshooting Scenarios

### Symptom → Root Cause → Diagnostic Commands

| Symptom | Likely Root Cause | Diagnostic Commands |
| ------- | ----------------- | ------------------- |
| CrashLoopBackOff | App crash, bad config, missing secret, probe failure | `kubectl logs <pod>`, `kubectl logs <pod> --previous`, `kubectl describe pod <pod>`, `kubectl exec <pod> -- env` |
| ImagePullBackOff | Wrong image/tag, registry auth, network, imagePullSecrets | `kubectl describe pod <pod>`, `kubectl get events --sort-by=.lastTimestamp`, `kubectl get secret <image-pull-secret>` |
| Pod Pending | Insufficient resources, taints, node selector, PVC binding | `kubectl describe pod <pod>` (events), `kubectl get nodes`, `kubectl top nodes`, `kubectl get pvc` |
| Node NotReady | Kubelet down, disk pressure, network, memory pressure | `kubectl get nodes`, `kubectl describe node <node>`, `ssh <node> systemctl status kubelet`, `ssh <node> df -h` |
| High CPU / OOMKill (exit 137) | Missing limits, memory leak, traffic spike, infinite loop | `kubectl top pods`, `kubectl describe pod <pod>`, `kubectl logs <pod>`, metrics-server |
| Service timeout | Wrong selector, pod not ready, NetworkPolicy, backend down | `kubectl get endpoints <svc>`, `kubectl get svc <svc>`, `kubectl get networkpolicy`, `kubectl describe svc <svc>` |
| DNS resolution failure | CoreDNS down, NetworkPolicy blocking port 53, service not found | `kubectl get pods -n kube-system | grep coredns`, `kubectl logs -n kube-system deployment/coredns`, `kubectl exec <test-pod> -- nslookup kubernetes.default.svc.cluster.local`, `kubectl get networkpolicy -n kube-system` |
| Evicted pod | Node disk/memory pressure, inode exhaustion | `kubectl describe pod <pod>`, `kubectl get events`, `df -h` on node, `df -i` on node |
| Service 503/504 Errors | Backend pods unhealthy, readiness probe failing, upstream timeout | `kubectl describe svc <svc>`, `kubectl get endpoints <svc>`, `kubectl logs <backend-pod>`, `kubectl describe pod <backend-pod>` |
| Ingress 502 Bad Gateway | Backend service down, wrong port, TLS misconfiguration | `kubectl get ingress <ingress>`, `kubectl describe ingress <ingress>`, `kubectl get svc <backend-svc>`, `kubectl logs <ingress-controller-pod>` |
| Certificate Expired | TLS cert expiration, wrong secret reference | `kubectl get secret <tls-secret>`, `kubectl describe secret <tls-secret>`, `openssl x509 -in cert.pem -text -noout` |
| Kubernetes API Server Down | etcd failure, apiserver crash, certificate rotation | `kubectl get componentstatuses`, `systemctl status kube-apiserver`, `journalctl -u kube-apiserver`, `etcdctl endpoint health` |
| kubelet Not Starting | Certificate expiry, disk full, wrong kubeconfig | `systemctl status kubelet`, `journalctl -u kubelet`, `df -h`, `ls -la /var/lib/kubelet/pki/` |

### Specific Troubleshooting Playbooks

#### CrashLoopBackOff

**Symptom:** Pod restarts continuously, status shows CrashLoopBackOff

**Detailed Root Causes:**
- Application exits immediately due to bad configuration (missing env vars, wrong config file path)
- Database or external dependency unreachable (wrong connection string, firewall blocking)
- Missing Secret or ConfigMap referenced in pod spec but not created
- Liveness probe failing repeatedly (wrong path, wrong port, probe too aggressive)
- Container entrypoint script missing or not executable
- Resource limits too restrictive (OOMKilled immediately on start)
- Image entrypoint incompatible with container OS (e.g., glibc vs musl)

**Detailed Debug Steps:**
1. Check current logs: `kubectl logs <pod-name> -c <container-name>`
2. Check previous instance logs (crash reason): `kubectl logs <pod-name> --previous -c <container-name>`
3. Describe pod for events: `kubectl describe pod <pod-name>`
4. Check restart count: `kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[*].restartCount}'`
5. Verify environment variables: `kubectl exec <pod-name> -- env | grep -i DB`
6. Check liveness/readiness probe config: `kubectl get pod <pod-name> -o yaml | grep -A 10 livenessProbe`
7. Verify referenced Secrets/ConfigMaps exist: `kubectl get secret <secret-name>`, `kubectl get configmap <configmap-name>`
8. Check container exit code: `kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[*].state.terminated.exitCode}'`

**Fix/Resolution:**
- Fix application configuration or add missing env vars
- Create missing Secrets/ConfigMaps or fix references
- Adjust liveness probe thresholds (initialDelaySeconds, periodSeconds, failureThreshold)
- Increase resource limits if OOMKilled
- Fix entrypoint script permissions or path

**Prevention:**
- Add startup probes for slow-starting applications
- Use proper resource requests/limits
- Validate ConfigMap/Secret references before deployment
- Add health check endpoints to application

#### ImagePullBackOff

**Symptom:** Pod cannot pull container image, status shows ImagePullBackOff or ErrImagePull

**Detailed Root Causes:**
- Wrong image name or tag (typo, tag doesn't exist in registry)
- Private registry without imagePullSecret configured
- ImagePullSecret missing, expired, or wrong credentials
- Network connectivity issue to container registry
- Registry rate limiting (Docker Hub anonymous pulls)
- Image digest mismatch or image deleted from registry
- Air-gapped environment without proper mirror configured

**Detailed Debug Steps:**
1. Describe pod for pull events: `kubectl describe pod <pod-name>`
2. Check recent events: `kubectl get events --sort-by=.lastTimestamp | grep -i failed`
3. Verify imagePullSecret exists: `kubectl get secret <image-pull-secret> -n <namespace>`
4. Check secret is referenced in pod spec: `kubectl get pod <pod-name> -o jsonpath='{.spec.imagePullSecrets}'`
5. Test registry connectivity from node: `ssh <node> docker pull <image-name>` or `crictl pull <image-name>`
6. Verify image exists in registry: `skopeo inspect docker://<image-name>` or `docker manifest inspect <image-name>`
7. Check kubelet image pull logs: `journalctl -u kubelet | grep -i pull`

**Fix/Resolution:**
- Correct image name/tag in deployment manifest
- Create/update imagePullSecret with valid registry credentials
- Add imagePullSecret to service account for automatic injection
- Fix network connectivity or configure proxy for registry
- Use image digest instead of tag for immutability
- Configure registry mirror or local registry for air-gapped environments

**Prevention:**
- Use image digests (@sha256:...) instead of mutable tags in production
- Automate imagePullSecret rotation before expiration
- Monitor registry rate limits and use authenticated pulls
- Implement image scanning and promotion pipeline

#### DNS Failure (CoreDNS)

**Symptom:** Services cannot resolve each other, DNS lookup failures

**Detailed Root Causes:**
- CoreDNS pods in CrashLoopBackOff or NotReady
- NetworkPolicy blocking UDP/TCP port 53 to CoreDNS
- Wrong cluster domain configuration (not cluster.local)
- Service not existing in the namespace being queried
- DNS cache poisoning or stale cache in application
- CoreDNS resource limits too low under load
- Upstream DNS configuration issues in CoreConfigMap

**Detailed Debug Steps:**
1. Check CoreDNS status: `kubectl get pods -n kube-system | grep coredns`
2. Check CoreDNS logs: `kubectl logs -n kube-system deployment/coredns`
3. Test DNS from test pod: `kubectl exec <test-pod> -- nslookup kubernetes.default.svc.cluster.local`
4. Test external DNS: `kubectl exec <test-pod> -- nslookup google.com`
5. Check CoreDNS service: `kubectl get svc -n kube-system kube-dns`
6. Verify NetworkPolicy: `kubectl get networkpolicy -n kube-system`
7. Check CoreConfigMap: `kubectl get configmap -n kube-system coredns -o yaml`
8. Test from multiple namespaces to isolate scope

**Fix/Resolution:**
- Restart CoreDNS: `kubectl rollout restart deployment/coredns -n kube-system`
- Scale CoreDNS: `kubectl scale deployment/coredns --replicas=3 -n kube-system`
- Update NetworkPolicy to allow DNS traffic (UDP/TCP 53)
- Fix CoreConfigMap upstream servers
- Increase CoreDNS resource limits
- Clear application DNS cache if caching locally

**Prevention:**
- Run CoreDNS with multiple replicas for HA
- Set appropriate resource requests/limits for CoreDNS
- Monitor CoreDNS health and query latency
- Implement network policy that explicitly allows DNS

#### Exit Code 137 (OOMKill)

**Symptom:** Pod terminated with OOMKilled

**Detailed Root Causes:**
- Missing or too low memory limits causing OOMKilled
- Memory leak in application code (gradual memory growth)
- Sudden traffic spike exceeding capacity
- Infinite loop or inefficient algorithm in application
- Sidecar containers consuming excessive resources
- JVM heap not configured correctly for container limits
- No resource requests set (BestEffort QoS, first to be killed)

**Detailed Debug Steps:**
1. Check pod resource usage: `kubectl top pods --sort-by=memory` or `kubectl top pods --sort-by=cpu`
2. Check terminated container reason: `kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'`
3. Describe pod for limits: `kubectl describe pod <pod-name> | grep -A5 Limits`
4. Check application logs for errors: `kubectl logs <pod-name> --previous`
5. Monitor memory trend over time: `kubectl top pods` at multiple intervals
6. Check JVM heap settings if Java app: `kubectl exec <pod-name> -- java -XX:+PrintFlagsFinal -version | grep HeapSize`
7. Review node-level pressure: `kubectl describe node <node-name> | grep -A5 MemoryPressure`

**Fix/Resolution:**
- Set appropriate memory requests and limits (Guaranteed QoS: requests == limits)
- Fix memory leaks in application code
- Implement horizontal pod autoscaling based on CPU/memory
- Configure JVM heap to 80% of container limit
- Add resource quotas to namespace to prevent runaway consumption
- Use vertical pod autoscaler for recommendations

**Prevention:**
- Always set resource requests and limits for production workloads
- Use Guaranteed QoS class for critical applications
- Implement memory and CPU alerts in monitoring
- Conduct load testing to determine appropriate resource values

---

#### Pod Pending

**Symptom:** Pod remains in Pending state for extended period

**Detailed Root Causes:**
- Insufficient CPU or memory on any node (cluster at capacity)
- Taints on nodes without matching tolerations on pod
- Node selector or affinity rules that match no nodes
- PersistentVolumeClaim not bound (no matching PV or storage class issue)
- Node affinity/anti-affinity constraints too restrictive
- PriorityClass preemption blocking lower priority pods
- Volume mounting failure (wrong path, permission issues)

**Detailed Debug Steps:**
1. Check pod events: `kubectl describe pod <pod-name>`
2. View scheduler decisions: `kubectl get events --sort-by=.lastTimestamp | grep -i schedul`
3. Check node capacity: `kubectl top nodes` and `kubectl describe node <node>`
4. Verify node taints: `kubectl get nodes -o jsonpath='{.items[*].spec.taints}'`
5. Check PVC status: `kubectl get pvc <pvc-name>` and `kubectl describe pvc <pvc-name>`
6. Verify node selector/affinity: `kubectl get pod <pod-name> -o yaml | grep -A 20 affinity`
7. Check priority class: `kubectl get priorityclass` and `kubectl get pod <pod-name> -o jsonpath='{.spec.priorityClassName}'`

**Fix/Resolution:**
- Scale up cluster (add nodes) or reduce resource requests
- Add matching tolerations or remove taints
- Adjust node selector/affinity rules to match available nodes
- Create PV or fix StorageClass for dynamic provisioning
- Lower pod priority or remove restrictive anti-affinity rules
- Fix volume mount paths and permissions

**Prevention:**
- Set resource requests/limits appropriately for capacity planning
- Use cluster autoscaler to handle capacity automatically
- Define node pools for different workload types
- Implement pod priority classes for critical workloads

---

#### Node NotReady

**Symptom:** Node shows NotReady status, pods may be evicted

**Detailed Root Causes:**
- kubelet service stopped or crashed on node
- Node disk pressure (disk full or inode exhaustion)
- Node memory pressure or PID pressure
- Network connectivity loss between node and control plane
- kubelet certificate expired
- Container runtime (containerd/CRI-O) not running
- Node hardware failure or cloud provider issue

**Detailed Debug Steps:**
1. Check node status: `kubectl get nodes` and `kubectl describe node <node-name>`
2. Check kubelet service: `ssh <node-name> systemctl status kubelet`
3. View kubelet logs: `ssh <node-name> journalctl -u kubelet -f`
4. Check disk usage: `ssh <node-name> df -h` and `ssh <node-name> df -i`
5. Check container runtime: `ssh <node-name> systemctl status containerd` or `crictl status`
6. Verify kubelet certificate: `ls -la /var/lib/kubelet/pki/` and check expiry
7. Test API server connectivity: `ssh <node-name> curl -k https://<master-ip>:6443/healthz`

**Fix/Resolution:**
- Restart kubelet: `systemctl restart kubelet`
- Free up disk space: remove old logs, images, or expand volume
- Renew kubelet certificates if expired
- Restart container runtime if not running
- Fix network connectivity issues
- Cordon and drain node if hardware failure, then replace

**Prevention:**
- Set up node monitoring with disk/memory alerts
- Enable automatic certificate rotation
- Use cluster autoscaler with healthy node replacement
- Implement node problem detector for early warning

---

#### Service Timeout

**Symptom:** Service requests timing out or returning connection refused

**Detailed Root Causes:**
- Service selector doesn't match any pod labels (no endpoints)
- Pods not ready (readiness probe failing)
- NetworkPolicy blocking traffic to service ports
- Backend application not listening on targetPort
- Service type mismatch (ClusterIP accessed from outside cluster)
- kube-proxy not functioning correctly on node
- Conntrack table full on node

**Detailed Debug Steps:**
1. Check service endpoints: `kubectl get endpoints <svc-name>`
2. Describe service: `kubectl describe svc <svc-name>`
3. Verify pod labels match selector: `kubectl get pods --show-labels` and compare with service selector
4. Check pod readiness: `kubectl get pods` and verify READY column
5. Test direct pod access: `kubectl exec <test-pod> -- curl <pod-ip>:<port>`
6. Check NetworkPolicy: `kubectl get networkpolicy` and `kubectl describe networkpolicy <np-name>`
7. Test from within cluster: `kubectl exec <test-pod> -- curl <svc-name>.<namespace>.svc.cluster.local:<port>`
8. Check kube-proxy: `ssh <node> iptables-save | grep <svc-name>` or `ipvsadm -ln`

**Fix/Resolution:**
- Fix pod labels to match service selector
- Fix readiness probe so pods become ready
- Update NetworkPolicy to allow traffic to service ports
- Ensure application listens on correct targetPort
- Use NodePort/LoadBalancer for external access
- Restart kube-proxy or fix conntrack issues

**Prevention:**
- Use label selectors that are stable and well-documented
- Implement readiness probes for all services
- Test service connectivity after deployment
- Monitor endpoint health and service latency

---

#### Service 503/504 Errors

**Symptom:** Service returns 503 Service Unavailable or 504 Gateway Timeout

**Detailed Root Causes:**
- Backend pods not ready (readiness probe failing)
- No healthy endpoints behind service
- Upstream application timeout (application too slow)
- Ingress controller timeout configuration too low
- Connection pool exhausted on backend
- Circuit breaker tripped in service mesh
- Downstream dependency (database, API) slow or down

**Detailed Debug Steps:**
1. Check service endpoints: `kubectl get endpoints <svc-name>`
2. Check pod readiness: `kubectl get pods -l app=<app-name>`
3. Check backend logs: `kubectl logs <backend-pod-name>`
4. Check ingress controller logs: `kubectl logs -n ingress-nginx deployment/ingress-nginx-controller`
5. Verify readiness probe: `kubectl describe pod <backend-pod-name> | grep -A10 Readiness`
6. Test backend directly: `kubectl exec <test-pod> -- curl -v <pod-ip>:<port>/health`
7. Check response time: `kubectl exec <test-pod> -- curl -w "@curl-format.txt" -o /dev/null -s <svc-url>`
8. Check downstream services: database connectivity, external API calls

**Fix/Resolution:**
- Fix readiness probe configuration
- Scale up backend if under-provisioned
- Optimize slow database queries or application code
- Increase ingress timeout settings
- Implement circuit breakers and retries properly
- Add connection pooling configuration

**Prevention:**
- Implement proper health checks (liveness + readiness)
- Set realistic timeout values based on load testing
- Monitor application response times and error rates
- Use service mesh for advanced traffic management

---

#### Ingress 502 Bad Gateway

**Symptom:** Ingress returns 502 Bad Gateway to clients

**Detailed Root Causes:**
- Backend service down or no endpoints
- Wrong targetPort in service (application not listening there)
- TLS termination mismatch (ingress expects HTTPS, backend HTTP)
- Ingress controller not running or unhealthy
- Wrong host/path routing rules in ingress resource
- SSL certificate mismatch or expired
- Backend pod startup probe failing (not ready yet)

**Detailed Debug Steps:**
1. Check ingress resource: `kubectl get ingress <ingress-name>` and `kubectl describe ingress <ingress-name>`
2. Check ingress controller: `kubectl get pods -n ingress-nginx` and `kubectl logs -n ingress-nginx <controller-pod>`
3. Verify backend service: `kubectl get svc <backend-svc-name>` and `kubectl get endpoints <backend-svc-name>`
4. Test backend directly: `kubectl exec <test-pod> -- curl <pod-ip>:<target-port>`
5. Check TLS configuration: `kubectl get secret <tls-secret-name>` and verify cert validity
6. Review ingress rules: paths, hosts, and backend references
7. Check controller config: ConfigMap for ingress-nginx settings

**Fix/Resolution:**
- Fix ingress routing rules (host, path, backend)
- Correct targetPort in service to match application port
- Ensure TLS termination is consistent (ingress ↔ service ↔ pod)
- Restart or scale ingress controller
- Renew or fix SSL certificates
- Add startup delay or readiness gate for backend pods

**Prevention:**
- Validate ingress YAML before applying
- Use certificate management (cert-manager) for automatic TLS
- Monitor ingress controller health and error rates
- Implement canary deployments for ingress changes

---

#### Certificate Expired

**Symptom:** TLS connection failures, browsers showing certificate warnings

**Detailed Root Causes:**
- TLS certificate reached expiration date
- Secret containing cert not updated before expiration
- cert-manager not configured or failed to renew
- Wrong certificate secret referenced in ingress/load balancer
- Intermediate certificate chain incomplete
- Certificate not valid for the hostname (SAN mismatch)

**Detailed Debug Steps:**
1. Check TLS secret: `kubectl get secret <tls-secret-name> -o yaml`
2. Decode and inspect certificate: `echo <base64-cert> | base64 -d | openssl x509 -text -noout`
3. Check expiration date: `openssl x509 -in cert.pem -text -noout | grep -A1 Validity`
4. Verify certificate matches hostname: `openssl s_client -connect <host>:443 -servername <host>`
5. Check cert-manager status: `kubectl get certificate -A` and `kubectl get certificaterequest -A`
6. Verify secret reference in ingress: `kubectl get ingress <ingress-name> -o yaml | grep -A5 tls`
7. Check cert-manager logs: `kubectl logs -n cert-manager deployment/cert-manager`

**Fix/Resolution:**
- Renew certificate manually or through cert-manager
- Update TLS secret with new certificate
- Configure cert-manager with issuer for automatic renewal
- Verify certificate SANs include all hostnames
- Ensure full certificate chain (leaf + intermediate + root)
- Set up certificate expiration alerts (30, 14, 7 days)

**Prevention:**
- Use cert-manager for automated certificate management
- Set up monitoring alerts for certificate expiry
- Use wildcard certificates or SANs for multiple subdomains
- Implement certificate rotation policies

---

#### Kubernetes API Server Down

**Symptom:** kubectl commands fail, cluster unreachable, deployments cannot be modified

**Detailed Root Causes:**
- etcd cluster failure (loss of quorum)
- kube-apiserver process crashed
- API server certificate expired
- Control plane node down (in self-managed clusters)
- Cloud provider control plane issue (EKS, GKE, AKS)
- Network partition between nodes and control plane
- API server resource exhaustion (CPU/memory)

**Detailed Debug Steps:**
1. Check component status: `kubectl get componentstatuses` (if API server partially working)
2. Check etcd health: `etcdctl endpoint health --cluster` or `kubectl get pod -n kube-system -l component=etcd`
3. Check API server logs: `journalctl -u kube-apiserver` or `kubectl logs -n kube-system <apiserver-pod>`
4. Check control plane node: `systemctl status kube-apiserver` and `systemctl status etcd`
5. Verify etcd quorum: `etcdctl member list -w table`
6. Check API server certificates: `ls -la /etc/kubernetes/pki/` and verify expiry
7. Check cloud provider status page for managed control planes

**Fix/Resolution:**
- Restore etcd from backup if quorum lost
- Restart kube-apiserver: `systemctl restart kube-apiserver`
- Renew expired certificates
- Scale control plane nodes for HA
- Contact cloud provider for managed service issues
- Increase API server resources if exhausted

**Prevention:**
- Run etcd with odd number of members (3, 5, 7) for quorum
- Enable etcd automatic backups and test restore procedures
- Monitor API server latency and error rates
- Use managed Kubernetes (EKS/GKE/AKS) for control plane HA
- Implement certificate rotation and monitoring

---

#### kubelet Not Starting

**Symptom:** Node cannot join cluster, pods not running on node

**Detailed Root Causes:**
- kubelet certificate expired
- Node disk full (cannot write kubelet state)
- Wrong kubelet configuration or kubeconfig
- Container runtime not running (containerd/CRI-O)
- Node IP address changed (cloud instance reboot)
- cgroup driver mismatch (cgroupfs vs systemd)
- kubelet flags incompatible with cluster configuration

**Detailed Debug Steps:**
1. Check kubelet service: `systemctl status kubelet` and `journalctl -u kubelet -f`
2. Check disk space: `df -h` and `df -i`
3. Verify kubelet config: `cat /var/lib/kubelet/config.yaml` or check `--config` flag
4. Check container runtime: `systemctl status containerd` and `crictl version`
5. Verify kubelet certificates: `ls -la /var/lib/kubelet/pki/` and check expiry
6. Check cgroup driver: `docker info | grep Cgroup` or `containerd info | grep cgroup`
7. Verify node IP: `ip addr` and compare with kubelet --node-ip flag

**Fix/Resolution:**
- Renew kubelet certificates or restart kubelet
- Free up disk space on node
- Fix kubelet configuration to match cluster settings
- Restart container runtime
- Set static node IP or update kubelet --node-ip
- Align cgroup driver between kubelet and container runtime

**Prevention:**
- Enable automatic certificate rotation for kubelet
- Monitor node disk and memory with alerts
- Use configuration management for kubelet settings
- Implement node readiness checks in cluster provisioning

---

#### Evicted Pod

**Symptom:** Pod shows Evicted status, terminated by kubelet

**Detailed Root Causes:**
- Node disk pressure (ephemeral storage full)
- Node memory pressure
- Node PID pressure (too many processes)
- Node inode exhaustion
- Image garbage collection failing
- Log rotation not configured, logs filling disk
- Container image layers consuming excessive disk

**Detailed Debug Steps:**
1. Check pod eviction reason: `kubectl describe pod <pod-name>`
2. Check node conditions: `kubectl describe node <node-name>` (look for DiskPressure, MemoryPressure)
3. Check node disk: `ssh <node-name> df -h` and `ssh <node-name> df -i`
4. Check node memory: `ssh <node-name> free -h`
5. Check kubelet eviction thresholds: `ps -ef | grep kubelet | grep eviction`
6. Review large directories: `ssh <node-name> du -sh /var/lib/kubelet/*`
7. Check image garbage collection logs: `journalctl -u kubelet | grep -i gc`

**Fix/Resolution:**
- Free up disk space on node (remove old logs, unused images)
- Expand node disk volume
- Configure log rotation (/etc/logrotate.d/)
- Set image garbage collection thresholds appropriately
- Add ephemeral storage requests/limits to pods
- Implement node auto-replacement for chronic pressure issues

**Prevention:**
- Set ephemeral-storage requests/limits on pods
- Implement log rotation and retention policies
- Monitor node disk and memory pressure with alerts
- Use cluster autoscaler to replace unhealthy nodes

---

## 11. kubectl Diagnostic Commands

| Command | Purpose |
| ------- | ------- |
| `kubectl get pods -o wide` | Pods + node assignment + IP |
| `kubectl get events --sort-by=.lastTimestamp` | Recent cluster events |
| `kubectl describe pod <name>` | Detailed state, events, conditions |
| `kubectl logs <pod> --previous` | Previous container logs (crash) |
| `kubectl exec -it <pod> -- bash` | Debug shell (if image has one) |
| `kubectl debug <pod> -it --image=netshoot` | Ephemeral debug container (Distroless) |
| `kubectl get endpoints <svc>` | Backend pods behind service |
| `kubectl top pods / top nodes` | Resource usage (requires metrics-server) |
| `kubectl rollout status deploy <name>` | Deployment rollout progress |
| `kubectl rollout history deploy <name>` | Revision history |
| `kubectl rollout undo deploy <name>` | Rollback to previous revision |
| `kubectl api-resources` | List all API resources |
| `kubectl auth can-i <verb> <resource>` | RBAC authorization check |
| `kubectl get netpol` | Network policies |
| `kubectl describe node <name>` | Node conditions, capacity, allocatable |

---

## 12. Curated Interview Q&A


**Answer:** Kubernetes follows a Control Plane + Worker Node model. The Control Plane runs kube-apiserver (entry point), kube-scheduler (pod placement), kube-controller-manager (state reconciliation), and etcd (distributed state store). Worker nodes run kubelet (node agent), kube-proxy (networking), and a container runtime. All cluster state lives in etcd — back it up regularly.

### Q2. Deployment vs ReplicaSet?

**Answer:** ReplicaSet only maintains a replica count. Deployment manages ReplicaSets and adds rolling updates, rollbacks, revision history, and scaling. In production, always use Deployments — never bare ReplicaSets or Pods.


**Answer:** Pods are ephemeral — IPs change on recreation. Services provide a stable virtual IP (ClusterIP) and DNS name, load-balancing traffic across healthy pods via label selectors.


**Answer:** ClusterIP = internal only (default). NodePort = exposes on a static port on every node (testing). LoadBalancer = provisions a cloud load balancer (production internet-facing).


**Answer:** Ingress is an API object that manages external HTTP/HTTPS access to services. An Ingress Controller (NGINX, ALB, Traefik) implements the routing. Enables host/path-based routing, SSL termination, and reduces cost vs multiple LoadBalancers.


**Answer:** ConfigMaps store non-sensitive config (URLs, flags). Secrets store sensitive data (passwords, API keys, certs). Secrets are base64-encoded (obfuscation, not encryption) — enable encryption at rest for etcd.

### Q7. Liveness vs Readiness Probe?

**Answer:** Liveness probe detects a dead container → Kubelet restarts it. Readiness probe detects a pod not ready to serve traffic → removed from Service endpoints. Use both: readiness for traffic routing, liveness for self-healing.

### Q8. What is HPA?

**Answer:** Horizontal Pod Autoscaler automatically adjusts replica count based on CPU/memory/custom metrics. Configure min/max replicas and target utilization.

### Q9. How do you achieve zero-downtime deployments?

**Answer:** Use Deployments with RollingUpdate strategy (maxUnavailable: 0), multiple replicas, readiness probes, and verify rollout status before considering deployment complete. Pair with PodDisruptionBudgets.

### Q10. How do you troubleshoot CrashLoopBackOff?

**Answer:** Check `kubectl logs <pod>` and `--previous` for crash reason. `kubectl describe pod` for events (config errors, missing secrets, OOM). Verify env vars, image entrypoint, and resource limits. For Distroless images, use `kubectl debug`.


**Answer:** NetworkPolicies are Layer 3/4 firewall rules for pods. Default allow-all; apply default-deny then explicitly allow required ingress/egress. Example: CoreDNS allows UDP/TCP port 53 from all namespaces.


**Answer:** etcd is the distributed key-value store — the single source of truth for all cluster state. Loss of etcd without backup means cluster unrecoverable. Run 3/5-node quorum, enable encryption at rest, schedule regular snapshots.

### Q13. How do you secure a Kubernetes cluster?

**Answer:** RBAC with least privilege, NetworkPolicies for micro-segmentation, image scanning (Trivy), read-only root filesystems, non-root users, secrets management (external secrets/OCI Vault), etcd encryption, audit logging, and PodSecurityPolicy/PSA.

### Q14. What is an Operator?

**Answer:** An Operator is a custom controller that watches Custom Resources (CRDs) and automates day-2 operations for complex applications (databases, Kafka, Elasticsearch) — backup, failover, scaling, upgrades.

### Q15. CNI plugin choice — what matters?

**Answer:** CNI provides pod networking. Choose based on NetworkPolicy needs (Calico/Cilium), performance (Cilium eBPF), cloud integration (VPC CNI for EKS), and operational simplicity. Affects IPAM, overlay vs routing, and policy enforcement.

---

## 13. Oracle DevOps Experience Positioning

**Interview Answer:**

At Oracle, we managed Kubernetes clusters running mission-critical microservices. Deployments were delivered through GitLab CI/CD pipelines that built, scanned (Fortify, Black Duck, OWASP ZAP), and pushed Docker images to a registry before Helm-based deployment to K8s. We used Deployments with rolling updates and readiness probes for zero-downtime releases, Services for stable internal networking, Ingress for external HTTP/HTTPS traffic, ConfigMaps and Secrets for configuration, and HPA for autoscaling based on CPU/memory. CoreDNS handled service discovery, and NetworkPolicies enforced zero-trust segmentation between namespaces. Monitoring was via Prometheus/Grafana with Alertmanager for on-call paging.

**STAR Example (ADB Ingestion Special-Character RCA):**

- **Situation:** Production Oracle Autonomous Database (ADB) onboarding began failing for specific customer records.
- **Task:** Identify root cause and restore onboarding without data loss.
- **Action:** Investigation showed records containing special characters were causing ingestion parsing failures. We reviewed application logs, identified the parsing issue, implemented input validation and sanitization, validated successful onboarding, and introduced schema validation to prevent recurrence.
- **Result:** Onboarding success rate restored to 100%; no recurrence after deploying input validation. This is a strong STAR-format RCA example directly aligned with production experience.

---

## 14. 5-Minute Quick Revision Table

| Topic | Key Point |
| ----- | --------- |
| Pod | Smallest deployable unit; never use bare pods in prod |
| ReplicaSet | Maintains desired pod count; managed by Deployments |
| Deployment | Manages ReplicaSets; rolling updates & rollbacks |
| StatefulSet | Stable network ID + persistent storage for DBs |
| DaemonSet | One pod per node; monitoring/logging agents |
| Job | Run-to-completion batch task |
| CronJob | Scheduled recurring job |
| Service | Stable ClusterIP + DNS for pods |
| Ingress | HTTP/HTTPS entry point; SSL termination |
| ConfigMap | Non-sensitive configuration (URLs, flags) |
| Secret | Sensitive data (base64-encoded); enable etcd encryption |
| RBAC | Role/ClusterRole + Binding; least privilege |
| NetworkPolicy | Pod firewall; default-deny then allow |
| HPA | Auto-scale replicas on CPU/memory |
| VPA | Auto-adjust CPU/memory requests |
| PDB | Min replicas during disruptions |
| QoS | Guaranteed = requests==limits (production) |
| CNI | Pod networking (Calico, Cilium, VPC CNI) |
| Helm | Package manager; charts, releases, rollbacks |
| Operator | Custom controller for CRDs; day-2 automation |
| etcd | Cluster state store; backup + encrypt |
| kubectl debug | Ephemeral container for Distroless debugging |
| Exit 137 | OOMKill; set requests==limits |
| Exit 143 | SIGTERM graceful shutdown |

| Docker Init | Initialize Docker working directory |
| docker build | Build Docker image from Dockerfile |
| docker run | Run Docker container |
| docker volume create | Create named volume |
| docker network create | Create custom network |
| docker-compose up | Start multi-container application |

| Docker | Containerization Platform |
| docker init | Initialize Docker working directory |
| docker build | Build Docker image from Dockerfile |
| docker run | Run Docker container |
| docker volume | Manage persistent storage |
| docker network | Configure container networking |
| docker-compose | Multi-container application |

| Topic | Key Point |
| ----- | --------- |
| Docker | Containerization Platform |
| Dockerfile | Read-only Blueprint |
| Container | Running Instance of Image |
| Layer | Read-only Filesystem Layer |
| Writable Layer | Stores Runtime Changes |
| Copy-on-Write | Copies Files Only When Modified |
| OverlayFS | Merges Layers into One View |
| Bridge | Default Network |
| Volume | Persistent Storage |
| Compose | Multi-container |
| Multi-stage | Smaller Images |
| Docker Init | Initialize Docker environment |
| Docker Build | Build Docker image |
| Docker Run | Run Docker container |
| Docker Volume | Persistent Storage |
| Docker Network | Container networking |
| Docker Compose | Multi-container |

