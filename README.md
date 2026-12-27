# ydjs-env-aws

Reusable **AWS** (S3 + EC2), **Docker Compose**, and **Jenkins** CI/CD
deployment artifacts, host bootstrap scripts, runtime configuration templates,
and operational guides for a Java 21 Spring Boot backend paired with an
Angular frontend. All environment-specific values and secrets are isolated in
a single gitignored `.env` file documented by [.env.example](./.env.example).

## Architecture at a Glance

- **Local (`docker/`)** -- Docker Compose runs two containers (Spring Boot
  backend and Angular/Nginx frontend) on one bridge network. Nginx
  reverse-proxies `/api/*` to the backend so the browser sees a single origin
  without CORS.
- **Production (`docs/remote-deploy.md` and `scripts/`)** -- The compiled
  Angular bundle is hosted as an **AWS S3** static website while the Spring
  Boot backend runs in a Docker container on an **AWS EC2** instance. Because
  the browser loads from S3 and calls EC2 directly, **CORS** is configured on
  the backend via `CORS_ALLOWED_ORIGINS`.
- **CI/CD (`jenkins/`)** -- **Jenkins** runs inside its own container on the
  EC2 host using Docker-outside-of-Docker (mounted host `/var/run/docker.sock`).
  Its declarative pipeline loads configuration from `/run/secrets/.env`, checks
  out the target repository, builds and tests the backend, builds the frontend,
  redeploys the backend container, and syncs the compiled frontend bundle to S3.

## Repository Layout

```text
ydjs-env-aws/
├── .env.example                 # Tracked 12-Factor environment blueprint
├── .gitignore                   # Universal ignore rules (.env excluded)
├── LICENSE
├── README.md
├── configs/
│   └── frontend-runtime/        # Angular runtime API routing templates
│       ├── app-config.ts
│       └── config.json
├── docker/                      # Local containerization and Compose template
│   ├── compose.yaml             # Canonical Compose Specification file
│   ├── backend/
│   │   ├── .dockerignore
│   │   └── Dockerfile
│   └── frontend/
│       ├── .dockerignore
│       ├── Dockerfile
│       └── nginx.conf
├── docs/                        # Operational guides, specs, and diagrams
│   ├── local-deploy.md          # Local Docker Compose and Nginx guide
│   ├── remote-deploy.md         # Production AWS S3 + EC2 guide
│   ├── images/
│   │   ├── 01-aws-deployment.png
│   │   ├── 02-docker-outside-of-docker.png
│   │   ├── 03-iam-jenkins.png
│   │   └── 04-env-injection.png
│   └── specs/
│       ├── cloud-infrastructure.md
│       └── cicd-pipeline.md
├── jenkins/                     # Jenkins controller image and pipeline
│   ├── Dockerfile
│   ├── Jenkinsfile
│   ├── compose.yaml             # Canonical Compose file for Jenkins on EC2
│   └── plugins.txt
└── scripts/
    └── ec2-setup.sh             # Amazon Linux EC2 bootstrap script
```

## Artifact Reference

### Containerization (`docker/`)

| File | Target Location in App Repo | Purpose |
| --- | --- | --- |
| [compose.yaml](./docker/compose.yaml) | Project root | Backend + frontend Compose stack |
| [backend/Dockerfile](./docker/backend/Dockerfile) | `spring-todo-backend/` | Gradle 8 + JRE 21 multi-stage build |
| [backend/.dockerignore](./docker/backend/.dockerignore) | `spring-todo-backend/` | Excludes Gradle, build, and DB files |
| [frontend/Dockerfile](./docker/frontend/Dockerfile) | `angular-todo-frontend/` | Node 22 + Nginx Alpine multi-stage build |
| [frontend/.dockerignore](./docker/frontend/.dockerignore) | `angular-todo-frontend/` | Excludes `node_modules/` and `dist/` |
| [frontend/nginx.conf](./docker/frontend/nginx.conf) | `angular-todo-frontend/` | Static serving, `/api/*` proxy, SPA fallback |

### CI/CD Pipeline (`jenkins/`)

| File | Purpose |
| --- | --- |
| [Jenkinsfile](./jenkins/Jenkinsfile) | Declarative pipeline (Config, Checkout, Build/Test, Deploy) |
| [Dockerfile](./jenkins/Dockerfile) | Jenkins LTS Alpine image with Docker CLI, Node.js, AWS CLI |
| [compose.yaml](./jenkins/compose.yaml) | Runs Jenkins on EC2 with Docker socket and `.env` mount |
| [plugins.txt](./jenkins/plugins.txt) | Manifest of pre-installed Jenkins plugins |

### Host Provisioning and Runtime Config (`scripts/` and `configs/`)

| File | Purpose |
| --- | --- |
| [scripts/ec2-setup.sh](./scripts/ec2-setup.sh) | EC2 bootstrap (swap, Docker, Compose, Buildx, AWS CLI, Jenkins) |
| [configs/frontend-runtime/config.json](./configs/frontend-runtime/config.json) | Default runtime `apiUrl` (`""` locally, EC2 URL on S3) |
| [configs/frontend-runtime/app-config.ts](./configs/frontend-runtime/app-config.ts) | Angular `InjectionToken` contract for runtime `/config.json` |

### Documentation and Architecture Diagrams (`docs/`)

