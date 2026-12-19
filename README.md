# DevOps + AIOps Series

A simple guide to this project. It explains what each tool does and why we use it.

This is an end-to-end DevOps project. We build a small online shop, test it, put it in containers, deploy it on Kubernetes, and let AI tools help with the work.

The goal is to connect the dots: how code moves from a laptop to a server, and how AI can help along the way.

---

## What we do in this project

- Build microservices and run them on a local machine.
- Use Claude and other AI tools to help write and debug code.
- Test and build everything step by step.
- Move the system to AWS EKS (Kubernetes in the cloud).
- Build a CI/CD pipeline with GitHub Actions.
- Use ArgoCD for GitOps (the cluster follows Git).
- Add AIOps ideas with AWS Bedrock (AI that helps run systems).

---

## Part 1: Running the app locally

### Microservices
Instead of one big app, we build many small apps. Each one does one job:

| Service | Port | Job |
|---------|------|-----|
| frontend | 3000 | The website (React) |
| gateway | 3001 | The front door for all API calls |
| auth | 3002 | Login and tokens |
| product | 3003 | Product list |
| order-service | 3004 | Create orders |
| orders | 3005 | Read order history |
| user | 3006 | User data |
| postgres | 5432 | Database |
| prometheus | 9090 | Collect metrics |
| grafana | 3007 | Show metrics in graphs |

Each service can be built and changed on its own.

### Docker
Docker packs an app and all its libraries into one "container". A container always runs the same way, on any computer. Each service has a `Dockerfile` that says how to build its container.

### Docker Compose
`projects/docker-compose.yaml` starts all the services together with one command. It also sets up:

- **ports** — `"3002:3002"` means host port 3002 goes to container port 3002. The left side is what you open in your browser.
- **environment variables** — values like `PORT=3002` or `DATABASE_URL=...` that the app reads at start time. This is why a port may not be written in the code.
- **volumes** — folders saved on the host so database data is not lost when a container stops.
- **networks** — a private network so services can call each other by name, like `http://auth:3002`.
- **healthcheck** — Compose waits until Postgres is really ready before starting apps that need it (`depends_on` + `condition: service_healthy`).

```sh
cd projects
docker compose up
```

### Prometheus and Grafana
Prometheus collects numbers from the services (requests, errors, and so on). Grafana shows those numbers as graphs. Both run as containers next to the app.

---

## Part 2: Tools on your laptop

### Devbox
Devbox gives you a clean, private shell for this project. It is like `venv` in Python, but for all command-line tools, not just Python packages.

- `devbox.json` — lists the tools the project needs. Here the list is empty for now, so we mainly use it as a known shell.
- `devbox.lock` — pins the exact tool versions so everyone gets the same setup.
- `.devbox/` — files Devbox creates for that shell.

```sh
devbox init        # create devbox.json (only needed once)
devbox shell       # enter the clean shell
devbox run -- ...  # run one command in that shell without entering it
```

The idea is: no fighting with packages installed on your own machine.

### Task (Taskfile.yaml)
Task is a small command runner. Think of it as a nicer `Makefile`, written in YAML. Instead of remembering long commands, we run a named task.

- `Taskfile.yaml` at the root collects tasks from every service using `includes`.
- Each service has its own `Taskfile.yaml` with tasks such as `install-ci`, `build`, `test`, and `build-container-image`.
- `utils/Taskfile.yaml` holds tasks that create version numbers and image tags.

```sh
task --list-all          # show every task you can run
task frontend:build      # build only the frontend
task build               # build all services
task test                # run tests
```

Useful pieces inside a Taskfile:

- `desc` — the text shown in `task --list-all`.
- `cmds` — the shell commands to run.
- `vars` — values you can reuse, written as `{{.NAME}}` in commands.
- `env` / `dotenv` — environment variables, also loaded from a `.env` file.
- `task: another:task` — call another task from a task.
- `CLI_ARGS` — text you add after `--`, for example `task utils:generate-version -- <service>`.

### act
GitHub Actions normally runs in GitHub's cloud. **act** runs the same workflow files on your laptop, inside Docker. This lets us test a pipeline before pushing code.

```sh
act push -W .github/workflows/container.yaml -e push-tag.json
```

Common options used here:

- `-W` — which workflow file to run.
- `-e` — a JSON file that acts like the event that started the workflow (a push, a tag, or a manual click).
- `-s GITHUB_TOKEN` — pass a secret from your machine (`gh auth token`).
- `--directory` — where the repository is.
- `-P ubuntu=catthehacker/ubuntu:act-latest` — use a Docker image that looks like GitHub's runner.
- `--container-architecture linux/amd64` — use the same CPU type as GitHub uses.

