# Template Directory

Mustache templates for generating Kubernetes manifests via the Camel CDC consumer.

## Overview

When a form request is submitted, the Camel consumer renders these templates and pushes the results to Gitea repositories.

## Critical Path Constraints

> **WARNING:** The following directory names are **HARDCODED** in Java renderers and **MUST NOT** be renamed.

| Directory | Hardcoded In | Purpose |
|-----------|--------------|---------|
| `infra/` | `InfraTemplateRenderer.java` | Template INPUT subdirectory |
| `{formId}/` | `ClusterTemplateRenderer.java` | Template INPUT subdirectory |
| `base/` | `ClusterTemplateRenderer.java` | Cluster template subdirectory |

### Template Discovery Mechanism

**Infra Templates** (`InfraTemplateRenderer.java`):
```java
Path infraTemplatePath = Path.of(effectiveTemplatePath, "infra");
// Walks directory with max depth 2
// Expects: {basePath}/infra/{category}/*.yaml.mustache
```

**Cluster Templates** (`ClusterTemplateRenderer.java`):
```java
Path baseTemplatePath = Path.of(effectiveTemplatePath, formId, "base");
Path kustomizationTemplate = Path.of(effectiveTemplatePath, formId, "kustomization.yaml.mustache");
// Lists files in base/ (single level, not recursive)
```

## Directory Structure

```
templates/
├── README.md
├── infra/                            # NAME IS HARDCODED - DO NOT RENAME
│   ├── argocd/
│   │   ├── applicationset.yaml.mustache
│   │   └── appproject.yaml.mustache
│   └── rhacm/
│       ├── binding.yaml.mustache
│       └── managedclusterset.yaml.mustache
├── cluster-request/                  # {formId} directory
│   ├── kustomization.yaml.mustache
│   └── base/                         # NAME IS HARDCODED - DO NOT RENAME
│       ├── etcd-encryption-secret.yaml.mustache
│       ├── hostedcluster.yaml.mustache
│       ├── namespace.yaml.mustache
│       └── nodepool.yaml.mustache
└── vm-request/
    └── .keep
```

## Template Categories

### Infra Templates (`infra/`)

Per-organization infrastructure resources pushed to `gdfkube-infra`:

| Template | Output Path | Purpose |
|----------|-------------|---------|
| `argocd/appproject.yaml.mustache` | `argocd/orgs/{org}/appproject.yaml` | Scopes permissions for org |
| `argocd/applicationset.yaml.mustache` | `argocd/orgs/{org}/applicationset.yaml` | Discovers clusters in org repo |
| `rhacm/managedclusterset.yaml.mustache` | `rhacm/orgs/{org}/managedclusterset.yaml` | Groups org's clusters |
| `rhacm/binding.yaml.mustache` | `rhacm/orgs/{org}/binding.yaml` | Projects cluster set to org namespace |

**Variable:** `{{org}}` - Organization identifier

### Cluster Templates (`{formId}/`)

Per-cluster HyperShift resources pushed to `gdfkube-{org}/clusters/{clusterName}/`:

| Template | Purpose |
|----------|---------|
| `namespace.yaml.mustache` | Org-level namespace (`hc-{org}`) |
| `hostedcluster.yaml.mustache` | HyperShift HostedCluster CRD |
| `nodepool.yaml.mustache` | HyperShift NodePool CRD |
| `etcd-encryption-secret.yaml.mustache` | ETCD encryption key |
| `kustomization.yaml.mustache` | Kustomize manifest |

**Variables (from CDC event body):**
- `{{body.vars.clusterName}}` - Cluster name identifier
- `{{body.meta.requesterGroupName}}` - Organization identifier

## Namespace Pattern

**Pattern:** `hc-{org}` (org-level, shared by all clusters in the organization)

Example: Organization `educ` with clusters `moodle` and `canvas`:
- Namespace: `hc-educ` (single namespace)
- HostedCluster names: `moodle`, `canvas` (within same namespace)

This pattern enables:
- Single ManagedClusterSetBinding per organization
- Multiple clusters share the namespace, identified by resource name

## Hardcoded Values

For testing purposes, most values are hardcoded:

| Value | Default |
|-------|---------|
| Gitea URL | `http://gitea:3000/gdfkube/` |
| Base domain | `example.com` |
| Cluster CIDR | `10.132.0.0/14` |
| Service CIDR | `172.31.0.0/16` |
| Node cores | `2` |
| Node memory | `8Gi` |
| Node replicas | `2` |
| Root volume | `32Gi` |

## Mustache Syntax

### Basic Substitution

```yaml
name: {{body.vars.clusterName}}
namespace: hc-{{body.meta.requesterGroupName}}
```

### ArgoCD Go Template Escaping

ArgoCD templates use `<% %>` Mustache delimiters to avoid conflicts with ArgoCD's `{{ }}` templating:

```yaml
{{=<% %>=}}
name: clusters-<%org%>
path: '{{.path.path}}'
namespace: hc-<%org%>
<%={{ }}=%>
```

- `<%...%>` = Mustache variables (processed by Camel at render time)
- `{{...}}` = ArgoCD Go templates (passed through, processed by ArgoCD at sync time)

## Standard Labels

All resources include platform labels:

```yaml
labels:
  gdfkube.io/managed: "true"
  gdfkube.io/organization: "{{body.meta.requesterGroupName}}"
  gdfkube.io/cluster: "{{body.vars.clusterName}}"
  gdfkube.io/form-type: "cluster-request"
```

These labels enable:
- RHACM ManagedClusterSet membership via label selectors
- ArgoCD ApplicationSet discovery
- Resource ownership tracking

## Testing

To test template rendering manually:

```bash
# Render a template with test values
echo '{"body":{"vars":{"clusterName":"test-cluster"},"meta":{"requesterGroupName":"educ"}}}' | \
  mustache - templates/cluster-request/base/namespace.yaml.mustache
```
