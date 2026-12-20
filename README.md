# TaskForge CloudOps

**A full-stack project management platform engineered from the ground up, with asynchronous job processing and an automated AWS deployment pipeline.**

<p>
  <a href="https://13.205.250.123/login">Live Application</a> ·
  <a href="https://github.com/yash-rai-93/taskforge-cloudops/releases/tag/v2.0.0">Latest Release · v2.0.0</a> ·
  <a href="https://github.com/yash-rai-93/taskforge-cloudops/actions/runs/42828875258">Production Deployment</a>
</p>

![TaskForge CloudOps dashboard](screenshots/dashboard/1.png)

## Overview

TaskForge CloudOps is a full-stack application for organizing teams, projects, and tasks in a collaborative workspace. It combines a responsive Next.js interface, a NestJS backend, PostgreSQL persistence, Redis-backed queues, and a dedicated BullMQ worker.

I designed and built the complete application from scratch, including the frontend, backend services, authentication and authorization flows, data layer, background-processing workflows, container setup, cloud infrastructure, CI/CD automation, and production deployment.

The project is deployed on AWS EC2 and uses GitHub Actions to validate changes, build and publish versioned container images, and deliver verified releases to production.

## Highlights

- **Workspace and organization management** — organize users, projects, and collaboration around organization boundaries.
- **Project and task workflows** — create projects, manage tasks, and track work through a responsive interface.
- **Secure authentication** — JWT-based authentication with organization- and project-scoped authorization.
- **Real-time updates** — Socket.IO integration for live application events.
- **Background processing** — dedicated BullMQ worker for asynchronous activity and project-summary jobs.
- **Project insights** — generate summaries containing task totals, status and priority breakdowns, and completion percentage.
- **Resilient job execution** — progress tracking, bounded retries, exponential backoff, safe failure handling, and result retention.
- **Containerized deployment** — independently deployable frontend, API, and worker services with PostgreSQL, Redis, and Nginx.
- **Automated delivery** — GitHub Actions, GitHub Container Registry, digest-pinned releases, and AWS deployment automation.

## Application

| Dashboard | Project details |
| --- | --- |
| ![Dashboard](screenshots/dashboard/1.png) | ![Project details](screenshots/dashboard/project-detail.png) |

| Task management | Organization workspace |
| --- | --- |
| ![Tasks](screenshots/dashboard/tasks.png) | ![Organization](screenshots/dashboard/organization.png) |

## Architecture

~~~mermaid
flowchart TD
    User["User / Browser"] --> Caddy["Caddy · HTTPS"]
    Caddy --> Nginx["Nginx reverse proxy"]
    Nginx --> Web["Next.js frontend"]
    Nginx --> API["NestJS API"]
    Web <--> API
    API --> DB[("PostgreSQL")]
    API --> Redis[("Redis")]
    Redis --> Worker["BullMQ worker"]
    Worker --> DB
~~~

The application is served through a single HTTPS origin. Caddy terminates TLS on the EC2 host and forwards requests to Nginx. Nginx routes frontend traffic to Next.js and API/WebSocket traffic to NestJS.

PostgreSQL and Redis are kept on the internal Docker Compose network. The API submits asynchronous jobs to Redis through BullMQ, while the dedicated worker processes jobs and persists the resulting data.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript |
| Backend | NestJS 11, Node.js, TypeORM |
| Authentication | JWT, Passport, role- and organization-scoped authorization |
| Database | PostgreSQL 16 |
| Queue and cache | Redis 7, BullMQ, ioredis |
| Real-time | Socket.IO |
| Containers and proxy | Docker, Docker Compose, Nginx |
| Cloud infrastructure | AWS EC2, VPC, Elastic IP, EBS, Terraform |
| CI/CD | GitHub Actions, GitHub Container Registry |
| Deployment | GitHub OIDC, AWS Systems Manager |
| HTTPS | Caddy, Let's Encrypt |

## Asynchronous project summaries

Project summaries are processed as background jobs instead of holding an API request open while the work runs.

~~~mermaid
sequenceDiagram
    participant UI as Next.js UI
    participant API as NestJS API
    participant Q as Redis / BullMQ
    participant W as Worker
    participant DB as PostgreSQL

    UI->>API: Request project summary
    API->>API: Authenticate and authorize
    API->>Q: Enqueue summary job
    API-->>UI: Return job ID
    Q->>W: Deliver job
    W->>DB: Read consistent project snapshot
    DB-->>W: Task aggregates
    W->>Q: Update progress and store result
    UI->>API: Poll job status
    API->>Q: Read job state and result
    API-->>UI: Return progress or summary
~~~

