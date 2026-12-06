# GitHub Actions Capstone

[![PR Pipeline](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/pr-pipeline.yml/badge.svg?event=pull_request)](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/pr-pipeline.yml)
[![Main Pipeline](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/main-pipeline.yml/badge.svg)](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/main-pipeline.yml)
[![Health Check](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/health-check.yml/badge.svg)](https://github.com/Nimrah-dev/github-actions-capstone/actions/workflows/health-check.yml)

A small Express app used to practice GitHub Actions: reusable workflows, a pull request pipeline, a main branch pipeline that tests, builds and pushes a Docker image and deploys, and a scheduled health check.

The app serves a status page and a health endpoint, so the pipelines have something real to build, test, containerize and monitor.

## Endpoints

| Endpoint | Response |
|---|---|
| `GET /` | A status page |
| `GET /health` | `{ "status": "ok" }` |
| `GET /api/info` | Name, version, commit, Node version and uptime |

## Pipeline architecture

```mermaid
flowchart LR
    subgraph PR["Pull request"]
        direction LR
        P1["PR opened or updated"] --> P2["Build and test"]
        P2 --> P3{"Tests passed?"}
        P3 -- "Yes" --> P4["PR checks pass"]
        P3 -- "No" --> P5["PR check fails"]
    end
```

```mermaid
flowchart LR
    subgraph MAIN["Merge to main"]
        direction LR
        M1["Push to main"] --> M2["Build and test"]
        M2 --> M3{"Tests passed?"}
        M3 -- "Yes" --> M4["Docker build and push"]
        M4 --> M5["Deploy to production"]
        M3 -- "No" --> M6["Pipeline stops"]
    end
```

```mermaid
flowchart LR
    subgraph HC["Scheduled health check"]
        direction LR
        H1["Every 12 hours or manual run"] --> H2["Pull latest image"]
        H2 --> H3["Run container"]
        H3 --> H4["Call /health"]
        H4 --> H5["Summary and cleanup"]
    end
```

In text form:

```
PR opened       -> build & test -> PR checks pass (fails if tests fail)
Merge to main   -> build & test -> tests passed? -> Docker build & push -> deploy
Every 12 hours  -> pull latest image -> run -> curl /health -> summary
```

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `reusable-build-test.yml` | `workflow_call` | Checks out the code, sets up Node.js, runs `npm ci` and the tests (optional), and returns `test_result` (`passed`, `failed` or `skipped`) |
| `reusable-docker.yml` | `workflow_call` | Logs in to Docker Hub, builds and pushes the image with two tags, and returns `image_url` |
| `pr-pipeline.yml` | Pull request to `main` | Calls the build and test workflow, then `pr-comment` prints a summary and fails if the tests did not pass. It never builds or pushes an image |
| `main-pipeline.yml` | Push to `main` | Build and test, then `check-tests` stops the run unless the tests passed, then Docker build and push, then deploy to the `production` environment |
| `health-check.yml` | Every 12 hours, or manually | Pulls the latest image, runs it, calls `/health`, writes a summary, and removes the container |

### Design decisions

- **Reusable workflows.** The build and test logic and the Docker logic are written once and called by the pipelines with different inputs.
- **Tests gate the release.** The build and test workflow reports its result through the `test_result` output instead of failing the job, and the calling pipelines read that output. A failing test therefore stops the Docker push and the deploy.
- **Two image tags.** Every push creates `latest` and `sha-` followed by the 7-character commit hash, so an image can always be traced back to its commit and an earlier version can be redeployed.
- **Docker Hub username as a variable, token as a secret.** GitHub hides workflow outputs that contain a secret value, so a username stored as a secret would blank out the `image_url` output. The username is not sensitive, so it is a repository variable, and only the access token is a secret.
- **Deployment environment.** The deploy job uses the `production` environment, which can require a manual approval.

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

- **Branch protection with required status checks.** The PR pipeline runs the tests, but nothing forces a pull request to pass them before merging. Requiring the checks on `main` would block broken code.
- **A staging environment.** Deploy to staging first, run a smoke test against it, and only then promote the same image to production.
- **A real deployment target.** Replace the placeholder deploy step with a deployment to a server, for example an Azure VM, using the image tagged with the commit hash.
- **Rollback.** Because every image has a `sha-` tag, a manual workflow that takes a tag as input could redeploy any earlier version quickly.
- **Failure notifications.** The health check runs unattended every 12 hours, so a failure should reach me by email or Slack instead of waiting in the Actions tab.
- **Image vulnerability scanning.** Scan the image with Trivy and fail the pipeline on CRITICAL findings before it is pushed.
