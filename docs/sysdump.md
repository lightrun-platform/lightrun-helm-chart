# Collect a Sysdump for Lightrun Support

When you open a support ticket for a self-hosted Lightrun server on Kubernetes, Lightrun support may ask you for a **sysdump**. A sysdump is a single zip file with the logs, Kubernetes resources and configuration of your Lightrun installation. It gives support the full picture of your deployment in one step, instead of back-and-forth requests for individual logs or `kubectl` output.

You collect it with the `lightrun-diagnostics` command-line tool. It runs on your machine and reads from the cluster with your existing `kubectl` access.

> [!IMPORTANT]
> Passwords, tokens, license keys and other secrets are redacted before anything is written to the sysdump. Secret values are never collected, only the names and types of Secrets.

## What the sysdump contains

- Logs of all Lightrun pods and their init containers, including pods that are crashing or restarting.
- A summary of pods that are not ready, crashing or restarted, and the events in the Lightrun namespace.
- The Kubernetes resources of the installation: Deployments, StatefulSets, Jobs, CronJobs, Services, Endpoints, Ingresses, NetworkPolicies, ConfigMaps, PersistentVolumeClaims, HorizontalPodAutoscalers and PodDisruptionBudgets.
- The Helm release values and metadata (redacted).
- With the optional cluster-wide permissions: nodes, namespaces, IngressClasses, PersistentVolumes, StorageClasses, API server metrics, and the Gateway API, ArgoCD and Flux resources that route to or deploy Lightrun.
- The Kubernetes version, the tool version, and a log of the collection itself.

## Requirements

- `kubectl` access to the cluster Lightrun runs in. The tool uses your current kubeconfig context, the same as `kubectl`.
- Read permissions in the Lightrun namespace. See [Required permissions](#required-permissions).

## 1. Install the tool

**macOS / Linux:**

```bash
curl -fsSL https://artifacts.lightrun.com/lightrun-diagnostics/install.sh | sh
```

The tool is installed in `/usr/local/bin`, and the installer uses `sudo` only when that directory isn't writable. To install without `sudo`, into a directory you own, use `--dir`:

```bash
curl -fsSL https://artifacts.lightrun.com/lightrun-diagnostics/install.sh | sh -s -- --dir "$HOME/.local/bin"
```

**Windows (PowerShell):**

```powershell
irm https://artifacts.lightrun.com/lightrun-diagnostics/install.ps1 | iex
```

The tool is installed in `%LOCALAPPDATA%\Programs\lightrun-diagnostics`. If that directory isn't in your `PATH`, the installer prints the command to add it.

The installer installs the latest version and verifies the download's checksum. To install a specific version, add `--version <version>` (PowerShell: `-Version <version>`). The available versions are listed in [versions.txt](https://artifacts.lightrun.com/lightrun-diagnostics/versions.txt).

To check the installed version:

```bash
lightrun-diagnostics version
```

## 2. Collect the sysdump

Run the tool with the namespace Lightrun is installed in:

```bash
lightrun-diagnostics sysdump -n <lightrun-namespace>
```

The tool first checks your connection to the cluster and your permissions. It reports any permissions you are missing and skips what it can't read instead of failing. When it finishes, it writes `lightrun-sysdump-<timestamp>.zip` to the current directory.

### Common options

| Flag | Default | Description |
|------|---------|-------------|
| `-n, --namespace` | `lightrun` | Namespace Lightrun is installed in |
| `--context` | Current context | kubeconfig context to use |
| `--kubeconfig` | `~/.kube/config` | Path to the kubeconfig file |
| `--helm-release-name` | `lightrun` | Helm release name of the Lightrun installation |
| `--skip-helm` | `false` | Skip Helm values, for example when Lightrun is installed with ArgoCD or Flux. Detected automatically when there is no Helm release. |
| `--logs-since-time` | `8760h` | How far back to collect logs |
| `--quick` | `false` | Skip the slower collection tasks for a faster, smaller sysdump |

Run `lightrun-diagnostics sysdump --help` for all options.

## 3. Send the sysdump to Lightrun support

Attach the `lightrun-sysdump-<timestamp>.zip` file to your support ticket. If the file is too large to attach, mention it in the ticket and Lightrun support will tell you how to send it.

## Required permissions

The `sysdump` command only reads from the cluster. You need the namespace-scoped permissions below at minimum. The optional cluster-wide permissions add more context to the sysdump.

### Minimum (namespace-scoped)

Enough for Lightrun pods, logs, events, workloads, configuration, storage, networking and Helm values in the Lightrun namespace.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: lightrun-diagnostics
  namespace: lightrun            # the namespace Lightrun is installed in
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "events", "services", "endpoints"]
    verbs: ["get", "list"]
  - apiGroups: ["discovery.k8s.io"]
    resources: ["endpointslices"]
    verbs: ["list"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses", "networkpolicies"]
    verbs: ["list"]
  - apiGroups: [""]
    resources: ["configmaps", "persistentvolumeclaims"]
    verbs: ["list"]
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets"]
    verbs: ["list"]
  - apiGroups: ["batch"]
    resources: ["jobs", "cronjobs"]
    verbs: ["list"]
  - apiGroups: ["autoscaling"]
    resources: ["horizontalpodautoscalers"]
    verbs: ["list"]
  - apiGroups: ["policy"]
    resources: ["poddisruptionbudgets"]
    verbs: ["list"]
  # Optional: Helm values (Helm stores releases as secrets) and the names and types of Secrets.
  # Secret values are never written to the sysdump, and Helm values are redacted.
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: lightrun-diagnostics
  namespace: lightrun
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: lightrun-diagnostics
subjects:
  - kind: User                   # or Group / ServiceAccount
    name: <user>
```

### Optional (cluster-wide)

Adds nodes, namespaces, IngressClasses, PersistentVolumes, StorageClasses, API server metrics, and the Gateway API, ArgoCD and Flux resources that route to or deploy Lightrun. Bind it to the same subject with a `ClusterRoleBinding`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: lightrun-diagnostics
rules:
  - apiGroups: [""]
    resources: ["nodes", "namespaces", "pods", "services", "persistentvolumes"]
    verbs: ["list"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingressclasses"]
    verbs: ["list"]
  - apiGroups: ["storage.k8s.io"]
    resources: ["storageclasses"]
    verbs: ["list"]
  - apiGroups: ["gateway.networking.k8s.io"]
    resources: ["gatewayclasses", "gateways", "httproutes", "grpcroutes", "tlsroutes", "referencegrants"]
    verbs: ["list"]
  - apiGroups: ["argoproj.io"]
    resources: ["applications"]
    verbs: ["list"]
  - apiGroups: ["helm.toolkit.fluxcd.io"]
    resources: ["helmreleases"]
    verbs: ["list"]
  - nonResourceURLs: ["/metrics"]
    verbs: ["get"]
```
