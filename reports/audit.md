# G050 · MP308 submission readiness audit

**Audit date** 28 November 2026 (IST)

**Branch and snapshot** `main` at [`294fb17`](https://github.com/Ridit-007/G050_MP308-Warehouse-Picking-MLOps/commit/294fb1767783bf87df355175580e3adf8e27491c)

The required Stage 1–4 artifacts are present on `main`. All 12 tests passed locally, and GitHub Actions passed on the audited commit. The audit reproduced the Stage 4 comparison and confirmed all 250 holdout predictions. The outstanding submission items are the fourth team member’s GitHub access and contribution, and confirmation that each member submitted the form. [Assignment handbook](../STUDENT_HANDBOOK.md) · [Problem specification](../PROBLEM.md) · [Successful main CI run](https://github.com/Ridit-007/G050_MP308-Warehouse-Picking-MLOps/actions/runs/46163562667)

## Technical checks

| Handbook check | Audit result |
|---|---|
| A · Project layout and documentation | Verified that the README identifies G050, MP308, and all four enrollment numbers. Internal links resolve, dependencies are pinned, and the code reads `params.yaml`. |
| B · Tests | All 12 tests passed locally, including FastAPI TestClient tests and PSI boundary tests. |
| C · DVC | Both labeled CSVs matched the original group ZIP exactly. Their MD5 hashes and byte counts matched the DVC pointers. Both CSVs are ignored by Git. |
| D · Data-quality findings | Re-ran all seven checks on the original data. The results and recorded details matched `findings.yaml`. |
| E · MLflow | SQLite integrity passed. Five finished runs record the original training SHA-256 and an MAE metric. The recorded winning run matches registry version 1, and `@champion` resolves to version 2. |
| F · Prediction API | Verified `/health`, the eight required inputs, a prediction from the bundled champion, and HTTP 422 for both client-rule violations. |
| G · Docker | Verified the Dockerfile and `.dockerignore`, including dependency installation before copying the source, port 8000, and the Uvicorn entry point. The Docker daemon was unavailable, so the build and container runtime were not tested. |
| H · GitHub Actions | Successful push run on `main` at `294fb17`. The workflow uses a valid `on:` mapping and runs pytest on Python 3.12. |
| I · Kubernetes | Verified `mp308-api`, `mp308-svc`, four replicas, image `mp308-api:1.0`, matching selectors, and routing from port 80 to 8000. Both probes use `/health` and liveness starts later. The handbook grades the manifests and does not require a live cluster. |
| J · Structured logging | Observed one JSON prediction record on the logger’s stdout stream for a successful request. |
| K · Drift and promotion | Recomputed all six PSI values and v1 MAE by shift. Order weight drifted most (PSI **5.6087**), and Morning had the highest v1 MAE (**123.80 s**). On the chronological 90-row check set, v2 reduced MAE from **38.25 s** to **22.21 s** (**41.9%**), meeting the 10% promotion rule. |
| L · Holdout predictions | Verified `record_id,prediction`, all 250 unique IDs in source order, finite predictions, and agreement with the independently retrained v2, the registry champion, and the exported model. The course’s holdout MAE requires the grader’s target values. |

[README](../README.md) · [Findings](findings.yaml) · [MLflow database](../mlflow.db) · [Holdout predictions](../predictions/holdout_predictions.csv)

## What is left

1. **Confirm the fourth member’s GitHub access and contribution.** The active collaborator roster and commits on `main` show `Ridit-007`, `Md-Amaan-Haque2`, and `Shikhar2818`. Navnidh Malik’s account and contribution could not be verified in either. Confirm the intended GitHub username and any pending invitation, then make sure any genuine work is committed under that account and included on `main`. [Group roster](../GROUP.md) · [Main commit history](https://github.com/Ridit-007/G050_MP308-Warehouse-Picking-MLOps/commits/main/)
2. **Confirm each member submitted the required form.** Each member must submit separately with their Bennett account and the same public repository URL. The deadline is **29 November 2026 at 11:59 PM IST**. GitHub does not show form submission status. [Submission form](https://forms.cloud.microsoft/r/9ZPB1ZzcAK)
3. **Check the workflow key order against the handbook.** The workflow begins with `name: CI` and then defines a valid `on:` block. GitHub Actions passes, and moving `on:` to the first line would match the handbook’s literal wording. [CI workflow](../.github/workflows/ci.yml) · [Handbook §9](../STUDENT_HANDBOOK.md#9-the-service-the-container-ci-and-kubernetes)

## Reproduction notes

Restore the labeled CSVs from the original group archive, since there is no shared DVC remote. The committed SQLite database contains run and registry metadata. MLflow model files live in the ignored local `mlruns/` directory and can be recreated using the README steps. The bundled champion lets a fresh clone run the API and generate holdout predictions after installing the dependencies. The audited API tests emitted a TestClient dependency deprecation warning and passed. [Reproduction steps](../README.md#reproduce-the-training-and-holdout-results)
