# Evidence

Commands and outputs from real runs on the development machine (Windows 11, Docker Desktop, minikube). Terminal text is pasted verbatim from saved output files; screenshots are in `docs/screenshots/`. Where a tool printed noise that is not part of the result, it is called out next to the output.
How some commands were run: bash-style commands were run from Git Bash. `kubectl run ... --rm -i` sometimes drops the first output lines before it attaches, so counts from those loops can be slightly below the number of requests sent (noted where it happens). Screenshots were taken with a throwaway headless-Chromium script that drives the real page (types in the form, clicks "Add loan"); the script is not part of the repository.

## Contents

1. [Environment and versions](#1-environment-and-versions)
2. [Part B: Docker](#2-part-b-docker)
3. [Part C: three-tier connectivity on Docker Compose](#3-part-c-three-tier-connectivity-on-docker-compose)
4. [Part D: Kubernetes](#4-part-d-kubernetes)
5. [Tests](#5-tests)
6. [Part A: Git](#6-part-a-git)

## 1. Environment and versions

```text
$ docker version --format "client={{.Client.Version}} server={{.Server.Version}}"
client=29.9.3 server=29.9.3 (linux/amd64)
$ docker compose version
Docker Compose version v5.7.1
$ minikube version
minikube version: v1.39.0
$ kubectl version
Client Version: v1.35.2
Server Version: v1.37.0
$ minikube profile list (driver/runtime)
$ python (backend image)
Python 3.12.16
$ postgres
postgres (PostgreSQL) 17.12
$ nginx (frontend image)
nginx version: nginx/1.30.6
$ OS
Microsoft Windows [Version 10.0.26200.9974]
$ git --version
git version 2.56.1.windows.1
```

Cluster used for Part D: **minikube v1.39.0** (driver `docker`, runtime `containerd`), Kubernetes v1.37.0. No kind, k3d or cloud cluster was used. A kubeconfig entry for an unrelated cloud cluster exists on this machine; it was never used: every command here and in `scripts/deploy.sh` names the context `minikube` explicitly.

## 2. Part B: Docker

### B1 - Dockerfile checks: pinned tags, multi-stage, non-root, healthcheck, `.dockerignore`, no build tools in the final image

```text
$ grep -nE "^(FROM|USER|HEALTHCHECK|EXPOSE|ARG)" backend/Dockerfile frontend/Dockerfile
backend/Dockerfile:4:FROM python:3.12.16-slim-trixie AS build
backend/Dockerfile:20:FROM python:3.12.16-slim-trixie AS runtime
backend/Dockerfile:23:ARG APP_VERSION=dev
backend/Dockerfile:38:USER 10001:10001
backend/Dockerfile:40:EXPOSE 8000
backend/Dockerfile:43:HEALTHCHECK --interval=10s --timeout=3s --start-period=15s --start-interval=2s --retries=3 \
frontend/Dockerfile:5:FROM node:24.22.3-alpine3.24 AS build
frontend/Dockerfile:16:FROM nginxinc/nginx-unprivileged:1.30.6-alpine3.24
frontend/Dockerfile:28:USER root
frontend/Dockerfile:34:USER 101:101
frontend/Dockerfile:36:EXPOSE 8080
frontend/Dockerfile:38:HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \

$ grep -rn ":latest\|FROM .*:latest" backend/Dockerfile frontend/Dockerfile docker-compose.yml k8s/   (must print nothing)
(end - nothing above means no unpinned images)

$ cat backend/.dockerignore | grep -v "^#"
.git
.gitignore
.env
.env.*
Dockerfile
.dockerignore
.venv
venv
__pycache__
*.py[cod]
.pytest_cache
tests
pytest.ini
requirements-dev.txt

$ cat frontend/.dockerignore | grep -v "^#"
.git
.gitignore
.env
.env.*
Dockerfile
.dockerignore
node_modules
npm-debug.log*
.cache
dist
build
coverage
*.log

$ docker run --rm --entrypoint sh loantrack-backend:v1 -c "ls /app /app/app; pip --version; ls /opt/venv/lib/python3.12/site-packages | grep -iE ^(pip|setuptools|wheel|pytest|httpx)"
/app:
app

/app/app:
__init__.py
config.py
db.py
loans.py
main.py
middleware.py
schemas.py
/usr/local/bin/pip
site-packages: no pip/setuptools/wheel/pytest/httpx
no compiler/build tools
uid=10001(app) gid=10001(app) groups=10001(app)

$ docker run --rm --entrypoint sh loantrack-frontend:v1 -c "find /usr/share/nginx/html -type f; which node npm; id"
/usr/share/nginx/html/50x.html
/usr/share/nginx/html/css/styles.css
/usr/share/nginx/html/index.html
/usr/share/nginx/html/js/app.js
no node/npm in the final image
uid=101(nginx) gid=101(nginx) groups=101(nginx)

$ docker inspect --format "{{json .Config.Healthcheck}}" loantrack-backend:v1
{"Test":["CMD","python","-c","import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"],"Interval":10000000000,"Timeout":3000000000,"StartPeriod":15000000000,"StartInterval":2000000000,"Retries":3}
$ docker inspect --format "user={{.Config.User}}" loantrack-backend:v1 loantrack-frontend:v1
$ docker inspect --format "{{.Config.User}}" for both images
loantrack-backend:v1  user=10001:10001
loantrack-frontend:v1  user=101:101

$ docker run --rm --entrypoint sh loantrack-backend:v1 -c "pip --version; ls -d /opt/venv/lib/python3.12/site-packages/pip*"   (pip comes from the base image, not our venv)
pip 25.0.1 from /usr/local/lib/python3.12/site-packages/pip (python 3.12)
ls: cannot access '/opt/venv/lib/python3.12/site-packages/pip*': No such file or directory
```

Note: the base image `python:3.12-slim` itself contains `pip` (`/usr/local/bin/pip`); the virtualenv that is copied into the final image does not, and there is no compiler.

### B1 - image sizes (backend limit: 300 MB), `whoami`, health, network and volume

The images were built by `docker compose up -d` on a clean copy of the repository (images deleted first). Backend: **220 MB** (220,118,917 bytes when measured earlier); frontend: 90.2 MB.

```text
$ docker compose ps
NAME                   IMAGE                       STATUS                            PORTS
loantrack-backend-1    loantrack-backend:v1        Up 6 seconds (healthy)            8000/tcp
loantrack-db-1         postgres:17.12-alpine3.24   Up 12 seconds (healthy)           5432/tcp
loantrack-frontend-1   loantrack-frontend:v1       Up 3 seconds (health: starting)   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp

$ docker images (loantrack)
REPOSITORY                             TAG                   IMAGE ID       SIZE
loantrack-backend                      v1                    bed282bae97b   220MB
loantrack-frontend                     v1                    1911c49766be   90.2MB

$ docker exec loantrack-backend-1 whoami
app
$ docker exec loantrack-backend-1 id
uid=10001(app) gid=10001(app) groups=10001(app)
$ docker exec loantrack-frontend-1 whoami
nginx
$ docker exec loantrack-frontend-1 id
uid=101(nginx) gid=101(nginx) groups=101(nginx)

$ docker inspect --format "{{.Name}} health={{.State.Health.Status}}" (all three)
/loantrack-db-1 health=healthy
/loantrack-backend-1 health=healthy
/loantrack-frontend-1 health=healthy

$ docker network inspect loantrack-net (containers)
loantrack-frontend-1 loantrack-db-1 loantrack-backend-1 

$ docker volume ls (loantrack)
DRIVER    VOLUME NAME
local     loantrack_pgdata
```

### B1 - layer order: a source change reuses the cached dependency layer

Run on a temporary copy of the repository. In the second build only `COPY app/` is re-run (the dependency steps are followed by `CACHED`); in the third build, after changing `requirements.txt`, the install layer is rebuilt. Each `CACHED` line follows the step it refers to.

```text
$ docker build -t loantrack-backend:cache-test backend            (baseline: everything already built earlier)
[internal] load build definition from Dockerfile
[auth] docker/dockerfile:pull token for registry-1.docker.io
[internal] load metadata for docker.io/library/python:3.12.16-slim-trixie
[auth] library/python:pull token for registry-1.docker.io
[internal] load metadata for docker.io/library/python:3.12.16-slim-trixie
[internal] load .dockerignore
[internal] load build context
[build 1/4] FROM docker.io/library/python:3.12.16-slim-trixie@sha256:191083cdf6c7bda8c76158983163ead5d5cf7b77cf3033e805bb0f5296f51b4b
[build 2/4] RUN python -m venv --without-pip /opt/venv
[build 3/4] COPY requirements.txt /tmp/requirements.txt
[build 4/4] RUN pip --python /opt/venv/bin/python install -r /tmp/requirements.txt
[runtime 2/5] RUN groupadd --system --gid 10001 app  && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app
[runtime 3/5] WORKDIR /app
[runtime 4/5] COPY --from=build /opt/venv /opt/venv
[runtime 5/5] COPY app/ ./app/

$ echo "# edited" >> backend/app/loans.py     (change application source only; in the temp copy)
$ docker build -t loantrack-backend:cache-test backend            (after the source edit)
[internal] load build definition from Dockerfile
CACHED
[internal] load metadata for docker.io/library/python:3.12.16-slim-trixie
[internal] load .dockerignore
[internal] load build context
[build 1/4] FROM docker.io/library/python:3.12.16-slim-trixie@sha256:191083cdf6c7bda8c76158983163ead5d5cf7b77cf3033e805bb0f5296f51b4b
[build 3/4] COPY requirements.txt /tmp/requirements.txt
CACHED
[build 4/4] RUN pip --python /opt/venv/bin/python install -r /tmp/requirements.txt
CACHED
[runtime 2/5] RUN groupadd --system --gid 10001 app  && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app
CACHED
[runtime 3/5] WORKDIR /app
CACHED
[build 2/4] RUN python -m venv --without-pip /opt/venv
CACHED
[runtime 4/5] COPY --from=build /opt/venv /opt/venv
CACHED
[runtime 5/5] COPY app/ ./app/

$ echo "fastapi-extra-comment" >> backend/requirements.txt     (change the dependency list)
$ docker build ...                                              (after the requirements edit)
[internal] load build definition from Dockerfile
CACHED
[internal] load metadata for docker.io/library/python:3.12.16-slim-trixie
[internal] load .dockerignore
[internal] load build context
[build 1/4] FROM docker.io/library/python:3.12.16-slim-trixie@sha256:191083cdf6c7bda8c76158983163ead5d5cf7b77cf3033e805bb0f5296f51b4b
[build 2/4] RUN python -m venv --without-pip /opt/venv
CACHED
[build 3/4] COPY requirements.txt /tmp/requirements.txt
[build 4/4] RUN pip --python /opt/venv/bin/python install -r /tmp/requirements.txt
[runtime 2/5] RUN groupadd --system --gid 10001 app  && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app
CACHED
[runtime 3/5] WORKDIR /app
CACHED
[runtime 4/5] COPY --from=build /opt/venv /opt/venv
[runtime 5/5] COPY app/ ./app/
```

### B2 - Docker Compose acceptance on a clean copy: `cp .env.example .env` then `docker compose up -d`

Clean copy made from the files Git would track (`git ls-files --cached --others --exclude-standard`, so no `.env`), local images removed first. No other manual step.

```text
$ cp .env.example .env
$ docker compose up -d
 Image loantrack-backend:v1 Building 
 Image loantrack-frontend:v1 Building 
 Image loantrack-backend:v1 Built 
 Image loantrack-frontend:v1 Built 
 Volume loantrack_pgdata Creating 
 Network loantrack-net Creating 
 Volume loantrack_pgdata Created 
 Network loantrack-net Created 
 Container loantrack-db-1 Creating 
 Container loantrack-db-1 Created 
 Container loantrack-backend-1 Creating 
 Container loantrack-backend-1 Created 
 Container loantrack-frontend-1 Creating 
 Container loantrack-frontend-1 Created 
 Container loantrack-db-1 Starting 
 Container loantrack-db-1 Started 
 Container loantrack-db-1 Waiting 
 Container loantrack-db-1 Healthy 
 Container loantrack-backend-1 Starting 
 Container loantrack-backend-1 Started 
 Container loantrack-backend-1 Waiting 
 Container loantrack-backend-1 Healthy 
 Container loantrack-frontend-1 Starting 
 Container loantrack-frontend-1 Started 
```

Endpoints through nginx on port 8080: the `/api` prefix is removed by nginx; `/healthz` on the frontend is answered by nginx itself; the 307 is the backend redirecting a trailing slash (documented as a limitation in the README).

```text
$ curl -s -o /dev/null -w "%{http_code} %{content_type}\n" http://localhost:8080/
200 text/html
$ curl -s http://localhost:8080/healthz      # answered by nginx itself
HTTP/1.1 200 OK
ok
$ curl -si http://localhost:8080/api/healthz
HTTP/1.1 200 OK
x-served-by: fd3429a05581
x-app-version: v1
{"status":"ok","served_by":"fd3429a05581","version":"v1"}

$ curl -si http://localhost:8080/api/readyz
HTTP/1.1 200 OK
x-served-by: fd3429a05581
x-app-version: v1
{"status":"ready","database":"ok","served_by":"fd3429a05581","version":"v1"}

$ curl -s http://localhost:8080/api/loans | python (count + first row)
6 loans; newest: {'id': 6, 'borrower_name': 'Ananya Iyer', 'loan_amount': '3325000.25', 'property_city': 'Chennai', 'status': 'PENDING'}
$ curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/loans/   (trailing slash)
307
```

## 3. Part C: three-tier connectivity on Docker Compose

### Add a loan in the UI, then show the same row with `psql` in the DB container

The browser script filled the form, clicked "Add loan", and saw the table go from 6 to 7 rows; the footer shows the serving container and version.

```text
[docker] page title: 'LoanTrack'
[docker] rows in table before: 6  (count label: '(6)')
[docker] footer before: served-by='fd3429a05581' version='v1'
[docker] success message: 'Loan #7 for UI Docker Borrower added with status PENDING.'
[docker] rows in table after: 7
[docker] newest row: ['7', 'UI Docker Borrower', '2,500,000.00', 'Nashik', 'PENDING', 'Nov 27, 2026, 11:59 AM']
[docker] footer after: served-by='fd3429a05581' version='v1'
[docker] browser API calls: ['GET /api/loans -> 200', 'POST /api/loans -> 201', 'GET /api/loans -> 200']
```

```text
$ docker compose exec db psql -U loantrack_user -d loantrack -c "SELECT id, borrower_name, loan_amount, property_city, status, created_at FROM loans WHERE borrower_name = 'UI Docker Borrower';"
 id |   borrower_name    | loan_amount | property_city | status  |          created_at           
----+--------------------+-------------+---------------+---------+-------------------------------
  7 | UI Docker Borrower |  2500000.00 | Nashik        | PENDING | 2026-11-27 11:59:20.414915+00
(1 row)

```

Screenshots: ![list before](docs/screenshots/ui-docker-1-list.png) ![after adding a loan](docs/screenshots/ui-docker-2-added.png)

### Database down: `/healthz` stays 200, `/readyz` returns 503, loan endpoints return 503, the backend keeps running

All services were stopped, then **only the backend and frontend were started, with the database still stopped** (backend started before the database).

```text
$ docker compose stop
 Container loantrack-frontend-1 Stopped 
 Container loantrack-backend-1 Stopped 
 Container loantrack-db-1 Stopped 
$ docker compose up -d --no-deps --force-recreate backend frontend   # database NOT running
 Container loantrack-backend-1 Recreated 
 Container loantrack-frontend-1 Recreated 
 Container loantrack-backend-1 Started 
 Container loantrack-frontend-1 Started 
$ docker compose ps
NAME                   STATUS
loantrack-backend-1    Up 3 seconds (healthy)
loantrack-db-1         Exited (0) 11 seconds ago
loantrack-frontend-1   Up Less than a second (health: starting)

```

```text
--- while PostgreSQL is down (db container stopped; backend started without it) ---
$ docker compose ps -a
NAME                   STATUS
loantrack-backend-1    Up 3 minutes (healthy)
loantrack-db-1         Exited (0) 3 minutes ago
loantrack-frontend-1   Up 3 minutes (healthy)
$ curl -s -w '%{http_code}' http://localhost:8080/api/healthz
HTTP 200  {"status":"ok","served_by":"73c8dec148b1","version":"v1"}
$ curl -s -w '%{http_code}' http://localhost:8080/api/readyz
HTTP 503  {"status":"not_ready","database":"unavailable","served_by":"73c8dec148b1","version":"v1"}
$ curl -s -w '%{http_code}' http://localhost:8080/api/loans
HTTP 503  {"detail":"database unavailable"}
$ docker inspect -f "{{.State.Health.Status}} restarts={{.RestartCount}}" loantrack-backend-1
healthy restarts=0
```

```text
[docker] error banner: 'The loan service is temporarily unavailable (database not reachable). Please try again shortly.'
[docker] footer: served-by='73c8dec148b1' version='v1'
```

Screenshot of what the user sees: ![outage](docs/screenshots/ui-docker-outage.png)

### Backend retry log and automatic recovery (database started later, backend never restarted)

`docker compose up -d db`, then the backend log. Retries back off 0.5 s, 1, 2, 4, 8, 16, 30, 30, ... and the log ends with the connection being established. `RestartCount` stays 0.

```text
$ docker compose up -d db
 Container loantrack-db-1 Started 
(readyz returned 200 after ~19s)
$ curl http://localhost:8080/api/readyz
HTTP 200  {"status":"ready","database":"ok","served_by":"73c8dec148b1","version":"v1"}
$ curl http://localhost:8080/api/loans  (count)
7 loans
$ docker inspect -f "{{.State.Health.Status}} restarts={{.RestartCount}} started={{.State.StartedAt}}" loantrack-backend-1
healthy restarts=0 started=2026-11-27T11:59:51.378094882Z

$ docker compose logs backend   (application lines; uvicorn access lines omitted)
INFO:     Started server process [1]
INFO:     Waiting for application startup.
2026-11-27T11:59:53+0000 INFO loantrack.db database pool opened in background; connectivity monitor started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
2026-11-27T11:59:55+0000 WARNING loantrack.db database not reachable: attempt=1 retry_in=0.5s error=TimeoutError
2026-11-27T11:59:58+0000 WARNING loantrack.db database not reachable: attempt=2 retry_in=1.0s error=TimeoutError
2026-11-27T12:00:01+0000 WARNING loantrack.db database not reachable: attempt=3 retry_in=2.0s error=TimeoutError
2026-11-27T12:00:05+0000 WARNING loantrack.db database not reachable: attempt=4 retry_in=4.0s error=TimeoutError
2026-11-27T12:00:11+0000 WARNING loantrack.db database not reachable: attempt=5 retry_in=8.0s error=TimeoutError
2026-11-27T12:00:21+0000 WARNING loantrack.db database not reachable: attempt=6 retry_in=16.0s error=TimeoutError
2026-11-27T12:00:39+0000 WARNING loantrack.db database not reachable: attempt=7 retry_in=30.0s error=TimeoutError
2026-11-27T12:00:57+0000 WARNING loantrack.api database unavailable: path=/loans error=PoolTimeout
2026-11-27T12:01:11+0000 WARNING loantrack.db database not reachable: attempt=8 retry_in=30.0s error=TimeoutError
2026-11-27T12:01:43+0000 WARNING loantrack.db database not reachable: attempt=9 retry_in=30.0s error=TimeoutError
2026-11-27T12:02:15+0000 WARNING loantrack.db database not reachable: attempt=10 retry_in=30.0s error=TimeoutError
2026-11-27T12:02:27+0000 WARNING loantrack.api database unavailable: path=/loans error=PoolTimeout
2026-11-27T12:02:47+0000 WARNING loantrack.db database not reachable: attempt=11 retry_in=30.0s error=TimeoutError
2026-11-27T12:02:53+0000 WARNING loantrack.api database unavailable: path=/loans error=PoolTimeout
2026-11-27T12:03:10+0000 WARNING loantrack.api database unavailable: path=/loans error=PoolTimeout
2026-11-27T12:03:19+0000 WARNING loantrack.db database not reachable: attempt=12 retry_in=30.0s error=TimeoutError
2026-11-27T12:03:51+0000 WARNING loantrack.db database not reachable: attempt=13 retry_in=30.0s error=TimeoutError
2026-11-27T12:04:21+0000 INFO loantrack.db database connectivity established after 13 failed attempt(s)
```

### `docker compose down` then `up`: data survives; then `down -v`

One line on `down -v`: **it also deleted the named volume `loantrack_pgdata`, so the next `up` initialised an empty database again from `db/migrations/` (6 seed rows) and the loan added through the UI was gone.**

```text
$ docker exec loantrack-db-1 psql ... (before)
7 rows; UI row present: 1

$ docker compose down
 Container loantrack-frontend-1 Removed 
 Container loantrack-backend-1 Removed 
 Container loantrack-db-1 Removed 
 Network loantrack-net Removing 
 Network loantrack-net Removed 
$ docker volume ls --filter name=loantrack_pgdata
loantrack_pgdata
$ docker compose up -d
 Container loantrack-backend-1 Started 
 Container loantrack-backend-1 Healthy 
 Container loantrack-frontend-1 Started 
$ docker exec loantrack-db-1 psql ... (after down/up)
7 rows; UI row present: 1

$ docker compose down -v
 Container loantrack-frontend-1 Removed 
 Container loantrack-backend-1 Removed 
 Container loantrack-db-1 Removed 
 Network loantrack-net Removing 
 Volume loantrack_pgdata Removing 
 Volume loantrack_pgdata Removed 
 Network loantrack-net Removed 
$ docker volume ls --filter name=loantrack_pgdata
(no output = volume deleted)
$ docker compose up -d
 Container loantrack-db-1 Healthy 
 Container loantrack-backend-1 Started 
 Container loantrack-backend-1 Healthy 
 Container loantrack-frontend-1 Started 
$ docker exec loantrack-db-1 psql ... (after down -v / up)
6 rows; UI row present: 0
$ docker compose logs db | grep docker-entrypoint-initdb.d
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/001_create_loans.sql
CREATE TABLE
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/002_seed_loans.sql
INSERT 0 6
```

## 4. Part D: Kubernetes

### Cluster start

```text
* minikube v1.39.0 on Microsoft Windows 11 Home 25H2
* Using the docker driver based on user configuration
* Using Docker Desktop driver with root privileges
* Starting "minikube" primary control-plane node in "minikube" cluster
* Pulling base image v0.0.51 ...
* Preparing Kubernetes v1.37.0 on containerd 2.3.4 ...
* Configuring CNI (Container Networking Interface) ...
* Verifying Kubernetes components...
  - Using image gcr.io/k8s-minikube/storage-provisioner:v5
* Enabled addons: storage-provisioner, default-storageclass

! C:\ProgramData\chocolatey\bin\kubectl.exe is version 1.35.2, which may have incompatibilities with Kubernetes 1.37.0.
  - Want kubectl v1.37.0? Try 'minikube kubectl -- get pods -A'
* Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default

real	1m42.895s
user	0m0.030s
sys	0m0.000s
minikube start exit=0
```

### E2 - one-command deploy from an empty cluster (`./scripts/deploy.sh`)

Before this run the namespace was deleted and no `loantrack` images existed in minikube. Docker build progress lines are omitted from the output below. The first attempt of this script failed; see [ISSUES.md](ISSUES.md) entry 1 and the diagnosis output at the end of this section.

```text
$ ./scripts/deploy.sh   (empty cluster: no namespace, no images, no PVC)
==> Checking prerequisites
==> Building images and loading them into minikube (tag: v1)
loaded into minikube: loantrack-backend:v1
loaded into minikube: loantrack-frontend:v1
==> Namespace and configuration
namespace/loantrack created
configmap/loantrack-config created
configmap/postgres-migrations created
==> Database Secret
no k8s/secret.yaml and no existing Secret - generating a random password
secret/loantrack-db created
==> PostgreSQL (StatefulSet)
service/postgres-headless created
service/postgres created
statefulset.apps/postgres created
Waiting for 1 pods to be ready...
partitioned roll out complete: 1 new pods have been updated...
==> Backend
deployment.apps/backend created
service/backend created
Waiting for deployment "backend" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "backend" rollout to finish: 1 of 2 updated replicas are available...
deployment "backend" successfully rolled out
==> Frontend
deployment.apps/frontend created
service/frontend created
Waiting for deployment "frontend" rollout to finish: 0 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "frontend" rollout to finish: 1 of 2 updated replicas are available...
deployment "frontend" successfully rolled out
==> Deployed
NAME                           READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
pod/backend-5776469f55-8dbk2   1/1     Running   0          24s   10.244.0.8    minikube   <none>           <none>
pod/backend-5776469f55-g92vq   1/1     Running   0          24s   10.244.0.7    minikube   <none>           <none>
pod/frontend-d8f849bc9-cckx2   1/1     Running   0          8s    10.244.0.10   minikube   <none>           <none>
pod/frontend-d8f849bc9-cqn8x   1/1     Running   0          8s    10.244.0.9    minikube   <none>           <none>
pod/postgres-0                 1/1     Running   0          31s   10.244.0.6    minikube   <none>           <none>
NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE   SELECTOR
service/backend             ClusterIP   10.111.239.80    <none>        8000/TCP       24s   app.kubernetes.io/name=backend
service/frontend            NodePort    10.106.103.197   <none>        80:30080/TCP   8s    app.kubernetes.io/name=frontend
service/postgres            ClusterIP   10.111.224.29    <none>        5432/TCP       32s   app.kubernetes.io/name=postgres
service/postgres-headless   ClusterIP   None             <none>        5432/TCP       32s   app.kubernetes.io/name=postgres
Open the app (keep that terminal open while you use it):
  minikube service frontend -n loantrack
or:
  kubectl --context minikube -n loantrack port-forward svc/frontend 8081:80   ->  http://localhost:8081
real	1m49.343s
user	0m0.868s
sys	0m1.197s
exit=0
```

Second run (idempotency): `unchanged` for objects that did not change, the Secret is kept, the database pod is **not** restarted (`postgres-0` keeps its age and the same PVC), the Deployments are restarted to pick up rebuilt images and every rollout completes.

```text
$ ./scripts/deploy.sh   (second run, nothing changed: idempotency check)
==> Checking prerequisites
==> Building images and loading them into minikube (tag: v1)
loaded into minikube: loantrack-backend:v1
loaded into minikube: loantrack-frontend:v1
==> Namespace and configuration
namespace/loantrack unchanged
configmap/loantrack-config unchanged
configmap/postgres-migrations unchanged
==> Database Secret
Secret loantrack-db already exists - keeping it (the database was initialised with it)
==> PostgreSQL (StatefulSet)
service/postgres-headless unchanged
service/postgres unchanged
statefulset.apps/postgres configured
partitioned roll out complete: 1 new pods have been updated...
==> Backend
deployment.apps/backend unchanged
service/backend unchanged
deployment.apps/backend restarted
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
==> Frontend
deployment.apps/frontend unchanged
service/frontend unchanged
deployment.apps/frontend restarted
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "frontend" rollout to finish: 1 old replicas are pending termination...
deployment "frontend" successfully rolled out
==> Deployed
NAME                           READY   STATUS        RESTARTS   AGE    IP            NODE       NOMINATED NODE   READINESS GATES
pod/backend-589c786fc6-hvslw   1/1     Running       0          30s    10.244.0.11   minikube   <none>           <none>
pod/backend-589c786fc6-zlbrm   1/1     Running       0          23s    10.244.0.12   minikube   <none>           <none>
pod/frontend-6658b7f5-9vppl    1/1     Running       0          14s    10.244.0.13   minikube   <none>           <none>
pod/frontend-6658b7f5-np6vt    1/1     Running       0          7s     10.244.0.14   minikube   <none>           <none>
pod/frontend-d8f849bc9-cqn8x   1/1     Terminating   0          91s    10.244.0.9    minikube   <none>           <none>
pod/postgres-0                 1/1     Running       0          114s   10.244.0.6    minikube   <none>           <none>
NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE    SELECTOR
service/backend             ClusterIP   10.111.239.80    <none>        8000/TCP       107s   app.kubernetes.io/name=backend
service/frontend            NodePort    10.106.103.197   <none>        80:30080/TCP   91s    app.kubernetes.io/name=frontend
service/postgres            ClusterIP   10.111.224.29    <none>        5432/TCP       115s   app.kubernetes.io/name=postgres
service/postgres-headless   ClusterIP   None             <none>        5432/TCP       115s   app.kubernetes.io/name=postgres
Open the app (keep that terminal open while you use it):
  minikube service frontend -n loantrack
or:
  kubectl --context minikube -n loantrack port-forward svc/frontend 8081:80   ->  http://localhost:8081
real	1m17.745s
user	0m0.883s
sys	0m1.069s
exit=0
```

### D3 - DNS and database connectivity from a backend pod; the database is not exposed

Fully qualified name of the database Service: **`postgres.loantrack.svc.cluster.local`**. The first `cat /etc/resolv.conf` failed because Git Bash rewrote the path; it was re-run with path conversion disabled and its output is at the end of this block.

```text
=== D3: resolve and connect to the database Service by DNS name, from backend pod backend-589c786fc6-hvslw ===

$ kubectl exec backend-589c786fc6-hvslw -- getent hosts postgres.loantrack.svc.cluster.local
10.111.224.29   postgres.loantrack.svc.cluster.local

$ kubectl get svc postgres   (ClusterIP shown above must match)
NAME       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE     SELECTOR
postgres   ClusterIP   10.111.224.29   <none>        5432/TCP   2m15s   app.kubernetes.io/name=postgres

$ kubectl exec backend-589c786fc6-hvslw -- getent hosts postgres        (short name works in-namespace via search domains)
10.111.224.29   postgres.loantrack.svc.cluster.local

$ kubectl exec backend-589c786fc6-hvslw -- cat /etc/resolv.conf
cat: 'C:/Program Files/Git/etc/resolv.conf': No such file or directory
command terminated with exit code 1

$ kubectl exec backend-589c786fc6-hvslw -- python -c <connect with the pod's own env, print server info, never the password>
configured host : postgres (from ConfigMap)
connected       : database=loantrack user=loantrack_user server_ip=10.244.0.6/32 port=5432
server          : PostgreSQL 17.12

=== Migrations and seed data applied automatically inside postgres-0 ===
$ kubectl logs postgres-0 | grep initdb.d
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/001_create_loans.sql
CREATE TABLE
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/002_seed_loans.sql
INSERT 0 6
$ kubectl exec postgres-0 -- psql ... -c '\d loans' and row count
                                        Table "public.loans"
    Column     |           Type           | Collation | Nullable |              Default              
---------------+--------------------------+-----------+----------+-----------------------------------
 id            | integer                  |           | not null | nextval('loans_id_seq'::regclass)
 borrower_name | text                     |           | not null | 
 loan_amount   | numeric(14,2)            |           | not null | 
 property_city | text                     |           |          | 
 status        | text                     |           | not null | 'PENDING'::text
 created_at    | timestamp with time zone |           | not null | now()
Indexes:
    "loans_pkey" PRIMARY KEY, btree (id)

 seed_rows 
-----------
         6
(1 row)


=== Database is not exposed outside the cluster ===
$ kubectl get svc,sts -o custom-columns for exposure
NAME                TYPE        CLUSTER-IP       NODEPORT
backend             ClusterIP   10.111.239.80    <none>
frontend            NodePort    10.106.103.197   30080
postgres            ClusterIP   10.111.224.29    <none>
postgres-headless   ClusterIP   None             <none>
$ kubectl get pod postgres-0 -o jsonpath hostPort/hostNetwork
hostPort= hostNetwork=
$ minikube ssh -- (from the node) test TCP 192.168.49.2:5432 (would be the NodePort/hostPort path) vs 192.168.49.2:30080 (frontend NodePort)
bash: connect: Connection refused
bash: line 1: /dev/tcp/192.168.49.2/5432: Connection refused
192.168.49.2:5432 closed/refused
192.168.49.2:30080 OPEN

$ kubectl exec backend-589c786fc6-hvslw -- cat /etc/resolv.conf
search loantrack.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

### D3 - the exact command that opens the application

`minikube service frontend -n loantrack` (add `--url` to print the address instead of opening a browser). With the `docker` driver on Windows the command keeps a tunnel open, so the terminal must stay open. The page and the API were then requested through the printed address:

```text
$ minikube service frontend -n loantrack --url     (left running: it is a tunnel)
http://127.0.0.1:60102
! Because you are using a Docker driver on windows, the terminal needs to be open to run it.

$ curl -s -o /dev/null -w '%{http_code} %{content_type}' http://127.0.0.1:60102/
200 text/html
$ curl -si http://127.0.0.1:60102/api/readyz
HTTP/1.1 200 OK
x-served-by: backend-bf4b46b68-w5l2h
x-app-version: v1
{"status":"ready","database":"ok","served_by":"backend-bf4b46b68-w5l2h","version":"v1"}
```

### D4 - scale the backend to three replicas

```text
$ kubectl -n loantrack scale deployment/backend --replicas=3
deployment.apps/backend scaled
$ kubectl -n loantrack rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 2 of 3 updated replicas are available...
deployment "backend" successfully rolled out
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend -o wide
NAME                       READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
backend-589c786fc6-gfrj6   1/1     Running   0          7s    10.244.0.15   minikube   <none>           <none>
backend-589c786fc6-hvslw   1/1     Running   0          73s   10.244.0.11   minikube   <none>           <none>
backend-589c786fc6-zlbrm   1/1     Running   0          66s   10.244.0.12   minikube   <none>           <none>
$ kubectl -n loantrack get endpoints backend
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME      ENDPOINTS                                            AGE
backend   10.244.0.11:8000,10.244.0.12:8000,10.244.0.15:8000   2m30s
```

### D4 - requests served by more than one pod

Counts per pod name from 30 requests each. Totals are slightly below 30 (28 and 26) because `kubectl run -i` loses the first lines before it attaches.

```text
=== D4.3: repeated requests served by more than one pod ===
$ kubectl run curl-lb --rm -i --restart=Never --image=curlimages/curl:8.17.0 -- sh -c 'for i in $(seq 1 30); do curl -s http://backend:8000/healthz; echo; done' | count by served_by
      8 "served_by":"backend-589c786fc6-gfrj6"
     12 "served_by":"backend-589c786fc6-hvslw"
      8 "served_by":"backend-589c786fc6-zlbrm"

$ same, through the frontend NodePort path (nginx -> backend Service), reading the X-Served-By header
      4 x-served-by: backend-589c786fc6-gfrj6
     15 x-served-by: backend-589c786fc6-hvslw
      7 x-served-by: backend-589c786fc6-zlbrm

$ kubectl get pods -l app.kubernetes.io/name=backend   (names for comparison)
backend-589c786fc6-gfrj6
backend-589c786fc6-hvslw
backend-589c786fc6-zlbrm
```

### D4 - build a `:v2` image and load it into the cluster

```text
$ docker build --build-arg APP_VERSION=v2 -t loantrack-backend:v2 backend
#15 unpacking to docker.io/library/loantrack-backend:v2 1.6s done
#15 DONE 4.6s
$ minikube image load loantrack-backend:v2
$ minikube image ls | grep loantrack-backend
docker.io/library/loantrack-backend:v2
docker.io/library/loantrack-backend:v1
```

### D4 - rolling update to `:v2` (`kubectl rollout status`), then `kubectl rollout undo`

First measurement (before the `preStop` fix). A probe pod sent a request every 0.5 s through nginx to the backend during all of this. The `warning: couldn't attach` line is a kubectl artefact, not an application error.

```text
=== D4.5-6: rolling update to :v2 (probe running: 2 requests/s through nginx -> backend) ===
start: 17:49:51
$ kubectl -n loantrack set image deployment/backend backend=loantrack-backend:v2
deployment.apps/backend image updated
$ kubectl -n loantrack rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
end:   17:50:11
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend
NAME                       READY   STATUS        RESTARTS   AGE
backend-589c786fc6-zlbrm   1/1     Terminating   0          2m48s
backend-77d4698b47-f4wqr   1/1     Running       0          8s
backend-77d4698b47-kwq8t   1/1     Running       0          15s
backend-77d4698b47-mzh9j   1/1     Running       0          21s
$ kubectl -n loantrack get deployment backend -o jsonpath={.spec.template.spec.containers[0].image}
loantrack-backend:v2
$ kubectl -n loantrack rollout history deployment/backend
deployment.apps/backend 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>

$ curl -si http://frontend/api/healthz  (from inside the cluster)
warning: couldn't attach to pod/curl-v2, falling back to streaming logs: unable to upgrade connection: container curl-v2 not found in pod curl-v2_loantrack
HTTP/1.1 200 OK
x-served-by: backend-77d4698b47-mzh9j
x-app-version: v2
```

```text
=== D4.7: rollout undo (probe still running) ===
start: 17:50:20
$ kubectl -n loantrack rollout undo deployment/backend
deployment.apps/backend rolled back
$ kubectl -n loantrack rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
end:   17:50:41
$ kubectl -n loantrack get deployment backend -o jsonpath={.spec.template.spec.containers[0].image}
loantrack-backend:v1
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend
NAME                       READY   STATUS      RESTARTS   AGE
backend-589c786fc6-6dzzh   1/1     Running     0          15s
backend-589c786fc6-6rlq5   1/1     Running     0          22s
backend-589c786fc6-87tlk   1/1     Running     0          8s
backend-77d4698b47-mzh9j   0/1     Completed   0          51s
$ kubectl -n loantrack rollout history deployment/backend
deployment.apps/backend 
REVISION  CHANGE-CAUSE
1         <none>
3         <none>
4         <none>

$ curl -si http://frontend/api/healthz  (from inside the cluster)
HTTP/1.1 200 OK
x-served-by: backend-589c786fc6-6dzzh
x-app-version: v1
```

**What a user experiences mid-rollout, and what controls it:** requests keep being answered, with v1 and v2 answers interleaved while the pods are replaced one at a time; availability is controlled by the Deployment's `strategy.rollingUpdate.maxUnavailable` (0) and `maxSurge` (1) together with the readiness probe (a new pod only receives traffic once `/readyz` passes) and, for in-flight requests on terminating pods, the `preStop` hook.

#### Measured result - before the `preStop` fix (360 requests, rollout and undo)

Each line is a run of identical results: count, HTTP status, `X-App-Version` (`-` = no response header). **5 of 360 requests failed** (3 x HTTP 502, 2 x no response within 3 s), in short bursts during the two rollouts.

```text
=== User experience during rollout v1->v2 and undo v2->v1: 360 requests, one every ~0.5 s, through nginx -> backend Service ===
(each line = consecutive identical results: count, HTTP status, X-App-Version)
   42 x  200 v1
    1 x  200 v2
    4 x  200 v1
    1 x  200 v2
    5 x  200 v1
    1 x  200 v2
    1 x  502 -
    1 x  200 v1
    1 x  200 v2
    5 x  200 v1
   37 x  200 v2
    1 x  200 v1
    5 x  200 v2
    1 x  200 v1
    3 x  200 v2
    1 x  200 v1
    2 x  200 v2
    1 x  502 -
    1 x  FAIL -
    5 x  200 v1
    1 x  200 v2
    1 x  502 -
    1 x  FAIL -
  238 x  200 v1

totals by status:
    355 200
      3 502
      2 FAIL
totals by version:
      5 -
    303 v1
     52 v2
```

Fix: `lifecycle.preStop: sleep 5` on the backend and frontend containers (`k8s/backend.yaml`, `k8s/frontend.yaml`). The explanation and the limits of this measurement are in [ISSUES.md](ISSUES.md) entry 2.

#### Measured result - after the `preStop` fix (same probe, same rollout and undo)

**360 of 360 requests succeeded.** One run each before and after, so this supports the fix but is not a statistical proof. Rollout details:

```text
=== AFTER preStop: rolling update to :v2, then undo (probe: 2 requests/s through nginx -> backend) ===
start: 17:54:09
$ kubectl -n loantrack set image deployment/backend backend=loantrack-backend:v2
deployment.apps/backend image updated
$ kubectl -n loantrack rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
end:   17:54:27
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend
NAME                       READY   STATUS        RESTARTS   AGE
backend-86ccf48fb5-ffs5s   1/1     Running       0          7s
backend-86ccf48fb5-nww8c   1/1     Running       0          13s
backend-86ccf48fb5-wlqvk   1/1     Running       0          19s
backend-bf4b46b68-5djvw    1/1     Terminating   0          68s

$ kubectl -n loantrack rollout undo deployment/backend
deployment.apps/backend rolled back
$ kubectl -n loantrack rollout status deployment/backend
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "backend" rollout to finish: 1 old replicas are pending termination...
deployment "backend" successfully rolled out
end:   17:54:53
$ kubectl -n loantrack get deployment backend -o jsonpath={.spec.template.spec.containers[0].image}
loantrack-backend:v1
$ kubectl -n loantrack rollout history deployment/backend
deployment.apps/backend 
REVISION  CHANGE-CAUSE
1         <none>
3         <none>
4         <none>
6         <none>
7         <none>

```

```text
=== AFTER preStop: 360 requests through nginx -> backend Service during rollout v1->v2 and undo v2->v1 ===
   30 x  200 v1
    1 x  200 v2
    2 x  200 v1
    1 x  200 v2
    2 x  200 v1
    2 x  200 v2
    1 x  200 v1
    3 x  200 v2
    1 x  200 v1
    1 x  200 v2
    2 x  200 v1
    1 x  200 v2
    2 x  200 v1
   30 x  200 v2
    1 x  200 v1
    3 x  200 v2
    2 x  200 v1
    8 x  200 v2
    4 x  200 v1
    1 x  200 v2
    1 x  200 v1
    1 x  200 v2
  260 x  200 v1

totals by status:
    360 200
totals by version:
    308 v1
     52 v2
```

### D4 - delete a backend pod; Kubernetes replaces it

```text
=== D4.9: delete a backend pod; Kubernetes replaces it ===
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend
NAME                      READY   STATUS    RESTARTS   AGE
backend-bf4b46b68-82kvp   1/1     Running   0          2m46s
backend-bf4b46b68-mc967   1/1     Running   0          2m40s
backend-bf4b46b68-w5l2h   1/1     Running   0          2m33s
$ kubectl -n loantrack delete pod backend-bf4b46b68-82kvp
pod "backend-bf4b46b68-82kvp" deleted from loantrack namespace
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend   (t+1x2s)
NAME                      READY   STATUS              RESTARTS   AGE
backend-bf4b46b68-82kvp   1/1     Terminating         0          2m46s
backend-bf4b46b68-892j7   0/1     ContainerCreating   0          0s
backend-bf4b46b68-mc967   1/1     Running             0          2m40s
backend-bf4b46b68-w5l2h   1/1     Running             0          2m33s
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend   (t+2x2s)
NAME                      READY   STATUS        RESTARTS   AGE
backend-bf4b46b68-82kvp   1/1     Terminating   0          2m49s
backend-bf4b46b68-892j7   0/1     Running       0          3s
backend-bf4b46b68-mc967   1/1     Running       0          2m43s
backend-bf4b46b68-w5l2h   1/1     Running       0          2m36s
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend   (t+3x2s)
NAME                      READY   STATUS        RESTARTS   AGE
backend-bf4b46b68-82kvp   1/1     Terminating   0          2m51s
backend-bf4b46b68-892j7   0/1     Running       0          5s
backend-bf4b46b68-mc967   1/1     Running       0          2m45s
backend-bf4b46b68-w5l2h   1/1     Running       0          2m38s
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend   (t+4x2s)
NAME                      READY   STATUS    RESTARTS   AGE
backend-bf4b46b68-892j7   1/1     Running   0          7s
backend-bf4b46b68-mc967   1/1     Running   0          2m47s
backend-bf4b46b68-w5l2h   1/1     Running   0          2m40s
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend   (t+5x2s)
NAME                      READY   STATUS    RESTARTS   AGE
backend-bf4b46b68-892j7   1/1     Running   0          10s
backend-bf4b46b68-mc967   1/1     Running   0          2m50s
backend-bf4b46b68-w5l2h   1/1     Running   0          2m43s
$ kubectl -n loantrack get pods -l app.kubernetes.io/name=backend   (t+6x2s)
NAME                      READY   STATUS    RESTARTS   AGE
backend-bf4b46b68-892j7   1/1     Running   0          12s
backend-bf4b46b68-mc967   1/1     Running   0          2m52s
backend-bf4b46b68-w5l2h   1/1     Running   0          2m45s
$ kubectl -n loantrack rollout status deployment/backend
deployment "backend" successfully rolled out
$ kubectl -n loantrack get deployment backend
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
backend   3/3     3            3           11m
$ kubectl -n loantrack get events --sort-by=.lastTimestamp | grep -E "Killing|SuccessfulCreate|Scheduled|Started" (last)
2m43s       Normal    Killing                 pod/backend-86ccf48fb5-nww8c            Stopping container backend
15s         Normal    SuccessfulCreate        replicaset/backend-bf4b46b68            Created pod: backend-bf4b46b68-892j7
15s         Normal    Scheduled               pod/backend-bf4b46b68-892j7             Successfully assigned loantrack/backend-bf4b46b68-892j7 to minikube
15s         Normal    Killing                 pod/backend-bf4b46b68-82kvp             Stopping container backend
```

### D4 - add a loan through the UI on Kubernetes, then delete the PostgreSQL pod; the data survives

The UI was opened through `kubectl port-forward svc/frontend 8081:80`.

```text
[k8s] page title: 'LoanTrack'
[k8s] rows in table before: 6  (count label: '(6)')
[k8s] footer before: served-by='backend-bf4b46b68-mc967' version='v1'
[k8s] success message: 'Loan #7 for UI Kubernetes Borrower added with status PENDING.'
[k8s] rows in table after: 7
[k8s] newest row: ['7', 'UI Kubernetes Borrower', '2,500,000.00', 'Nashik', 'PENDING', 'Nov 27, 2026, 12:28 PM']
[k8s] footer after: served-by='backend-bf4b46b68-mc967' version='v1'
[k8s] browser API calls: ['GET /api/loans -> 200', 'POST /api/loans -> 201', 'GET /api/loans -> 200']
```

```text
=== UI add on Kubernetes verified in PostgreSQL, then the database pod is deleted ===
$ kubectl exec postgres-0 -- psql ... WHERE borrower_name = 'UI Kubernetes Borrower'   (BEFORE deleting the pod)
7|UI Kubernetes Borrower|2500000.00|Nashik|PENDING
7 rows in loans

$ kubectl -n loantrack get pod postgres-0 -o jsonpath={.metadata.uid} {.status.startTime}
uid=6e91471b-09c2-481e-bca3-f872f5f0d661 started=2026-11-27T12:15:53Z
$ kubectl -n loantrack get pvc
NAME              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
data-postgres-0   Bound    pvc-5a656f77-fa78-4e26-a8ae-3bbd98e79123   1Gi        RWO            standard       <unset>                 12m

$ kubectl -n loantrack delete pod postgres-0
pod "postgres-0" deleted from loantrack namespace
$ kubectl -n loantrack get pod postgres-0   (t+1x3s)
NAME         READY   STATUS        RESTARTS   AGE
postgres-0   1/1     Terminating   0          12m
$ kubectl -n loantrack get pod postgres-0   (t+2x3s)
NAME         READY   STATUS    RESTARTS   AGE
postgres-0   0/1     Running   0          3s
$ kubectl -n loantrack get pod postgres-0   (t+3x3s)
NAME         READY   STATUS    RESTARTS   AGE
postgres-0   1/1     Running   0          7s
$ kubectl -n loantrack rollout status statefulset/postgres
partitioned roll out complete: 1 new pods have been updated...

$ kubectl -n loantrack get pod postgres-0 -o jsonpath={.metadata.uid} {.status.startTime}   (new pod, same name)
uid=06f25449-e271-4df0-8569-b9cb303028ac started=2026-11-27T12:28:45Z
$ kubectl -n loantrack get pvc   (same PVC / volume reattached)
NAME              STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
data-postgres-0   Bound    pvc-5a656f77-fa78-4e26-a8ae-3bbd98e79123   1Gi        RWO            standard       <unset>                 13m

$ kubectl exec postgres-0 -- psql ...   (AFTER the pod was recreated)
7|UI Kubernetes Borrower|2500000.00|Nashik|PENDING
7 rows in loans

$ kubectl logs postgres-0 | grep -c initdb.d   (init scripts must NOT have run again on the existing volume)
0
$ kubectl logs postgres-0 | grep "Skipping initialization"
PostgreSQL Database directory appears to contain a database; Skipping initialization
```

The backend pods were not restarted while the database pod was recreated:

```text
=== Backend behaviour while postgres-0 was deleted (pod backend-bf4b46b68-892j7) ===
$ kubectl get pods   (RESTARTS must stay 0: a DB outage must not restart the backend)
NAME                       READY   STATUS    RESTARTS   AGE
backend-bf4b46b68-892j7    1/1     Running   0          105s
backend-bf4b46b68-mc967    1/1     Running   0          4m25s
backend-bf4b46b68-w5l2h    1/1     Running   0          4m18s
frontend-cf55d7d57-5wzrr   1/1     Running   0          5m45s
frontend-cf55d7d57-qptp2   1/1     Running   0          5m37s
postgres-0                 1/1     Running   0          20s

$ kubectl logs backend-bf4b46b68-892j7 | application lines around the DB restart
2026-11-27T12:27:24+0000 INFO loantrack.db database pool opened in background; connectivity monitor started
2026-11-27T12:27:24+0000 INFO loantrack.db database connectivity established after 0 failed attempt(s)
2026-11-27T12:28:52+0000 WARNING loantrack.db database not reachable: attempt=1 retry_in=0.5s error=TimeoutError
2026-11-27T12:28:53+0000 INFO loantrack.db database connectivity restored after 1 failed attempt(s)

$ curl http://localhost:8081/api/readyz  (through the tunnel)
{"status":"ready","database":"ok","served_by":"backend-bf4b46b68-mc967","version":"v1"}
$ curl http://localhost:8081/api/loans | count
7 loans
```

Screenshots under Kubernetes: ![list](docs/screenshots/ui-k8s-1-list.png) ![after adding a loan](docs/screenshots/ui-k8s-2-added.png) (the footer shows a backend pod name).

### D4 - final listings: `kubectl get all`, `kubectl get pvc,configmap,secret`, resources, nothing in `default`

```text
$ kubectl get all -n loantrack
NAME                           READY   STATUS    RESTARTS   AGE
pod/backend-bf4b46b68-892j7    1/1     Running   0          109s
pod/backend-bf4b46b68-mc967    1/1     Running   0          4m29s
pod/backend-bf4b46b68-w5l2h    1/1     Running   0          4m22s
pod/frontend-cf55d7d57-5wzrr   1/1     Running   0          5m49s
pod/frontend-cf55d7d57-qptp2   1/1     Running   0          5m41s
pod/postgres-0                 1/1     Running   0          24s

NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service/backend             ClusterIP   10.111.239.80    <none>        8000/TCP       13m
service/frontend            NodePort    10.106.103.197   <none>        80:30080/TCP   12m
service/postgres            ClusterIP   10.111.224.29    <none>        5432/TCP       13m
service/postgres-headless   ClusterIP   None             <none>        5432/TCP       13m

NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/backend    3/3     3            3           13m
deployment.apps/frontend   2/2     2            2           12m

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/backend-5776469f55   0         0         0       13m
replicaset.apps/backend-589c786fc6   0         0         0       11m
replicaset.apps/backend-77d4698b47   0         0         0       9m18s
replicaset.apps/backend-86ccf48fb5   0         0         0       5m
replicaset.apps/backend-bf4b46b68    3         3         3       5m49s
replicaset.apps/frontend-6658b7f5    0         0         0       11m
replicaset.apps/frontend-cf55d7d57   2         2         2       5m49s
replicaset.apps/frontend-d8f849bc9   0         0         0       12m

NAME                        READY   AGE
statefulset.apps/postgres   1/1     13m

$ kubectl get pvc,configmap,secret -n loantrack
NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-5a656f77-fa78-4e26-a8ae-3bbd98e79123   1Gi        RWO            standard       <unset>                 13m

NAME                            DATA   AGE
configmap/kube-root-ca.crt      1      13m
configmap/loantrack-config      10     13m
configmap/postgres-migrations   2      13m

NAME                  TYPE     DATA   AGE
secret/loantrack-db   Opaque   2      13m

$ kubectl get namespaces   (nothing of ours in default)
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   21m

$ kubectl get deploy,sts -n loantrack -o custom-columns (resources on every container)
NAME       CONTAINER   REQ_CPU   REQ_MEM   LIM_CPU   LIM_MEM
backend    backend     100m      128Mi     500m      256Mi
frontend   frontend    50m       32Mi      200m      64Mi
postgres   postgres    250m      256Mi     1         512Mi
```

### Diagnosis output from the failed first deploy (`ErrImageNeverPull`)

```text
$ kubectl -n loantrack get pods
NAME                       READY   STATUS              RESTARTS   AGE
backend-5776469f55-fpm9t   0/1     ErrImageNeverPull   0          4m14s
backend-5776469f55-msl57   0/1     ErrImageNeverPull   0          4m14s
postgres-0                 1/1     Running             0          5m9s

$ kubectl -n loantrack describe pod -l app.kubernetes.io/name=backend | (State/Reason/Events)
Name:             backend-5776469f55-fpm9t
    Image:          loantrack-backend:v1
    State:          Waiting
      Reason:       ErrImageNeverPull
  Warning  Failed             115s (x12 over 4m15s)  kubelet            spec.containers{backend}: Error: ErrImageNeverPull
  Warning  ErrImageNeverPull  104s (x13 over 4m15s)  kubelet            spec.containers{backend}: Container image "loantrack-backend:v1" is not present with pull policy of Never
Name:             backend-5776469f55-msl57
    Image:          loantrack-backend:v1
    State:          Waiting
      Reason:       ErrImageNeverPull
  Warning  Failed             2m (x12 over 4m15s)    kubelet            spec.containers{backend}: Error: ErrImageNeverPull
  Warning  ErrImageNeverPull  109s (x13 over 4m15s)  kubelet            spec.containers{backend}: Container image "loantrack-backend:v1" is not present with pull policy of Never

$ kubectl -n loantrack get events --field-selector reason=ErrImageNeverPull
LAST SEEN   TYPE      REASON              OBJECT                         MESSAGE
109s        Warning   ErrImageNeverPull   pod/backend-5776469f55-msl57   Container image "loantrack-backend:v1" is not present with pull policy of Never
104s        Warning   ErrImageNeverPull   pod/backend-5776469f55-fpm9t   Container image "loantrack-backend:v1" is not present with pull policy of Never

$ minikube image ls | grep loantrack
(no loantrack images in the cluster runtime)

$ minikube image build -t loantrack-frontend:v1 frontend ; echo "exit=$?"
#1 transferring dockerfile: 2B done
#1 DONE 0.0s
error: failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory
exit=0
$ minikube profile list
│ minikube │ docker │ containerd │ 192.168.49.2 │ v1.37.0 │ OK     │ 1     │ *              │ *                  │
```

### E2 - `IMAGE_TAG` is applied to the manifests (`apply_tagged`)

`scripts/deploy.sh` builds both images with the tag in `IMAGE_TAG` (default `v1`) and applies the manifests through the same substitution. This output is an **offline render of that `sed` expression, not a cluster run**: it shows what is piped to `kubectl apply`, and that the files on disk keep `:v1`. See [ISSUES.md](ISSUES.md) entry 3.

```text
$ IMAGE_TAG=v2 ; sed -e "s|loantrack-backend:v1|loantrack-backend:$IMAGE_TAG|" -e "s|loantrack-frontend:v1|loantrack-frontend:$IMAGE_TAG|" k8s/backend.yaml | grep -n image:
36:          image: loantrack-backend:v2
$ (same expression) k8s/frontend.yaml | grep -n image:
34:          image: loantrack-frontend:v2
$ grep -n image: k8s/backend.yaml k8s/frontend.yaml     (files on disk, unchanged)
k8s/backend.yaml:36:          image: loantrack-backend:v1
k8s/frontend.yaml:34:          image: loantrack-frontend:v1
```

## 5. Tests

```text
$ python -m pytest -p no:cacheprovider        (WITH TEST_DATABASE_URL -> real PostgreSQL on localhost:5433)
........................................................................ [ 31%]
........................................................................ [ 62%]
........................................................................ [ 93%]
..............                                                           [100%]
230 passed in 20.92s

$ python -m pytest -p no:cacheprovider        (WITHOUT TEST_DATABASE_URL)
........................................................................ [ 93%]
........ssssss                                                           [100%]
213 passed, 17 skipped in 18.78s

$ pytest collected per file:
     11 tests/test_api_integration.py
     60 tests/test_api_unit.py
      5 tests/test_backoff.py
     63 tests/test_config.py
     17 tests/test_db_recovery.py
     56 tests/test_frontend_static.py
     12 tests/test_headers.py
      6 tests/test_migrations_integration.py
```

The 17 skipped tests (6 + 11 in the two integration files) are the database tests, skipped only when `TEST_DATABASE_URL` is not set. They ran and passed in the first run. The test database was a throwaway container (`loantrack_test`); its row count was 6 before and after.

## 6. Part A: Git

Read-only commands, run on 2026-11-29. Pull request facts were read from the public GitHub API without logging in, which also shows the repository is public.

```text
$ git branch -a -vv
  develop                                      fef0712 [origin/develop] Merge pull request #4 from pratikbawkar/feature/kubernetes-image-tags
  feature/app-and-db                           740e983 [origin/feature/app-and-db] ignore pytest cache and local evidence notes
  feature/docker                               f9d817f [origin/feature/docker] Add Docker Compose stack with healthchecks and named volume
* feature/docs                                 34b8a80 [origin/feature/docs] Add documentation and evidence for Docker and Kubernetes runs
  feature/kubernetes                           0fe65be [origin/feature/kubernetes] Add idempotent deploy script
  feature/kubernetes-image-tags                bfe6d66 [origin/feature/kubernetes-image-tags] fix: apply IMAGE_TAG dynamically to Kubernetes manifests
  main                                         3eb558e [origin/main] add gitignore and readme stub
  remotes/origin/HEAD                          -> origin/main
  remotes/origin/develop                       fef0712 Merge pull request #4 from pratikbawkar/feature/kubernetes-image-tags
  remotes/origin/feature/app-and-db            740e983 ignore pytest cache and local evidence notes
  remotes/origin/feature/docker                f9d817f Add Docker Compose stack with healthchecks and named volume
  remotes/origin/feature/docs                  34b8a80 Add documentation and evidence for Docker and Kubernetes runs
  remotes/origin/feature/kubernetes            0fe65be Add idempotent deploy script
  remotes/origin/feature/kubernetes-image-tags bfe6d66 fix: apply IMAGE_TAG dynamically to Kubernetes manifests
  remotes/origin/main                          3eb558e add gitignore and readme stub
$ git ls-remote --heads --tags origin
fef071274df0788e6a3201a42f9b880546bfe8db	refs/heads/develop
740e983044bc729ad446d4ce7ba9029628659b2d	refs/heads/feature/app-and-db
f9d817f46f9ca8d114771f49d17719b2ffa76ad0	refs/heads/feature/docker
34b8a809d18c14e1c9bec69b11394a6588eaa12b	refs/heads/feature/docs
0fe65be40be0e070ce1db4b26e705d38923a96fb	refs/heads/feature/kubernetes
bfe6d66d041b6f733653314966673dbbdf5c04ab	refs/heads/feature/kubernetes-image-tags
3eb558e5410171a508b95a037d3c7a995ffa0178	refs/heads/main
b5b584fc6d955fdc9c3f121f962b308b8a8dc492	refs/tags/v1.0.0
64c2ae5c91d67cf238dfaa9b7a20ac755e43387e	refs/tags/v1.0.0^{}
70ddbbb4cf332e2449eec34d54b008b2d1898d09	refs/tags/v1.1.0
c7b1cc1ea46d5fd10ddee91fdce75fa761308720	refs/tags/v1.1.0^{}
$ git tag -n
v1.0.0          Docker Compose stack working
v1.1.0          Kubernetes deployment working
$ git cat-file -t v1.0.0 ; git cat-file -t v1.1.0   (tag = annotated)
tag
tag
$ git rev-list --count --no-merges develop
25
$ git rev-list --count main
1
$ git log --oneline --first-parent develop
fef0712 Merge pull request #4 from pratikbawkar/feature/kubernetes-image-tags
c7b1cc1 Merge pull request #3 from pratikbawkar/feature/kubernetes
64c2ae5 Merge pull request #2 from pratikbawkar/feature/docker
10c5459 Merge pull request #1 from pratikbawkar/feature/app-and-db
3eb558e add gitignore and readme stub
$ git log --no-merges --format=%s develop    (commit messages on develop, newest first)
fix: apply IMAGE_TAG dynamically to Kubernetes manifests
Add idempotent deploy script
Add frontend Deployment and NodePort Service
Add backend Deployment and Service
Add PostgreSQL StatefulSet with PVC
Add example Secret manifest
Add Docker Compose stack with healthchecks and named volume
Allow container files in frontend static checks
Add nginx frontend image with API proxy
Add multi-stage backend Dockerfile
ignore pytest cache and local evidence notes
add static dashboard with guard tests keeping it free of database code
add integration tests for api and migrations against postgresql
add database outage and recovery tests
add api validation and response header tests
add fake-pool test fixtures with configuration and backoff tests
add loans, health and readiness endpoints
add served-by and app-version response header middleware
add loan schemas and parameterised queries
add async connection pool with background retry monitor
add environment-based configuration with validated database settings
add backend package scaffold with pinned dependencies and pytest config
add idempotent null-safe seed migration for loans
add versioned loans table migration
add gitignore and readme stub
$ git check-ignore -v (should all be ignored)
ignored: .env
ignored: .env.local
ignored: node_modules/x
ignored: dist/x
ignored: build/x
ignored: __pycache__/x
ignored: venv/x
ignored: db-data/x
ignored: local-db/x
ignored: k8s/secret.yaml
$ git check-ignore .env.example   (must NOT be ignored)
.env.example is tracked normally
$ git log --all --full-history --oneline -- .env k8s/secret.yaml   (must print nothing)
(end)
$ git log --all --format=%B | grep -ciE "co-authored-by|generated with"   (AI trailers in history)
0
```

```text
$ curl -s https://api.github.com/repos/pratikbawkar/loantrack-devops-assignment/pulls/1   (unauthenticated)
{'title': 'Add LoanTrack backend, PostgreSQL migrations and static frontend', 'state': 'closed', 'merged': True, 'base': 'develop', 'head': 'feature/app-and-db', 'commits': 14, 'changed_files': 26, 'issue_comments': 1, 'review_comments': 0}
reviews: [('pratikbawkar', 'COMMENTED', 845)]
$ curl -s https://api.github.com/repos/pratikbawkar/loantrack-devops-assignment/pulls/2   (unauthenticated)
{'title': 'Add Dockerized LoanTrack application with Nginx and PostgreSQL', 'state': 'closed', 'merged': True, 'base': 'develop', 'head': 'feature/docker', 'commits': 4, 'changed_files': 8, 'issue_comments': 1, 'review_comments': 0}
reviews: [('pratikbawkar', 'COMMENTED', 820)]
$ curl -s https://api.github.com/repos/pratikbawkar/loantrack-devops-assignment/pulls/3   (unauthenticated)
{'title': 'Add Kubernetes deployment for LoanTrack', 'state': 'closed', 'merged': True, 'base': 'develop', 'head': 'feature/kubernetes', 'commits': 5, 'changed_files': 7, 'issue_comments': 1, 'review_comments': 2}
reviews: [('pratikbawkar', 'COMMENTED', 0)]
$ curl -s https://api.github.com/repos/pratikbawkar/loantrack-devops-assignment/pulls/4   (unauthenticated)
{'title': 'fix: apply IMAGE_TAG dynamically to Kubernetes manifests', 'state': 'closed', 'merged': True, 'base': 'develop', 'head': 'feature/kubernetes-image-tags', 'commits': 1, 'changed_files': 1, 'issue_comments': 1, 'review_comments': 2}
reviews: [('pratikbawkar', 'COMMENTED', 0)]
```

The release tags and the commits they mark:

```text
$ git show -s --format="%h %s (%ad)" --date=short v1.0.0^{commit} v1.1.0^{commit}
64c2ae5 Merge pull request #2 from pratikbawkar/feature/docker (2026-11-27)
c7b1cc1 Merge pull request #3 from pratikbawkar/feature/kubernetes (2026-11-27)
$ git ls-tree --name-only v1.0.0 | grep docker-compose        (Docker Compose present at v1.0.0)
docker-compose.yml
$ git ls-tree -r --name-only v1.1.0 | grep -E "^k8s/|^scripts/" (Kubernetes manifests and deploy script at v1.1.0)
k8s/backend.yaml
k8s/configmap.yaml
k8s/frontend.yaml
k8s/namespace.yaml
k8s/postgres.yaml
k8s/secret.example.yaml
scripts/deploy.sh
```
