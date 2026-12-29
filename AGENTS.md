# c2w-examples

Automated build pipeline converting standard Linux OCI images into multi-arch (Linux `x86_64` + WASM) images using `container2wasm`, published to `ghcr.io/kuack-io/c2w-examples/<image>`.

## Key Paths

- `images.txt` - Source list of upstream images (`alpine`, `busybox`, `nginx`, `python`, `node`, `ubuntu`).
- `Dockerfile` - Image conversion build definition.
- `.github/workflows/` - Scheduled weekly (Sunday 00:00 UTC) and push-triggered conversion/publish workflow.
- `scripts/` - Helper scripts for conversion and publishing.

## Cross-Repo Contracts

- Published image names and tags are consumed by `../e2e` (`features/execution/c2w-*.feature`) and documented in `../kuack` and `../docs`.
- Update `../e2e` and `../kuack` examples when adding, renaming, or removing entries in `images.txt`.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript) | `../agent` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images (this repo) | `.` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
