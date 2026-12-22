# Architecture

## Lab components

- **kubectl-ai** is an optional prompt-to-manifest plugin. It produces a draft; it is not the policy authority and it does not automatically get permission to modify a real cluster.
- **Reviewed Kustomize base** includes a Namespace, a ConfigMap with static HTML, one Deployment, and a ClusterIP Service.
- **Pod Security Admission** labels request Kubernetes' `restricted` profile for the lab namespace.
- **GitHub Actions** installs pinned tools, starts a temporary `kind` cluster, validates the checked-in manifests against the cluster API, deploys only the curated demo, checks HTTP, and removes the cluster.

## Trust boundaries

1. User prompt → model/provider: prompts can leave the machine when using a hosted service. Never include secrets, kubeconfig data, cluster inventories, customer names, internal IPs, or proprietary manifests in prompts.
2. Model response → local draft: output is untrusted text. It may invent APIs, use unsafe defaults, omit limits, or request broad permissions.
3. Local draft → Kubernetes API: use `kubectl diff` and `kubectl apply --dry-run=server` against an isolated test context before any apply. Review every resource; server validation checks schema/admission, not business intent.
4. CI → ephemeral cluster: GitHub CI never receives a kubeconfig or cloud credential. CI deploys only the checked-in manifest into a disposable kind cluster, not to production.

## Resource profile

The demo has one nginx replica with 10m CPU / 16Mi memory requests and 100m CPU / 64Mi limits. The namespace enforces Restricted Pod Security Admission on Kubernetes 1.35. CI's kind node exists only for the job duration. Local model serving and a local Kubernetes cluster are not bundled or automatically started.
