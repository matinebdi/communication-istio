# Communication Istio — Bookinfo on Minikube

End-to-end demo of the [Istio](https://istio.io) service mesh running on a local
[Minikube](https://minikube.sigs.k8s.io/) cluster, using the canonical **Bookinfo**
microservices application to showcase routing, ingress, mTLS-ready sidecars and the
full observability stack (Kiali, Prometheus, Grafana, Jaeger).

## Architecture

```
                                  ┌───────────────── default namespace ─────────────────┐
                                  │                                                     │
                                  │   ┌───────────────┐    ┌───────────┐                │
                                  │   │  productpage  │──► │  details  │                │
HTTP ──► istio-ingressgateway ──► │   │   (Python)    │    │  (Ruby)   │                │
                                  │   │               │    └───────────┘                │
                                  │   │               │    ┌───────────────────┐        │
                                  │   │               │──► │  reviews-v1 (Java)│        │
                                  │   │               │──► │  reviews-v2 (Java)│ ──┐    │
                                  │   │               │──► │  reviews-v3 (Java)│ ──┤    │
                                  │   └───────────────┘    └───────────────────┘   │    │
                                  │                                                ▼    │
                                  │                                       ┌───────────┐ │
                                  │                                       │  ratings  │ │
                                  │                                       │ (Node.js) │ │
                                  │                                       └───────────┘ │
                                  └─────────────────────────────────────────────────────┘
```

Each pod runs an **Envoy sidecar** injected by Istio (`istio-injection=enabled`),
intercepting every inbound and outbound request to expose telemetry without any
application change.

## Repository layout

| Path | Purpose |
|---|---|
| [bookinfo.yaml](bookinfo.yaml) | Deployments and Services for the 4 Bookinfo microservices (3 reviews versions). |
| [bookinfo-gateway.yaml](bookinfo-gateway.yaml) | Istio `Gateway` + `VirtualService` exposing `/productpage` on the ingress gateway. |
| [addons/](addons/) | Observability stack manifests (Kiali, Prometheus, Grafana, Jaeger). |
| [cleanup.sh](cleanup.sh) | Removes Bookinfo, the Gateway and its routing rules from the cluster. |

All YAML files are unmodified copies from the official `samples/` directory of
**Istio 1.30.0**.

## Prerequisites

- Docker Desktop running
- `minikube` (tested with v1.35+)
- `kubectl`
- `istioctl` 1.30 (download from https://github.com/istio/istio/releases)

## Usage

```bash
# 1. Local cluster + Istio control plane
minikube start
istioctl install --set profile=demo -y
kubectl label namespace default istio-injection=enabled

# 2. Deploy the app
kubectl apply -f bookinfo.yaml
kubectl apply -f bookinfo-gateway.yaml

# 3. Expose ingress on localhost (keep this open, requires admin on Windows)
minikube tunnel

# 4. Hit the app
curl http://127.0.0.1/productpage

# 5. Observability
kubectl apply -f addons/
istioctl dashboard kiali       # http://localhost:20001/kiali
istioctl dashboard grafana     # http://localhost:3000
istioctl dashboard jaeger      # http://localhost:16686

# 6. Generate some traffic so the dashboards have data to show
for i in $(seq 1 200); do curl -s -o /dev/null http://127.0.0.1/productpage; done
```

Open `http://127.0.0.1/productpage` in a browser and refresh a few times — the
*Reviews* block alternates between three versions (no stars / black stars / red
stars), demonstrating round-robin load balancing across the three `reviews`
deployments by their shared `app=reviews` selector.

## What you can observe

- **Kiali** — live topology graph: `ingressgateway → productpage → details, reviews → ratings`, with req/s, success rate, p95 latency and mTLS status on every edge.
- **Grafana** — pre-built *Istio Mesh / Service / Workload* dashboards backed by Prometheus.
- **Jaeger** — distributed traces of a single `/productpage` request, span-by-span through all four services.

## Teardown

```bash
bash cleanup.sh
kubectl delete -f addons/
istioctl uninstall -y --purge
kubectl delete namespace istio-system
kubectl label namespace default istio-injection-
```

## References

- Istio: https://istio.io/latest/docs/
- Bookinfo: https://istio.io/latest/docs/examples/bookinfo/
- Kiali: https://kiali.io/
