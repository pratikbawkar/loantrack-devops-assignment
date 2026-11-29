# LoanTrack

A small three-tier app: a static web page lists loans and adds new ones, a FastAPI backend serves them, and PostgreSQL stores them. It runs with Docker Compose and on a local Kubernetes cluster (minikube).

- **Frontend:** static HTML/CSS/JavaScript served by unprivileged nginx, which also proxies `/api/*` to the backend. It never talks to the database.
- **Backend:** Python / FastAPI with an async PostgreSQL connection pool. It keeps running and reconnects by itself if the database is down at startup or restarts.
- **Database:** PostgreSQL with one `loans` table, created and seeded from `db/migrations/`.

Other documents: [BRANCHING.md](BRANCHING.md) · [EVIDENCE.md](EVIDENCE.md) · [ISSUES.md](ISSUES.md) · [AI_USAGE.md](AI_USAGE.md) · [docs/DEMO.md](docs/DEMO.md)

## Tool versions used

| Tool | Version |
|---|---|
| Host OS | Windows 11, Git Bash / PowerShell |
| Docker Engine | 29.9.3 (Docker Desktop, WSL2) |
| Docker Compose | v5.7.1 |
| minikube | v1.39.0 (`docker` driver, `containerd` runtime) |
| Kubernetes (cluster) | v1.37.0 |
| kubectl | v1.35.2 |
| Python (backend image) | 3.12.16 (`python:3.12.16-slim-trixie`) |
| PostgreSQL | 17.12 (`postgres:17.12-alpine3.24`) |
| nginx (frontend image) | 1.30.6 (`nginxinc/nginx-unprivileged:1.30.6-alpine3.24`) |
| Node.js | 24.22.3, build stage only (`node --check`), not in the final image |

All image tags are pinned; nothing uses `latest`.

## Architecture

```text
 Docker Compose                                   Kubernetes (namespace "loantrack")

 Browser                                          Browser
   | http://localhost:8080                          | NodePort 30080 (minikube service / port-forward)
   v                                                v
 +-----------------------+                        +--------------------------------+
 | frontend (nginx) :8080|                        | Service frontend  80 -> 8080   |
 |  /          static    |                        |  Deployment frontend (2 pods)  |
 |  /healthz   200 ok    |                        +---------------+----------------+
 |  /api/* -> strip /api |                                        | HTTP /api/*
 +-----------+-----------+                                        v
             | HTTP backend:8000                  +--------------------------------+
             v                                    | Service backend  ClusterIP 8000|
 +-----------------------+                        |  Deployment backend (2 pods)   |
 | backend (FastAPI) :8000                        |  /healthz  /readyz  /loans     |
 |  /healthz  (no DB)    |                        +---------------+----------------+
 |  /readyz   (SELECT 1) |                                        | SQL (pooled)
 +-----------+-----------+                                        v
             | SQL  db:5432                       +--------------------------------+
             v                                    | Service postgres ClusterIP 5432|
 +-----------------------+                        |  StatefulSet postgres-0 + PVC  |
 | db (PostgreSQL 17)    |                        +--------------------------------+
 |  volume: pgdata       |
 |  :5432, not published |
 +-----------------------+
```

Traffic flows browser -> frontend -> backend -> database. Only the frontend is reachable from outside. The database accepts connections only from the backend (the Compose network `loantrack-net`, or the `postgres` ClusterIP Service). nginx removes the `/api` prefix: the browser calls `/api/loans`, the backend serves `/loans`.

## Run with Docker Compose

Needs Docker with Compose. Configuration comes from a git-ignored `.env` created from the example (dummy values):

```bash
git clone https://github.com/pratikbawkar/loantrack-devops-assignment.git
cd loantrack-devops-assignment
cp .env.example .env
docker compose up -d --build
```

Open <http://localhost:8080>. If port 8080 is taken, set `FRONTEND_HOST_PORT` in `.env`. Change `POSTGRES_PASSWORD` in your own `.env`; never commit it.

