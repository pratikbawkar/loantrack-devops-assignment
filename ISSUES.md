# Issues faced

Real problems met while building, deploying and testing LoanTrack. Each entry has a **Symptom**, **Diagnosis**, **Root cause** and **Fix**. Raw command output is in [EVIDENCE.md](EVIDENCE.md).

| # | Kind | Title |
|---|---|---|
| 1 | pod that would not start | `ErrImageNeverPull` after `scripts/deploy.sh` |
| 2 | failed connections | HTTP 502 and timeouts during a rolling update |
| 3 | configuration | The image tag issue |
| 4 | database connection | Backend started while PostgreSQL was unavailable |
| 5 | wrong address | Incorrect API URL |

No probe has killed a healthy container in this project, so there is no entry for that case. Entry 2 is a set of failed connections (502 and timeouts), not an outright "connection refused".

---

## 1. `ErrImageNeverPull` after `scripts/deploy.sh`

**Symptom.** The first `./scripts/deploy.sh` on an empty minikube ended with:

```
Waiting for deployment "backend" rollout to finish: 0 of 2 updated replicas are available...
error: timed out waiting for the condition
```

```
NAME                       READY   STATUS              RESTARTS   AGE
backend-5776469f55-fpm9t   0/1     ErrImageNeverPull   0          4m14s
backend-5776469f55-msl57   0/1     ErrImageNeverPull   0          4m14s
postgres-0                 1/1     Running             0          5m9s
```

Event: `Container image "loantrack-backend:v1" is not present with pull policy of Never`.

**Diagnosis** (in order)

1. `kubectl -n loantrack get pods` showed the status above; PostgreSQL was fine, so the cluster itself was healthy.
2. `kubectl -n loantrack describe pod -l app.kubernetes.io/name=backend` showed `State: Waiting, Reason: ErrImageNeverPull` and the event message.
3. `kubectl -n loantrack get events --field-selector reason=ErrImageNeverPull` confirmed it for both pods.
4. `minikube image ls | grep loantrack` printed nothing: the images never reached the cluster.
5. Re-read the start of the deploy output, which had scrolled past: `Incorrect Usage: flag provided but not defined: -build-arg` and `error: failed to solve: failed to read dockerfile: open Dockerfile: no such file or directory`. I reproduced the second one by running `minikube image build -t loantrack-frontend:v1 frontend` by hand: it printed the same error but **exited with code 0**.

**Root cause.** The script built images with `minikube image build`. On this setup (Windows, Git Bash, `containerd` runtime) that command sent an empty build context, did not accept the build-argument flag the way it was passed, and still returned success. `set -e` therefore did not stop the script; the manifests (which use `imagePullPolicy: Never`) were applied with no images present.

**Fix.** In `scripts/deploy.sh` the images are built with the host's Docker and copied in with `minikube image load`, and the script does not trust exit codes: it checks `minikube image ls | grep` for each image and fails with a clear message if one is missing. I then deleted the namespace, confirmed there were no `loantrack` images in minikube, and re-ran from empty: both images loaded and all rollouts completed in 1 min 49 s.

---

## 2. HTTP 502 and timeouts during a rolling update

**Symptom.** A probe pod requested the app through nginx twice a second while the backend was updated from `:v1` to `:v2` and then rolled back. Despite `maxUnavailable: 0`, **5 of 360 requests failed**: three `502` (bad gateway) and two requests with no response within 3 seconds. The failures were short bursts that coincided with old pods being replaced.

```
 1 x  502 -
 1 x  FAIL -
 ...
 355 x 200   3 x 502   2 x FAIL
```

**Diagnosis** (in order)

1. `kubectl set image deployment/backend backend=loantrack-backend:v2`, `kubectl rollout status`, then `kubectl rollout undo`, with the probe running in `kubectl run rollout-probe ...` (curl in a loop, one result per line: HTTP status and `X-App-Version`).
2. `kubectl logs rollout-probe`, compressed into runs of identical lines with `awk`. Mixed `v1`/`v2` answers were expected during a rollout. The `502` and `FAIL` lines appeared only inside the two rollout windows, never outside them.
3. Matched the timing against `kubectl get pods`: old pods go `Terminating` while new ones start.

**Root cause (likely; not proven with a packet capture).** When Kubernetes removes a pod it sends `SIGTERM` to the container and starts removing the pod from the Service endpoints at the same time. uvicorn stops accepting connections immediately on `SIGTERM`, while kube-proxy may still send a few requests to that pod for a moment, which nginx reports as 502 (or as a timeout when packets to the removed pod are dropped). nginx's error log was not captured at the time, so the exact low-level error was not recorded.

**Fix.** A `preStop` hook (`sleep 5`) on the backend and frontend containers keeps the pod serving until the endpoint change has propagated (`k8s/backend.yaml`, `k8s/frontend.yaml`). Repeating the identical test (same probe, same rollout and undo) gave **360 of 360 successful requests**. It was one run before and one run after, so this supports the explanation and the fix but is not a statistical proof.

---

## 3. The image tag issue

**Symptom.** While testing the version tags, the images were still tagged `v1`. The AI had set `v1` as the default tag, so the tag I chose was not used.

**Diagnosis.** I checked the image names in the Kubernetes manifests and in `scripts/deploy.sh`. Both had `loantrack-backend:v1` and `loantrack-frontend:v1` written in.

**Root cause.** The default version `v1` was hard-coded in the manifests and in the deploy script, so changing the tag had no effect.

**Fix.** The deploy script now replaces `:v1` with the `IMAGE_TAG` value when it applies the manifests (`apply_tagged`). The tag is applied to both the frontend and the backend. The files on disk are not changed. The substitution output is in [EVIDENCE.md](EVIDENCE.md).

---

## 4. Backend started while PostgreSQL was unavailable

**Symptom.** The backend could not connect to PostgreSQL during startup.

**Diagnosis.** I stopped the `db` service with the backend running. `docker compose ps` showed the backend still running, `/api/readyz` returned 503, and the backend log showed retry attempts.

**Root cause.** The connection pool was opened at startup and expected the database to be reachable straight away, so startup depended on PostgreSQL being up.

**Fix.** The pool is opened once with `open(wait=False)`, and a separate background task checks the database with capped exponential backoff. The backend keeps running and recovers when PostgreSQL returns. I ran `docker compose up -d --no-deps backend` to check that the backend stayed up without the database dependency.

---

## 5. Incorrect API URL

**Symptom.** Requests to `localhost:8000` returned an Nginx 404, because the backend port was not exposed on the host.

**Diagnosis.** I checked the Compose file: only the `frontend` service publishes a port (`8080`). The backend and database are reachable only inside the Compose network.

**Root cause.** I was calling the backend port directly from the host. Requests to the backend must go through the frontend's Nginx proxy.

**Fix.** I used the proxy path instead, for example `http://localhost:8080/api/healthz`, which Nginx forwards to the backend.
