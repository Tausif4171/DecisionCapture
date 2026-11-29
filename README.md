# DecisionCapture

Capture engineering decisions from GitHub pull requests and bring their reasoning into future reviews.

DecisionCapture stores decisions from merged PRs, connects them to GitHub issues, and checks new PRs for possible conflicts with earlier decisions. Engineers can find why an approach was chosen before changing direction.

[How it works](#how-it-works) | [Project status](#project-status) | [Quick start](#quick-start) | [Screenshots](#screenshots) | [Roadmap](#roadmap) | [Documentation](#documentation)

## How it works

Consider a team that replaces JWT authentication with server-managed sessions. The PR explains the security concerns and maintenance tradeoffs. Months later, someone proposes bringing JWT back.

DecisionCapture preserves the earlier reasoning and can surface it in the new PR as a potential conflict, with evidence and a link to the historical decision. The reviewer decides whether the warning applies.

### V1: Capture decisions

Merged PRs arrive through a GitHub webhook or the included GitHub Action. DecisionCapture collects the title, description, commits, changed files, bounded diff, comments, reviews, and approvals.

A scoring step filters low-signal changes before AI extraction. Ollama extracts the decision, reason, alternative, impact, category, and confidence. Results that meet the evidence and confidence checks can be auto-approved; others enter the review queue. Reviewers can edit, approve, reject, or reopen a decision, with changes recorded in an audit trail.

Search finds stored decisions by text, repository, category, status, author, or source PR.

### V2: Connect the context

Decisions can be linked to GitHub issues through an issue picker, an explicit reference in the merged PR description, or a manual URL.

GitHub issue synchronization stores metadata and the last successful sync time. If an issue becomes unavailable, its link and last known metadata remain. Document and meeting URLs can be linked manually; automatic ingestion and Linear/Jira integrations are not implemented.

### V3: Review relationships and conflicts

V3 has two separate workflows:

- **Decision relationships:** Compare an approved decision with earlier approved decisions from the same repository. Suggestions include related, builds on, supersedes, and possible conflict. A reviewer must accept a suggestion before it becomes a confirmed relationship.
- **Open-PR conflict detection:** Compare an eligible PR with earlier approved or rejected decisions. A bounded candidate search, embedding similarity, and evidence checks select potential conflicts. Results appear in the dashboard, a GitHub Check, and one updated bot comment.

Warnings are advisory and use a neutral check conclusion when a potential conflict is found. Dismissal and resolution record the reviewer and note. New commits trigger fresh analysis and make older open warnings stale.

Both V3 workflows are disabled by default and enabled separately.

## Project status

| Area | Current scope | Status |
| --- | --- | --- |
| V1 — Capture | PR capture, extraction, search, review, and audit history | Implemented |
| V2 — Context | Manual context links and GitHub issue linking/synchronization | Implemented; automatic integration is limited to GitHub issues |
| V3 — Intelligence | Reviewed decision relationships and advisory open-PR conflict detection | Implemented; remaining operational checks and scale benchmarks are pending |
| Observability | Metrics, dependency health, and alerting | Separate implementation; integration into `master` and production validation are pending |

### Observability rollout

The metrics endpoint, instrumentation, alert rules, and runbook are implemented on a separate branch and are not included in `master` yet. Integration, production metric collection, alert routing, and end-to-end recovery testing remain pending.

## Quick start

Requires Git, Docker, and Docker Compose. Ollama runs in the Docker stack; model downloads and inference need sufficient disk space and memory.

```bash
git clone https://github.com/Tausif4171/decisioncapture.git
cd decisioncapture
cp .env.example .env
```

Set `POSTGRES_PASSWORD` in `.env` to a local password, then start the stack and download the extraction model:

```bash
docker compose up -d --build
docker compose exec ollama ollama pull llama3.1
curl -fsS http://localhost:4000/health
```

Open the [local dashboard](http://localhost:3088). The [backend](http://localhost:4000/health) runs on port 4000. The stack includes PostgreSQL, Redis, Ollama, the backend with workers, and the frontend. Backend startup applies the checked-in migrations when pgvector is available.

To try capture without connecting GitHub, submit the included sample PR:

```bash
curl -fsS -X POST http://localhost:4000/demo/pr
```

This creates sample data in your local database. Wait for analysis, then open Decisions or Review queue. Inference time depends on your hardware.

Local defaults use `AUTH_MODE=disabled` and keep both V3 workflows off. Configure GitHub authentication before exposing the dashboard publicly. See [GitHub setup](#github-setup) and [Enable V3](#enable-v3) for the next steps.

Stop the stack with `docker compose down`. Named volumes retain the database and downloaded models.

## Screenshots

These four examples show V1 capture, V2 linked context, and both V3 workflows. Open an image to read it at its original size. Supporting screenshots are available below.

### Decision Detail

**V1:** [PR #15](https://github.com/Tausif4171/DecisionCapture/pull/15) records an indexing choice, reasoning from the review discussion, the alternative, expected impact, and capture history.

![Complete approved database decision page, including reasoning, source PR, changed file, and audit history](docs/screenshots/v1-decision.jpg)

### Linked GitHub Context

**V2:** The decision from [PR #30](https://github.com/Tausif4171/DecisionCapture/pull/30) is linked to [issue #29](https://github.com/Tausif4171/DecisionCapture/issues/29), which verifies automatic linking. The issue's status and metadata are synchronized.

![Complete decision page with a synchronized GitHub issue, source PR, reasoning, and audit history](docs/screenshots/v2-linked-context.jpg)

### Confirmed Decision Relationships

**V3:** A reviewer confirmed that [PR #40](https://github.com/Tausif4171/DecisionCapture/pull/40), which prioritizes explicit PR context, is related to [PR #38](https://github.com/Tausif4171/DecisionCapture/pull/38), which recognizes Markdown rationale sections. The record includes evidence and reviewer attribution.

![Complete decision page showing a confirmed relationship, its evidence, reviewer attribution, and audit events](docs/screenshots/v3-confirmed-relationship.jpg)

### Open-PR Conflict Review

**V3:** [PR #56](https://github.com/Tausif4171/DecisionCapture/pull/56) tests a proposal against the rejected decision from [PR #55](https://github.com/Tausif4171/DecisionCapture/pull/55). Both use documentation-only authentication-policy fixtures; runtime authentication is unchanged.

![Complete conflict review page showing the advisory notice, evidence, confidence, source links, and Dismiss and Resolve controls](docs/screenshots/v3-conflict-review.jpg)

<details>
<summary>More screenshots: Decision Memory, Review Queue, GitHub PR Review Comment, and Dashboard</summary>

The V1 search, review queue, and PR comment images are earlier captures; their counts and navigation reflect that stage of development.

### Decision Memory

**V1:** Find decisions and their reasoning, then open the source record.

![Decision search with status and sort controls, showing captured decisions and reviewer attribution](docs/screenshots/decisions.png)

### Review Queue

**V1:** Reviewers can correct extracted fields and approve or reject a pending decision. Fallback extraction is explicitly marked for human review.

![A pending decision with editable fields, approval and rejection actions, and a fallback review notice](docs/screenshots/pending.png)

### GitHub PR Review Comment

**V1:** The bot links the PR conversation back to the decision record and updates its comment as review progresses.

![Complete GitHub App review comment showing an approved decision, reviewer attribution, and a link to the stored record](docs/screenshots/github-pr-comment.png)

### Dashboard

This dashboard capture shows 25 stored decisions, review progress, recent decisions, and categories.

![Complete current dashboard showing decision counts, review progress, recent decisions, and categories](docs/screenshots/product-dashboard.jpg)

</details>

<details>
<summary>Complete GitHub conversation for the V3 conflict test</summary>

The [bot's comment](https://github.com/Tausif4171/DecisionCapture/pull/56#issuecomment-6032200109) includes evidence, confidence, similarity, and a link to the historical decision for the same test.

![Complete GitHub PR 56 conversation, including the DecisionCapture conflict review comment](docs/screenshots/v3-github-conflict.jpg)

</details>

## Architecture

```mermaid
flowchart TD
  Merged["Merged PR: Action or webhook"] --> CaptureQueue["BullMQ: decision analysis"]
  CaptureQueue --> Score["Score PR context"]
  Score -->|Below threshold| Ignore["Ignore"]
  Score -->|Eligible| Extract["Ollama extraction"]
  Extract --> Review["Evidence checks and review"]
  Review --> Memory["PostgreSQL: decisions and audit history"]

  Memory --> ContextQueue["BullMQ: GitHub issue sync"]
  ContextQueue --> Context["Linked context and stored metadata"]

  Memory --> Relationships["BullMQ: relationship analysis"]
  Relationships --> Confirm["Human confirmation"]

  Open["Open or updated PR: signed webhook"] --> ConflictQueue["BullMQ: conflict detection"]
  Memory --> Candidates["Bounded historical candidates"]
  ConflictQueue --> Candidates
  Candidates --> Rank["Ollama embeddings and pgvector ranking"]
  Rank --> Analyze["Evidence-backed conflict analysis"]
  Analyze --> Feedback["Dashboard, GitHub Check, and stable comment"]

  Memory --> UI["Next.js dashboard"]
  Context --> UI
  Confirm --> UI
```

**Stack:** TypeScript, Next.js, React, Express, Prisma, PostgreSQL with pgvector, Redis, BullMQ, Ollama, and Docker.

### Engineering choices

- **Evidence before approval.** Auto-approval requires explicit rationale, an impact statement, sufficient confidence, and a non-fallback extraction. Set `AUTO_APPROVAL_ENABLED=false` to require human review for every capture.
- **Required context.** Approval requires a decision, reason, and impact statement. An alternative is optional when no meaningful alternative was recorded.
- **Conservative fallback.** If Ollama extraction fails and fallback is enabled, explicit PR sections become a pending draft. Missing rationale is marked as missing.
- **Bounded analysis.** Conflict detection retrieves up to 100 lexical candidates and sends at most 20 embedding-ranked candidates to the analyzer by default.
- **Separate queues.** Capture, context sync, relationships, and conflict detection use distinct BullMQ queues with retries.
- **Review history.** Decisions retain source links, reviewer attribution, and audit records. Context and conflict review records are stored separately.

## GitHub setup

GitHub App credentials let the backend read PR context and post bot feedback. GitHub OAuth credentials let people sign in to the dashboard. Configure them separately.

### Connect a GitHub App

1. Install the App on the repositories you want to use.
2. Grant repository metadata and contents read access, plus issues, pull requests, and checks read/write access.
3. Point its webhook at `https://YOUR_BACKEND/github/webhook`. Use the same secret in GitHub and `GITHUB_WEBHOOK_SECRET`.
4. Subscribe to pull request, issues, issue comment, installation, and installation repositories events.
5. Configure these backend values:

```env
GITHUB_APP_ID=your-app-id
GITHUB_APP_INSTALLATION_ID=your-installation-id
GITHUB_APP_PRIVATE_KEY=your-private-key
GITHUB_WEBHOOK_SECRET=your-webhook-secret
APP_BASE_URL=https://your-dashboard.example.com
```

In a `.env` file, encode private-key line breaks as `\n`. Approve requested permission updates on the installed App as well as saving them in App settings.

A `GITHUB_API_TOKEN` is supported for PR enrichment and review comments. The V2 issue picker and synchronization use the configured GitHub App connection. An administrator or maintainer activates that connection from a decision's Linked context panel.

### Merged-PR GitHub Action

The included [workflow](.github/workflows/decisioncapture.yml) captures merged PRs. Configure these repository secrets:

| Secret | Value |
| --- | --- |
| `DECISIONCAPTURE_API_URL` | Public backend URL |
| `DECISIONCAPTURE_TOKEN` | Same value as backend `INGEST_API_TOKEN` |

Open-PR conflict detection uses webhooks; the merge-only Action does not trigger it.

<details>
<summary>Configure dashboard sign-in and permissions</summary>

Create a GitHub OAuth App and configure the backend:

```env
AUTH_MODE=github
AUTH_SESSION_SECRET=at-least-32-random-characters
GITHUB_CLIENT_ID=your-oauth-client-id
GITHUB_CLIENT_SECRET=your-oauth-client-secret
AUTH_ADMIN_LOGINS=your-github-login
AUTH_GITHUB_PUBLIC_VIEWERS=false
```

Generate a session secret with `openssl rand -hex 32`. Add other permitted accounts to `AUTH_ALLOWED_LOGINS` or the admin, maintainer, and reviewer lists.

For a hosted frontend that proxies API requests, use:

```env
# Frontend
NEXT_PUBLIC_API_URL=/api
API_INTERNAL_URL=https://your-backend.example.com

# Backend
APP_BASE_URL=https://your-frontend.example.com
FRONTEND_ORIGIN=https://your-frontend.example.com
GITHUB_OAUTH_CALLBACK_URL=https://your-frontend.example.com/api/auth/github/callback
```

Use that callback URL in the OAuth App too. For local development without the proxy, use `http://localhost:4000/auth/github/callback`.

Permissions are checked by the backend:

- Admins, maintainers, and reviewers can review decisions and manage conflict warnings.
- Admins and maintainers can reopen approved or rejected decisions.
- Viewers can read dashboard records. They can review a captured decision only when their login matches its author, recorded reviewer, or approver; they cannot dismiss or resolve conflicts.
- To allow any GitHub account to sign in as a viewer, use `AUTH_GITHUB_PUBLIC_VIEWERS=true`.

</details>

## Enable V3

First verify database migrations, queue workers, GitHub App permissions, and both Ollama models. For Docker, download the embedding model:

```bash
docker compose exec ollama ollama pull nomic-embed-text
```

Start with shadow mode so conflict scans store results without publishing GitHub feedback:

```env
QUEUE_MODE=bullmq
QUEUE_WORKER_ENABLED=true
RELATIONSHIP_ANALYSIS_ENABLED=true
CONFLICT_DETECTION_ENABLED=true
CONFLICT_DETECTION_REPOSITORIES=your-owner/your-repository
CONFLICT_EMBEDDING_MODEL=nomic-embed-text
CONFLICT_EMBEDDING_DIMENSIONS=768
CONFLICT_SHADOW_MODE=true
CONFLICT_CHECK_ENABLED=true
CONFLICT_COMMENT_ENABLED=true
```

Restart or redeploy after configuration changes. In Docker, recreate the backend with `docker compose up -d backend`. Compose already sets BullMQ mode and enables the embedded workers.

```bash
curl -fsS http://localhost:4000/health/queue
curl -fsS http://localhost:4000/health/ai
curl -fsS http://localhost:4000/health/conflicts
```

After validating scans in shadow mode, set `CONFLICT_SHADOW_MODE=false` to publish the advisory Check and comment. Keep the embedding dimension at 768 unless you add a compatible migration.

Use the [relationship runbook](docs/v3-decision-relationships-runbook.md) and [conflict runbook](docs/v3-decision-intelligence-runbook.md) for webhook tests, review lifecycle, failure recovery, and rollback.

## Development

For development outside Docker, use Node.js 22, npm, PostgreSQL with pgvector, Redis, and Ollama. Set `DATABASE_URL`, `REDIS_URL`, and `OLLAMA_BASE_URL` in `.env` to those services.

```bash
npm ci
npm run db:generate
npm run db:sync -w @decisioncapture/backend
npm run dev
```

The development frontend runs at [localhost:3000](http://localhost:3000); the backend runs on port 4000. Use checked-in migrations for existing databases.

```bash
npm run typecheck
npm run lint
npm run test
npm run build
npm run test:e2e
```

Playwright starts an isolated Docker stack on ports 3098 and 4010, uses a disposable database, and removes that stack after testing. It requires Docker and Playwright's Chromium browser; install the browser with `npx playwright install chromium`. Use `E2E_USE_EXISTING_STACK=true` only when deliberately targeting an existing test stack.

## Documentation

| Reference | Covers |
| --- | --- |
| [Environment template](.env.example) | Available configuration and defaults |
| [V2 GitHub integration](docs/v2-github-integration-runbook.md) | Issue linking, synchronization, permissions, and recovery |
| [V3 decision relationships](docs/v3-decision-relationships-runbook.md) | Suggestions, human confirmation, stale relationships, and rollout |
| [V3 conflict intelligence](docs/v3-decision-intelligence-runbook.md) | Candidate selection, GitHub feedback, verification, and rollback |

<details>
<summary>API overview</summary>

| Area | Routes |
| --- | --- |
| Health | `GET /health`, `/health/queue`, `/health/ai`, `/health/conflicts` |
| Ingestion | `POST /github/webhook`, `POST /decisions/analyze` |
| Decisions | `GET /decisions`, `GET /decisions/stats`, `GET /decisions/:id` |
| Review | `PATCH /decisions/:id`, `PATCH /decisions/:id/approve`, `PATCH /decisions/:id/reject`, `PATCH /decisions/:id/reopen` |
| Decision audit | `GET /decisions/:id/audit` |
| Context links | `GET/POST /decisions/:id/contexts`, `DELETE /decisions/:id/contexts/:contextId` |
| Context refresh | `POST /decisions/:id/contexts/:contextId/refresh` |
| GitHub connection | `GET /contexts/providers/github/connection`, `POST /contexts/providers/github/connect` |
| GitHub picker | `GET /contexts/providers/github/repositories`, `GET /contexts/providers/github/issues` |
| Relationships | `GET /decisions/:id/relationships`, `POST /decisions/:id/relationships/analyze` |
| Relationship review | `PATCH /decisions/:id/relationships/:relationshipId/accept` or `/dismiss` |
| Conflicts | `GET /conflicts`, `GET/PATCH /conflicts/:id`, `GET /conflict-scans/:id` |
| Decision conflicts | `GET /decisions/:id/conflicts` |
| Dashboard session | `GET /auth/me`, `GET /auth/github`, `POST /auth/logout` |

Ingestion uses `INGEST_API_TOKEN` when configured. Dashboard routes use the GitHub session when authentication is enabled. Webhook requests require signature verification.

</details>

<details>
<summary>Repository layout</summary>

```text
apps/backend/       Express API, Prisma, queues, extraction, and review
apps/frontend/      Next.js dashboard and review interfaces
packages/shared/    Shared TypeScript contracts
.github/workflows/  Merged-PR capture workflow
docs/               Runbooks and screenshots
scripts/            Local Ollama tunnel and proxy helpers
docker-compose.yml  Local application and dependencies
```

</details>

## Current limits

V3 suggestions depend on the available PR history, model output, and evidence thresholds. A clean scan does not prove a PR is conflict-free, and confidence scores are not measured accuracy guarantees. Production readiness still requires completing the operational checks and 1,000/10,000/100,000-decision benchmarks in the runbooks.

## Roadmap

V4 and V5 are planned and are not implemented:

- **V4 — Decision Learning:** Find recurring decision patterns and compare them with recorded outcomes, such as incidents or reversals. This requires outcome data and validation before drawing conclusions.
- **V5 — Decision Advisor:** Use relevant historical decisions to suggest approaches, reviewers, and draft architecture decision records (ADRs) before implementation. Suggestions would include sources and remain subject to human review.

Maintained by [Tausif Khan](https://github.com/Tausif4171). Report bugs or suggest improvements through [GitHub Issues](https://github.com/Tausif4171/decisioncapture/issues), including reproduction steps and relevant logs with credentials removed.
