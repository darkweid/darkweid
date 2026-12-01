## 👋 Hey! I'm Mark.

Software engineer with 5+ years of commercial experience, and a modern-day nomad 🌍:
I've lived in ten countries over the past four years.

Most of what I build I also run. I start from an empty repo or from a legacy codebase
nobody wants to touch, get it to production, and keep looking after it once real users
show up: the code, the cluster it runs on, the pipeline, the security review, the docs.
When something is broken or stuck, I'm usually the one who figures out why and gets it
shipped.

A lot of that work happens in **regulated domains**: US trucking compliance (ELD under
FMCSA/DOT rules) and **fintech and banking**, with card payments, bank security
requirements and audits. Audits stopped scaring me a while ago, because I plan for them
from the first commit.

Python is home. I reach for Go or TypeScript when the job needs them.

## What you can come to me for

- **A product from zero to production:** the domain model, APIs, background jobs,
  integrations, infrastructure and the first release, built by one person from start
  to finish.
- **A legacy rescue:** a live system with no tests, no types and hand-run deploys, made
  safe to change while features keep shipping. On one project the suite went from 6
  tests to over 1,500.
- **Production infrastructure:** Kubernetes or a single VPS, provisioned as code, with
  CI/CD, secrets, backups that are proven to restore, monitoring and alerts.
- **Safe releases:** rolling, canary and blue/green deploys, images built once and
  promoted, quick rollback.
- **Security and compliance work:** I studied cyber security, so auditors and
  information security teams are easy to work with for me. Audit trails, security
  questionnaires, threat-aware design.
- **Technical documentation when it matters:** architecture and deployment diagrams,
  data flows, sizing, HA/DR plans, API references.
- **Code review and mentoring:** I review the team's code, mentor developers and set
  the conventions and CI checks that keep a codebase in shape as the team grows.
- **Integrations:** payment gateways and card tokenization, subscription billing
  (Stripe, Polar), POS systems, government e-services and national ID sign-in, OAuth
  providers, telephony, SMS, email and push, alerts to Slack, Discord and webhooks,
  Telegram bots and Mini Apps, maps and routing, LLM and speech providers.

## Kinds of systems I've built and run

- **Regulated logistics platform:** core backend of an electronic logging (ELD)
  platform for US trucking. Hours of Service rules and violations, FMCSA submissions,
  IFTA fuel-tax and DVIR reports, auditable change history, multi-tenant RBAC,
  real-time updates over WebSockets, Kubernetes on AWS with autoscaling.
- **Geo service:** designed, built and launched on my own: GPS points turned into
  FMCSA-style locations, truck routing on OpenStreetMap data (Valhalla, PostGIS,
  pgRouting), state border distances, API keys with scoped permissions and rate limits.
- **Banking content platform:** CMS behind a bank's public website: a block-based
  page builder with one JSON Schema contract shared by admin, backend and site,
  versioning, scheduled publishing, three languages, antivirus scanning of uploads,
  full-text search. Built to bank security requirements.
- **Booking marketplace:** salons and independent masters: a booking engine with
  auto-accept, waitlists, cancellation rules and penalties; an AI assistant that talks to
  clients; phone calls through Asterisk with voice prompts in three languages; a
  Telegram Mini App. Over 500 endpoints and 10,000+ tests.
- **Entertainment venue platform:** reservations confirmed by staff through a
  Telegram bot, deposits, card payments, sync with club management and POS systems.
  Took over a live legacy codebase and brought it under tests, strict typing and safe deploys.
- **Food-tech ordering:** takeaway ordering synced with a POS, card payments with
  holds, retries and fiscal receipts, curbside pickup, real-time order status.
- **Multi-tenant B2B SaaS:** platform layer: auth, tenants, billing, Google Workspace
  integration with encrypted tokens, durable workflows on Temporal; AI features such as
  speech-to-form and generated job descriptions.
- **Healthcare, e-commerce, Telegram bots and LLM tools:** a CRM for an
  international network of dental clinics, a store backend for a website and two
  mobile apps, learning and trading bots, an LLM meal planner where every number comes
  from the database, never from the model.

## Expertise in detail

<details>
<summary><b>Infrastructure and delivery</b></summary>

- **Kubernetes:** k3s on bare cloud VMs and managed clusters on AWS. Helmfile and
  Kustomize, Traefik ingress, cert-manager, NetworkPolicies with reachability tests,
  RBAC, PriorityClasses, autoscaling.
- **Data in the cluster:** PostgreSQL on CloudNativePG, RabbitMQ through its operator,
  NATS JetStream, Redis.
