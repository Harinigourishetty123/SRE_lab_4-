# Grafana Observability Lab: Metrics, Logs and Traces on K3s

Step-by-step installation, data source setup and query languages. Based on the [DEVOPS_SRE_JITENDRA lab guide](https://github.com/papudippujitendra/DEVOPS_SRE_JITENDRA/blob/main/FULL_SRE_LAB/FULL-DevOps_SRE_Monitoring_Lab_Guide_Complete.md), with corrections.

> The commands have not been run on a live cluster for this document. Check each step's output as you go.

## Contents

1. [What you will build](#1-what-you-will-build)
2. [Prepare your machine and cluster](#2-prepare-your-machine-and-cluster)
3. [Install Prometheus and Grafana](#3-install-prometheus-and-grafana)
4. [Install Loki](#4-install-loki)
5. [Install Alloy](#5-install-alloy-to-collect-pod-logs)
6. [Install Tempo](#6-install-tempo-for-traces)
7. [Install the OpenTelemetry Collector](#7-install-the-opentelemetry-collector)
8. [Send test traces](#8-send-test-traces)
9. [Open Grafana](#9-open-grafana)
10. [Add the data sources](#10-add-and-configure-the-data-sources)
11. [Query languages](#11-query-languages)
12. [Build the dashboard](#12-build-the-dashboard)
13. [Troubleshooting and cleanup](#13-troubleshooting-and-cleanup)

## 1. What you will build

| Signal | Collected by | Stored in | Query language |
|---|---|---|---|
| Metrics | Prometheus (scrapes) | Prometheus | PromQL |
| Logs | Grafana Alloy | Loki | LogQL |
| Traces | OpenTelemetry Collector | Tempo | TraceQL |

Grafana queries all three stores. The Collector only receives and forwards data, so it is not added as a data source.

### Changes from the reference guide

- Loki and Tempo now come from the `grafana-community` chart repository.
- The Alloy settings are nested under `alloy:`, where the chart reads them.
- Alloy adds `namespace`, `pod` and `container` labels, which the log queries need.
- The Collector listens on `0.0.0.0`, so `kubectl port-forward` can reach it.
- The Prometheus service name matches the `monitoring` release name.

## 2. Prepare your machine and cluster

**Step 1.** In Windows PowerShell, check that Ubuntu runs on WSL2. If it is missing, run `wsl --install -d Ubuntu`.

```powershell
wsl -l -v
```

**Step 2.** In Ubuntu, install `labctl` and sign in.

```bash
curl -sf https://labs.iximiuz.com/cli/install.sh | sh
labctl auth login
```

**Step 3.** Start a K3s playground (skip if one is running), then connect with its Run ID.

```bash
labctl playground start k3s
labctl ssh YOUR_RUN_ID
```

Run all `kubectl` and `helm` commands below inside this playground shell.

**Step 4.** Check the cluster and Helm, and create the namespace.

```bash
kubectl get nodes -o wide
helm version
kubectl create namespace monitoring
```

If Helm is missing:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

**Step 5.** Add the chart repositories.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

## 3. Install Prometheus and Grafana

Create `monitoring-values.yaml` with `nano` (save with Ctrl+O, Enter, then Ctrl+X). Choose your own password, and do not commit it to Git.

```yaml
alertmanager:
  enabled: false
grafana:
  adminPassword: "ChangeMe-Lab-Password"
  persistence:
    enabled: false
prometheus:
  prometheusSpec:
    retention: 6h
    scrapeInterval: 30s
    resources:
      requests: {cpu: 200m, memory: 512Mi}
      limits: {cpu: 1000m, memory: 1Gi}
```

Install and verify:

```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring -f monitoring-values.yaml --wait --timeout 10m
kubectl get pods,svc -n monitoring
```

All pods should be `Running` and ready.

## 4. Install Loki

Create `loki-values.yaml`:

```yaml
deploymentMode: Monolithic
loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: loki_index_
          period: 24h
  storage:
    type: filesystem
singleBinary:
  replicas: 1
  persistence:
    enabled: false
gateway: {enabled: false}
chunksCache: {enabled: false}
resultsCache: {enabled: false}
backend: {replicas: 0}
read: {replicas: 0}
write: {replicas: 0}
```

Install and check that Loki answers `ready`:

```bash
helm upgrade --install loki grafana-community/loki \
  -n monitoring -f loki-values.yaml --wait --timeout 10m

kubectl run loki-check -n monitoring --rm -i --restart=Never \
  --image=curlimages/curl -- curl -s http://loki.monitoring.svc.cluster.local:3100/ready
```

## 5. Install Alloy to collect pod logs

Create `alloy-values.yaml`:

```yaml
controller:
  type: deployment
  replicas: 1
alloy:
  configMap:
    content: |
      discovery.kubernetes "pods" {
        role = "pod"
      }

      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
      }

      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.write.default.receiver]
      }

      loki.write "default" {
        endpoint {
          url = "http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push"
        }
      }
```

```bash
helm upgrade --install alloy grafana/alloy \
  -n monitoring -f alloy-values.yaml --wait --timeout 10m
kubectl logs deployment/alloy -n monitoring -c alloy --tail=50
```

## 6. Install Tempo for traces

Create `tempo-values.yaml`:

```yaml
tempo:
  reportingEnabled: false
  retention: 24h
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318
persistence:
  enabled: false
```

```bash
helm upgrade --install tempo grafana-community/tempo \
  -n monitoring -f tempo-values.yaml --wait --timeout 10m
kubectl get svc tempo -n monitoring
```

Ports: `3200` is for queries (Grafana), `4317` is OTLP gRPC ingestion and `4318` is OTLP HTTP ingestion.

## 7. Install the OpenTelemetry Collector

Create `otel-values.yaml`:

```yaml
mode: deployment
image:
  repository: otel/opentelemetry-collector
config:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317
        http:
          endpoint: 0.0.0.0:4318
  exporters:
    otlp_grpc:
      endpoint: tempo.monitoring.svc.cluster.local:4317
      tls:
        insecure: true
    debug: {}
  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [otlp_grpc, debug]
      metrics: null
      logs: null
```

```bash
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector \
  -n monitoring -f otel-values.yaml --wait --timeout 10m
kubectl get pods,svc -n monitoring
```

If any chart rejects a setting, compare your file with `helm show values <chart>`, because chart keys change between versions.

## 8. Send test traces

```bash
sudo apt update && sudo apt install -y python3-venv
mkdir -p ~/python-otel-demo && cd ~/python-otel-demo
python3 -m venv venv && source venv/bin/activate
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-grpc
```

Create `app.py`:

```python
import time
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider(resource=Resource.create({"service.name": "python-otel-demo"}))
provider.add_span_processor(BatchSpanProcessor(
    OTLPSpanExporter(endpoint="localhost:4317", insecure=True)))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("demo")

for order_id in range(1, 11):
    with tracer.start_as_current_span("process-order") as span:
        span.set_attribute("order.id", order_id)
        with tracer.start_as_current_span("validate-order"):
            time.sleep(0.2)
        with tracer.start_as_current_span("payment-processing"):
            time.sleep(0.3)
        print("Order", order_id, "done")

provider.shutdown()
```

In a second playground terminal, keep this running:

```bash
kubectl port-forward -n monitoring svc/otel-collector-opentelemetry-collector 4317:4317
```

In the first terminal, run `python app.py`.

## 9. Open Grafana

In a playground terminal:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

In a separate WSL terminal on your computer:

```bash
labctl port-forward YOUR_RUN_ID -m dev-machine -L 3000:3000
```

Open `http://localhost:3000` and sign in as `admin` with your password.

## 10. Add and configure the data sources

Go to **Connections → Data sources → Add new data source**, pick the type, enter the URL and click **Save & test**. Use in-cluster addresses, not `localhost`.

| Data source | URL | Settings |
|---|---|---|
| Prometheus | `http://monitoring-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090` | Scrape interval `30s` |
| Loki | `http://loki.monitoring.svc.cluster.local:3100` | No authentication in this lab |
| Tempo | `http://tempo.monitoring.svc.cluster.local:3200` | Use port 3200, not 4317 |

### Prometheus

The Helm chart normally adds a Prometheus data source for you. Open it and test it; add another only if it is missing.

### Loki

After saving, open **Explore**, choose Loki and run `{namespace="monitoring"}`.

### Tempo

After saving, you can link traces to the other signals in the same settings page:

- **Trace to logs:** select Loki, so you can jump from a span to related logs. This needs matching tags and labels, and the Python demo sends no logs to Loki.
- **Service graph:** select Prometheus. The graph stays empty until Tempo's metrics generator is configured, which this lab does not do.

Grafana persistence is off, so data sources you add by hand are lost if the Grafana pod restarts.

## 11. Query languages

### PromQL (metrics)

PromQL selects a metric by name, filters by labels in `{}` and applies functions such as `rate` and `sum`.

| Goal | Query |
|---|---|
| Targets up or down | `up` |
| CPU used % per node | `100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))` |
| Memory used % per node | `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)` |
| CPU per pod | `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="monitoring", container!=""}[5m]))` |
| Restarts in 1 hour | `sum by (pod) (increase(kube_pod_container_status_restarts_total[1h]))` |

### LogQL (logs)

LogQL first selects log streams by label, then filters lines. It can also turn logs into numbers.

| Goal | Query |
|---|---|
| Namespace logs | `{namespace="monitoring"}` |
| Grafana pod logs | `{namespace="monitoring", pod=~".*grafana.*"}` |
| Lines with error, any case | `{namespace="monitoring"} \|~ "(?i)error"` |
| Error count per pod | `sum by (pod) (count_over_time({namespace="monitoring"} \|= "error" [5m]))` |

### TraceQL (traces)

TraceQL selects spans by their attributes inside `{}`.

| Goal | Query |
|---|---|
| All demo traces | `{ resource.service.name = "python-otel-demo" }` |
| Payment spans | `{ name = "payment-processing" }` |
| One order | `{ span.order.id = 5 }` |
| Slow spans | `{ duration > 250ms }` |
| Failed spans | `{ status = error }` |

## 12. Build the dashboard

1. Open **Dashboards → New → New dashboard → Add visualization**.
2. Pick Prometheus, paste the node CPU query, choose **Time series** and set the unit to percent (0-100).
3. Add a memory panel the same way.
4. Add a panel with Loki, use `{namespace="monitoring"} |~ "(?i)error"` and choose **Logs**.
5. Add a panel with Tempo, choose **Table**, select TraceQL and use the demo traces query.
6. Name the dashboard `SRE Overview` and save it. Export its JSON to keep a copy.

## 13. Troubleshooting and cleanup

| Problem | What to check |
|---|---|
| Pod is `Pending` or crashing | `kubectl describe pod POD -n monitoring` and `kubectl logs POD -n monitoring` |
| Data source test fails | Service name and port in `kubectl get svc -n monitoring` |
| No logs | Widen the time range and check Alloy logs |
| No traces | Keep the 4317 port-forward running and check Collector logs |
| Grafana page does not open | Both port-forward commands must be running |

When finished, press Ctrl+C on the port-forwards. Copy your YAML files and `app.py` off the playground before deleting it.

These settings are for learning only: there is no persistent storage, high availability or Loki authentication.
