# Architecture

## Overview

```
GitHub Webhook → nginx → Traefik → FastAPI Agent → Groq API → GitHub PR Comment
```

## Request Flow

1. Developer opens or pushes to a PR
2. GitHub fires a `pull_request` webhook to `http://<VM_IP>/webhook`
3. **nginx** receives the request and proxies to Traefik (port 80)
4. **Traefik** routes `/webhook` to the `review-agent` service
5. **FastAPI** (`agent.py`) verifies the HMAC-SHA256 signature and queues a background task
6. Background task fetches PR files via GitHub API (paginated)
7. **diff_parser** filters out binary files, lock files, and oversized diffs
8. Each file diff is sent to **Groq API** (llama-3.1-8b-instant) for review
9. Results are aggregated into a single formatted review comment
10. **github_client** posts the comment to the PR conversation

## Module Breakdown

| Module | Responsibility |
|---|---|
| `agent.py` | FastAPI app, webhook handler, review orchestration, metrics |
| `webhook_verify.py` | HMAC-SHA256 signature verification |
| `diff_parser.py` | Parse and filter GitHub diff format |
| `groq_client.py` | Groq API calls, response parsing, categorization |
| `github_client.py` | GitHub API (fetch files, PR details, post comments) |
| `idempotency.py` | SQLite-based duplicate webhook prevention |
| `metrics.py` | Prometheus counters, histograms, gauges |
| `config.py` | Pydantic settings from environment variables |

## Review Comment Format

```
## Code Review 🤖
---

### ✅ What's Good
- Clear separation of concerns between modules

### Issues Found

**🔴 Critical:**
- issue 1 — SQL injection risk `[app.py line 45]`

**🟡 Major:**
- issue 1 — Missing error handling `[api.py line 23]`

**🔵 Minor:**
- issue 1 — Unclear variable name `[utils.py line 10]`

**💡 Nit:** *(non-blocking)*
- issue 1 — Consider using f-string `[main.py line 5]`

---
*Reviewed by PR Review Bot · powered by Groq llama-3.1-8b-instant*
```

## Infrastructure

```
VM (Ubuntu, 10GB RAM)
├── nginx (port 8501, public entry point)
│   ├── /webhook → Traefik:80
│   └── /grafana → Traefik:80
└── k3s
    └── namespace: ai-reviewer
        ├── review-agent (FastAPI, port 8000)
        ├── prometheus (port 9090)
        ├── grafana (port 3000)
        └── Traefik ingress
```
