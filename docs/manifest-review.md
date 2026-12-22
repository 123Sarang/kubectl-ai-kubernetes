# AI-Generated Manifest Review Checklist

An LLM is a drafting aid, not a Kubernetes security scanner. Review every generated document before it can reach a cluster.

## 1. Scope and intent

- Does each resource match the requested goal? Remove unrelated namespaces, workloads, RBAC, Secrets, CRDs, and cluster-scoped resources.
- Is the namespace explicit and dedicated to the lab?
- Are object names, labels, selectors, and references consistent?

## 2. Exposure and permissions

- Is a Service necessary? Prefer `ClusterIP` for a local exercise; reject unexpected `LoadBalancer`, `NodePort`, host networking, or Ingress.
- Does the workload really need a ServiceAccount? Keep token automount disabled when it does not call the Kubernetes API.
- Reject broad or unexpected RBAC roles, bindings, impersonation, or cluster-scoped permissions.
- Treat Secret values as sensitive. Never commit real values or send them in prompts.

## 3. Pod and container security

- Use an approved image and explicit tag/digest; do not trust invented image names.
- Run as non-root, drop all capabilities, disable privilege escalation, and use RuntimeDefault seccomp where supported.
- Reject privileged mode, `hostPath`, host namespace sharing, writable host mounts, and unrequested device access.
- Consider read-only root filesystem and writable `emptyDir` mounts only when compatible with the image.
- Confirm the namespace's Pod Security profile accepts the Pod spec.

## 4. Reliability and resources

- Set realistic CPU/memory requests and limits for the test environment.
- Add readiness and liveness probes only when their paths/ports actually exist.
- Verify Deployment selectors match template labels and Service selectors.
- Confirm replica counts and rollout strategy do not overconsume cluster capacity.

## 5. Validation order

1. Parse/render locally: `kubectl kustomize ./manifests`.
2. Review exact edits: `kubectl diff --context <test-context> -f <candidate.yaml>`.
3. Validate against the live API/admission policy: `kubectl apply --context <test-context> --dry-run=server -f <candidate.yaml>`.
4. Apply only to the disposable test context after review; check rollout, events, and logs.
5. Never infer that schema-valid means secure or correct. `--dry-run=server` cannot judge intent, image trust, resource suitability, or all runtime behavior.
