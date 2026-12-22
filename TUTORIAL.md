# Step-by-Step Tutorial: kubectl-ai with a Disposable Kubernetes Cluster

This exercise generates a Kubernetes manifest draft with `kubectl-ai`, reviews it, validates it against a disposable cluster API, and applies it only after review. CI already does a separate integration test of the checked-in, manually reviewed baseline; it does not call an AI model.

## 1. Review the project before running anything

- Read [the manifest review checklist](docs/manifest-review.md) and [resource notes](docs/resources.md).
- Open GitHub Actions and confirm **Kubernetes manifest validation** passed. That run created and deleted its own temporary kind cluster.
- Never use a production kubeconfig for this tutorial. Do not include secrets, internal hostnames, customer data, or kubeconfig content in prompts.

## 2. Prepare tools and an isolated cluster

Install Docker Desktop (or Podman), `kubectl`, `kind`, and the `kubectl-ai` plugin using their official project instructions. Plugin/provider options can change; consult the upstream [kubectl-ai repository](https://github.com/sozercan/kubectl-ai). A hosted model provider may require a key and may incur charges. Keep credentials outside the repo.

With 8 GB total RAM, Docker Desktop/WSL and kind can consume most available memory; do **not** run a local LLM at the same time. If the machine is under memory pressure, use GitHub Actions as the disposable test cluster and skip this local-cluster tutorial.

Check the current kubectl context before proceeding:

```powershell
kubectl config current-context
kubectl config get-contexts
```

Create a separate local cluster. This example uses a Kubernetes v1.35 kind node image to match the repo's CI:

```powershell
kind create cluster --name kubectl-ai-lab --image kindest/node:v1.35.0 --wait 120s
kubectl cluster-info --context kind-kubectl-ai-lab
kubectl config current-context
```

Continue only if the context is `kind-kubectl-ai-lab`. Create a dedicated namespace and enforce Restricted Pod Security Admission:

```powershell
kubectl create namespace kubectl-ai-lab
kubectl label namespace kubectl-ai-lab `
  pod-security.kubernetes.io/enforce=restricted `
  pod-security.kubernetes.io/enforce-version=v1.35 `
  pod-security.kubernetes.io/warn=restricted `
  pod-security.kubernetes.io/warn-version=v1.35 `
  --overwrite
```

## 3. Generate an untrusted draft

The upstream project currently documents the `kubectl ai` plugin command. Ask it only for namespaced application resources in the existing lab namespace; do not ask it to create a namespace, RBAC, Secrets, ingress, or cluster resources in this exercise.

```powershell
kubectl ai "In the existing namespace kubectl-ai-lab, create a single-replica NGINX Deployment and a ClusterIP Service. Use an approved non-root NGINX image listening on 8080, runAsNonRoot true, RuntimeDefault seccomp, allowPrivilegeEscalation false, drop ALL capabilities, small CPU/memory requests and limits, HTTP readiness/liveness probes, and disable service-account token automount. Do not create any Namespace, Secret, RBAC, LoadBalancer, NodePort, Ingress, hostPath, privileged container, or cluster-scoped resource." --raw > candidate.yaml
```

Open `candidate.yaml` in an editor. The generated response may include invalid YAML, commentary, nonexistent image tags, unsafe settings, or resources you did not ask for. Do not pipe model output into `kubectl apply`. If the plugin does not accept this exact flag syntax, stop and check its current upstream help instead of improvising against a live cluster.

## 4. Review the entire draft

Compare it against the checklist. At minimum:

- Ensure it contains only the expected Deployment and ClusterIP Service in `kubectl-ai-lab`.
- Verify the image and tag exist and support non-root port 8080.
- Confirm resource requests/limits, probes, selectors, security context, no token automount, and no broad permissions.
- Delete any unrequested resources. Do not add a real Secret or credential to the file.

Render the checked-in reference manifests and compare them with your draft:

```powershell
kubectl kustomize .\manifests
kubectl diff --context kind-kubectl-ai-lab -f .\candidate.yaml
```

`kubectl diff` can return exit code 1 when changes are present; review the diff. Do not assume the generated output should replace the reference.

## 5. Validate against the isolated API server

```powershell
kubectl apply --context kind-kubectl-ai-lab --dry-run=server -f .\candidate.yaml
```

Server-side dry-run checks Kubernetes API schema and admission policies without persisting the candidate. A successful dry-run does **not** prove the image is trustworthy, the workload is secure, or it will work at runtime. Fix validation failures and review the full manifest again before continuing.

## 6. Apply only after review, then verify

When every resource has been reviewed and the dry-run passes:

```powershell
kubectl apply --context kind-kubectl-ai-lab -f .\candidate.yaml
kubectl rollout status --context kind-kubectl-ai-lab -n kubectl-ai-lab deployment/<deployment-name> --timeout=120s
kubectl get --context kind-kubectl-ai-lab -n kubectl-ai-lab deployments,pods,services
kubectl describe --context kind-kubectl-ai-lab -n kubectl-ai-lab deployment/<deployment-name>
```

Replace `<deployment-name>` with the reviewed object name. Inspect events and container logs if the rollout fails:

```powershell
kubectl get events --context kind-kubectl-ai-lab -n kubectl-ai-lab --sort-by=.metadata.creationTimestamp
kubectl logs --context kind-kubectl-ai-lab -n kubectl-ai-lab deployment/<deployment-name>
```

Only open a local port-forward if the reviewed Service and its port are correct:

```powershell
kubectl port-forward --context kind-kubectl-ai-lab -n kubectl-ai-lab service/<service-name> 8080:<service-port>
```

Open `http://localhost:8080` in another terminal/browser. Stop port-forward with Ctrl+C.

## 7. Clean up the cluster

Confirm the current context one last time, then delete only the named local lab cluster:

```powershell
kubectl config current-context
kind delete cluster --name kubectl-ai-lab
```

Do not use cleanup commands against a context you have not verified.

## What the repository CI proves

The GitHub-hosted workflow installs pinned kubectl/kind, server-validates the checked-in Kustomize manifests, deploys the curated sample to a temporary kind cluster, checks its HTTP page, and deletes the cluster. It does not install `kubectl-ai`, use a model, apply generated manifests, or access your personal cluster. The committed demo YAML is manually reviewed, not represented as AI-generated.
