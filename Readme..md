# Kubernetes SRE Monitoring Lab — K3d, Prometheus and Grafana

> **Repository:** `Harinigourishetty123/SRE_lab`  
> **Environment:** GitHub Codespaces  
> **Platform:** Docker + K3d (K3s in Docker) + Kubernetes + Helm  
> **Monitoring stack:** Prometheus, kube-state-metrics, Node Exporter and Grafana  
> **Next observability extensions:** Loki, Grafana Alloy, OpenTelemetry Collector and Tempo

---

## 1. Project Overview

This project demonstrates how to create a local Kubernetes cluster using K3d inside GitHub Codespaces and deploy a monitoring stack with Helm.

Prometheus collects metrics from Kubernetes components and workloads. Grafana connects to Prometheus and displays those metrics through dashboards. kube-state-metrics exposes information about Kubernetes objects such as Pods, Deployments and Nodes, while Node Exporter provides host-level metrics.

The lab is designed for learning Kubernetes monitoring and SRE observability concepts in a repeatable environment.

### Learning objectives

- Understand the relationship between Docker, K3d, K3s and Kubernetes.
- Create and inspect a Kubernetes cluster.
- Work with namespaces, Pods, Deployments and Services.
- Install Helm charts and manage releases.
- Collect Kubernetes metrics with Prometheus.
- Understand kube-state-metrics and Node Exporter.
- Connect Grafana to Prometheus.
- Explore CPU, memory, Pod status and cluster health.
- Practice scaling and troubleshooting workloads.
- Identify the next steps for logs and distributed tracing.

## 2. Architecture

```text
                 GitHub Codespaces
                        |
                     Docker
                        |
                 K3d Kubernetes
                   (K3s cluster)
                        |
             +----------+-----------+
             |                      |
        Application Pods       monitoring namespace
                                      |
                         +------------+------------+
                         |                         |
                    Prometheus                  Grafana
                         |                         |
             +-----------+----------+              |
             |                      |              |
       kube-state-metrics     Node Exporter         |
             |                      |              |
             +------ Kubernetes metrics ---------+
                                                   |
                                              Dashboards
```

### Component responsibilities

| Component | Purpose |
|---|---|
| GitHub Codespaces | Cloud development environment used to run the lab |
| Docker | Container runtime used by K3d |
| K3d | Runs lightweight K3s Kubernetes clusters in Docker |
| Kubernetes | Orchestrates Pods, Deployments, Services and other resources |
| Helm | Installs and manages Kubernetes applications using charts |
| Prometheus | Scrapes, stores and queries time-series metrics |
| kube-state-metrics | Exposes Kubernetes object state as metrics |
| Node Exporter | Exposes node operating-system metrics |
| Grafana | Visualizes metrics through dashboards |

## 3. Prerequisites

The lab is intended to run inside a GitHub Codespace with sufficient CPU, memory and disk capacity.

Check the available environment:

```bash
docker version
kubectl version --client
helm version
free -h
df -h
```

If a command is not installed, install the relevant CLI in the Codespace or use the tool installation steps provided by the Codespaces environment.

## 4. Create the K3d Cluster

Check whether a cluster already exists:

```bash
k3d cluster list
kubectl config get-contexts
```

Create a cluster only if you do not already have one:

```bash
k3d cluster create sre-lab
```

Check the cluster:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get namespaces
```

Expected result: a Kubernetes node should appear with a `Ready` status. Exact node names and versions depend on the K3d/K3s version.

> **Important:** If the cluster already exists, do not create another cluster with the same name. Reuse the existing context.

## 5. Create the Monitoring Namespace

Create a dedicated namespace for monitoring components:

```bash
kubectl create namespace monitoring
```

If it already exists, continue without recreating it.

Verify:

```bash
kubectl get namespace monitoring
```

A namespace logically separates monitoring components from application workloads.

## 6. Configure Helm Repositories

Add the Prometheus Community chart repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Verify that the chart is available:

```bash
helm repo list
helm search repo prometheus-community/kube-prometheus-stack
```

The `kube-prometheus-stack` chart installs Prometheus and related monitoring components, including Grafana, Prometheus Operator, kube-state-metrics and Node Exporter (subject to the chart values).

## 7. Configure Prometheus and Grafana

Keep the configuration files in the GitHub repository so that the lab can be reproduced.

Example resource-conscious configuration for a Codespaces learning environment:

Create or update `Prometheus-values.yaml`:

```yaml
alertmanager:
  enabled: false