- **Servers as code:** Ansible for provisioning and hardening: SSH, nftables firewall,
  admin access only through Tailscale, separate admin and deploy accounts.
- **Backups:** etcd snapshots of the cluster state stored off the node; Barman Cloud
  and pgBackRest point-in-time recovery to encrypted, versioned object storage with
  object lock; regular restore drills.
- **Observability:** Prometheus, Grafana, Loki, Alloy, Sentry; alert rules covered by
  unit tests.
- **CI/CD:** GitHub Actions and GitLab CI, stage and prod pipelines, Telegram release
  notifications.
- **CI runners:** dozens of self-hosted GitHub Actions and GitLab runners,
  provisioned as code, with rootless BuildKit image builds.

</details>

<details>
<summary><b>Security</b></summary>

Things I put into a project by default:

- **Supply chain:** SBOM in CycloneDX with SPDX licenses and vulnerability checks,
  Trivy image scans, pip-audit, Dependabot, pinned and hash-checked dependencies.
- **Secrets:** gitleaks in every pipeline; secrets live in HashiCorp Vault or Infisical and
  reach workloads through operators, never baked into images.
- **Application:** RBAC and scoped API keys, append-only audit logs, Argon2 password
  hashing, rotating refresh tokens with reuse detection, encrypted third-party tokens,
  antivirus scanning of uploads, card tokenization with no card numbers stored, Bandit
  in CI.
- **Working with security teams:** I prepare what auditors and information security
  departments ask for, answer their security requirements and fix what they find.

</details>

<details>
<summary><b>CI/CD and code quality</b></summary>

To me the pipeline is part of the product. On legacy code I add tests and strict mypy
a bit at a time: around the risky parts first, then as a CI gate so nothing slides back.