```bash
docker compose ps                          # db, backend and frontend should be (healthy)
curl -s http://localhost:8080/api/readyz   # backend readiness through the proxy
docker compose logs -f backend             # retry and recovery messages
docker compose exec db psql -U loantrack_user -d loantrack -c "SELECT * FROM loans ORDER BY id;"
docker compose down                        # stop; data stays in the pgdata volume
docker compose down -v                     # also delete the volume; the DB is re-created and re-seeded on next up
```

**Migrations:** `db/migrations/` is mounted at `/docker-entrypoint-initdb.d/`. The PostgreSQL image runs `001_create_loans.sql` then `002_seed_loans.sql` automatically, only when the data volume is empty. No manual SQL is needed.

## Run on Kubernetes (minikube)

Needs Docker running, `minikube` and `kubectl`.

**One command**, from an empty or existing cluster (safe to run again):

```bash
./scripts/deploy.sh
```

The script starts minikube if needed, builds both images with Docker and loads them into minikube, applies the namespace, ConfigMaps and manifests in order, creates the database Secret if it does not exist, waits for every rollout and prints how to open the app. All `kubectl` calls use the `minikube` context. To deploy another image tag: `IMAGE_TAG=v2 ./scripts/deploy.sh`.

**Open the app:**

```bash
minikube service frontend -n loantrack                  # prints a localhost URL; keep the terminal open
# or
kubectl -n loantrack port-forward svc/frontend 8081:80  # then open http://localhost:8081
```

**Secret:** the real Secret is never committed (`k8s/secret.yaml` is git-ignored; `k8s/secret.example.yaml` has dummy values). On the first run `deploy.sh` generates a random password if no Secret exists. To create it yourself, after the namespace exists:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl -n loantrack create secret generic loantrack-db \
  --from-literal=POSTGRES_USER=loantrack_user \
  --from-literal=POSTGRES_PASSWORD="$(openssl rand -hex 24)"
```

**Useful commands:**

```bash
kubectl -n loantrack get all
kubectl -n loantrack scale deployment/backend --replicas=3
kubectl -n loantrack rollout status deployment/backend
kubectl -n loantrack rollout undo deployment/backend
kubectl -n loantrack logs deploy/backend
kubectl -n loantrack describe pod <pod>
```

## Design decisions

- **Backend base image:** `python:3.12.16-slim-trixie` (Debian, glibc): `psycopg[binary]` installs from a prebuilt wheel there, so no compiler is needed; the final image is 220 MB.
- **Layer-cache boundary:** `requirements.txt` is installed into a virtualenv in a build stage before `app/` is copied, so a source-only change re-runs just the final `COPY app/` layer and the dependency layers stay cached.
- **StatefulSet vs Deployment for Postgres:** a StatefulSet gives the database a stable name (`postgres-0`) and a per-pod PersistentVolumeClaim that is re-attached when the pod is recreated, while a Deployment's rolling update could start a second pod against the same volume.
- **Liveness vs readiness:** a failing liveness probe restarts the container, while a failing readiness probe only removes the pod from the Service; so backend liveness is `/healthz` (never touches the database) and readiness is `/readyz` (`SELECT 1`).
- **Memory vs CPU limit:** a container that exceeds its memory limit is killed by the OOM killer (`OOMKilled`, exit code 137) and restarted, while one that wants more CPU than its limit is only throttled, not killed.
- **Base64 in a Secret:** base64 is a reversible encoding, not encryption, so anyone who can read the Secret can decode it; in production I would use etcd encryption at rest with RBAC and an external secret manager (for example Vault or a cloud secret service) synced in by the External Secrets Operator.

## Notes

- Local single-node cluster; one PostgreSQL replica, no backups.
- With the `docker` driver on Windows and macOS the node IP is not routable from the host, so use `minikube service` or `port-forward` to reach NodePort 30080.
- The Compose database service is named `db`; in Kubernetes it is the `postgres` Service. The backend reads the host from `DB_HOST`.
- No TLS and no authentication; this is a learning environment.
- Use `/api/loans` without a trailing slash; `/api/loans/` is redirected to a URL without the `/api` prefix.
- Backend tests: `cd backend && pip install -r requirements-dev.txt && python -m pytest`. Integration tests are skipped unless `TEST_DATABASE_URL` points at a separate throwaway database.
