# Grafana LGTM Observability Stack

![Grafana LGTM Observability Stack](https://raw.githubusercontent.com/Ahmedsaifan/infra-lgtm-observability/a75e9897877e2727953b19f290e8444b1bca863d/docs/images/Gemini_Generated_Image_qc8bafqc8bafqc8b.jpeg)

**Unified metrics, logs, and traces architecture for Kubernetes**

The Grafana LGTM stack is an open-source observability platform for monitoring applications and infrastructure. This repository demonstrates how to deploy and connect Grafana, Loki, Tempo, Mimir, and telemetry collectors in Kubernetes.

## Components

| Component | Purpose |
|---|---|
| [Loki](https://grafana.com/oss/loki/) | Aggregates and queries logs from applications and infrastructure. |
| [Grafana](https://grafana.com/oss/grafana/) | Queries, visualizes, and alerts on telemetry data across backends. |
| [Tempo](https://grafana.com/oss/tempo/) | Stores and searches distributed traces. |
| [Mimir](https://grafana.com/oss/mimir/) | Provides horizontally scalable, highly available Prometheus metrics storage. |
| [Grafana Agent](https://grafana.com/oss/agent/) | Collects telemetry. Grafana Alloy is its successor. |

## Scenarios

### 1. Distributed traces with Tempo

Deploy Tempo and Grafana using the provided Helm values:

```bash
kubectl create namespace tempo
kubectl create namespace grafana
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install tempo grafana/tempo-distributed -n tempo -f helm-values/tempo-values.yml
helm install grafana grafana/grafana -n grafana -f helm-values/grafana-values-scenario-1.yml
```

Install the OpenTelemetry Operator in a cluster with cert-manager:

```bash
kubectl apply -f https://github.com/open-telemetry/opentelemetry-operator/releases/latest/download/opentelemetry-operator.yaml
kubectl apply -f open-telemetry-operator/colllector.yml
kubectl apply -f open-telemetry-operator/instrument.yml
```

Build and deploy the example Python application:

```bash
cd trace-python-app
docker build -t myapp .
kubectl apply -f trace-python-app-manifests/deployment.yml
kubectl apply -f trace-python-app-manifests/service.yml
```

Forward a port to the application Pod and generate traces by refreshing `/rolldice`:

```bash
kubectl port-forward <POD_NAME> 8080
```

Visit `http://localhost:8080/rolldice`. In Grafana **Explore**, select Tempo to view the generated traces.

### 2. Metrics with Mimir and logs with Loki

This scenario uses Grafana Agent Operator to collect kubelet and cAdvisor metrics, and Pod logs, then sends them to Mimir and Loki. It also demonstrates parsing Nginx access logs to add `method` and `status_code` labels.

Configure MinIO object storage for Loki and Mimir in `helm-values/loki-values.yml` and `helm-values/mimir-values.yml`. Replace example credentials and storage settings with values for your environment.

Install the stack and deploy Nginx:

```bash
helm install collector grafana/grafana-agent-operator
helm install loki grafana/loki -n loki --create-namespace -f helm-values/loki-values.yml
helm install mimir grafana/mimir-distributed -n mimir --create-namespace -f helm-values/mimir-values.yml
helm install grafana grafana/grafana -n grafana --create-namespace -f helm-values/grafana-values-scenario-2.yml
kubectl apply -f nginx/
```

Apply the Grafana Agent resources:

```bash
kubectl apply -f agent-operator/grafana-agent.yml
kubectl apply -f agent-operator/metric-instance.yml
kubectl apply -f agent-operator/kubelet-svc-monitor.yml
kubectl apply -f agent-operator/cadvisor-svc-monitor.yml
kubectl apply -f agent-operator/log-instance.yml
kubectl apply -f agent-operator/pod-logs.yml
```

The sample `PodLogs` resource tails logs from the `nginx` namespace. Adjust its `matchLabels` selector to change which Pods are collected. In Grafana **Explore**, select Mimir for metrics or Loki for logs. Example LogQL query for 4xx responses:

```logql
{namespace="nginx", status_code=~"4.*"}
```

### 3. Migrate from Grafana Agent to Grafana Alloy

Grafana Alloy is the successor to Grafana Agent and supports Prometheus and OpenTelemetry pipelines for metrics, logs, traces, and profiles. Grafana Agent Operator and its `GrafanaAgent`, `MetricsInstance`, and `LogsInstance` resources are deprecated. Alloy supports PodMonitor, ServiceMonitor, Probe, and PodLogs natively.

Migrate metrics collection:

```bash
kubectl create namespace alloy-metrics
kubectl apply -f migrate-from-agent-to-alloy/metrics/alloy-configMap.yml
kubectl apply -f migrate-from-agent-to-alloy/metrics/cadvisor-serviceMonitor.yml
kubectl apply -f migrate-from-agent-to-alloy/metrics/kubelet-serviceMonitor.yml
helm install alloy-metrics grafana/alloy -n alloy-metrics -f migrate-from-agent-to-alloy/metrics/alloy-helmValues.yml
```

Migrate log collection:

```bash
kubectl create namespace alloy-logs
kubectl apply -f migrate-from-agent-to-alloy/logs/alloy-configMap.yml
helm install alloy-logs grafana/alloy -n alloy-logs -f migrate-from-agent-to-alloy/logs/alloy-helmValues.yml
```

The Alloy `loki.process` pipeline parses Nginx access logs and adds `status_code` and `method` labels to logs from the `nginx` namespace.

## Repository structure

```text
.
├── agent-operator/
├── helm-values/
├── migrate-from-agent-to-alloy/
├── nginx/
├── open-telemetry-operator/
├── trace-python-app/
└── trace-python-app-manifests/
```

## Author

Ahmed Saifan 👤