`.actrc` stores these defaults so we do not type them every time. `--no-skip-checkout` tells act to really check out the code, which reveals problems that only happen in a clean copy.

### GitHub CLI (`gh`)
Used to check GitHub and to get the login token (`gh auth token`) that Task passes to act.

### Python virtual environment (`.venv`)
A local Python environment for helper scripts. Same idea as Devbox, but only for Python.

### pre-commit and gitleaks
`.pre-commit-config.yaml` runs **gitleaks** before each commit. Gitleaks looks for passwords, tokens, and keys in the code. This stops secrets from being pushed by mistake.

---

## Part 3: CI/CD with GitHub Actions

CI means *Continuous Integration*: every change is checked automatically. CD means *Continuous Delivery*: checked code is packaged and prepared to deploy.

Workflows live in `.github/workflows/`. A workflow has:

- **triggers** — when it runs: a push to `main`, a tag like `frontend@1.0.0`, or `workflow_dispatch` (a manual button).
- **jobs** — big blocks of work, each on its own machine (`runs-on: ubuntu-latest`).
- **steps** — the small commands inside a job.
- **needs** — one job waits for another.
- **matrix** — run the same job many times, once per service.
- **outputs** — a value one job gives to another. We write these to `GITHUB_OUTPUT` as `key=value`.
- **secrets and variables** — private values (like `DOCKERHUB_TOKEN`) and public values (like `DOCKERHUB_USERNAME`) stored in GitHub.

### The workflows in this project

- `ci.yaml` ("ultimate CI") — checks code style, scans for secrets, finds changed services, then installs and tests each one.
- `container.yaml` ("build images") — works out the image tag for a service and prepares the build. This is the one we run most often with act.
- `main.yaml` — the full pipeline: detect changes, build and test, then build and tag images.
- Smaller files under `.github/workflows/test/` are experiments we keep while learning.

### Tools inside the pipeline

- **dorny/paths-filter** — reads `.github/utils/file-filters.yml` and tells us which services changed. Only those services are built. This saves time.
- **super-linter** — checks many file types (JavaScript, YAML, JSON, Terraform, env files) for style and simple mistakes.
- **Trivy** — scans the repository for secrets and known problems.
- **setup-node** — installs Node.js 20 and reuses downloaded packages from the npm cache.
- **supplypike/setup-bin** — downloads the `task` binary so the pipeline can use our Taskfiles.
- **SonarQube** (`sonar-project.properties`) — reports code quality issues.
- **Syft + Grype** (`sbom-sca.sh`) — Syft writes an SBOM (a list of every dependency we use). Grype checks that list for known vulnerabilities. Reports go to `reports/sbom/` and `reports/sca/`.

### Shift-left testing
"Shift left" means finding problems early: on your laptop or in the first CI step, not after deploy. Devbox, act, pre-commit, and the scans above all do this.

---

## Part 4: Images and versions

### Container image
A built, ready-to-run package of a service. We store images in Docker Hub (`yogas4/boutique-frontend`) and later in AWS ECR.

### Image tag
The part after the colon, for example `yogas4/boutique-frontend:1.0.0`. It says which version of the app this image is.

### Version from Git
`utils/Taskfile.yaml` uses `git describe` to find the newest release tag. Release tags look like:

```
projects/boutique-microservices/frontend@1.0.0
```

Two kinds of version are made:

- **production** — just `1.0.0`, taken from the release tag.
- **everything else** — `1.0.0-0003-gabc1234`, which adds how many commits came after the tag and the short commit id.

The workflow picks one based on the `ENVIRONMENT` value (`production` or `staging`/`development`).

### buildx and QEMU
`docker buildx` can build an image for more than one CPU type (for example `linux/amd64` and `linux/arm64`) at the same time. QEMU helps build the other CPU type on a normal machine.

---

## Part 5: Kubernetes deployment

Kubernetes runs containers and keeps them running. It replaces Docker Compose when we move to a cluster.

### Plain manifests (`Manifest/`)
YAML files that describe what we want in the cluster:

- **Deployment** — how many copies of a service to run and which image to use.
- **Service** — a stable address to reach those copies.
- **Namespace** — a separate area, for example `backend`, `frontend`, `database`.
- **ConfigMap / Secret** — normal settings and private settings.
- **Ingress / Gateway / HTTPRoute** — rules for outside traffic reaching the services.
- **StatefulSet + PVC** — Postgres with storage that stays after a restart.
- **HPA** — adds more copies when the app is busy.
- **RBAC** — who is allowed to do what in the cluster.
- **NetworkPolicy** — which services may talk to each other.

### Kustomize (`Kustomize/`)
Kustomize keeps one base set of files and adds small changes per environment. `base/` has the common files; `overlays/dev`, `overlays/staging`, and `overlays/pre-prod` adjust them. Same app, different settings.

