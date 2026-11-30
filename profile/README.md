# ReliaForge

Self-hosted operations console and Python plugin runtime for Proxmox VE, Docker Compose, Kubernetes, Argo CD, observability (Cilium Hubble eBPF service flow maps, Prometheus, Loki, Tempo, Alertmanager), edge HTTP/TCP/TLS/DNS probes, storage and backup SLAs, and zero-frontend schema-driven Python runbooks. Runs behind your existing reverse proxy with 3-tier RBAC (`viewer`, `operator`, `admin`), SQLite audit logging, and an English / Simplified Chinese UI with Light and Dark themes.

## Quick start

```bash
docker pull ghcr.io/reliaforge/reliaforge:latest
```

- **Website**: [reliaforge.dev](https://reliaforge.dev/)
- **Interactive console demo**: [demo.reliaforge.dev](https://demo.reliaforge.dev/)
- **Documentation**: [docs.reliaforge.dev](https://docs.reliaforge.dev/) · [中文文档](https://docs.reliaforge.dev/zh/) · [Docker Compose quick start](https://github.com/ReliaForge/reliaforge-plugins/blob/main/deploy/compose.yaml)

## Repositories

| Repository | Scope |
| --- | --- |
| [reliaforge-backend](https://github.com/ReliaForge/reliaforge-backend) | FastAPI plugin host, lifecycle API, 3-tier proxy RBAC, schema runbook engine (`reliaforge.runbooks`), and `reliaforge-scaffold` CLI |
| [reliaforge-frontend](https://github.com/ReliaForge/reliaforge-frontend) | React console shell (EN/ZH, Light/Dark), `@reliaforge/plugin-sdk`, live asset command palette, and interactive browser demo |
| [reliaforge-plugins](https://github.com/ReliaForge/reliaforge-plugins) | 9 official plugins (`infra_overview`, `proxmox`, `kubernetes`, `gitops_argocd`, `observability`, `storage_backup`, `edge_health`, `docker_compose`, `ops_audit`), example schema runbooks, and single-container `Dockerfile` |
| [reliaforge-docs](https://github.com/ReliaForge/reliaforge-docs) | Bilingual operator and plugin developer documentation (`docs.reliaforge.dev`) |
| [reliaforge](https://github.com/ReliaForge/reliaforge) | Public project website (`reliaforge.dev`) |

All repositories are released under the MIT License.
