# Setup & Deployment

## Prerequisites

- Docker & Docker Compose (local dev)
- Ubuntu VM with k3s (production)
- GitHub personal access token with `repo` scope
- GitHub webhook secret
- Groq API key (free at [console.groq.com](https://console.groq.com/keys))

## Local Development

```bash
git clone https://github.com/Gokulkrishna07/github_pr_review_agent.git
cd github_pr_review_agent
cp .env.example .env
# Fill in GH_TOKEN, GH_WEBHOOK_SECRET, GROQ_API_KEY

docker-compose up --build
curl http://localhost:8000/health
```

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `GH_TOKEN` | Yes | — | GitHub personal access token (`repo` scope) |
| `GH_WEBHOOK_SECRET` | Yes | — | Secret configured in GitHub webhook settings |
| `GROQ_API_KEY` | Yes | — | Groq API key from console.groq.com |
| `GROQ_MODEL` | No | `llama-3.1-8b-instant` | Groq model to use |
| `GROQ_TIMEOUT` | No | `60` | Groq API timeout in seconds |
| `LOG_LEVEL` | No | `INFO` | Logging level |
| `MAX_DIFF_LINES` | No | `500` | Max lines per file diff to review |

## Kubernetes Deployment (k3s)

### First-time setup

```bash
curl -sfL https://get.k3s.io | sh -

kubectl apply -f k8s/namespace.yaml

kubectl create secret generic agent-secret \
  --namespace=ai-reviewer \
  --from-literal=GH_TOKEN=<your_token> \
  --from-literal=GH_WEBHOOK_SECRET=<your_secret> \
  --from-literal=GROQ_API_KEY=<your_groq_key>

kubectl apply -f k8s/agent-configmap.yaml
kubectl apply -f k8s/agent-deployment.yaml
kubectl apply -f k8s/monitoring/prometheus.yaml
kubectl apply -f k8s/monitoring/grafana.yaml
kubectl apply -f k8s/ingress.yaml
```

### Update secrets

```bash
kubectl create secret generic agent-secret \
  --namespace=ai-reviewer \
  --from-literal=GH_TOKEN=<new_token> \
  --from-literal=GH_WEBHOOK_SECRET=<secret> \
  --from-literal=GROQ_API_KEY=<groq_key> \
  --dry-run=client -o yaml | kubectl apply -f -

kubectl rollout restart deployment/review-agent -n ai-reviewer
```

## CI/CD Pipeline

Pushes to `main` automatically deploy via GitHub Actions:

1. **Lint** — ruff check on `agent/`
2. **Deploy** — SSH into VM, pull latest, build Docker image, import to k3s, apply manifests, rollout restart

### Required GitHub Secrets

| Secret | Description |
|---|---|
| `VM_HOST` | VM IP or hostname |
| `VM_SSH_KEY` | SSH private key |
| `VM_SSH_USER` | SSH username |
| `VM_SSH_PORT` | SSH port |

## GitHub Webhook Configuration

1. Go to repo → **Settings → Webhooks → Add webhook**
2. **Payload URL**: `http://<VM_IP>/webhook`
3. **Content type**: `application/json`
4. **Secret**: same value as `GH_WEBHOOK_SECRET`
5. **Events**: select **Pull requests** only

## Troubleshooting

```bash
# Pod status
kubectl get pods -n ai-reviewer

# Agent logs
kubectl logs -f deployment/review-agent -n ai-reviewer

# Check metrics
curl http://<VM_IP>/metrics

# Test health
curl http://<VM_IP>/health
```
