# PRism PR Reviewer

[![CI](https://github.com/runlingli/prism/actions/workflows/ci.yml/badge.svg)](https://github.com/runlingli/prism/actions/workflows/ci.yml)

**Live demo:** [runling.online/prism](https://runling.online/prism/). Sign in with the prefilled demo account to explore the console, task dashboard and reports. The public demo has no model key configured, so it does not run new reviews.

- Reviews unified diffs and produces structured findings, suggested fixes, and tests.
- Handles GitHub `pull_request` webhooks for `opened`, `reopened`, and `synchronize`.
- Coordinates Lead, Security, Correctness and Reliability, and Critic agents.
- Stores task state, execution traces, and reports in SQLite.
- Exposes a JSON API and Markdown reports.
- Verifies webhook signatures with HMAC-SHA256 and can post review comments back to GitHub.
- Provides a web console, a task dashboard, and Prometheus metrics.
- Makes five model calls for a standard review. The Lead runs twice, two workers run once each, and the Critic runs once. High-risk reviews allow up to one worker revision round.
- Supports model-generated unified patches, AST/CST edits, and before-and-after tests in a sandbox. Automated fixes go to draft pull requests.
- Supports PostgreSQL and Redis for production deployments.
- Uses review feedback to evaluate, activate, and roll back prompt versions.
- Supports persisted checkpoints, execution budgets, and resuming interrupted tasks.
- Validates tool arguments against schemas and records structured observations.
- Isolates confirmed feedback by tenant and repository, supports retrieval, and expires old records.
- Uses Redis Streams acknowledgments, worker leases, exponential backoff, and a dead-letter queue.
- Deduplicates webhook deliveries, enforces replay windows, and updates existing review comments.
- Supports sign-in, role-based access control, tenant and repository isolation, and an immutable administrative audit trail.
- Validates skill manifests and signatures and isolates skill execution in a separate process.
- Checks compilation and tests after automated fixes and supports canary and shadow deployments.
- Emits OpenTelemetry traces, Prometheus metrics, and persisted alerts.

## Benchmark

Measured on `evaluation_data/pr_diff_100.jsonl`, 100 synthetic pull request diffs with labelled issues (all code and names in the fixtures are fictional). Every configuration used the same model and the same token and time budget.

| Configuration | F1 | High-risk recall |
|---|---|---|
| Single LLM reviewer | 0.814 | |
| Lead and workers, no Critic | 0.889 | |
| Lead, workers and Critic | **0.925** | **0.947** |
| With self-evolved review skills | 0.946 | |

The Critic only keeps findings backed by code evidence, which is where most of the gain over the plain multi-agent setup comes from.

To reproduce, point PRism at an OpenAI-compatible endpoint and run the ablation script. It makes real model calls, so it costs whatever your provider charges.

```bash
export PRISM_LLM_BASE_URL=https://your-provider.example/v1
export PRISM_LLM_API_KEY=...
export PRISM_LLM_MODEL=your-model
python scripts/run_agentic_evaluation.py evaluation_data/pr_diff_100.jsonl
```

## Quick Start

PRism uses Python 3.11. Install the dependencies and configure a local administrator in the same PowerShell session.

```powershell
python -m pip install -r requirements.txt

$bytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$env:PRISM_AUTH_REQUIRED = 'true'
$env:PRISM_AUTH_SECRET = [Convert]::ToBase64String($bytes)
$env:PRISM_BOOTSTRAP_ADMIN_USERNAME = 'admin'
$env:PRISM_BOOTSTRAP_ADMIN_PASSWORD = '<replace with a password of at least 10 characters>'

python -m prism
```

On macOS or Linux, the same setup in bash or zsh:

```bash
python3 -m pip install -r requirements.txt

export PRISM_AUTH_REQUIRED=true
export PRISM_AUTH_SECRET="$(openssl rand -base64 32)"
export PRISM_BOOTSTRAP_ADMIN_USERNAME=admin
export PRISM_BOOTSTRAP_ADMIN_PASSWORD='<replace with a password of at least 10 characters>'

python3 -m prism
```

Replace the placeholders with your own credentials. These variables apply to the current PowerShell session and its child processes. Restart PRism after changing them. The service can start and respond to health checks before a model is configured. Complete [Model Configuration](#model-configuration) before submitting a review.

PRism creates the bootstrap administrator only if the username is new. Restarting the service preserves existing passwords.

The default address is `http://127.0.0.1:8080/`. The console displays its sign-in dialog after an unauthorized API response and stores the session in browser `localStorage`. Sign out or clear site data to reset the session.

Sign in and send the returned bearer token with API requests.

```powershell
$session = Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/v1/auth/login `
  -ContentType 'application/json' `
  -Body (@{username='admin'; password='<your password>'} | ConvertTo-Json)
$headers = @{Authorization="Bearer $($session.access_token)"}
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/v1/reviews `
  -Headers $headers `
  -ContentType 'application/json' `
  -Body (@{
    repository = 'demo/api'
    pull_request = 12
    mode = 'agentic'
    diff = "diff --git a/app.py b/app.py`n--- a/app.py`n+++ b/app.py`n@@ -1 +1,2 @@`n+password = 'secret'`n+eval(user_input)"
  } | ConvertTo-Json)
```

The same request with curl (requires `jq`):

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8080/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<your password>"}' | jq -r .access_token)
curl -s -X POST http://127.0.0.1:8080/v1/reviews \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"repository":"demo/api","pull_request":12,"mode":"agentic","diff":"diff --git a/app.py b/app.py\n--- a/app.py\n+++ b/app.py\n@@ -1 +1,2 @@\n+password = '"'"'secret'"'"'\n+eval(user_input)"}'
```

Retrieve a task and its report.

```powershell
Invoke-RestMethod -Headers $headers http://127.0.0.1:8080/v1/tasks/<task-id>
Invoke-WebRequest -Headers $headers http://127.0.0.1:8080/v1/tasks/<task-id>/report
```

Run the test suite.

```powershell
python -m unittest discover -s tests -v
```

`evaluation_data/pr_diff_100.jsonl` contains 100 synthetic pull request diffs for controlled offline evaluation. The prompt evolution replay test requires `evaluation_data/prompt_evolution_130.jsonl`. To evaluate a different annotated dataset, run `python scripts/run_prompt_evolution_proof.py --dataset <replay-data.jsonl>`.

## Model Configuration

Use the DeepSeek API for token-based billing.

```powershell
$env:PRISM_LLM_PROVIDER = 'deepseek'
$env:PRISM_DEEPSEEK_API_KEY = '<deepseek-api-key>'
python -m prism
```

Free DeepSeek models on OpenRouter are subject to rate limits and availability.

```powershell
$env:PRISM_LLM_PROVIDER = 'openrouter-deepseek-free'
$env:PRISM_OPENROUTER_API_KEY = '<openrouter-api-key>'
python -m prism
```

If the configured free model becomes unavailable, set `PRISM_LLM_MODEL` to an available `:free` model or set the provider to `openrouter-free` to let the free router choose one.

Set the provider to `custom` for other OpenAI Chat Completions-compatible endpoints.

```powershell
$env:PRISM_LLM_PROVIDER = 'custom'
$env:PRISM_LLM_BASE_URL = 'https://example.com/v1'
$env:PRISM_LLM_API_KEY = '<token>'
$env:PRISM_LLM_MODEL = '<model-name>'
```

Supply secrets through the environment and keep them out of Git. PRism loads `.env` in the repository root or `prism/.env`. Environment variables take precedence over either file. Git ignores the root `.env` file.

```env
PRISM_LLM_PROVIDER=deepseek
PRISM_DEEPSEEK_API_KEY=<your API key>
```

## GitHub Webhook

PRism receives events through a repository webhook. A fine-grained personal access token is optional for public, read-only reviews.

```text
GitHub pull request event
        │
        ▼
https://<public-host>/webhooks/github
        │ HTTPS tunnel or reverse proxy
        ▼
http://127.0.0.1:8080/webhooks/github
        │
        ▼
PRism queues a review
```

### 1. Configure PRism

Generate a webhook secret and set a fine-grained GitHub token if your workflow needs one.

```powershell
$webhookBytes = New-Object byte[] 32
[Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($webhookBytes)
$env:PRISM_GITHUB_WEBHOOK_SECRET = [Convert]::ToBase64String($webhookBytes)

# Required for private repositories, posted review comments, or automated fixes.
$env:PRISM_GITHUB_TOKEN = '<GitHub fine-grained PAT>'

# Enable this to post or update a comment after each review.
$env:PRISM_AUTO_POST_REVIEW = 'true'

python -m prism
```

PRism verifies GitHub's HMAC-SHA256 signature with the webhook secret. Use a separate value for `PRISM_AUTH_SECRET`. The webhook endpoint authenticates requests using the signature, while the console uses bearer tokens.

Restrict the token to the repositories you plan to review and grant only the permissions required by your workflow.

| Operation | Permissions |
|---|---|
| Read private pull request diffs | `Contents: Read` and `Pull requests: Read` |
| Post review comments | `Pull requests: Read and write` |
| Create automated fix branches and commits | `Contents: Read and write` and `Pull requests: Read and write` |

A token is optional if you only receive events and review public repositories without posting comments or creating fixes. Set credentials before starting PRism and restart it after changes.

### 2. Forward HTTPS Traffic

GitHub needs a public HTTPS endpoint. For local development, forward traffic to `http://127.0.0.1:8080` with one installed tool.

```powershell
# Cloudflare Quick Tunnel
cloudflared tunnel --url http://127.0.0.1:8080

# Or use ngrok
ngrok http 8080
```

The tunnel displays a URL such as `https://example.trycloudflare.com` or `https://example.ngrok-free.app`. Keep the tunnel and PRism running. If the URL changes after a restart, update the webhook payload URL.

These quick tunnels expose the entire console and API on port 8080. Keep `PRISM_AUTH_REQUIRED=true` and use a strong administrator password and a random `PRISM_AUTH_SECRET`. For longer-lived deployments, use a reverse proxy to publish only `/webhooks/github` and, if needed, `/health`.

### 3. Add the Repository Webhook

In the repository, open **Settings → Webhooks → Add webhook** and configure the following fields.

| Field | Value |
|---|---|
| Payload URL | `https://<public-host>/webhooks/github` |
| Content type | `application/json` |
| Secret | The value of `PRISM_GITHUB_WEBHOOK_SECRET` |
| SSL verification | Enabled |
| Events | Choose **Let me select individual events** and select **Pull requests** |
| Active | Enabled |

PRism processes `opened`, `reopened`, and `synchronize` actions. It ignores other `pull_request` actions, downloads each accepted pull request diff, and queues a review.

### 4. Verify Delivery

Check that the health endpoint responds both locally and through the public address.

```powershell
Invoke-RestMethod http://127.0.0.1:8080/health
Invoke-RestMethod https://<public-host>/health
```

Open or reopen a pull request, or push a commit to an open pull request. In **Settings → Webhooks → Recent Deliveries**, check that `/webhooks/github` returns `202` and that the task appears in the console. If delivery fails, check the tunnel, the webhook path, the signing secret, and the token permissions.

By default, PRism stores results in the console. Set `PRISM_AUTO_POST_REVIEW=true` to post comments to the pull request.

Automated fixes cover supported patterns such as debug output, `shell=True`, and hardcoded Python credentials. PRism commits them to a new `prism/fix-pr-*` branch for review.

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Check service health |
| `POST` | `/v1/auth/login` | Sign in and get a short-lived, tenant-scoped bearer token |
| `POST` | `/v1/reviews` | Run a synchronous review |
| `POST` | `/v1/reviews?async=true` | Queue an asynchronous review |
| `GET` | `/v1/tasks/{id}` | Get task state, execution trace, and report |
| `GET` | `/v1/tasks/{id}/report` | Get the Markdown report |
| `GET` | `/v1/tasks/{id}/feedback` | List feedback for a completed review |
| `POST` | `/v1/tasks/{id}/fix` | Create and commit to an automated fix branch |
| `POST` | `/v1/tasks/{id}/feedback` | Submit a false positive, missed issue, or incorrect fix |
| `POST` | `/v1/tasks/{id}/cancel` | Request cancellation |
| `POST` | `/v1/tasks/{id}/resume` | Resume from the latest checkpoint |
| `POST` | `/webhooks/github` | Receive GitHub pull request webhooks |
| `POST` | `/v1/skills/reload` | Reload skills from the registry |
| `POST` | `/v1/evolution/auto` | Generate and evaluate a prompt from failure feedback |
| `POST` | `/v1/evolution/propose` | Evaluate a supplied prompt candidate |
| `GET/POST` | `/v1/evaluation/cases` | List or add versioned evaluation cases |
| `GET` | `/v1/evolution/status` | Check model and evaluation readiness |
| `GET` | `/v1/evolution/runs` | List persisted prompt evaluations |
| `POST` | `/v1/skills/{name}/versions/{version}/activate` | Activate or roll back a version |
| `POST` | `/v1/skill-evolution/auto` | Generate and evaluate a skill candidate from confirmed feedback |
| `POST` | `/v1/skill-evolution/propose` | Evaluate a supplied Agent Skill `SKILL.md` artifact |
| `GET` | `/v1/skill-evolution/status?skill_name={name}` | Check skill evaluation gates and the active version |
| `GET` | `/v1/skill-evolution/runs` | List skill evolution runs and metrics |
| `GET` | `/v1/skill-evolution/{name}/versions` | List skill artifact versions |
| `POST` | `/v1/skill-evolution/{name}/versions/{version}/activate` | Activate or roll back a skill artifact |
| `GET` | `/metrics` | Get Prometheus metrics |
| `GET` | `/api/alerts` | List tenant alerts |
| `GET` | `/api/audit` | List tenant audit events |
| `GET` | `/api/queue/dead-letters` | List dead-letter tasks |
| `POST` | `/v1/queue/dead-letters/replay` | Replay a dead-letter task |
| `GET/POST` | `/api/deployments/llm-review`, `/v1/deployments/llm-review` | Inspect or configure canary and shadow deployments |

By default, `POST /v1/reviews` accepts up to 1 MiB of diff text. A task has a default budget of eight steps and 120 seconds. See `.env.example` for configuration options.

## Architecture

```text
HTTP / GitHub Webhook
        │
        ▼
 ReviewService ── TaskStore (SQLite / PostgreSQL)
        │
        ▼
        ReviewHarness (runtime, checkpoints, resume, budgets, and tracing)
        │
        ├── DiffParser
        ├── Redis Streams (ACK, leases, retries, and dead letters)
        └── Multi-Agent Review
              ├── Lead: assigns work, assesses risk, and consolidates findings
              ├── Security Worker: checks inputs, permissions, and data handling
              ├── Correctness and Reliability Worker: checks state, failures, and concurrency
              ├── Critic: independently validates findings against evidence
              └── Gates: check output format, evidence, confidence, and release criteria
```

The Lead can request one revision round for a high-risk review. Workers use repository tools for evidence, and the Critic challenges findings with counterexamples.

## Writing Review Skills

Each directory under `skills/` defines an Agent Skill for a review domain. A skill supplies review criteria, investigation steps, and output requirements. Workers execute the tools provided by the runtime.

A skill package contains at least a `SKILL.md` file.

```text
skills/<skill-name>/
└── SKILL.md                 # YAML metadata and review instructions
```

The runtime reads these frontmatter fields.

- `name` must match the directory name and use lowercase letters, digits, and hyphens.
- `description` helps the Lead discover a skill and decide when to use it.
- `allowed-tools` lists the tools the skill can request. A worker receives only the tools permitted by both the skill and its role.

The Lead selects a skill and passes its Markdown instructions to the worker. Describe the scope, investigation steps, edge cases, evidence and severity criteria, false positives to rule out, remediation, verification, and output fields.

A package may include supporting text resources such as reference excerpts or checklists. The runtime exposes `read_skill_resource` only for selected skills and keeps reads within the package directory. Implementations live in `RepositoryToolSuite`, external integrations, or plugins.

```text
Discover SKILL.md
        ↓ Expose the name and description to the Lead
Select a review skill
        ↓ Load its instructions and restrict the available tools
Worker gathers repository evidence
        ↓
Validate finding format, evidence, confidence, and release criteria
```

Keep small, shared instructions in the global prompt. A separate skill can have its own scope, tool permissions, versions, and evaluations. Use `/v1/skill-evolution/*` to evaluate candidates, apply release gates, and roll back changes.

The built-in skills include a mission, review procedure, checklist, evidence and severity rules, remediation and verification, and an output contract. Copy a built-in skill as a starting point, adapt it to the new domain, and call `POST /v1/skills/reload` to load it for new tasks.
