# SCSE3040 MLOps Mini Project — Group G050, Problem MP308

**Problem:** MP308 — Warehouse Picking Time (Dehradun Fulfilment Centre)
**Faculty:** Dr. Avantika Saklani | **Batch:** 73

## Group members

| Enrolment No. | Name |
|---|---|
| S24CSEU2805 | Ridit Saxena |
| S24CSEU2818 | Shikhar Verma |
| S24CSEU2807 | Md Amaan Haque |
| S24CSEU0368 | Navnidh Malik |

## Problem

The fulfilment centre wants to predict how long an order takes to pick so slow
orders can be started early enough to catch the evening truck. This is a
supervised regression task. The target is **`pick_seconds`**, and models are
measured with mean absolute error (MAE), in seconds.

## Work by assignment stage

| Stage | Work |
|---|---|
| 1 — Data audit | Added DVC tracking files and code to check the seven data-quality issues. Recorded the findings in `reports/findings.yaml`. |
| 2 — Cleaning and training | Added configurable cleaning and preprocessing, evaluated four v1 model candidates with MLflow, registered the model, and added data-quality and preprocessing tests. |
| 3 — Service and deployment | Added the FastAPI service, request validation, JSON logging to stdout, Dockerfile, GitHub Actions workflow, and Kubernetes manifests. |
| 4 — Monitoring and predictions | Calculated feature PSI and per-shift MAE, retrained and evaluated v2 using the promotion rule, and generated holdout predictions. |

## Repository layout

```text
src/warehouse_mlops/   data audit, preprocessing, training, monitoring, prediction
app/main.py            FastAPI service: GET /health and POST /predict
tests/                 pytest tests, including API tests with TestClient
data/raw/              DVC pointer files and holdout_features.csv
models/model.joblib    champion model loaded by the API
reports/findings.yaml  data, tracking, and monitoring findings
predictions/           holdout_predictions.csv
k8s/                   Kubernetes Deployment and Service
```

## Setup and data

```cmd
git clone https://github.com/Ridit-007/G050_MP308-Warehouse-Picking-MLOps.git
cd G050_MP308-Warehouse-Picking-MLOps
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip install -e .
```

`train.csv` and `later.csv` are supplied in the original group archive and are
not committed to this public repository. Copy them into `data/raw/` before
running the audit, training, or monitoring commands. The DVC pointer files
record their expected content hashes. A shared DVC remote is not configured;
the local DVC remote used by the maintainer is machine-specific, so `dvc pull`
will not restore the files for a fresh clone. Keep the raw CSVs and local
`dvc-store/` out of Git, and do not share the data or code with other groups.

Do not open and save the CSVs in Excel; that can change their contents and
break the data hash check.

## Pipeline commands

Run these from the repository root after setup and placing the supplied data
in `data/raw/`.

| Step | Command | Result |
|---|---|---|
| Data audit | `python -m warehouse_mlops.data_quality` | Prints checks for the seven data issues. |
| Tests | `python -m pytest -v` | Runs the project tests. |
| Train v1 | `python -m warehouse_mlops.train` | Evaluates four candidates and records runs in MLflow. |
| Drift and retraining | `python -m warehouse_mlops.monitoring` | Computes PSI and per-shift MAE, evaluates v2, and applies the promotion rule. |
| Holdout prediction | `python -m warehouse_mlops.predict` | Writes `predictions/holdout_predictions.csv`. |
| Run the API | `uvicorn app.main:app --host 0.0.0.0 --port 8000` | Serves `/health` and `/predict`. |
| Build the container | `docker build -t mp308-api:1.0 .` | Builds the required API image. |

MLflow stores the run metadata, registry versions, and `champion` alias in
`mlflow.db`. The registered model artifacts are stored locally under
`mlruns/`. To reproduce training in a fresh clone, move the committed
`mlflow.db` aside as a backup, then run the training, monitoring, and
prediction commands in that order. The API and holdout command use the
exported champion in `models/model.joblib`. They can run from a fresh clone
with the pinned dependencies and the committed model.

## Data problems found in `train.csv`

| Kind | Present | Detail |
|---|---|---|
| `leaking_column` | Yes | `pick_time_from_scanner`, which is absent from the holdout features. |
| `unit_mixup` | No | No group was found with a unit-scale difference. |
| `sentinel_value` | Yes | `shift_hour = -1` appears in 55 rows. |
| `duplicate_rows` | Yes | 31 extra duplicate rows. |
| `stuck_sensor` | Yes | `shelf_height_m = 1.35` from 2026-05-09 through 2026-05-24. |
| `target_typos` | No | No 10x target typo cluster was found. |
| `spelling_variants` | Yes | `zone_type` contains spelling and formatting variants; there are 3 real levels. |

The checks are implemented in `src/warehouse_mlops/data_quality.py`.

## API request rules

`POST /predict` accepts exactly these fields: `items_in_order`,
`aisle_distance_m`, `picker_exp_months`, `shelf_height_m`, `shift_hour`,
`order_weight_kg`, `zone_type`, and `shift`. The schema rejects weights above
45 kg and negative picker experience with HTTP 422. `GET /health` returns
`{"status": "ok"}`. Each prediction emits one JSON log line to stdout.

## Stage 4 — Monitoring and retraining

The monitoring code measures PSI for the six numeric features using training
deciles as shared bin boundaries. It merges tied boundaries, includes values
beyond the original range, and excludes missing values feature by feature.
It measures v1 MAE by shift on all later orders and evaluates both models on
the last 90 later orders by date. Orders on the same date retain their CSV
order. v2 trains on the cleaned training set and the first 210 later orders.
Promotion requires at least a 10% reduction in MAE on the 90-order check set.

| Numeric feature | PSI |
|---|---:|
| `items_in_order` | 0.0740 |
| `aisle_distance_m` | 0.0468 |
| `picker_exp_months` | 0.0515 |
| `shelf_height_m` | 0.0508 |
| `shift_hour` | 0.0970 |
| **`order_weight_kg`** | **5.6087** |

| Shift | v1 MAE on all later orders (seconds) |
|---|---:|
| **Morning** | **123.80** |
| Evening | 25.82 |
| Night | 24.65 |

On the 90-order check set, v1 MAE was **38.25 seconds** and v2 MAE was
**22.21 seconds**. The **41.9% reduction** met the promotion threshold, so
MLflow points `@champion` to version 2. The exported champion generated
predictions for all **250** holdout records.

See the [full findings](reports/findings.yaml) and
[holdout predictions](predictions/holdout_predictions.csv).

## Stage 3 — Service and deployment

- **API:** `app/main.py` provides `GET /health` and `POST /predict`.
- **Request validation:** `/predict` accepts the eight required fields, rejects extra fields, rejects `order_weight_kg` above 45, and rejects negative `picker_exp_months`.
- **Logging:** Each prediction writes a JSON log line to stdout.
- **Docker:** The Dockerfile builds the `mp308-api:1.0` image and serves the API on port 8000.
- **CI:** `.github/workflows/ci.yml` runs the pytest suite on pushes. Check the repository’s Actions tab for the latest run.
- **Kubernetes:** `mp308-api` runs four replicas; `mp308-svc` exposes port 80 and forwards to port 8000. Readiness and liveness probes use `/health`.
- **Tests.** The full suite passed all 12 tests, including API validation and PSI boundary checks.