### Helm (`charts/dev-manifest/`)
Helm is another way to package Kubernetes files. `Chart.yaml` describes the package, `values.yaml` holds the settings, and `templates/` holds the YAML with placeholders. We also use ready-made Helm charts from other projects to install ArgoCD and Prometheus.

### kind (`Manifest/kind-clusters/`)
kind runs a small Kubernetes cluster inside Docker. It is how we test Kubernetes on a laptop before using AWS.

### Kyverno (`Manifest/kyverno/`)
Kyverno checks requests to the cluster against rules. For example, it can block images with the `:latest` tag so every deploy uses a fixed version.

### External Secrets (`Manifest/External-secrets/`)
Instead of putting secrets directly in the cluster, we keep them in a secret manager and let External Secrets pull them in. This is safer than plain Kubernetes Secrets.

---

## Part 6: Cloud and GitOps

### Terraform (`Infrastructure/`, `infra-yogase/`)
Terraform creates cloud resources from code. We write what we want in `.tf` files and Terraform builds it. Modules are reusable blocks:

- **vpc** — the private network.
- **eks** — the Kubernetes cluster (EKS is AWS's managed Kubernetes).
- **ecr** — the place where we store container images on AWS.
- **argo** — installs ArgoCD and the monitoring stack with Helm.

`infra-yogase/` has extra practice work: an S3 static website, a Lambda function, and an Ansible playbook. Ansible installs and configures software on servers after they are created.

### ArgoCD and GitOps
ArgoCD watches a Git repository and makes the cluster match what is in Git. If someone changes the cluster by hand, ArgoCD can fix it (self-heal). Git stays the single source of truth. This is called GitOps.

### AIOps and AWS Bedrock
AIOps means using AI to help run systems: explain errors, suggest fixes, or summarize logs. In this series, Claude and other AI tools help us write and debug code. AWS Bedrock is the planned part for AI help inside the operations flow.

---

## Part 7: Learning material in this repo

These files are notes from real debugging sessions, not just theory:

- `yoga.md` — a full CI run analysis: what ran, where it failed, root cause, and fix.
- `rca-ci.md` — longer root cause reports.
- `conversation-notes.md` — how we traced which port a service uses.
- `issue.md` — two real bugs we found in the Compose setup.
- `reports/` — SBOM, vulnerability scans, and "shift-left" notes.
- `agents.md` — tasks given to an AI assistant, with the expected results.

This shows the habit of writing down **what happened, why it happened, and how to stop it happening again**.

---

## Quick start

```sh
# enter the project shell
devbox shell

# see all tasks
task --list-all

# start every service
cd projects && docker compose up
```

```sh
# build and test one service
task frontend:build
task frontend:test

# run the GitHub workflow locally (needs Docker, act, and gh)
cd .github/workflows/build-container
task trigger-workflow
```

---

## Folder map

| Folder | What is inside |
|--------|----------------|
| `projects/boutique-microservices/` | The app: frontend, backend services, Dockerfiles |
| `projects/docker-compose.yaml` | Runs the whole app locally |
| `.github/workflows/` | CI/CD pipeline files |
| `.github/utils/file-filters.yml` | Which files belong to which service |
| `.github/actions/` | A small reusable action |
| `Taskfile.yaml` | Root task list for every service |
| `utils/Taskfile.yaml` | Version and image tag tasks |
| `devbox.json` / `devbox.lock` | Local shell setup |
| `.actrc` | Default settings for act |
| `.pre-commit-config.yaml` | Secret scan before commit |
| `Manifest/` | Plain Kubernetes YAML |
| `Kustomize/` | Base + per-environment changes |
| `charts/` | Helm chart |
| `Infrastructure/` | Terraform for AWS (VPC, EKS, ECR, ArgoCD) |
| `infra-yogase/` | Extra Terraform and Ansible practice |
| `reports/` | Scan results and write-ups |
| `scripts/` | Small helper shell scripts |

---

## Skills shown here

- Containers: Docker, Docker Compose, multi-arch builds.
- Local developer setup: Devbox, Task, act, pre-commit.
- CI/CD: GitHub Actions, change detection, matrix builds, secrets.
- Security: Trivy, gitleaks, Syft, Grype, SonarQube, shift-left testing.
- Kubernetes: manifests, Kustomize, Helm, kind, Kyverno, External Secrets, RBAC.
- Cloud: Terraform, AWS EKS, AWS ECR, S3, Lambda, Ansible.
- GitOps: ArgoCD.
- AI help: Claude and the planned AWS Bedrock AIOps part.
- Debugging: root cause notes and clear documentation.
