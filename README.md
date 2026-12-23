# Vicevice / wear.

Vicevice is a wardrobe application made of three deployable services:

| Service | Technology | Responsibility |
| --- | --- | --- |
| `frontend` | React, Vite, Nginx | Browser UI and `/api` reverse proxy |
| `backend` | Java 21, Spring Boot | REST API, authentication, image storage and Flyway migrations |
| `database` | PostgreSQL 16 | Persistent users, clothing items and outfits |

Ollama is an optional external dependency for AI image analysis. The application can still store and manage items when Ollama is unavailable.

## Architecture

```text
Browser
  |
  v
Ingress (vicevice.local)
  |
  v
Frontend Service -> Nginx/React pods
                         |
                         | /api
                         v
                  Backend Service -> Spring Boot pod -> image PVC
                                           |
                                           v
                                   PostgreSQL Service
                                           |
                                           v
                                   PostgreSQL StatefulSet -> database PVC
```

## Run with Docker Compose

Prerequisites: Docker Desktop with Docker Compose.

1. Create a local environment file and replace the example password:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Build and start the three services:

   ```powershell
   docker compose up --build -d
   docker compose ps
   ```

3. Open <http://localhost:8088>. The backend health endpoint is available at <http://localhost:8080/actuator/health>.

4. Stop the services without deleting their data:

   ```powershell
   docker compose down
   ```

PostgreSQL data and uploaded images are stored in the `postgres_data` and `uploaded_images` named volumes. `docker compose down -v` also deletes these volumes and their data.

## Continuous integration and delivery

The workflow in `.github/workflows/ci.yml` runs for pull requests and pushes to `main`:

1. Backend tests run with Java 21 and Maven.
2. Frontend dependencies are installed with `npm ci`.
3. Frontend lint and production build run.
4. After successful checks on `main`, Buildx publishes two images to GitHub Container Registry:
   - `ghcr.io/orcenaumovski/vicevice-backend:latest`
   - `ghcr.io/orcenaumovski/vicevice-frontend:latest`
5. Each image also receives an immutable `sha-<commit>` tag.
6. The final job updates the Kubernetes manifests to those immutable tags and pushes a `[skip ci]` deployment commit.

The workflow authenticates with the repository's built-in `GITHUB_TOKEN`; no Docker Hub password is stored in the repository.

### GitOps deployment with Argo CD

Argo CD watches the public repository's `k8s` directory. Automated sync, pruning and self-healing are enabled in `argocd/vicevice-application.yaml`. The CI runner never receives Kubernetes credentials:

```text
Push to main
  -> GitHub Actions tests
  -> build and publish sha-<commit> images
  -> commit immutable image tags to Git
  -> Argo CD detects the Git change
  -> automatic Kubernetes rollout
```

Install Argo CD and register the application:

```powershell
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s
kubectl apply -f argocd/vicevice-application.yaml
```

Verify the CD state:

```powershell
kubectl get application vicevice -n argocd
kubectl get pods -n vicevice
```

A healthy deployment reports `Synced` and `Healthy`. Argo CD reconciles manual drift because `selfHeal` is enabled.

## Deploy to Kubernetes

Prerequisites: a Kubernetes cluster, `kubectl`, a default StorageClass, and an Nginx Ingress controller.

For Docker Desktop, install ingress-nginx once:

```powershell
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/cloud/deploy.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s
```

Deploy all application resources with Kustomize:

```powershell
kubectl apply -k k8s
kubectl get all,pvc,ingress -n vicevice
```

The manifests create the following resources in the dedicated `vicevice` namespace:

- React frontend Deployment with two replicas and a ClusterIP Service
- Spring Boot backend Deployment with ConfigMap, Secret, PVC and ClusterIP Service
- PostgreSQL StatefulSet with a headless Service, ConfigMap, Secret and volume claim template
- Nginx Ingress for the `vicevice.local` host

The committed Secret contains a demo-only password. Replace it before deploying outside a local development cluster.

Test the Ingress without changing the system hosts file:

```powershell
curl.exe --resolve vicevice.local:80:127.0.0.1 http://vicevice.local/
```

For browser access on Windows, add `127.0.0.1 vicevice.local` to `C:\Windows\System32\drivers\etc\hosts` with administrator privileges, then open <http://vicevice.local>.

Remove only the application resources with:

```powershell
kubectl delete -k k8s
```

## Useful verification commands

```powershell
# Application tests
cd backend
.\mvnw.cmd test
cd ..\frontend
npm ci
npm run lint
npm run build

# Docker Compose health
cd ..
docker compose ps

# Kubernetes rollout and database state
kubectl rollout status deployment/backend -n vicevice
kubectl rollout status deployment/frontend -n vicevice
kubectl rollout status statefulset/postgres -n vicevice
kubectl exec -n vicevice postgres-0 -- psql -U vicevice -d vicevice -c "\dt"
```
