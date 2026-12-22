# Resource and Tooling Notes

## Local vs hosted validation

GitHub Actions uses a temporary kind cluster for integration checks, so you can inspect a successful workflow without installing Kubernetes locally. A local kind cluster requires Docker or Podman. On Windows, Docker Desktop/WSL needs memory reserved for its Linux VM; kind's documentation recommends at least 6 GiB dedicated to the Docker VM for basic usage and more for additional workloads.

With 8 GB total system RAM, running Windows, Docker Desktop/WSL, a kind control-plane container, a browser/editor, and a local LLM at once can cause memory pressure. Keep local validation optional, run no local model concurrently, and stop/delete the cluster when finished. Kubernetes node images and container images use disk, so download only what you need.

## kubectl-ai provider notes

The upstream `kubectl-ai` README documents OpenAI, Azure OpenAI, and OpenAI-compatible endpoints and uses `OPENAI_ENDPOINT`, `OPENAI_DEPLOYMENT_NAME`, and `OPENAI_API_KEY`. A hosted provider may have costs. An OpenAI-compatible local server (for example, an Ollama endpoint) may avoid per-request API fees but requires model RAM and may compete with kind for resources. Provider/model support can change; consult the upstream project before installing.

Keep API keys in the current shell or a secrets manager, never in the repository or command transcript. Do not use the project as an automatic cluster agent.

## Official setup links

- [Kubernetes tools](https://kubernetes.io/docs/tasks/tools/)
- [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kubectl-ai](https://github.com/sozercan/kubectl-ai)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
