# OPA Gatekeeper Policies for Kubernetes

A collection of **OPA Gatekeeper** constraint templates and constraints for enforcing security baselines, resource management, and naming conventions on Kubernetes clusters.

Tested on **Gatekeeper v3.19 – v3.21.1** running on **RKE2** clusters managed by **Rancher**.

## Policy Overview

| Policy | Category | Enforcement | Description |
|--------|----------|-------------|-------------|
| Require Resource Limits | Resources | `deny` | All containers must have CPU and memory limits |
| Block Privileged Containers | Security | `deny` | No privileged containers allowed |
| Require Non-Root | Security | `deny` | Containers must run as non-root user |
| Block Default Namespace | Operations | `deny` | Workloads cannot be deployed to `default` namespace |
| Enforce Image Registry | Security | `deny` | Images must come from approved registries |
| Require Labels | Operations | `deny` | Pods must have required labels |
| Block NodePort Services | Network | `deny` | NodePort services are not allowed |
| Require Read-Only Root FS | Security | `warn` | Containers should use read-only root filesystem |

## Repository Structure

```
.
├── constraint-templates/        # ConstraintTemplate CRDs (Rego policies)
│   ├── require-resource-limits.yaml
│   ├── block-privileged.yaml
│   ├── require-non-root.yaml
│   ├── block-default-namespace.yaml
│   ├── allowed-registries.yaml
│   ├── require-labels.yaml
│   └── block-nodeport.yaml
├── constraints/                 # Constraint instances (apply templates with params)
│   ├── require-resource-limits.yaml
│   ├── block-privileged.yaml
│   ├── require-non-root.yaml
│   ├── block-default-namespace.yaml
│   ├── allowed-registries.yaml
│   ├── require-labels.yaml
│   └── block-nodeport.yaml
├── tests/                       # Test pods for validation
│   ├── test-pass.yaml
│   └── test-fail.yaml
└── README.md
```

## Quick Start

### Prerequisites

- Kubernetes cluster with OPA Gatekeeper installed
- `kubectl` configured with cluster access

### Install Gatekeeper

If not already installed:

```bash
# Via Helm
helm repo add gatekeeper https://open-policy-agent.github.io/gatekeeper/charts
helm install gatekeeper/gatekeeper --name-template=gatekeeper --namespace gatekeeper-system --create-namespace

# Or via Rancher Apps & Marketplace
# Navigate to: Cluster → Apps → Charts → OPA Gatekeeper
```

### Deploy Policies

```bash
# Step 1: Apply constraint templates (Rego logic)
kubectl apply -f constraint-templates/

# Step 2: Wait for templates to be ready
kubectl get constrainttemplates

# Step 3: Apply constraints (parameterized enforcement)
kubectl apply -f constraints/

# Step 4: Verify
kubectl get constraints
```

### Test Policies

```bash
# This should be REJECTED (violates multiple policies)
kubectl apply -f tests/test-fail.yaml

# This should be ACCEPTED (compliant pod)
kubectl apply -f tests/test-pass.yaml
```

## Policy Details

### Require Resource Limits

Every container must define `resources.limits.cpu` and `resources.limits.memory`. Prevents resource starvation and ensures fair scheduling.

### Block Privileged Containers

Denies any pod with `securityContext.privileged: true`. Privileged containers have full host access and are a critical security risk.

### Require Non-Root User

Containers must set `runAsNonRoot: true` or specify a `runAsUser` > 0. Running as root inside containers is a common attack vector.

### Block Default Namespace

Workloads cannot be deployed to the `default` namespace. Enforces proper namespace organization and RBAC isolation.

### Allowed Image Registries

Container images must be pulled from approved registries only. Prevents use of untrusted or public images in production.

### Require Labels

Pods must have specific labels (e.g., `app`, `team`, `environment`). Ensures consistent resource identification and cost tracking.

### Block NodePort Services

Services of type `NodePort` are denied. Forces use of `ClusterIP` + Ingress or `LoadBalancer` for external access.

## Upgrading Gatekeeper

Tested upgrade path: **v3.19 → v3.21.1** on RKE2/Rancher.

Key considerations:
- Always back up existing constraint templates before upgrading
- Check for deprecated API versions in your constraints
- Schedule a maintenance window — admission webhook downtime can block all deployments
- Test in a staging cluster first
- Monitor the `gatekeeper-audit` and `gatekeeper-controller-manager` pods after upgrade

## Customization

To add a new policy:

1. Create a `ConstraintTemplate` in `constraint-templates/` with your Rego logic
2. Create a `Constraint` in `constraints/` that references the template
3. Add test cases in `tests/`
4. Apply and verify

## License

MIT
