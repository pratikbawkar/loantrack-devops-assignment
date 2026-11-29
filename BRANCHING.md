# Branching model

**Model:** a simplified Git Flow with two long-lived branches and short feature branches.

## Branches

- `main` is the release branch. It receives tested work from `develop` through a pull request. Each release on `main` gets an annotated tag: `v1.0.0` when the Docker Compose setup works, `v1.1.0` when the Kubernetes deployment works. Neither tag has been created yet.
- `develop` is the integration branch. Nothing is committed to it directly.
- Each part of the work has its own `feature/*` branch, created from `develop` and merged back into `develop` through a pull request.

## Branches used so far

| Branch | Purpose | Pull request |
|---|---|---|
| `feature/app-and-db` | Backend, frontend, database migrations, tests | #1 |
| `feature/docker` | Dockerfiles, `.dockerignore`, nginx template, Compose file | #2 |
| `feature/kubernetes` | Kubernetes manifests and `scripts/deploy.sh` | #3 |
| `feature/kubernetes-image-tags` | Use the `IMAGE_TAG` value when applying manifests | #4 |
| `feature/docs` | README, branching, AI usage, issues, evidence | not yet opened |

## Rules

- Pull requests are merged with a merge commit, not squashed or rebased, so every commit stays in the history.
- Feature branches are kept after merging.
- Each pull request has a written description (what changed, how it was tested, known limitations).
- Commit messages describe the change ("add readiness probe to backend deployment"), not the activity ("update", "fix", "wip").
- No AI co-author trailers in commits or pull request descriptions.

## Would I recommend this to a team of five shipping daily?


For a team of five shipping daily in a fintech environment, I would recommend trunk-based development with short-lived feature branches. Every change should go through a pull request, automated testing, and code review before merging into the protected main branch.
This keeps development fast while maintaining the security, reliability, and traceability that financial applications require.
