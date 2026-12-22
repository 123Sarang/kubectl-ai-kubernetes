# kubectl-ai Kubernetes Manifest Review Lab

A small portfolio project for practicing AI-assisted Kubernetes operations without trusting generated YAML blindly. The lab pairs `kubectl-ai` raw manifest generation with a manually reviewed, Restricted-Pod-Security demo workload, server-side API validation, and an ephemeral `kind` cluster smoke test in GitHub Actions.

> **Safety and scope:** AI output is treated as an untrusted draft. The workflow never uses AI output or deploys to a personal/production cluster. CI creates a disposable cluster, validates the checked-in manifests, deploys a tiny NGINX demo, tests HTTP, then deletes the cluster. No cluster credentials or AI keys are stored in this repository.

## What it demonstrates

- Use natural-language prompts to draft Kubernetes YAML with `kubectl-ai`.
- Save drafts separately, inspect and diff them against reviewed examples, validate against the API server, and only then apply manually.
- Use Kustomize, namespace-level Pod Security Admission `restricted`, resource requests/limits, readiness/liveness probes, a non-root container, and a ClusterIP service.
- Validate and smoke-test the reviewed manifests in a temporary Kubernetes cluster on a GitHub-hosted runner.

## Architecture

```mermaid
flowchart LR
    Prompt[Natural-language prompt] --> Plugin[kubectl-ai --raw]
    Plugin --> Draft[Untrusted candidate.yaml]
    Draft --> Review[Human review + diff]
    Review --> Validate[Server-side dry-run in isolated kind]
    Validate --> Apply[Manual apply to disposable lab only]
    CI[GitHub Actions] --> Kind[Ephemeral kind cluster]
    Kind --> Kustomize[Render + API validation]
    Kustomize --> Workload[Restricted NGINX demo]
    Workload --> Smoke[HTTP smoke test]
    Smoke --> Cleanup[Delete cluster]
```

## Repository contents

```text
.
├── .github/workflows/kubernetes-validation.yml
├── docs/
│   ├── architecture.md
│   ├── cv-summary.md
│   ├── manifest-review.md
│   └── resources.md
├── manifests/
│   ├── deployment.yaml
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── service.yaml
│   └── web-content.yaml
└── README.md
```

## CI result

Every push or pull request to `main` runs these checks on GitHub's hosted runner:

1. Install a pinned `kubectl` binary after verifying its published SHA-256 checksum.
2. Install pinned `kind` and create an ephemeral single-node Kubernetes v1.35 cluster.
3. Create the restricted lab namespace, run `kubectl apply --dry-run=server -k ./manifests`, and render the Kustomize overlay.
4. Apply the reviewed manifests to the temporary cluster, wait for the Deployment, and verify the HTTP response through a port-forward.
5. Delete the temporary cluster even if a check fails.

This uses hosted CI resources rather than your PC. Docker is needed by `kind` on a local machine, but not to review the manifests or use GitHub-hosted CI.

## Try the kubectl-ai review exercise

### Prerequisites

- `kubectl` and the `kubectl-ai` plugin installed from their upstream documentation/release.
- A test Kubernetes context only if you intend to run server-side validation/apply. Never point this exercise at a production context.
- An OpenAI-compatible model endpoint supported by the plugin. A hosted endpoint may require an account/API key and may incur charges. Never commit credentials.

The upstream plugin currently documents `kubectl ai` syntax and `--raw` output. Its release history may lag current model/provider APIs, so verify upstream compatibility before installing it: [kubectl-ai repository](https://github.com/sozercan/kubectl-ai).

### Generate to a draft file—do not pipe to apply

PowerShell example:

```powershell
kubectl ai "Create a Kubernetes v1.35 Namespace called kubectl-ai-lab with Pod Security Admission restricted. Then create a single-replica NGINX web Deployment and ClusterIP Service in it. Use a non-root container, drop all Linux capabilities, disable privilege escalation, set RuntimeDefault seccomp, set small CPU and memory requests/limits, and include HTTP readiness and liveness probes. Do not create a LoadBalancer, NodePort, Ingress, ServiceAccount token, Secret, hostPath, privileged container, or RBAC permissions." --raw > candidate.yaml
```

The prompt intentionally sets constraints and explicitly forbids risky/unneeded resources. Treat `candidate.yaml` as **untrusted** even if kubectl-ai displays a confirmation prompt. Never use `--require-confirmation=false` for this exercise and never pipe raw output directly into `kubectl apply`.

1. Inspect the complete YAML and all resources. Check image provenance, namespace, selectors, service exposure, permissions, storage, probes, resource sizing, security context, and API versions. See the [review checklist](docs/manifest-review.md).
2. Render the curated baseline and compare it to the draft:

   ```powershell
   kubectl kustomize .\manifests
   kubectl diff --context kind-kubectl-ai-lab -f .\candidate.yaml
   ```

   `kubectl diff` requires an accessible test cluster and can return exit code 1 when differences exist; review those differences rather than treating them as a failure.
3. Validate server-side against the **disposable** cluster first:

   ```powershell
   kubectl apply --context kind-kubectl-ai-lab --dry-run=server -f .\candidate.yaml
   ```
4. Only after a human review, apply to the disposable test cluster, then check `kubectl rollout status`, `kubectl get pods,svc`, and logs. Delete the test cluster when done.

The actual checked-in baseline is in `manifests/`; it is a reviewed example, **not claimed to be generated by an AI model**. Do not commit generated drafts containing sensitive data.

## Local cluster and resource limits

The project's automated integration test runs in GitHub Actions; local Kubernetes is optional. `kind` needs Docker or Podman and allocates a Kubernetes node container. With only 8 GB total RAM, Docker Desktop/WSL plus a local cluster can consume most available memory; do **not** run a local LLM and kind cluster together unless you have checked available resources. Your 30–40 GB free disk is ample for this small repo but image/node downloads still use disk. No Docker, Kubernetes tools, model, or cluster were installed on your PC for this project.

See [resource notes and setup links](docs/resources.md) before attempting a local cluster. A hosted LLM can cost money; a local OpenAI-compatible server avoids API billing but adds substantial RAM use.

## License

This repository's files are MIT-licensed. Kubernetes, `kubectl-ai`, `kind`, container images, and model providers are separate projects/services with their own licenses and terms.
