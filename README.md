# orders-fawkes-path

orders-fawkes-path. 

## Development

### Prerequisites

- Python 3.12+
- Docker and the `pack` CLI (only to build the image locally)
- kubectl

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally
uvicorn app.main:app --reload --port 8000

# Run tests
pytest tests/ -v

# Lint
black app/ tests/
flake8 app/ tests/
```

### API Documentation

Once running, visit:

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Deployment

This service is deployed via GitOps using Argo CD. Push to the main branch to trigger deployment.
Argo CD runs it as two apps, one per environment: `orders-fawkes-path-staging` and
`orders-fawkes-path-prod`.

```bash
# Check deployment status
argocd app get orders-fawkes-path-staging
argocd app get orders-fawkes-path-prod
```

## Monitoring

- Metrics: the `orders-fawkes-path` dashboard in your platform's Grafana
- Logs: Grafana's Explore view, with the Loki data source
- Traces: Grafana's Explore view, with the Tempo data source