| File | Purpose |
| --- | --- |
| [docs/local-deploy.md](./docs/local-deploy.md) | Complete local Docker Compose and Nginx deep dive |
| [docs/remote-deploy.md](./docs/remote-deploy.md) | Production AWS S3 + EC2 deployment, CORS, and systemd guide |
| [docs/specs/cloud-infrastructure.md](./docs/specs/cloud-infrastructure.md) | Cloud provisioning requirements and checkpoints |
| [docs/specs/cicd-pipeline.md](./docs/specs/cicd-pipeline.md) | CI/CD pipeline stages and testing gate requirements |
| [docs/images/01-aws-deployment.png](./docs/images/01-aws-deployment.png) | AWS S3 + EC2 deployment architecture diagram |
| [docs/images/02-docker-outside-of-docker.png](./docs/images/02-docker-outside-of-docker.png) | Jenkins Docker-outside-of-Docker sibling container diagram |
| [docs/images/03-iam-jenkins.png](./docs/images/03-iam-jenkins.png) | AWS IAM credential flow diagram for Jenkins |
| [docs/images/04-env-injection.png](./docs/images/04-env-injection.png) | Read-only `.env` secret injection flow diagram |

## End-to-End Workflow

1. Copy [.env.example](./.env.example) to `/home/ec2-user/.env` (`chmod 600`)
   and populate real deployment values.
2. Execute [scripts/ec2-setup.sh](./scripts/ec2-setup.sh) on the EC2 host to
   install Docker, Compose, Buildx, and AWS CLI, clone `GIT_REPO_URL`, and
   start Jenkins via [jenkins/compose.yaml](./jenkins/compose.yaml).
3. Jenkins (built from [jenkins/Dockerfile](./jenkins/Dockerfile)) runs
   [jenkins/Jenkinsfile](./jenkins/Jenkinsfile) on pushes to `GIT_BRANCH`.
4. The pipeline builds and tests the Spring Boot backend, rebuilds the backend
   container via [docker/backend/Dockerfile](./docker/backend/Dockerfile), and
   restarts it with `--env-file /run/secrets/.env`.
5. The pipeline compiles the Angular frontend, rewrites `config.json` with
   `EC2_PUBLIC_IP`, and syncs the static bundle to `S3_BUCKET` with
   `aws s3 sync --delete`.
6. Because S3 and EC2 operate on distinct origins, `CORS_ALLOWED_ORIGINS` in
   `.env` must authorize the S3 static website URL as detailed in
   [docs/remote-deploy.md](./docs/remote-deploy.md).

## Environment Configuration (`.env.example` and `.env`)

Following the Twelve-Factor App (Factor III), Docker Compose Specification,
and OWASP secret-separation rules, all committed files contain only `${VAR}`
references and RFC 5737 documentation placeholders (`203.0.113.10`), while
real credentials remain in a single gitignored `.env` file (`cp .env.example .env`).

- [.env.example](./.env.example) is tracked in Git (`!.env.example` in
  [.gitignore](./.gitignore)) and declares every required key (`GIT_REPO_URL`,
  `GIT_BRANCH`, `BACKEND_IMAGE`, `SPRING_DATASOURCE_URL`, `JWT_SECRET`,
  `CORS_ALLOWED_ORIGINS`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`,
  `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET`, and `EC2_PUBLIC_IP`).
- `.env` is ignored automatically by [.gitignore](./.gitignore) (`L6142`) and
  stores environment-specific secrets locally or on EC2 (`/home/ec2-user/.env`
  with `chmod 600`, mounted read-only into Jenkins at `/run/secrets/.env:ro`).
- Never bake `.env` or `.env.production` into Docker images; inject variables
  at container runtime via Docker Compose `--env-file` or a secret manager
  such as AWS Secrets Manager.

## Cloud Provider Profile

Peer environments -- **AWS** | [Azure][env-azure] | [GCP][env-gcp] | [OCI][env-oci]

- **Key Products** -- EC2, S3, VPC, IAM, Lambda, RDS, DynamoDB, EKS, Bedrock.
- **Strengths and Best Fit** -- 200+ managed services, the largest tooling and
  partner ecosystem, and a mature multi-AZ/edge footprint (40 Geographic
  Regions, 127 Availability Zones, 700+ CloudFront PoPs). Best fit for
  general-purpose cloud architectures, multi-team enterprises, and specialized
  managed services.
- **Key Trade-Offs** -- High internet egress fees (starting near `$0.09/GB`
  after 100 GB free) and fewer total geographic regions than Azure or GCP
  (though every launched AWS Region provides 3+ Availability Zones).

### Quarterly Benchmark Log

| Quarter | Share | YoY Growth (Scope) | Footprint | Pricing Note | Notable Shift |
| --- | --- | --- | --- | --- | --- |
| Q3 2026 | 26% | +39.3% (`$46.0B` AWS) | 40 Regions, 127 AZs | `~$0.09/GB` egress, `$0.023` S3 | 6th straight speedup |

Sources -- Synergy Research Group (global share) and official AWS earnings and
global infrastructure documentation.

[env-azure]: https://github.com/YundaeLeeSong/ydjs-env-azure#cloud-provider-profile
[env-gcp]: https://github.com/YundaeLeeSong/ydjs-env-gcp#cloud-provider-profile
[env-oci]: https://github.com/YundaeLeeSong/ydjs-env-oci#cloud-provider-profile
