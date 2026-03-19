# Monitoring

## Grafana Dashboard

Access at: `http://<VM_IP>/grafana`  
Login: `admin` / `admin`

The pre-built **PR Review Agent** dashboard has 4 sections:

### Overview
| Panel | Description |
|---|---|
| Total Reviews | All-time review count |
| Success Rate | % of reviews completed successfully |
| Active Reviews | Currently in-progress (max 3) |
| Avg Review Duration | Rolling 1h average end-to-end time |
| Groq Error Rate | % of Groq API calls that failed |
| Agent Memory | Current RSS memory usage |

### PR Reviews
- **Review Rate by Status** — success / failed / duplicate / skipped over time
- **Review Duration Percentiles** — p50 / p95 / p99 latency

### Groq API
- **Groq Request Rate** — success vs error per second
- **Total Groq Calls** / **Groq Errors** / **Groq Successes**

### Agent Health
- CPU usage, memory (RSS + virtual), open file descriptors, GC collections

---

## Prometheus Metrics

Scraped from `http://<VM_IP>/metrics` every 15 seconds.

| Metric | Type | Labels | Description |
|---|---|---|---|
| `pr_reviews_total` | Counter | `status` | Reviews by outcome |
| `pr_review_duration_seconds` | Histogram | — | End-to-end review time |
| `groq_requests_total` | Counter | `status` | Groq API calls |
| `active_reviews` | Gauge | — | In-progress reviews |
| `process_resident_memory_bytes` | Gauge | — | Agent RSS memory |
| `process_cpu_seconds_total` | Counter | — | Agent CPU time |

## Useful PromQL Queries

```promql
# Success rate over last hour
sum(rate(pr_reviews_total{status="success"}[1h])) /
sum(rate(pr_reviews_total[1h])) * 100

# p95 review duration
histogram_quantile(0.95, rate(pr_review_duration_seconds_bucket[5m]))

# Groq error rate
sum(rate(groq_requests_total{status="error"}[5m])) /
sum(rate(groq_requests_total[5m])) * 100

# Semaphore saturation check
active_reviews >= 3
```

## Recommended Alerts

| Alert | Condition | Severity |
|---|---|---|
| High failure rate | `rate(pr_reviews_total{status="failed"}[5m]) > 0.1` | Critical |
| Semaphore saturated | `active_reviews >= 3` for > 5 min | Warning |
| Groq errors spiking | `rate(groq_requests_total{status="error"}[5m]) > 0.2` | Warning |
| High review latency | p95 duration > 30s | Warning |
| Agent memory high | RSS > 200MB | Warning |

## Log Format

Logs are structured JSON:

```json
{"timestamp": "2026-03-19 05:42:08", "level": "INFO", "logger": "agent.agent", "message": "PR #3: review complete"}
```

```bash
# Follow logs
kubectl logs -f deployment/review-agent -n ai-reviewer

# Errors only
kubectl logs deployment/review-agent -n ai-reviewer | grep '"level": "ERROR"'
```
