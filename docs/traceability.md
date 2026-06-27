# Requirements ↔ Tests Traceability

> Status: **draft / bootstrap**. Updated in every PR via the PR template. Every requirement should have at least one test by the time it ships.

## Conventions

- **REQ-IDs** are stable across PRs: `REQ-` + 4-digit number, e.g. `REQ-0007`.
- **TEST-IDs** mirror the test file/case, e.g. `TEST-backend-api-health-001`.
- Status values:
  - `planned` — requirement captured, not yet implemented.
  - `in-progress` — implementation under way.
  - `verified` — implemented and covered by at least one passing test.
  - `deprecated` — explicitly removed; keep the row with date for audit.

## Categories

- `FUNC` — functional requirement
- `NFR`  — non-functional requirement (latency, availability, security…)
- `OPS`  — operational requirement (runbook, observability, rollback)
- `VER`  — verification requirement (test coverage, gates)

## Matrix

| Req ID    | Cat  | Description                                                              | Test ID(s)                       | Status      | Notes |
| --------- | ---- | ------------------------------------------------------------------------ | -------------------------------- | ----------- | ----- |
| REQ-0001  | FUNC | API exposes `/healthz` returning 200 when the process is alive.          | TEST-backend-health-001          | planned     |       |
| REQ-0002  | FUNC | API exposes `/readyz` returning 200 only when DB + ONNX session are up.  | TEST-backend-readyz-001          | planned     |       |
| REQ-0003  | FUNC | `POST /v1/predict/next-weight` returns a recommended weight (float kg).  | TEST-backend-predict-001         | planned     |       |
| REQ-0004  | FUNC | Predict endpoint rejects malformed input with 422 + structured error.    | TEST-backend-predict-validation  | planned     |       |
| REQ-0005  | NFR  | Predict endpoint p95 latency < 100 ms on warmed single instance.         | TEST-load-predict-p95            | planned     | k6    |
| REQ-0006  | NFR  | API test coverage ≥ 80% statement (CI gate).                             | TEST-ci-coverage-gate            | planned     |       |
| REQ-0007  | VER  | Model release gated by MAE ≤ baseline + tolerance.                       | TEST-model-eval-gate             | planned     |       |
| REQ-0008  | OPS  | Container image is non-root and pinned by digest.                        | TEST-build-image-policy          | planned     |       |
| REQ-0009  | OPS  | `/metrics` exposes API RED + inference latency histograms.               | TEST-backend-metrics-shape       | planned     |       |
| REQ-0010  | OPS  | Rollback path documented in runbook and exercised at least once.         | TEST-ops-rollback-rehearsal      | planned     |       |

> Add rows as features land. Never silently delete a row — mark it `deprecated` with the PR that removed it.
