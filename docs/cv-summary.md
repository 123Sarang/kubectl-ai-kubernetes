# CV / Portfolio Summary

## Project description

**kubectl-ai Kubernetes Manifest Review Lab** demonstrates a guarded AI-assisted Kubernetes workflow: generate YAML drafts from natural language, review and diff them, validate against a Kubernetes API server, then apply only to an isolated test cluster. GitHub Actions creates an ephemeral kind cluster, deploys a reviewed Restricted-Pod-Security sample workload, verifies HTTP, and cleans up.

## Resume bullet (use once you personally run the exercise)

> Evaluated kubectl-ai for natural-language Kubernetes manifest drafting; implemented a human-review workflow with Kustomize rendering, server-side dry-run validation, Restricted Pod Security Admission, resource requests/limits, probes, and ephemeral kind-based CI smoke tests.

## What the repository currently verifies

- GitHub Actions validates Kustomize manifests against a temporary Kubernetes v1.35 API server.
- A single-replica non-root NGINX workload deploys in a restricted namespace and serves the expected page in CI.
- Temporary cluster cleanup runs after validation, including failed jobs.
- Generated AI output is not applied by CI and no production kubeconfig is configured.

## Record your own experience honestly

After testing kubectl-ai, record plugin version, model/provider, prompt, number of review changes, API validation results, cluster version, and any failures. The checked-in manifests are manually curated; this repo does not claim that a real AI model generated them or that a user cluster was deployed. Add measured experience before stating those claims in a CV.
