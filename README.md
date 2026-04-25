# Tracker App

> A full-stack GitOps platform demonstrating production-grade Kubernetes deployment patterns — FastAPI backend, Python frontend, GitHub Actions CI/CD, Flux CD GitOps, Kustomize overlays, and automated release management.

**The app itself is a session tracker. The point of this repo is the platform it runs on.**

---

## Platform Architecture

```
Developer pushes tag (e.g. backend-v1.2.3)
         │
         ▼
  GitHub Actions
  ┌──────────────────────────────────────────────┐
  │  1. Build Docker image                       │
  │  2. Push to GHCR (GitHub Container Registry) │
  │  3. Trigger GitOps update workflow           │
  └──────────────────────┬───────────────────────┘
                         │
                         ▼
  tracker-app-gitops repo (Kustomize manifests)
  ┌──────────────────────────────────────────────┐
  │  • Update image tag in dev kustomization     │
  │  • Open PR to update prod kustomization      │
  └──────────────────────┬───────────────────────┘
                         │
                         ▼
  Flux CD (watching tracker-app-gitops)
  ┌──────────────────────────────────────────────┐
  │  • Detects manifest change                   │
  │  • Reconciles Kubernetes cluster             │
  │  • Rolls out new image version               │
  └──────────────────────────────────────────────┘
```

**GitOps manifests live in a separate repo:** [tracker-app-gitops](https://github.com/t12-pybash/tracker-app-gitops)

---

## Application Stack

| Component | Tech |
|---|---|
| Backend API | FastAPI (Python), REST endpoints for sessions and stats |
| Frontend | Python (server-side rendered HTML) |
| Container runtime | Docker (multi-stage builds) |
| Orchestration | Kubernetes with Kustomize overlays (base/dev/prod) |
| GitOps controller | Flux CD |
| Package manager | `uv` |
| Task runner | `mise` |

---

## CI/CD Pipeline (GitHub Actions)

| Workflow | Trigger | What it does |
|---|---|---|
| `backend-tests.yaml` | PR / push | Pytest unit tests for the API |
| `frontend-tests.yaml` | PR / push | Frontend test suite |
| `e2e-tests.yaml` | PR / push | End-to-end tests against k3d cluster |
| `docker-build-push.yaml` | Git tag (`*-v*`) | Build + push to GHCR, trigger GitOps update |
| `update-gitops.yaml` | Called by above | Update Kustomize image tags, open prod PR |
| `release-please.yaml` | Push to main | Automated changelog and release tagging |

**Release flow:**
1. `release-please` opens a release PR with updated `CHANGELOG.md`
2. Merging that PR creates a git tag (e.g. `backend-v1.2.3`)
3. The tag triggers `docker-build-push` → image built → GitOps repo updated → Flux reconciles

---

## Kubernetes Structure

```
kubernetes/
├── k3d-config.yaml           # Local dev cluster config
├── manifests/
│   ├── base/                 # Base Kustomize manifests
│   │   ├── backend/          # Deployment + Service
│   │   └── frontend/         # Deployment + Service
│   └── dev/                  # Dev overlay (image tags, replicas)
└── e2e_test.py               # End-to-end cluster tests
```

Overlays use Kustomize image patching — the GitOps workflow updates the image tag in the overlay rather than the base manifest.

---

## Local Development

```bash
# Clone both repos
git clone https://github.com/t12-pybash/tracker-app
git clone https://github.com/t12-pybash/tracker-app-gitops

# Start local k3d cluster with Flux
cd tracker-app
./kubernetes/setup_cluster_gitops

# Or run without GitOps (minimal local setup)
./kubernetes/setup_cluster_minimal
```

Dev container configuration included (`.devcontainer/`) for a fully reproducible development environment.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | API info |
| `GET` | `/health` | Kubernetes liveness probe |
| `POST` | `/sessions` | Create a new session |
| `GET` | `/sessions` | List sessions (optional `?tag=` filter) |
| `GET` | `/stats` | Aggregated statistics by tag |

---

*See [t-12.io](https://t-12.io) for more.*
