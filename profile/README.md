## ReliaForge

Self-hosted console for Proxmox VE, Kubernetes, Argo CD, Prometheus/Loki/Alertmanager, and custom Python ops scripts. Runs in a single FastAPI process behind your reverse proxy.

``bash
docker pull ghcr.io/reliaforge/reliaforge:latest
``

- **Website**: [reliaforge.dev](https://reliaforge.dev/)
- **Interactive demo**: [demo.reliaforge.dev](https://demo.reliaforge.dev/)
- **Docs**: [docs.reliaforge.dev](https://docs.reliaforge.dev/) · [中文文档](https://docs.reliaforge.dev/zh/) · [compose.yaml](https://github.com/ReliaForge/reliaforge-plugins/blob/main/deploy/compose.yaml)

| Repository | Scope |
| --- | --- |
| [eliaforge-backend](https://github.com/ReliaForge/reliaforge-backend) | FastAPI plugin host, lifecycle API, proxy auth, and eliaforge-scaffold |
| [eliaforge-frontend](https://github.com/ReliaForge/reliaforge-frontend) | React console shell, @reliaforge/plugin-sdk, and browser demo |
| [eliaforge-plugins](https://github.com/ReliaForge/reliaforge-plugins) | Proxmox VE, Kubernetes, Argo CD, observability, and SQLite audit plugins |
| [eliaforge-docs](https://github.com/ReliaForge/reliaforge-docs) | English & Simplified Chinese documentation (docs.reliaforge.dev) |
| [eliaforge](https://github.com/ReliaForge/reliaforge) | Product website (eliaforge.dev) |