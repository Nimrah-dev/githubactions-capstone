# DevSecOps Pipeline with GitHub Actions

[![PR Pipeline](https://github.com/Nimrah-dev/githubactions-capstone/actions/workflows/pr-pipeline.yml/badge.svg?event=pull_request)](https://github.com/Nimrah-dev/githubactions-capstone/actions/workflows/pr-pipeline.yml)
[![DevSecOps](https://github.com/Nimrah-dev/githubactions-capstone/actions/workflows/devsecops.yml/badge.svg)](https://github.com/Nimrah-dev/githubactions-capstone/actions/workflows/devsecops.yml)
[![Health Check](https://github.com/Nimrah-dev/githubactions-capstone/actions/workflows/health-check.yml/badge.svg)](https://github.com/Nimrah-dev/githubactions-capstone/actions/workflows/health-check.yml)

A small Express app protected by a security-focused CI/CD pipeline. Every change is linted, tested and scanned for leaked secrets, vulnerable dependencies, Dockerfile problems, image vulnerabilities and code quality issues before an image is pushed. After deployment, the running app is scanned with OWASP ZAP.

![DevSecOps pipeline run](docs/devsecops-run.png)

## Pipeline architecture

Pull requests run the checks only. Nothing is pushed or deployed.

```mermaid
flowchart LR
    A["Pull request"] --> B["Code quality"]
    A --> C["Secret scan"]
    A --> D["Dependency scan"]
    A --> E["Docker scan"]
    B --> F["PR checks pass or fail"]
    C --> F
    D --> F
    E --> F
```

The DevSecOps workflow runs all checks first, and the image is built and pushed only if every check passes.

```mermaid
flowchart LR
    A["Manual run"] --> B["Code quality"]
    A --> C["Secret scan"]
    A --> D["Dependency scan"]
    A --> E["Docker scan"]
    A --> F["SonarQube scan"]
    B --> G["Build and push image"]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H["Deploy"]
    H --> I["DAST with OWASP ZAP"]
```

A separate scheduled workflow monitors the published image:

```mermaid
flowchart LR
    A["Every 12 hours or manual run"] --> B["Pull latest image"]
    B --> C["Run container and call /health"]
    C --> D["Summary and cleanup"]
```

In text form:

```
Pull request  -> lint+tests, secret scan, dependency scan, docker scan -> checks pass or fail
DevSecOps run -> all five checks -> build and push -> deploy -> OWASP ZAP scan
Every 12 hours -> pull latest image -> run -> curl /health -> summary
```

## Security checks

| Check | Tool | What it looks for | Blocks the pipeline |
|---|---|---|---|
| Code quality | ESLint, `node --test` | Code problems and failing tests | Yes |
| Secret scanning | Gitleaks (full git history) | Passwords, tokens and keys committed to the repo | Yes |
| Dependency scan | Dependency review (pull requests), `npm audit` | Known vulnerabilities in packages. Critical ones fail the check | Yes |
| Dockerfile lint | Hadolint | Bad practices in the Dockerfile | Yes |
| Image scan | Trivy | Fixable CRITICAL and HIGH vulnerabilities in the built image. A SARIF report is uploaded to the Security tab | Yes |
| Static analysis | SonarQube | Bugs, vulnerabilities and code smells in the source code | Report only |
| Dynamic analysis (DAST) | OWASP ZAP baseline scan | Issues in the running app, such as missing security headers | Report only |

![Trivy scan result](docs/trivy-scan.png)

![SonarQube dashboard](docs/sonarqube.png)

![OWASP ZAP report](docs/zap-report.png)

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `pr-pipeline.yml` | Pull request to `main` | Calls the code quality, dependency, secret scanning and Docker scan workflows |
| `devsecops.yml` | Manual (`workflow_dispatch`) | Runs every check, then builds and pushes the image, deploys it, and runs the DAST scan |
| `health-check.yml` | Every 12 hours, or manually | Pulls the published image, runs it, calls `/health`, and writes a summary |
| `code-quality.yml` | `workflow_call` | `npm ci`, ESLint and the tests |
| `secret-scanning.yml` | `workflow_call` | Gitleaks over the full history |
| `dependency-scan.yml` | `workflow_call` | Dependency review on pull requests, `npm audit`, and an uploaded audit report |
| `docker-scan.yml` | `workflow_call` | Hadolint, a test build, a Trivy scan (SARIF upload and a table that blocks on fixable CRITICAL or HIGH) |
| `sonar-scan.yml` | `workflow_call` | SonarQube scan on the self-hosted runner |
| `reusable-docker.yml` | `workflow_call` | Logs in, builds and pushes the image with two tags, and returns `image_url` |
| `deploy.yml` | `workflow_call` | Pulls the new image and restarts the container on the self-hosted runner |
| `dast.yml` | `workflow_call` | Waits for `/health`, then runs the OWASP ZAP baseline scan against the running app |

### Design decisions

- **Shift left.** The cheap checks run first, and the image is pushed only after every check passes, because the push job `needs` all of them.
- **Reusable workflows.** Each check is a separate workflow that both the pull request pipeline and the DevSecOps pipeline can call.
- **Two image tags.** Each image is pushed as `latest` and as `sha-` followed by the 7-character commit hash.
- **Least-privilege permissions.** Workflows default to `contents: read`. Only the jobs that upload SARIF results get `security-events: write`.
- **Pinned scanner.** The Trivy action is pinned to a commit SHA instead of a movable tag.
- **Self-hosted runner only where needed.** SonarQube, the deployed container and the ZAP scan run on a self-hosted runner (Ubuntu on WSL). The pull request pipeline runs only on GitHub-hosted runners, so code from a pull request never runs on that machine.
- **Docker Hub username as a variable, token as a secret.** GitHub hides workflow outputs that contain a secret value, and the username is not sensitive.

## Configuration

| Name | Type | Used for |
|---|---|---|
| `DOCKER_USERNAME` | Repository variable | Docker Hub username for image names and tags |
| `DOCKER_TOKEN` | Repository secret | Docker Hub access token with write permission |
| `SONAR_TOKEN` | Repository secret | Authentication for SonarQube |
| `SONAR_URL` | Repository secret | SonarQube server URL |
| Self-hosted runner | Runner | Ubuntu (WSL) with Docker, where SonarQube runs on port 9000 and the app is deployed on port 3000 |

## Run it

1. Open the **Actions** tab, choose **DevSecOps**, and click **Run workflow**.
2. Watch the checks run in parallel, followed by build, deploy and the ZAP scan.
3. Check the **Security** tab for the Trivy results and the run's **Artifacts** for the audit and ZAP reports.

## Run locally

```bash
npm install
npm run lint
npm test
npm start
```

Open http://localhost:3000.

## What I would add next

- **Run the DevSecOps workflow on every push to `main`.** It is manual for now.
- **Branch protection.** Require the pull request checks to pass before merging.
- **Fail on the SonarQube quality gate.** The scan currently reports without blocking.
- **Pin every action to a commit SHA.** Only the Trivy action is pinned so far.
