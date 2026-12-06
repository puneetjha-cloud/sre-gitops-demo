# End-to-End CI/CD & GitOps Demo on Kubernetes

A lightweight, hands-on project demonstrating how a code change moves automatically from a Git push to a running Kubernetes deployment using **Docker**, **GitHub Actions (CI)**, and **ArgoCD (GitOps CD)**.

## Architecture & Flow

```text
Code Push (main)
   │
   ▼
GitHub Actions (CI)
   ├── Builds slim Docker image
   ├── Pushes image tagged with Git Commit SHA to Docker Hub
   └── Updates image tag in k8s/deployment.yaml ([skip ci])
   │
   ▼
ArgoCD (GitOps CD)
   ├── Watches k8s/ directory for drift
   └── Auto-syncs changes to Kubernetes (Self-Heal + Prune enabled)
   │
   ▼
Kubernetes Cluster
   └── 2 Replicas running /health endpoint behind NodePort 30080
```

## Repository Structure

* **`app.py`** — Lightweight Python HTTP server exposing a `/health` endpoint on port `8080`.
* **`Dockerfile`** — Builds a minimal container image using `python:3.12-slim`.
* **`.github/workflows/ci.yml`** — CI pipeline that builds/pushes the Docker image on every push to `main` and commits the updated image SHA back to `k8s/deployment.yaml`.
* **`k8s/deployment.yaml`** — Kubernetes Deployment running 2 replicas with HTTP `readinessProbe` and `livenessProbe` checks.
* **`k8s/service.yaml`** — `NodePort` Service exposing port `8080` on host port `30080`.
* **`argocd-app.yaml`** — Declarative ArgoCD `Application` manifest tracking the `k8s/` folder with automated sync, `prune: true`, and `selfHeal: true`.

## Quick Verification (Local Kubernetes)

1. **Apply the declarative ArgoCD Application** (requires ArgoCD installed in the `argocd` namespace):
   ```bash
   kubectl apply -f argocd-app.yaml
   ```

2. **Verify Pods, Service, and Health Endpoint:**
   ```bash
   kubectl get pods,svc
   curl -i http://localhost:30080/health
   ```

3. **Test Self-Healing:**
   Delete the service manually and watch ArgoCD recreate it automatically from Git:
   ```bash
   kubectl delete svc sre-gitops-service
   kubectl get svc sre-gitops-service
   ```

## Key Implementation & Debugging Notes

* **Preventing Infinite CI Loops:** The automated manifest commit step uses `[skip ci]` in its commit message so the bot's commit to `k8s/deployment.yaml` does not re-trigger the GitHub Actions workflow.
* **Least-Privilege Workflow Permissions:** Explicitly scoped `permissions: contents: write` in `ci.yml` to allow `GITHUB_TOKEN` to push manifest updates.
* **Large CRD Handling in ArgoCD:** Used `kubectl apply --server-side --force-conflicts` during ArgoCD installation to bypass Kubernetes' 256 KB `metadata.annotations` limit on the `applicationsets.argoproj.io` CRD.
* **Immutable Image Tagging:** Images are tagged with `\${{ github.sha }}` instead of `:latest` so every Kubernetes rollout maps directly to a specific Git commit.