grafana:
  enabled: true
  adminUser: admin
  # For a real environment, use a Kubernetes Secret instead of committing a password.
  adminPassword: "CHANGE_ME"
  persistence:
    enabled: false
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      cpu: 300m
      memory: 384Mi

prometheus:
  enabled: true
  prometheusSpec:
    replicas: 1
    retention: 6h
    scrapeInterval: 30s
    evaluationInterval: 30s
    resources:
      requests:
        cpu: 200m
        memory: 512Mi
      limits:
        cpu: 1000m
        memory: 1Gi

prometheusOperator:
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 300m
      memory: 256Mi

kube-state-metrics:
  enabled: true
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 128Mi

prometheus-node-exporter:
  enabled: true
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 128Mi
```

> If your existing `Prometheus-values.yaml` differs, retain the configuration that you have tested. Helm chart values can change between versions; inspect the chart defaults before changing a working setup.

Inspect chart defaults when needed:

```bash
helm show values prometheus-community/kube-prometheus-stack > kube-prometheus-stack-defaults.yaml
```

## 8. Install the Monitoring Stack

Install or upgrade the Helm release:

```bash
helm upgrade --install monitoring \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values Prometheus-values.yaml \
  --wait \
  --timeout 10m
```

This command is repeatable: it installs the release if it does not exist or upgrades it if it already exists.

Check the Helm release:

```bash
helm list -n monitoring
```

Check Pods and Services:

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
kubectl get deployments -n monitoring
```

Wait until the required monitoring Pods show `Running` and all containers are ready.

## 9. Verify Prometheus and Kubernetes Metrics

Check the monitoring Pods:

```bash
kubectl get pods -n monitoring -o wide
```

Check resource usage:

```bash
kubectl top nodes
kubectl top pods -n monitoring
```

> `kubectl top` requires Metrics Server. If the command reports that the Metrics API is unavailable, check whether Metrics Server is installed and healthy. Prometheus metrics collection and the Kubernetes Metrics API are separate mechanisms.

Check that kube-state-metrics and Node Exporter resources exist:

```bash
kubectl get pods -n monitoring | grep -E 'kube-state-metrics|node-exporter'
kubectl get services -n monitoring
```

Check Prometheus targets using the Prometheus web interface (see the access section). Targets should show as `UP` when scraping is working.

### Useful PromQL queries

Open Prometheus or Grafana Explore and try:

```promql
up
```

Shows whether scrape targets are available.

```promql
kube_pod_info
```

Shows information about Kubernetes Pods.

```promql
count by (namespace) (kube_pod_info)
```

Counts Pods by namespace.

```promql
sum(rate(container_cpu_usage_seconds_total[5m]))
```

Shows the rate of container CPU usage where the metric is available.

```promql
kube_node_status_condition{condition="Ready"}
```

Shows Kubernetes node readiness metrics where exposed by kube-state-metrics.

Metric availability depends on the installed chart version, scrape configuration and workload.

## 10. Access Grafana in GitHub Codespaces

Find the Grafana Service:

```bash
kubectl get svc -n monitoring
```

The service created by the chart is commonly named `monitoring-grafana`. Confirm the actual name before forwarding.

Start port forwarding:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

In GitHub Codespaces, open the **Ports** tab and locate port `3000`. Use the forwarded port URL to open Grafana in the browser. If Codespaces does not detect the port automatically, add port `3000` manually.

Sign in with the username and password configured in the Helm values. Do not commit real credentials to GitHub.

### Prometheus access

Find the Prometheus Service:

```bash
kubectl get svc -n monitoring | grep prometheus
```

Use the actual Service name returned by the command. For example, if the service is `monitoring-kube-prometheus-prometheus`:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open port `9090` through the Codespaces Ports tab.

## 11. Configure Prometheus as a Grafana Data Source

The `kube-prometheus-stack` chart commonly configures Prometheus as a Grafana data source automatically.

To verify:

1. Open Grafana.
2. Navigate to **Connections → Data sources**.
3. Select Prometheus.
4. Check the URL and connection status.
5. Use **Save & test** if required.

From inside the Kubernetes cluster, the Prometheus URL commonly follows this format:

```text
http://monitoring-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090
```

Always confirm the actual Service name:

```bash
kubectl get svc -n monitoring
```

## 12. Explore Grafana Dashboards

In Grafana:

1. Open **Dashboards**.
2. Explore the Kubernetes dashboards available with the installed chart.
3. Select a suitable time range, such as Last 15 minutes.
4. Review node CPU and memory, Pod CPU and memory, Pod restarts and workload status.
5. Use **Explore** to run PromQL queries directly.

### What to observe

- CPU and memory usage of nodes.
- CPU and memory usage of Pods.
- Number of running, pending and failed Pods.
- Container restarts.
- Node readiness.
- Deployment and ReplicaSet status.

## 13. Kubernetes Scaling Exercise

List the workloads:

```bash
kubectl get deployments -A
kubectl get pods -A
```

Scale a test Deployment (replace the namespace and Deployment name with an actual workload):

```bash
kubectl scale deployment <deployment-name> --replicas=3 -n <namespace>
```

Verify:

```bash
kubectl get deployment <deployment-name> -n <namespace>
kubectl get pods -n <namespace>
```

Observe the updated Pod count and resource metrics in Grafana.

If you do not have an application Deployment, create a small test workload:

```bash
kubectl create deployment nginx-demo --image=nginx --replicas=2 -n default
kubectl get pods -n default
```

Scale it:

```bash
kubectl scale deployment nginx-demo --replicas=4 -n default
kubectl get pods -n default
```

Clean up the test workload:

```bash
kubectl delete deployment nginx-demo -n default
```

## 14. Troubleshooting

| Problem | Checks and actions |
|---|---|
| `kubectl` cannot connect to the cluster | Check `k3d cluster list`, `kubectl config current-context` and `kubectl get nodes`. |
| Node is `NotReady` | Run `kubectl describe node <node-name>` and inspect Events. |
| Pod is `Pending` | Run `kubectl describe pod <pod-name> -n monitoring`; check resource availability and scheduling events. |
| Pod is `CrashLoopBackOff` | Run `kubectl logs <pod-name> -n monitoring --previous` and inspect the Pod description. |
| Helm installation fails | Run `helm list -n monitoring`, inspect the Helm error and check the values file. |
| Grafana page does not open | Check the Service name, port-forward process and Codespaces forwarded port visibility. |
| Prometheus target is `DOWN` | Open Prometheus **Status → Targets** and inspect the scrape error. |
| `kubectl top` fails | Check Metrics Server and the Metrics API; this is separate from Prometheus scraping. |
| Grafana has no metrics | Check the Prometheus data source, time range, scrape targets and query. |

Useful diagnostic commands:

```bash
kubectl get events -n monitoring --sort-by=.lastTimestamp
kubectl describe pod <pod-name> -n monitoring
kubectl logs <pod-name> -n monitoring --tail=100
helm status monitoring -n monitoring
kubectl get pods,svc,deployments -n monitoring
```

## 15. Lab Verification Checklist

Use this checklist after setting up or restarting the lab:

- [ ] Codespaces environment is running.
- [ ] Docker is available.
- [ ] K3d cluster exists.
- [ ] Kubernetes context points to the intended K3d cluster.
- [ ] Kubernetes node status is `Ready`.
- [ ] `monitoring` namespace exists.
- [ ] Helm repository is configured.
- [ ] `kube-prometheus-stack` Helm release is installed.
- [ ] Prometheus Pod is ready.
- [ ] Grafana Pod is ready.
- [ ] kube-state-metrics is running.
- [ ] Node Exporter is running.
- [ ] Prometheus targets are healthy.
- [ ] Grafana is accessible through Codespaces port forwarding.
- [ ] Prometheus data source is working.
- [ ] Kubernetes dashboards display metrics.
- [ ] Scaling exercise has been tested.

## 16. Screenshots for the GitHub Repository

Capture your own screenshots and save them in a folder such as `screenshots/`.

Suggested screenshots:

| Suggested filename | Screenshot |
|---|---|
| `01-codespaces-terminal.png` | Codespaces terminal and environment |
| `02-k3d-cluster.png` | `kubectl get nodes -o wide` |
| `03-monitoring-namespace.png` | Monitoring namespace |
| `04-helm-release.png` | `helm list -n monitoring` |
| `05-monitoring-pods.png` | `kubectl get pods -n monitoring` |
| `06-prometheus-targets.png` | Prometheus targets showing scrape status |
| `07-grafana-home.png` | Grafana home page |
| `08-grafana-dashboard.png` | Kubernetes metrics dashboard |
| `09-scaling-test.png` | Deployment scaling and Pod count |