The worker calculates task totals, status counts, priority counts, and completion percentage from a consistent PostgreSQL snapshot. The frontend displays the real queue state and completed result.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/projects/:projectId/reports` | Enqueue a project-summary job |
| GET | `/api/v1/projects/:projectId/reports/:id` | Retrieve job state, progress, and result |
| GET | `/api/v1/health` | Check API and dependency health |

Job access is scoped to the requesting user, organization, and project. Transient processing failures use three attempts with exponential backoff. Completed and failed jobs follow bounded retention policies.

More detail: [Background Job Processing](docs/BACKGROUND_JOBS.md).

## Infrastructure and deployment

The production application runs on an Ubuntu 24.04 AWS EC2 instance in the Mumbai region.

- Terraform provisions a dedicated VPC, subnet, EC2 instance, Elastic IP, and encrypted EBS storage.
- Docker Compose runs the frontend, API, worker, PostgreSQL, Redis, and Nginx.
- Caddy terminates HTTPS and proxies traffic to the application.
- AWS Systems Manager provides secure host access and deployment transport.
- PostgreSQL and Redis use persistent storage.

### CI/CD workflow

~~~mermaid
flowchart TD
    Change["Pull request / push to main"] --> Checks["Lint, tests, audits and builds"]
    Change --> Images["Build frontend, API and worker images"]
    Images --> Integration["Compose and browser integration tests"]
    Checks --> Gate{"All required checks pass?"}
    Integration --> Gate
    Gate -->|Yes| Publish["Publish versioned images to GHCR"]
    Publish --> Bundle["Create digest-pinned release bundle"]
    Bundle --> Deploy["Deploy to AWS using OIDC and SSM"]
    Deploy --> Health["Container and public HTTPS health checks"]
    Health --> Complete["Promote verified release"]
    Gate -->|No| Stop["Stop release"]
~~~

The pipeline validates the backend and frontend, runs tests and dependency audits, builds all application images, and exercises the containerized stack. Successful main-branch builds publish versioned images to GitHub Container Registry and create a release bundle containing immutable image digests.

For production delivery, GitHub Actions obtains short-lived AWS credentials through OIDC and uses Systems Manager to reach the EC2 host. The deployment process applies database migrations, starts the release, waits for service health, and verifies the public HTTPS endpoint. Failed deployments trigger an attempt to restore the previous healthy release.

## Production release

| Detail | Value |
| --- | --- |
| Release | [v2.0.0](https://github.com/yash-rai-93/taskforge-cloudops/releases/tag/v2.0.0) |
| Commit | `400c8effe8583956cc1ef4a23dc192f85bb6db2c` |
| Deployment date | 10 November 2026 |
| Deployment workflow | [GitHub Actions run](https://github.com/yash-rai-93/taskforge-cloudops/actions/runs/42828875258) |
| Live application | [TaskForge CloudOps](https://13.205.250.123/login) |

The v2.0.0 production deployment completed successfully. GitHub Actions verified the public HTTPS application, and the running frontend, API, and worker image digests matched the release manifest. All six long-running containers were reported healthy.

## Run locally

### Prerequisites

- Git
- Docker Engine with Docker Compose v2.24 or later, or Docker Desktop with Compose

### Start the stack

~~~bash
git clone https://github.com/yash-rai-93/taskforge-cloudops.git
cd taskforge-cloudops

docker compose up -d --build --wait --wait-timeout 180
~~~

Open the following URLs:

- **Application:** http://localhost:8080
- **Mailpit inbox:** http://localhost:8025

Register a local account and complete email verification using the Mailpit inbox. Create a project, add tasks, and try **Project summary → Generate summary**.

### Useful commands

~~~bash
# View service status
docker compose ps -a

# Inspect application logs
docker compose logs --tail 80 api worker frontend nginx

# Stop the stack
docker compose down
~~~

A normal `docker compose down` preserves named data volumes. Adding `-v` removes the volumes and their data.

### Host-based development

To run the application processes directly on your machine, start the supporting services first:

~~~bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d postgres redis mailpit
~~~

Use Node.js 22 and the example environment files to run the API, worker, and frontend in separate terminals. See [Container Setup](docs/CONTAINERS.md) for the detailed development workflow.

## Configuration and security

Example configuration files are provided for local development and production:

| File | Purpose |
| --- | --- |
| `.env.example` | Local Compose configuration |
| `backend/.env.example` | Backend and worker development |
| `frontend/.env.local.example` | Frontend development |
| `.env.production.example` | Production configuration template |

Generate unique production database, Redis, and JWT credentials. Keep real environment files, private keys, access tokens, and credentials out of Git. Public Next.js environment variables are embedded at build time, so rebuild the frontend image after changing them.

## Operations and reliability

- Health checks cover the frontend, API, worker, PostgreSQL, Redis, and reverse proxy.
- Scheduled host checks monitor container health, restart counts, disk usage, persistent storage, backup freshness, and HTTPS.
- PostgreSQL backups run daily, are validated, and are retained locally for approximately seven days.
- Redis uses authenticated access and append-only-file persistence.
- The deployment system retains current and previous release bundles and includes an application rollback path.
- Application rollback preserves database volumes and does not automatically reverse database migrations.

Operational procedures and infrastructure details are available in the [Production Runbook](docs/PRODUCTION.md) and [AWS Infrastructure Guide](infra/aws/README.md).

## Production notes

- SMTP delivery is disabled in the current production configuration. Self-service registration verification, password-reset emails, and invitations require SMTP configuration.
- Stripe billing is optional and is not enabled in the current deployment.
- The application runs on a single EC2 instance, so deployments can briefly interrupt service.
- PostgreSQL backups are stored on the host's data volume; off-host backup replication and external paging are not configured.
- The rollback mechanism is implemented, but a live production rollback drill has not been performed.

## Documentation

- [Container setup and networking](docs/CONTAINERS.md)
- [Background job processing](docs/BACKGROUND_JOBS.md)
- [CI/CD and image releases](docs/CI_CD.md)
- [Production deployment and operations](docs/PRODUCTION.md)
- [Terraform and AWS infrastructure](infra/aws/README.md)

## Author

**Yash Rai** · [GitHub](https://github.com/yash-rai-93)
