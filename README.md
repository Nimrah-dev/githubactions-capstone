# GitHub Actions Capstone

[![PR Pipeline](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/pr-pipeline.yml/badge.svg?event=pull_request)](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/pr-pipeline.yml)
[![Main Pipeline](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/main-pipeline.yml/badge.svg)](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/main-pipeline.yml)
[![Health Check](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/health-check.yml/badge.svg)](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/health-check.yml)

A small Express app used to practice GitHub Actions: reusable workflows, a pull request pipeline with a dependency check, a main branch pipeline that tests, scans, builds and pushes a Docker image and deploys, and a scheduled health check.

The app serves a status page and a health endpoint, so the pipelines have something real to build, test, scan, containerize and monitor.

## Endpoints

| Endpoint | Response |
|---|---|
| `GET /` | A status page |
| `GET /health` | `{ "status": "ok" }` |
| `GET /api/info` | Name, version, commit, Node version and uptime |

## Pipeline architecture

Pull requests: tests and the dependency check run side by side.

```mermaid
flowchart LR
    A["PR opened or updated"] --> B["Build and test"]
    A --> C["Dependency review"]
    B --> D["PR checks pass or fail"]
    C --> D
```

Merge to main: the image is scanned before it is pushed.

```mermaid
flowchart LR
    A["Push to main"] --> B["Build and test"]
    B --> C["Check tests passed"]
    C --> D["Build image"]
    D --> E["Trivy scan"]
    E --> F["Push image"]
    F --> G["Deploy"]
```

Scheduled health check:

```mermaid
flowchart LR
    A["Every 12 hours or manual run"] --> B["Pull latest image"]
    B --> C["Run container and call /health"]
    C --> D["Summary and cleanup"]
```

In text form:

```
PR opened       -> build & test + dependency review -> PR checks pass or fail
Merge to main   -> build & test -> build image -> Trivy scan -> push -> deploy
Every 12 hours  -> pull latest image -> run -> curl /health -> summary
```

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `reusable-build-test.yml` | `workflow_call` | Checks out the code, sets up Node.js, runs `npm ci` and the tests (optional), and returns `test_result` (`passed`, `failed` or `skipped`) |
| `reusable-docker.yml` | `workflow_call` | Logs in to Docker Hub, builds the image, scans it with Trivy, uploads the report, pushes the image with two tags, and returns `image_url` |
| `pr-pipeline.yml` | Pull request to `main` | Runs build and test, then `pr-comment` fails if the tests did not pass. A dependency review job fails the check on critical vulnerabilities in new dependencies. It never builds or pushes an image |
| `main-pipeline.yml` | Push to `main` | Build and test, then `check-tests` stops the run unless the tests passed, then the Docker workflow (scan before push), then deploy to the `production` environment |
| `health-check.yml` | Every 12 hours, or manually | Pulls the latest image, runs it, calls `/health`, writes a summary, and removes the container |

### Design decisions

- **Reusable workflows.** The build and test logic and the Docker logic are written once and called by the pipelines with different inputs.
- **Tests gate the release.** The build and test workflow reports its result through the `test_result` output instead of failing the job, and the calling pipelines read that output. A failing test therefore stops the Docker push and the deploy.
- **Two image tags.** Every push creates `latest` and `sha-` followed by the 7-character commit hash, so an image can always be traced back to its commit. The deploy step receives the `sha-` tag.
- **Docker Hub username as a variable, token as a secret.** GitHub hides workflow outputs that contain a secret value, so a username stored as a secret would blank out the `image_url` output. The username is not sensitive, so it is a repository variable, and only the access token is a secret.
- **Deployment environment.** The deploy job uses the `production` environment, which can require a manual approval.

## Security

- **Image scanning.** Trivy scans the built image before it is pushed. A fixable CRITICAL or HIGH vulnerability fails the pipeline, so the image is never pushed. Vulnerabilities that have no fix yet are ignored, because blocking on them would stop every build.
- **Scan report in the Security tab.** The scan also writes a SARIF report, which is uploaded to the repository's code scanning results even when the scan fails.
- **Dependency review.** Pull requests that add a dependency with a critical vulnerability fail the check.
- **Least-privilege permissions.** Workflows default to `contents: read`. Only the job that uploads the scan report gets `security-events: write`.
- **Pinned third-party action.** The Trivy action is pinned to a commit SHA instead of a movable tag, which protects against a tag being changed silently.
- **Secrets.** The Docker Hub token lives in repository secrets, and no `.env` files are committed.

## Configuration

To run the pipelines in your own copy of this repository, create:

| Name | Type | Used for |
|---|---|---|
| `DOCKER_TOKEN` | Repository secret | Docker Hub access token with write permission, used to log in and push |
| `DOCKER_USERNAME` | Repository variable | Docker Hub username, used in the image tags, the image URL and the health check |
| `production` | Environment | The deploy job. Add required reviewers for a manual approval step |

## Project structure

```
.
├── app.js              # routes
├── server.js           # starts the server
├── public/index.html   # status page
├── test/app.test.js    # tests (node --test)
├── Dockerfile
├── .dockerignore
├── package.json
└── .github/workflows/
    ├── reusable-build-test.yml
    ├── reusable-docker.yml
    ├── pr-pipeline.yml
    ├── main-pipeline.yml
    └── health-check.yml
```

`app.js` defines the routes and `server.js` starts the server, so tests can load the app on a free port without starting the real one.

## Run locally

```bash
npm install
npm test
npm start
```

Open http://localhost:3000.

## Run with Docker

```bash
docker build -t capstone-app:local .
docker run -d --name capstone -p 3000:3000 capstone-app:local
curl localhost:3000/health
docker rm -f capstone
```

## What I would add next

- **Branch protection.** Require the pull request checks to pass before anything can be merged into `main`.
- **Pin every action to a commit SHA.** Only the Trivy action is pinned so far.
- **Rollback.** Use the `sha-` tags to redeploy an earlier version quickly.
- **Failure notifications.** Send an email or Slack message when the scheduled health check fails.