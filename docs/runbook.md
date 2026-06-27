# Runbook

> Status: **draft / bootstrap**. Each operational procedure here will be exercised at least once before being marked "verified".

## Index

1. [Local development](#1-local-development)
2. [Deploy a new version](#2-deploy-a-new-version)
3. [Rollback](#3-rollback)
4. [Database migrations](#4-database-migrations)
5. [Model release](#5-model-release)
6. [Observability — where to look first](#6-observability--where-to-look-first)
7. [Incidents](#7-incidents)
8. [Common errors](#8-common-errors)

---

## 1. Local development

```bash
# Bring the full stack up
docker compose up --build

# Apply DB migrations
docker compose exec api alembic upgrade head

# Hit a smoke endpoint
curl -s http://localhost:8000/healthz | jq
curl -s -X POST http://localhost:8000/v1/predict/next-weight \
  -H 'content-type: application/json' \
  -d '{"history": [...]}' | jq
```

## 2. Deploy a new version

1. Open PR. CI must pass (lint, type-check, tests+coverage, SBOM, trivy).
2. Merge to `main`. CI builds the image and pushes to `ghcr.io/<owner>/workout-ml-serving:<sha>`.
3. CI bumps the image tag in `infra/k8s/overlays/dev/kustomization.yaml` and commits to the manifest path.
4. Argo CD detects the change and syncs the `dev` Application automatically.
5. Promote to `prod` via PR that bumps the tag in `infra/k8s/overlays/prod/kustomization.yaml`.

## 3. Rollback

Two options, pick whichever is faster.

**a. Argo CD UI / CLI** (recommended for application-level rollback)
```bash
argocd app rollback workout-prod <revision-id>
```

**b. Manifest revert** (declarative, audit-friendly)
```bash
git revert <bad-commit>
git push
# Argo CD picks up the revert and reconciles.
```

## 4. Database migrations

- Migrations are reversible whenever possible (`downgrade` implemented).
- Migrations run as an init container before the API starts.
- For destructive migrations, gate behind a feature flag and split into expand → migrate data → contract.

```bash
# Author a new migration
docker compose exec api alembic revision --autogenerate -m "add table xxx"

# Apply locally
docker compose exec api alembic upgrade head

# Inspect
docker compose exec api alembic history --verbose
```

## 5. Model release

- A new model is released only when:
  1. `model/train.py` regenerates `*.onnx` and `eval_report.json`.
  2. CI compares `eval_report.json` against `model/registry/baseline.json` and verifies MAE has **not regressed** beyond tolerance.
  3. The artifact is uploaded with content hash; image build references it by digest.
- Rolling back a model is achieved by reverting the manifest commit that points to the new model image tag.

## 6. Observability — where to look first

| Symptom                       | First place to look                                       |
| ----------------------------- | --------------------------------------------------------- |
| Elevated 5xx                  | Grafana — API RED panel, then logs (request-id grep)      |
| Slow inference (p95 ↑)        | Grafana — `inference_latency_seconds` per model           |
| Pod restarts                  | `kubectl describe pod`, then liveness/readiness probe log |
| DB connection saturation      | Grafana — Postgres dashboard, `pg_stat_activity`          |
| Argo CD out-of-sync           | Argo CD UI app diff; check most recent CI commit          |

## 7. Incidents

- Page criteria: API 5xx rate > 1% for 5 minutes, OR `inference_errors_total` rate > 0 for 5 minutes.
- Severity: SEV-2 by default (single-region demo). Promote to SEV-1 if customer-facing impact > 30 minutes.
- After every incident: write a 1-page postmortem under `docs/postmortems/YYYY-MM-DD-<slug>.md` and link from the traceability matrix.

## 8. Common errors

> Will be populated as we exercise the system. Each entry maps to a defensive test in `tests/`.
