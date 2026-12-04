# Helm Interview Handbook

> **Target Audience:** 3–7 Years Experience
> **Role:** DevOps Engineer / Platform Engineer / SRE
> **Interview Weightage:** ⭐⭐⭐⭐⭐

---

## Table of Contents

- [1. What is Helm?](#1-what-is-helm)
- [2. Chart Structure](#2-chart-structure)
- [3. Key Concepts](#3-key-concepts)
- [4. Working with Charts](#4-working-with-charts)
- [5. Helm Commands](#5-helm-commands)
- [6. Templating & Values](#6-templating--values)
- [7. Chart Repositories](#7-chart-repositories)
- [8. Helm vs Kustomize](#8-helm-vs-kustomize)
- [9. Best Practices](#9-best-practices)
- [10. Common Interview Questions](#10-common-interview-questions)
- [11. Oracle DevOps Positioning](#11-oracle-devops-positioning)
- [12. 5-Minute Quick Revision Table](#12-5-minute-quick-revision-table)

---

## 1. What is Helm?

Helm is the package manager for Kubernetes, making it easy to find, share, and install Kubernetes applications. It uses Charts, which are pre-configured Kubernetes resources, and Releases, which are running instances of a Chart.

### Key Features

| Feature | Description |
| ------- | ----------- |
| Chart | Collection of Kubernetes YAML manifests |
| Release | Installed instance of a chart |
| Repository | Location where charts are stored |
| Template | Go template-based YAML generation |
| Versioning | Track releases and rollbacks |
| Hooks | Pre/post-install lifecycle events |

### Helm Architecture

```text
Client                Server (Tiller - deprecated in v3)
  │                     │
  ├─ helm command       │
  ├─ templates          │
  └─ plugins            │
                      │
  ├─ provision          │
  ├─ release storage    │
  └─ content trust      │
```

### Use Cases

| Use Case | Description |
| -------- | ----------- |
| Application Deployment | Deploy microservices to K8s |
| Environment Promotion | Dev → QA → Production |
| Template Rendering | Dynamic config with values |
| Application Lifecycle | Install, upgrade, rollback |
| Packaging Software | Share K8s apps easily |
| Multi-Environment | Same chart, different values |

### Helm Release Lifecycle

```text
Development → Testing → Staging → Production
     ↑                                           |
     ────────────────────── rollback ──────────|
```

## 2. Chart Structure

### Chart Directory Layout

```text
my-chart/
  Chart.yaml    # Chart metadata
  values.yaml   # Default values
  .helmignore   # Files to ignore
  charts/       # Dependency charts
  templates/    # Kubernetes manifests
    hpa.yaml
    deployment.yaml
    service.yaml
  namespace.yaml
```

### Chart.yaml Metadata

```yaml
apiVersion: v2
name: my-chart
description: A Helm chart for Kubernetes
type: application
version: 0.1.0  # Chart version
appVersion: "1.0"  # Application version
```

### Default Values (values.yaml)

```yaml
replicaCount: 1

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "latest"

service:
  type: ClusterIP
  port: 80

resources: {}
  # We typically recommend not to specify default resource requests and limits
  # to allow the VPA or HPA to automatically determine the right values.

nodeSelector: {}

tolerations: []

affinity: {}
```

### Templates Directory

```text
templates/ contains:
  _helpers.tpl  # Helper functions
  deployment.yaml  # Pod/Deployment definition
  service.yaml  # Service definition
  hpa.yaml  # Horizontal Pod Autoscaler
  network-policy.yaml  # Network policy
```

## 3. Key Concepts

### Chart

A Chart is a collection of files that describe a related set of Kubernetes resources. A chart:
- Describes the package application with its default configuration
- Can be versioned and shared via repositories
- Contains templates rendered with Go templates using values from `values.yaml`

### Release

A Release is an instance of a Chart running in a Kubernetes cluster. Multiple releases can be created from the same chart, each with its own:
- Release name
- Namespace
- Configuration overrides (values.yaml)
- Revision history

### Repository

A Repository is an HTTP server hosting Helm charts. Charts can be:
- Public (Artifact Hub, Docker Hub, GitHub)
- Private (internal registry, Nexus, S3 with helm plugin)

### Versioning

| Component | Version Type |
| --------- | ------------ |
| Chart | ` Chart.yaml: version` (incremented on significant changes) |
| App | ` values.yaml: appVersion` (application's own version) |
| Release | Managed by Helm (v1, v2, v3, etc.) |

### Hooks

```yaml
hooks:
  - name: pre-install
    chart: bitnami/kubectl
    args:
      - "--help"
  - name: post-upgrade
    chart: bitnami/kubectl
```

### Notes

Special Kubernetes resources rendered as a single manifest:
```yaml
{{- range .Files }} 
{{ . }} 
{{- end }}
```

## 4. Working with Charts

### Installing a Chart

```bash
# Install from a repository
helm install my-release bitnami/nginx

# Install with custom values
helm install my-release bitnami/nginx -f my-values.yaml

# Install with override flags
helm install my-release bitnami/nginx --set replicaCount=3 --set image.tag=v1.16
```

### Upgrading a Release

```bash
# Upgrade with new values
helm upgrade my-release bitnami/nginx -f new-values.yaml

# Upgrade with flag overrides
helm upgrade my-release bitnami/nginx --set image.tag=v1.18

# Check rollout status
helm status my-release
```

### Rolling Back

```bash
# List release history
helm history my-release

# Rollback to previous revision
helm rollback my-release 1

# Rollback to specific revision
helm rollback my-release 3
```

### Uninstalling

```bash
# Uninstall a release
helm uninstall my-release

# Check status after uninstall
helm status my-release  # Will show UNKNOWN
```

### Dry Run (Preview)

```bash
# Render templates without installing
helm install --dry-run --debug my-release bitnami/nginx

# Or just template output
helm template my-release bitnami/nginx
```

## 5. Helm Commands

### Search & Repo

```bash
# Search charts
helm search repo nginx

# Search local chart
helm search local nginx

# Add repository
helm repo add bitnami https://charts.bitnami.com

# Update repositories
helm repo update

# List repositories
helm repo list
```

### Chart Management

```bash
# Lint a chart
helm lint my-chart

# Package a chart
helm package my-chart

# Index a repository
helm repo index ./
```

### Release Management

```bash
# Install
helm install my-release ./my-chart

# Install with name
helm install my-release-name ./my-chart

# Upgrade
helm upgrade my-release ./my-chart

# Rollback
helm rollback my-release 1

# Uninstall
helm uninstall my-release

# Status
helm status my-release

# Test
helm test my-release
```

### Debug

```bash
# Debug release
helm get notes my-release

# Get hooks
helm get hook my-release

# Get manifest
helm get manifest my-release

# Get values
helm get values my-release

# All info
helm get my-release
```

## 6. Templating & Values

### Go Template Basics

```yaml
# Basic template
replicaCount: {{ .Values.replicaCount }}

# Conditional
{{- if .Values.enabled }}
type: LoadBalancer
{{- end }}

# Function calls
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"

# String functions
fullname: {{ include "fullname" . }}

# Default values
replicaCount: {{ .Get "replicaCount" "1" }}
```

### Helper Functions

```yaml
# _helpers.tpl
{{- define "fullname" -}}
{{- .Chart.Name -}}-{{ .Release.Name -}}
{{- end -}}
```

### Passing Values

```bash
# From command line
helm install my-release bitnami/nginx \
  --set replicaCount=3 \
  --set image.repository=nginx \
  --set image.tag=stable

# From values file
helm install my-release bitnami/nginx -f values.yaml

# Environment variables
helm install my-release bitnami/nginx --set env.MY_VAR=value
```

### Common Template Patterns

```yaml
# Resource limits
resources:
  limits:
    cpu: "{{ .Values.resources.limit_cpu }}"
    memory: "{{ .Values.resources.limit_memory }}"
  requests:
    cpu: "{{ .Values.resources.request_cpu }}"
    memory: "{{ .Values.resources.request_memory }}"

# Pod annotations
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "9100"

# Node affinity
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: beta.kubernetes.io/os
              operator: In
              values:
                - linux
```

## 7. Chart Repositories

### Adding & Managing Repos

```bash
# Add a repository
helm repo add bitnami https://charts.bitnami.com/bitnami

# Add with custom URL
helm repo add my-repo http://my-registry:8080/charts

# List all repositories
helm repo list

# Update repositories
helm repo update

# Remove a repository
helm repo remove bitnami
```

### Artifact Hub

- Centralized Helm chart discovery
- https://artifacthub.io
- Provides metadata: stars, versions, dependencies
- Supports public and private charts
- Integration with GitHub Actions

### Private Repositories

| Option | Description |
| ------ | ----------- |
| **ChartMuseum** | Open-source HTTP server for Helm charts |
| **Harbor** | Enterprise registry with Helm support |
| **GitHub Packages** | Store charts in GitHub Packages |
| **S3/MinIO** | Host charts in object storage with helm plugin |

### Repository Configuration

```yaml
# ~/.helm/repositories.yaml (auto-generated)
repos:
  bitnami: https://charts.bitnami.com/bitnami
  jetstack: https://charts.jetstack.io
```

## 8. Helm vs Kustomize

| Aspect | Helm | Kustomize |
| ------ | ---- | --------- |
| **Type** | Package manager | K8s resource customization |
| **Templates** | Go templates (complex logic) | Plain YAML + strategic merge |
| **Dependencies** | Built-in chart dependencies | Built-in K8s features |
| **Versions** | Versioned releases | No built-in versioning |
| **Lifecycle** | Install, upgrade, rollback | Apply, replace, delete |
| **Reusability** | Charts (shareable) | Overlays (project-specific) |
| **Environment** | Different values per env | Different overlays per env |
| **Learning Curve** | Moderate (templates) | Low (YAML only) |

### When to Use Which

| Use Case | Recommendation |
| -------- | ------------- |
| Deploying complex apps | Helm (charts, deps, hooks) |
| Simple K8s config tweaks | Kustomize (no template engine) |
| Multi-environment deployments | Helm (values.yaml per env) |
| Infrastructure as Code | Terraform + Kustomize/Helm |
| Team familiarity | Use the team's preferred tool |

### Hybrid Approach

Many teams use both:
- **Helm** for application deployment
- **Kustomize** for cluster-level configuration
- **Terraform** for infrastructure provisioning

## 9. Best Practices

### Chart Development

| Practice | Recommendation |
| -------- | ------------- |
| **Use subcharts/deps** | For reusable components |
| **Pin dependency versions** | In `requirements.yaml` |
| **Use .helmignore** | Exclude tests, docs, large files |
| **Semantic versioning** | Chart versioning per semver |
| **Test hooks** | Include test manifest |

### Values Design

| Practice | Recommendation |
| -------- | ------------- |
| **Flatten structure** | Avoid deep nesting when possible |
| **Use defaults** | Provide sensible defaults in values.yaml |
| **Document values** | Comments in values.yaml |
| **Validate inputs** | Use schema validation |
| **Environment-specific** | Separate values files per env |

### Security

| Practice | Recommendation |
| -------- | ------------- |
| **Use `--dry-run`** | Preview before deploying |
| **Scan charts** | Trivy, Grype on chart packages |
| **Restrict resources** | Set CPU/memory limits |
| **Use RBAC** | Limit who can install charts |
| **Image tags** | Use immutable tags (not `latest`) |

### CI/CD Integration

```bash
# CI pipeline example
helm lint chart/
helm package chart/
helm repo index ./
# Deploy to dev
helm upgrade dev ./chart --install --set env=dev
# Deploy to staging
helm upgrade staging ./chart --install --set env=staging
# Deploy to production
helm upgrade prod ./chart --install --set env=prod
```

### Common Anti-Patterns

- ❌ Using `latest` image tags
- ❌ Hardcoding credentials in values
- ❌ Missing `helm lint` in CI
- ❌ No rollback strategy
- ❌ Large charts doing too much
- ❌ Missing tests/hooks

## 10. Common Interview Questions

### Q1. What is Helm and why is it used?

**Answer:** Helm is the package manager for Kubernetes, simplifying the deployment and management of Kubernetes applications. It uses Charts (pre-configured K8s resources) and Releases (running instances) to package, configure, and deploy applications. Helm enables versioning, rollbacks, and environment-specific configuration through values.

### Q2. Explain the difference between Chart and Release.

**Answer:** A Chart is the package/templates/source code describing K8s resources with default values. A Release is a specific instance of a Chart running in a cluster with its own release name, namespace, and overridden values. Multiple releases can be created from one chart.

### Q3. How does Helm templating work?

**Answer:** Helm uses Go templates to render K8s manifests. Templates contain template actions (double curly braces `{{ }}`) that can access `.Release`, `.Chart`, `.Values`, and `.Files` objects. Helper functions and partials (defined in `_helpers.tpl`) enable code reuse. Values from `values.yaml` are injected during template rendering.

### Q4. What are Helm Hooks and when would you use them?

**Answer:** Hooks are special Kubernetes resources that run at specific times in the Chart lifecycle (pre-install, post-install, pre-upgrade, post-upgrade, pre-delete, post-delete). Common uses: running backups before upgrade, sending notifications after deploy, database migration before delete.

### Q5. How do you manage chart dependencies?

**Answer:** Dependencies are managed via `Chart.yaml` `dependencies` field or `helm dependency build`/`helm dependency update`. Charts are versioned and pinned to specific versions. Dependencies are stored in the `charts/` directory and can be from public repos or private registries.

### Q5. (Re-asked with correct numbering) Explain `helm install --dry-run`.

**Answer:** `--dry-run` renders the templates without actually installing the release. Combined with `--debug`, it shows the rendered manifest. This allows users to preview what will be deployed before committing, essential for reviewing resource changes.

### Q6. What is Artifact Hub and why is it useful?

**Answer:** Artifact Hub (artifacthub.io) is a centralized website for discovering, publishing, and managing Kubernetes charts. It provides chart metadata (stars, version history, dependencies), security scanning, and integrates with GitHub Actions. It's the go-to place for finding community and official charts.

### Q7. How do you perform a rolling update with Helm?

**Answer:** Helm itself doesn't manage rolling updates - that's handled by the native K8s Deployment controller. Helm releases the updated Chart, and the Deployment's rollout strategy (maxSurge/maxUnavailable) controls the update process. Use `helm upgrade` to trigger a new release with updated image/tags.

### Q8. What are some Helm best practices?

**Answer:** Use semantic versioning for charts, pin dependency versions, use `.helmignore`, provide default values, implement hooks for lifecycle events, use `--dry-run`/`--debug` before deploying, scan images for vulnerabilities, avoid `latest` tags, and structure values for environment-specific overrides.

### Q9. How do you rollback a Helm release?

**Answer:** Use `helm history <release>` to view revision history, then `helm rollback <release> <revision>` to restore a previous release state. Helm automatically preserves the release's manifest and values, allowing recovery from failed deployments.

### Q10. What is the difference between `helm upgrade` and `helm install --upgrade`?

**Answer:** `helm upgrade` updates an existing release, while `helm install --upgrade` behaves like upgrade if the release already exists, or installs if it doesn't. This provides a idempotent way to ensure a release is at the desired state without checking existence first.

---

## 11. Oracle DevOps Positioning

**Interview Answer:**

At Oracle, I leveraged Helm for packaging and deploying Kubernetes applications across multiple environments. We used Helm charts to standardize microservice deployments, enabling consistent releases from development through production. With Artifact Hub, we centralized our internal charts, and implemented CI/CD pipelines that automated chart testing, scanning, and deployment. Helm's release history and rollback capabilities provided safety for production deployments, while value overrides allowed environment-specific configuration without maintaining separate charts.

**STAR Example (Helm-Based Migration to Kubernetes):**

- **Situation:** Oracle was migrating on-premises Java applications to Kubernetes, requiring consistent deployment patterns across clusters. Previous manual manifest deployment caused configuration drift and inconsistent releases.
- **Task:** Design a packaging strategy to containerize and deploy applications using Kubernetes with consistent, repeatable releases across dev, test, and production environments.
- **Action:** I created reusable Helm charts for each application, incorporating templates for Deployments, Services, ConfigMaps, and Secrets. Implemented chart dependencies for shared components (sidecars, observability agents). Set up Artifact Hub as our internal chart repository. Configured GitLab CI/CD pipelines that built Docker images, scanned for vulnerabilities, and promoted Helm chart releases through environments. Used `helm upgrade --install` with value files for environment-specific configuration. Leveraged Helm's built-in rollback for one failed deployment, restoring service within minutes.
- **Result:** Reduced deployment time from 45 minutes to 8 minutes. Achieved 100% configuration consistency across environments. Team could deploy new application versions on demand with confidence, and rollback times decreased from hours to minutes.

---

## 12. 5-Minute Quick Revision Table

| Topic | Key Point |
| ----- | --------- |
| Helm | Package manager for Kubernetes |
| Chart | Collection of K8s YAML manifests |
| Release | Installed instance of a chart |
| Repository | Location where charts are stored |
| Templating | Go templates with values |
| Versioning | Chart version + app version |
| Hooks | Pre/post lifecycle events |
| Artifact Hub | Chart discovery repository |
| dry-run | Preview before deploying |
| rollback | Restore previous release |

| helm install | Install a release |
| helm upgrade | Update a release |
| helm rollback | Restore previous revision |
| helm uninstall | Remove a release |
| helm ls | List releases |
| helm get values | Get release values |
| helm lint | Validate chart |
| helm dependency | Manage chart deps |
| Chart.yaml | Chart metadata |
| values.yaml | Default configuration |

| Go Templates | Double braces `{{ }}` |
| .Values | User-provided configuration |
| .Chart | Chart metadata |
| .Release | Release information |
| Helper functions | Partials in `_helpers.tpl` |
| Dependency | `requirements.yaml` + `helm dep` |
| Subchart | Reusable chart package |
| Values override | `--set` or `-f` flag |
| Repository | `helm repo add` + `update` |

| Helm | Package Manager for K8s |
| Chart | K8s YAML Manifests |
| Release | Running Chart Instance |
| Dependency | Reusable Chart Parts |
| Repository | Chart Storage Location |
| Template | Go Template Syntax |
| Versioning | Semantic Versioning |
| Hooks | Lifecycle Events |
| Artifact Hub | Chart Discovery |
| dry-run | Safe Preview |
| rollback | Release Recovery |

---
