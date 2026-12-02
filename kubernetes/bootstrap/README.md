# Bootstrap

Infrastructure components managed by ArgoCD via the [App of Apps pattern](_apps.yaml).

## Components

| Component | Description |
|-----------|-------------|
| argocd | GitOps continuous delivery |
| cert-manager | TLS certificate management |
| cilium | CNI and network policies |
| cloudflared | Cloudflare Tunnel for external access |
| democratic-csi | CSI driver for TrueNAS storage |
| intel-gpu-plugin | Intel GPU device plugin |
| monitoring | Prometheus + Grafana stack |
| reflector | Secret/ConfigMap mirroring across namespaces |
| traefik | Ingress/Gateway API proxy |

## External Services

Some services run outside the cluster and are exposed through Traefik with the wildcard certificate:

| Service | Address | Hostname |
|---|---|---|
| TrueNAS | `10.0.0.3:443` | `data.local.nunosousa.dev` |
| Home Assistant | `10.0.0.103:8123` | `home.local.nunosousa.dev` |

Traffic flow:
```
Client → Cloudflare (*.local.nunosousa.dev)
       → 10.0.0.30 (k8s LoadBalancer / Traefik)
       → IngressRoute / HTTPRoute (Host match)
       → external host
```

Each external service uses a selector-less `Service` with a manually-created `Endpoints` resource. ArgoCD excludes `Endpoints` by default, so these resources must be applied manually after cluster bootstrap:

```bash
./kubernetes/bootstrap/traefik/apply-external-endpoints.sh
```

### Why manual?

ArgoCD excludes `Endpoints` and `EndpointSlice` to avoid noise from Kubernetes constantly updating them as pods scale. Overriding this exclusion works but adds unnecessary reconciliation churn. For a few static endpoints, a manual apply on bootstrap is the simplest trade-off.
