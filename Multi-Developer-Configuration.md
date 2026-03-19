# Multi-Developer Configuration (Web UI)

## Why This Is Needed

The agent currently uses a single hardcoded prompt and global config. This works for one team but breaks down when distributing the bot across multiple developers and repos:

- Different repos need different review focus (security-first vs. move-fast)
- Developers can't customize behavior without editing source code
- A `.pr-review.yaml` file per repo adds friction — not all developers have commit access
- No way to enable/disable the bot per repo from a central place

**Solution:** A lightweight web dashboard where developers connect their repos via GitHub OAuth and configure the bot once — no YAML files, no code changes.

---

## User Flow

1. Developer visits the dashboard
2. Clicks **Login with GitHub** (OAuth)
3. Selects which repos to enable the bot on
4. Configures review preferences per repo
5. Bot uses those settings automatically on every PR — no further action needed

---

## Configuration Options (Per Repo)

| Setting | Type | Example |
|---|---|---|
| **Focus areas** | Checkboxes | Security, Performance, Code Quality, Best Practices |
| **Severity threshold** | Dropdown | Show all / Major+ only / Critical only |
| **Custom rules** | Text area | "Flag any raw SQL queries, always use ORM" |
| **Skip patterns** | Text input | `migrations/**`, `*.generated.ts` |
| **Model override** | Dropdown | Use a more powerful model for complex repos |
| **Enabled** | Toggle | Enable/disable per repo without deleting config |

---

## Architecture

### Current flow
```
GitHub Webhook → Agent → Groq (hardcoded prompt) → GitHub Comment
```

### New flow
```
GitHub OAuth → Dashboard → save config to PostgreSQL
GitHub Webhook → Agent → fetch repo config from DB → Groq (dynamic prompt) → GitHub Comment
```

### Backend changes (FastAPI agent)
- Add `/config` API endpoints (CRUD per repo)
- Add GitHub OAuth callback endpoint
- Replace SQLite with PostgreSQL (also fixes idempotency multi-replica issue)
- Dynamic prompt builder that merges repo config before each review

### Frontend (React + Next.js)
- Login with GitHub
- Repo list with enable/disable toggle
- Config form per repo
- Review history — list of PRs reviewed, issues found per severity

### Database schema
```sql
CREATE TABLE repo_configs (
    owner               TEXT NOT NULL,
    repo                TEXT NOT NULL,
    enabled             BOOLEAN DEFAULT TRUE,
    focus               TEXT[],
    severity_threshold  TEXT DEFAULT 'minor',
    custom_rules        TEXT,
    skip_patterns       TEXT[],
    model_override      TEXT,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (owner, repo)
);
```

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Frontend | Next.js + Tailwind | Fast to build, SSR handles OAuth callbacks cleanly |
| Backend | Extend existing FastAPI | No new service needed |
| Database | PostgreSQL | Replaces SQLite, handles multi-replica correctly |
| Auth | GitHub OAuth | Already have GitHub integration |
| Deployment | Add frontend container to docker-compose + k8s | Same infra, no new cluster |

---

## Implementation Phases

### Phase 1 — Core (MVP)
- [ ] GitHub OAuth login
- [ ] Repo enable/disable toggle
- [ ] Config form: focus areas + severity threshold + custom rules
- [ ] Agent reads config from DB before each review
- [ ] PostgreSQL replaces SQLite

### Phase 2 — Visibility
- [ ] Review history page — all PRs reviewed per repo with issue counts
- [ ] Per-developer settings (override repo-level config)
- [ ] Webhook auto-registration — install bot from dashboard, no manual webhook setup

### Phase 3 — Intelligence
- [ ] Recurring issue tracking — "this developer repeatedly misses null checks"
- [ ] Review quality feedback — 👍/👎 on bot comments feeds back into prompt tuning
- [ ] Usage analytics — reviews per day, most common issue types

---

## Related Issues

- [#57](../../issues/57) — Web UI for multi-developer per-repo configuration
- [#31](../../issues/31) — Configuration scattered across 4 locations
- [#44](../../issues/44) — In-process state breaks under multiple replicas
- [#24](../../issues/24) — Blocking SQLite I/O
- Production Roadmap Priority 8 — Per-repo configuration
