# Production Roadmap

A senior architect's assessment of what's needed to make this project truly production-grade. Ordered by priority.

---

## Priority 1 — Durable Job Queue

**Current state:** Background tasks live in FastAPI's memory. A pod restart silently drops all in-flight reviews.

**Fix:** Replace `BackgroundTasks` with **Redis + RQ** or **Celery**.

- Jobs survive pod restarts
- Failed jobs retry automatically (configurable backoff)
- Dead-letter queue for jobs that fail after max retries
- Job status visibility (pending / running / done / failed)

---

## Priority 2 — GitHub App Instead of Personal Access Token

**Current state:** `GH_TOKEN` is a personal access token. If leaked, full repository access is compromised. Token never expires.

**Fix:** Create a **GitHub App**.

- Comments appear as `pr-review-bot[bot]` with a custom avatar
- Installation tokens are scoped per-repo and expire every 1 hour
- Install once at org level — works across all repos automatically
- No risk of personal account compromise

---

## Priority 3 — Image Tagging + Rollback

**Current state:** Always deploying `review-agent:latest`. A bad deploy has no rollback path.

**Fix:**

- Tag images with git SHA: `review-agent:abc1234`
- Keep last 3 images in containerd
- CI/CD pipeline: build → test → deploy → smoke test → rollback on failure
- Add `kubectl rollout undo` to the deploy script as a fallback

---

## Priority 4 — Richer LLM Context

**Current state:** LLM only sees the raw diff with no surrounding code context.

**Fix:**

- Fetch ±50 lines around each changed hunk from GitHub API
- Include PR title, description, and labels in the prompt
- Detect file language and inject language-specific review rules
- Use a larger model (`llama-3.3-70b`) for complex files, fast model for trivial ones

---

## Priority 5 — Distributed Tracing (OpenTelemetry)

**Current state:** Logs exist but there's no trace linking webhook → diff fetch → Groq call → comment post.

**Fix:** Instrument with **OpenTelemetry**.

- Inject `trace_id` at webhook receipt and propagate through all async calls
- Export to **Grafana Tempo** (already using Grafana, natural fit)
- Every slow or failed review is one click to diagnose

---

## Priority 6 — Persistent Storage for Monitoring

**Current state:** Prometheus and Grafana use `emptyDir`. A pod restart wipes all metrics history.

**Fix:** Add PersistentVolumeClaims.

- 5Gi for Prometheus data (7-day retention)
- 1Gi for Grafana SQLite database

---

## Priority 7 — Pytest in CI

**Current state:** Tests exist but don't run in CI. Bad code can merge without tests running.

**Fix:** Add a test step to `.github/workflows/deploy.yml` before deploy.

```yaml
- name: Run tests
  run: pip install -r requirements-dev.txt && pytest tests/ -v
```

---

## Priority 8 — Per-Repo Configuration

**Current state:** Review behaviour is global. All repos get the same strictness and file filters.

**Fix:** Support a `.pr-review.yaml` in each repo root.

```yaml
skip_files:
  - "migrations/**"
  - "*.generated.ts"
severity_threshold: major
focus:
  - security
  - performance
model: llama-3.3-70b
```

---

## Additional Improvements

### Security
- **Secrets rotation** — use HashiCorp Vault or Kubernetes External Secrets Operator
- **Rate limiting** on `/webhook` endpoint via nginx `limit_req`
- **IP allowlist** — restrict `/webhook` to GitHub's published IP ranges only

### Reliability
- **Circuit breaker on Groq** — fail fast if Groq is down (use `pybreaker`)
- **Multi-replica safe semaphore** — move from in-process to Redis-backed concurrency control
- **Durable idempotency store** — SQLite resets on pod restart; move to Redis or Postgres

### Observability
- **Log aggregation** — ship logs to **Grafana Loki**
- **Grafana alerting rules** — alert on failure rate spikes or semaphore saturation
- **Review quality feedback** — track 👍/👎 reactions on bot comments to measure usefulness

### Developer Experience
- **Makefile** — `make dev`, `make test`, `make lint` targets
- **pre-commit hooks** — run ruff + pytest before every commit
- **Webhook simulator** — `scripts/simulate_webhook.py` to replay real payloads locally

---

## Current vs Target State

| Area | Current | Target |
|---|---|---|
| Job durability | In-memory (lost on restart) | Redis + RQ with DLQ |
| Auth | Personal Access Token | GitHub App |
| Deployments | `latest` tag, no rollback | SHA tags, automated rollback |
| LLM context | Raw diff only | Diff + surrounding code + PR context |
| Tracing | None | OpenTelemetry → Grafana Tempo |
| Storage | emptyDir (ephemeral) | PersistentVolumeClaims |
| Test CI | No | pytest gates merges |
| Config | Global | Per-repo `.pr-review.yaml` |
| Secrets | Static k8s Secrets | Vault / External Secrets |
| Concurrency | In-process semaphore | Redis-backed, multi-replica safe |
