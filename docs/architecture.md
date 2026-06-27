# Architecture

> Status: **draft / bootstrap**. This document evolves with each milestone in the roadmap.

## 1. Goals

1. Deliver a deployable, observable ML inference service end to end.
2. Make every layer **cloud-agnostic**: identical manifests run on `kind`, a self-hosted K8s cluster, or EKS.
3. Demonstrate software-verification discipline appropriate for safety-conscious environments (traceability, gates, reproducible builds).

## 2. High-level diagram

```
React Native client (separate repo)
       │
       │  HTTPS / JSON
       ▼
┌────────────────────────────────────────────────────────────┐
│ FastAPI service (this repo)                                │
│  ── /v1/sessions, /v1/sets         (sync API)              │
│  ── /v1/predict/next-weight        (inference)             │
│  ── /metrics, /healthz, /readyz                            │
│  ── ONNX Runtime (CPUExecutionProvider)                    │
└──────────────┬──────────────────────────────┬──────────────┘
               │ SQLAlchemy                   │ prometheus_client / OTel
               ▼                              ▼
        PostgreSQL                Prometheus  ──▶  Grafana
                                  OpenTelemetry collector ──▶ Tempo / Jaeger
```

## 3. Components

### 3.1 FastAPI service
- Single Python process, ASGI (uvicorn), workers tuned per pod.
- Settings via Pydantic-Settings (12-factor; `.env` for local, K8s `Secret`/`ConfigMap` in cluster).
- Structured JSON logging with request-id correlation.
- Health endpoints split into liveness (`/healthz`) and readiness (`/readyz`); readiness checks DB connectivity and ONNX session warm-up state.

### 3.2 ML serving
- Training pipeline (`model/train.py`) produces a versioned `*.onnx` artifact + an `eval_report.json`.
- A release-gate in CI rejects models whose evaluation metric is worse than the registered baseline.
- ONNX Runtime is loaded once per process; first request triggers a warm-up inference recorded in `inference_warmup_seconds`.
- Metrics: `inference_latency_seconds` (histogram), `inference_requests_total`, `inference_errors_total`, with `{model, version}` labels.

### 3.3 Data layer
- PostgreSQL 16. Schema lives under `backend/alembic/`.
- Migrations are part of the release pipeline; production deploys run `alembic upgrade head` as an init container.

### 3.4 Build & release
- Multi-stage Dockerfile: builder stage installs dependencies with `uv`, final stage is distroless / slim with non-root user.
- GitHub Actions pipeline: `lint → type-check → test+coverage → SBOM (syft) → vuln scan (trivy) → image push (ghcr.io) → manifest bump`.
- Argo CD watches the manifest repo path and syncs `dev` automatically; `prod` syncs are PR-gated.

### 3.5 Kubernetes layout
- Namespace per environment (`workout-dev`, `workout-prod`).
- `Deployment` (HPA), `Service`, `Ingress`, `PodDisruptionBudget`, `NetworkPolicy`.
- Postgres as managed (RDS) in cloud, as `StatefulSet` for local dev.

### 3.6 Observability
- Prometheus scrapes `/metrics` (FastAPI middleware exposes API RED + inference series).
- Single Grafana dashboard combining API RED (rate / errors / duration) and model SLO (latency p50/p95/p99, predictions/sec).
- OpenTelemetry auto-instrumentation for FastAPI + SQLAlchemy + httpx; traces sent to Tempo (or Jaeger in local).

## 4. Non-functional targets (initial)

| Concern              | Target                                                         |
| -------------------- | -------------------------------------------------------------- |
| API p95 latency      | < 100 ms (predict endpoint, single-instance, warmed)           |
| Availability         | 99.5% (single-region demo)                                     |
| Cold start           | Pod ready within 5 s (image pull excluded)                     |
| Test coverage        | ≥ 80% (statement) on `backend/`                                |
| Model evaluation     | MAE on holdout ≤ registered baseline                           |
| Rollback             | < 1 min via Argo CD `app rollback` or image tag revert         |

## 5. Open questions / ADRs to write

- ADR-001: Why ONNX Runtime instead of Triton for the v1 deployment.
- ADR-002: Sync API surface vs. event-driven (Kafka) for write path.
- ADR-003: Model registry choice (filesystem in image vs. S3 vs. MLflow).
