# Homework 10 — answers and execution notes

Official repository: DataTalksClub/machine-learning-zoomcamp, 2026 cohort. The manifests beside this file are the course-provided versions. The `cohorts/2026/homework/05-deployment` directory contains the model, API, and client used for this homework.

## Answers

| Question | Answer |
|---|---|
| Q1 — conversion probability | **0.770** (API value: `0.769799`; conversion: `true`) |
| Q2 — environment versions | `kind v0.33.0`; `kubectl v1.36.1` (Kustomize v5.8.1). This is not a graded answer. |
| Q3 — smallest unit managed by Kubernetes | **Pod** |
| Q4 — type of the `kubernetes` Service | **ClusterIP** |
| Q5 — load the local image into kind | **`kind load docker-image`** |
| Q6 — container port | **9696** |
| Q7 — Service selector | **`app: subscription`** |
| Q8 — HPA `maxReplicas` | **3** |

## Q1 verification

From the repository root:

```bash
cd cohorts/2026/homework/05-deployment
uv sync --locked
uv run python smoke_test.py
uv run uvicorn predict:app --host 0.0.0.0 --port 9696
```

In another terminal, from the same directory:

```bash
uv run python q6_test.py
```

Observed result from the official artifact:

```text
{'conversion_probability': 0.769799, 'conversion': True}
```

Rounded to three decimal places, `0.769799` is `0.770`.

## Deployment to kind

With Docker Desktop running and `kind` installed, run these commands from the repository root:

```bash
cd cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

In another terminal, run `python q6_test.py`; stop the container and continue:

```bash
cd cohorts/2026/homework/10-kubernetes
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context kind-mlzoomcamp-2026
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
```

With the port-forward active, run `python ../05-deployment/q6_test.py` again. The probability should match Q1 within `0.005`. For the HPA:

```bash
kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026
```

When finished, delete the cluster:

```bash
kind delete cluster --name mlzoomcamp-2026
```

## Execution status on this machine

The locked dependencies were installed with `uv sync --locked`, the `zoomcamp-model:2026-hw10` image was built, and the `mlzoomcamp-2026` cluster was created. The official smoke test and `q6_test.py` passed against the container API and then against the Kubernetes Service; both returned `0.769799`. The Deployment rollout completed and its Pod reached `1/1 Running`; the `subscription` Service was `ClusterIP` on port 80. Recorded versions: Docker `29.9.2`, kind `0.33.0`, kubectl `v1.36.1` (Kustomize `v5.8.1`).

The HPA was applied successfully with a replica range of 1 to 3. Its metric showed `cpu: <unknown>/20%` because the cluster did not have metrics-server installed. The homework identifies this as infrastructure status, not a graded answer. The cluster was deleted after verification, as instructed in the cleanup section.

## Suggested reflection

I learned that a container image in the local Docker daemon is not automatically available to kind nodes; the image must be loaded into the cluster. I also practiced how a Deployment manages Pods, how a Service finds them through labels, and how an HPA sets replica bounds and needs CPU metrics to make scaling decisions.