Add screenshots to this document using relative paths. Example:

```markdown
![K3d cluster nodes](screenshots/02-k3d-cluster.png)
```

Only add screenshots that you have actually captured from your environment.

## 17. Repository Structure

A suggested repository layout:

```text
SRE_lab/
├── README.md
├── FULL_SRE_LAB/
│   └── K3d_SRE_Monitoring_Lab_Guide.md
├── Prometheus-values.yaml
├── grafana-values.yaml
└── screenshots/
    ├── 01-codespaces-terminal.png
    ├── 02-k3d-cluster.png
    ├── 03-monitoring-namespace.png
    ├── 04-helm-release.png
    ├── 05-monitoring-pods.png
    ├── 06-prometheus-targets.png
    ├── 07-grafana-home.png
    ├── 08-grafana-dashboard.png
    └── 09-scaling-test.png
```

Adjust the paths to match the files that actually exist in your repository. Do not create empty screenshot files just to match this example.

## 18. Security and Lab Limitations

- This is a learning environment, not a production-ready high-availability monitoring platform.
- Grafana and Prometheus persistence may be disabled. Data can be lost when Pods or the cluster are recreated.
- Do not commit passwords, API keys, tokens or other credentials to GitHub.
- Use Kubernetes Secrets or an appropriate secret-management system for credentials.
- Resource requests and limits should be reviewed against the actual Codespaces capacity.
- A single-node K3d cluster does not provide the resilience of a production multi-node Kubernetes cluster.
- Keep Helm values files and chart versions under review because chart configuration can change.

## 19. Next Phase: Logs and Distributed Tracing

The current completed scope of this lab is Kubernetes metrics monitoring with Prometheus and Grafana. The following components are logical extensions and should be marked complete only after they have been installed and verified.

### 19.1 Centralized logging with Loki and Grafana Alloy

```text
Kubernetes Pod logs
        |
   Grafana Alloy
        |
        | Push log streams
        v
       Loki
        |
        v
     Grafana
```

- **Grafana Alloy:** discovers Kubernetes workloads and collects their logs.
- **Loki:** stores and indexes log labels so that logs can be queried.
- **Grafana:** explores logs using LogQL.

Example LogQL query after Loki and Alloy have been configured:

```logql
{namespace="monitoring"}
```

Search for error messages:

```logql
{namespace="monitoring"} |= "error"
```

### 19.2 Distributed tracing with OpenTelemetry and Tempo

```text
Instrumented application
          |
       OTLP data
          |
          v
OpenTelemetry Collector
          |
          v
        Tempo
          |
          v
       Grafana
```

- **OpenTelemetry SDK:** instruments application code and creates telemetry such as traces and spans.
- **OpenTelemetry Collector:** receives, processes and exports telemetry.
- **Tempo:** stores distributed traces.
- **Grafana:** searches and visualizes traces.

Common OTLP receiver ports:

| Port | Protocol |
|---|---|
| `4317` | OTLP gRPC |
| `4318` | OTLP HTTP |

Tempo commonly exposes its HTTP query API on port `3200`. The exact Service names and chart configuration must be checked in the deployed cluster.

### 19.3 The three pillars of observability

| Pillar | What it helps answer | Example tool |
|---|---|---|
| Metrics | How much, how often, and how well is the system performing? | Prometheus |
| Logs | What happened inside the application or system? | Loki |
| Traces | Where did a request spend time across services? | OpenTelemetry and Tempo |

Together, metrics, logs and traces help an SRE investigate system health and troubleshoot incidents.

## 20. Final Outcome

After completing the current phase, the lab provides a working K3d Kubernetes environment with Prometheus collecting Kubernetes metrics and Grafana visualizing them. It also provides hands-on practice with Helm, Kubernetes resources, monitoring dashboards, workload scaling and troubleshooting.

The next phase can extend the environment with Loki and Grafana Alloy for centralized logs, followed by OpenTelemetry Collector and Tempo for distributed tracing.

---

## References

- [Reference SRE Monitoring Lab Guide](https://github.com/papudippujitendra/DEVOPS_SRE_JITENDRA/blob/main/FULL_SRE_LAB/FULL-DevOps_SRE_Monitoring_Lab_Guide_Complete.md)
- [K3d Documentation](https://k3d.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [Grafana Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Grafana Alloy Documentation](https://grafana.com/docs/alloy/latest/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Grafana Tempo Documentation](https://grafana.com/docs/tempo/latest/)
