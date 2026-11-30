# Training: Kargo & Argo Rollouts

Hands-on workshop on progressive delivery with Argo Rollouts (canary with Gateway API traffic shifting) and Kargo (promotion across dev / preprod / prod).

## Layout

| Path | Content |
|---|---|
| `app/` | Go demo app: shows its version and color, exposes Prometheus metrics, can fail on purpose |
| `app/config.go` | The knobs you change for each release (`Color`, `ErrorRate`) |
| `gitops/chart/` | Helm chart deploying the app (Deployment, Service, HTTPRoute) |
| `.github/workflows/app.yaml` | Tests the app and pushes a multi-arch image to GHCR on `vX.Y.Z` tags |

## The demo app

| Endpoint | Description |
|---|---|
| `/` | Web UI polling `/api/info`: one colored square per request, to see the traffic split between versions |
| `/api/info` | `{"version", "color", "hostname"}`; returns HTTP 500 for a fraction `ErrorRate` of requests |
| `/metrics` | Prometheus metrics: `http_requests_total{handler,code}`, `http_request_duration_seconds` |
| `/healthz`, `/readyz` | Probes, always OK, so a broken version is only caught by the canary analysis |

Run it locally:

```bash
cd app && go run -ldflags "-X main.version=0.0.1" .
```

## Releasing a new version

```bash
git tag v1.1.0 && git push origin v1.1.0
```

The workflow pushes `ghcr.io/<owner>/<repo>/demo-app:1.1.0` (linux/amd64 + linux/arm64).
