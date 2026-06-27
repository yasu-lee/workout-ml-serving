# workout-ml-serving

End-to-end ML serving showcase: **PyTorch → ONNX → FastAPI → Kubernetes (Argo CD GitOps)**.

> Built as a deployment / CI-CD / model-serving showcase for the Boeing Korea AI Application Engineer role.
> **Domain**: fitness tracker — predicts "next set weight" recommendations from a user's workout history.
> The mobile client lives in a separate repo; this repo is the back-end + ML serving + infra story.

---

## Architecture (target)

```
┌──────────────────────┐    ┌──────────────────────────────────┐    ┌──────────────┐
│ React Native client  │ ─▶ │ FastAPI                          │ ─▶ │ PostgreSQL   │
│ (separate repo)      │    │   /v1/sessions, /v1/sets         │    └──────────────┘
└──────────────────────┘    │   /v1/predict/next-weight        │
                            │   ONNX Runtime (CPU EP)          │
                            └──────────────────────────────────┘
                                          │
                                          ▼
                            ┌──────────────────────────────────┐
                            │ Prometheus + Grafana             │
                            │ OpenTelemetry → Tempo / Jaeger   │
                            └──────────────────────────────────┘

Build/Release:  GitHub Actions  →  ghcr.io image  →  Argo CD  →  Kubernetes
```

## Tech stack

| Layer          | Choice                                                              |
| -------------- | ------------------------------------------------------------------- |
| API            | FastAPI, Pydantic v2, SQLAlchemy 2, Alembic                         |
| ML             | PyTorch (training) → ONNX → ONNX Runtime (serving, CPU EP)          |
| Data           | PostgreSQL 16                                                       |
| Container      | Multi-stage Dockerfile (uv-based)                                   |
| Orchestration  | Kubernetes (kind for local; EKS optional via Terraform)             |
| GitOps         | Argo CD                                                             |
| CI             | GitHub Actions — lint, type-check, test+coverage gate, scan, push   |
| Observability  | Prometheus + Grafana + OpenTelemetry                                |
| Load test      | k6                                                                  |

## Quick start (will fill in as each milestone lands)

```bash
# Local stack
docker compose up                          # api + postgres + prometheus + grafana

# Local Kubernetes
kind create cluster
kubectl apply -k infra/k8s/overlays/dev

# Release
git push origin main                       # CI → image → Argo CD sync
```

## Roadmap

- [x] Repo bootstrap, conventions, PR template, traceability skeleton
- [ ] FastAPI scaffold (health, structured logging, settings)
- [ ] PostgreSQL + Alembic baseline schema
- [ ] Training script: `next-set weight` regression (PyTorch) → ONNX export
- [ ] ONNX Runtime inference endpoint + per-model metrics
- [ ] Multi-stage Dockerfile + docker-compose stack
- [ ] GitHub Actions CI (lint → type → test+coverage → SBOM → trivy → push)
- [ ] Kubernetes manifests (kustomize) + Argo CD application
- [ ] Grafana dashboards (API RED + inference latency p50/p95/p99)
- [ ] OpenTelemetry auto-instrumentation
- [ ] Software verification: requirements ↔ tests traceability, model gate
- [ ] (Optional) Terraform IaC (VPC + EKS) / k6 load suite / Argo Rollouts canary

## Documentation

- [Architecture](docs/architecture.md)
- [Runbook](docs/runbook.md)
- [Requirements ↔ Tests traceability](docs/traceability.md)

## Repository conventions

- **Commits**: [Conventional Commits](https://www.conventionalcommits.org/) — `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`, `build`, `perf`.
- **Branches**: `feat/*`, `fix/*`, `chore/*` → PR → `main`.
- **PRs**: see [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md). Each PR maps to one or more requirement IDs in [`docs/traceability.md`](docs/traceability.md).
- **Releases**: image tags follow `vMAJOR.MINOR.PATCH`; container labels include git SHA + build timestamp.

## License

MIT (TBD — placeholder).