[fastapi-template](https://github.com/darkweid/fastapi-template) shows what that looks like:

- **Checks in parallel:** pre-commit (ruff, black, strict mypy, bandit, shellcheck,
  actionlint), Alembic migration heads, pip-audit, gitleaks.
- **1,800+ tests:** unit, integration and contract tests against real PostgreSQL and
  Redis, run in parallel with pytest-xdist, each worker on its own database. Coverage
  goes to Coveralls.
- **Backup smoke test:** CI proves a database backup actually restores.
- **No wasted runs:** a tree that has already passed CI is not tested again.
- **Build once, deploy the same image:** release promotes the exact image CI built;
  deploy checks it exists before it ships.
- **Infrastructure code is tested too:** the Ansible role runs on a matrix of Ubuntu
  versions; CI checks that a second run changes nothing and that failure cases fail safely.

</details>

<details>
<summary><b>Technical documentation</b></summary>

When a project needs paperwork, I write it: C4 context and container diagrams,
deployment schemes, data-flow diagrams that mark personal data, SBOM and license
registers for legal review, sizing, HA/DR and support models, decision logs, and API
references that frontend and mobile teams work from (one of them runs to 150+ pages).
Diagrams live as code and rebuild with one command.

</details>

<details>
<summary><b>Tech stack</b></summary>

| Area | What I run in production |
|---|---|
| **Backend** | Python 3.9–3.14: async FastAPI, SQLAlchemy 2, Alembic, Pydantic v2, Django/DRF, Flask, aiogram 3; Go for high-concurrency workers |
| **Architecture** | DDD-style modules, dependency injection, repositories and Unit of Work, transactional outbox, idempotent consumers, import-linter contracts between layers, WebSockets scaled across instances with Redis pub/sub |
| **Async and messaging** | Celery, taskiq, Temporal durable workflows, RabbitMQ, NATS JetStream, Redis Streams |
| **Data** | PostgreSQL (PostGIS, pgRouting, query tuning), Redis/Valkey, Elasticsearch, OpenSearch, S3-compatible storage (SeaweedFS, MinIO) |
| **Platform** | Kubernetes (k3s, EKS), Helm/Helmfile, Kustomize, operators (CloudNativePG, RabbitMQ, NATS), Traefik, cert-manager, Ansible, Tailscale, Cloudflare |
| **Delivery** | GitHub Actions and GitLab CI with self-hosted runner fleets, rootless BuildKit |
| **Reliability** | Prometheus, Grafana, Loki, Alloy, Sentry, tested alert rules, pgBackRest/Barman PITR, etcd snapshots, restore drills |
| **Security** | SBOM (CycloneDX), Trivy, pip-audit, Bandit, gitleaks, HashiCorp Vault, Infisical, OAuth 2.0/OIDC, Argon2, ClamAV |
| **Quality** | pytest with xdist on real databases, strict mypy, ruff, contract tests, Coveralls |
| **AI** | LLM features via OpenRouter, OpenAI and Anthropic; speech-to-text, text-to-speech, voice bots on Asterisk; MCP servers |

</details>

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Bash Script](https://img.shields.io/badge/bash_script-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)

![Postgresql](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/Rabbitmq-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?style=for-the-badge&logo=natsdotio&logoColor=white)
![Celery](https://img.shields.io/badge/celery-%2337814A.svg?style=for-the-badge&logo=celery&logoColor=white)
![Temporal](https://img.shields.io/badge/temporal-000000?style=for-the-badge&logo=temporal&logoColor=white)
![OpenSearch](https://img.shields.io/badge/opensearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/elasticsearch-%230377CC.svg?style=for-the-badge&logo=elasticsearch&logoColor=white)

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/helm-%230F1689.svg?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=for-the-badge&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/gitlab%20ci-%23181717.svg?style=for-the-badge&logo=gitlab&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Traefik](https://img.shields.io/badge/traefik-%2324A1C1.svg?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Tailscale](https://img.shields.io/badge/tailscale-%23242424.svg?style=for-the-badge&logo=tailscale&logoColor=white)

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Hetzner](https://img.shields.io/badge/hetzner-%23D50C2D.svg?style=for-the-badge&logo=hetzner&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-%230167ff.svg?style=for-the-badge&logo=digitalOcean&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Sentry](https://img.shields.io/badge/sentry-%23362D59.svg?style=for-the-badge&logo=sentry&logoColor=white)
![Trivy](https://img.shields.io/badge/trivy-1904DA?style=for-the-badge&logo=trivy&logoColor=white)

## How I work with AI

I use coding agents every day and built the setup they work in. My part is deciding
what gets built, giving agents the right context and checking what they produce.

- **Spec first:** every feature gets a spec and a plan, an independent review of the
  plan, implementation by subagents, and a review of the whole branch. Each step goes
  to the model that suits it; reviews and security audits always run on the strongest one.
- **Context engineering:** one set of rules every agent follows in every project,
  self-hosted long-term memory with semantic search, per-project lessons files, and a
  design checklist built from past audits that every spec and plan must pass. Hooks
  block wasteful reads, compress shell output and load the relevant lessons at the start
  of a session.
- **Done means verified:** a task is finished only when tests, linters and CI pass.
  Review findings are fixed in the same pass and re-reviewed until nothing serious is
  left, and every recurring mistake an agent made goes into the lessons so it doesn't happen
  again.
- **Parallel work:** several features move at once, each agent in its own git worktree.
- **Where agents run:** on my own machine, in the cloud, or on a development server I
  set up for this work and keep in sync with my machine.
- **Tools I wrote for it:** switching between subscriptions, a macOS widget for usage
  limits, Telegram pings when a session stalls and reminders that agents schedule.
- **AI inside products:** LLM features with provider fallback, answers grounded in the
  database instead of the model, an AI assistant that talks to clients, voice bots on
  Asterisk.
- **Evals before picking a model:** an offline harness that runs the production code
  path on a set of fixtures. Deterministic checks for schema and grounding come first,
  then a blind LLM judge looks for claims a wrong answer would make. Every config runs
  more than once to measure consistency, and the report projects monthly cost and
  latency per model under a hard spend cap.

## Open source

- **[fastapi-template](https://github.com/darkweid/fastapi-template):** production-ready
  FastAPI template with modular domains, Unit of Work, transactional outbox, cache
  layer, rate limiting, strict mypy, and Ansible that turns a bare VPS into a server
  ready for CD. Several of the systems above started from it.
- **[telegram-bot-template](https://github.com/darkweid/telegram-bot-template):**
  production-ready Telegram bot template on aiogram 3: layered architecture,
  transactional outbox for background tasks, an LLM layer with fallback, full Docker
  setup and the same Ansible server provisioning.
- **[EngFlowBot](https://github.com/darkweid/EngFlowBot):** Telegram bot for English
  learners: spaced-repetition vocabulary, micro grammar tests, reminders, admin tools.
- **[coding-agent-limits](https://github.com/darkweid/coding-agent-limits):** native
  macOS widget in Swift that shows Claude and Codex usage limits across accounts.

## A bit more about me

I mix tech with adventure, always exploring new places, cultures and ideas. When I'm not
behind the screen coding, you'll find me traveling, staying active and constantly
learning something new.

### **_Never stop exploring._**

## How to reach me

<a href="https://t.me/shamanskii">
  <img alt="Telegram" src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/mark-sh/">
  <img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" />
</a>
