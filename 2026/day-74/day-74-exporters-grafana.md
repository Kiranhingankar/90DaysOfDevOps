# Day 74 - Node Exporter, cAdvisor, and Grafana Dashboards

## Objective

Today I extended my observability stack by adding:

* Node Exporter for host-level metrics
* cAdvisor for container-level metrics
* Grafana for dashboards and visualization
* Grafana datasource provisioning using YAML

This setup provides complete visibility into both the Linux host and Docker containers.

---

# Architecture

```text
+----------------------+
|      Grafana         |
| Dashboards & Alerts  |
+----------+-----------+
           |
           v
+----------------------+
|     Prometheus       |
| Metrics Collection   |
+-----+-----------+----+
      |           |
      |           |
      v           v
+-----------+ +-----------+
| Node      | | cAdvisor  |
| Exporter  | |           |
+-----------+ +-----------+
      |           |
      v           v
 Linux Host   Docker Containers
```

---

# Updated docker-compose.yml

```yaml
version: "3.9"

services:

  notes-app:
    image: nginx:latest
    container_name: notes-app
    ports:
      - "8081:80"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    restart: unless-stopped

  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

---

# Updated prometheus.yml

```yaml
global:
  scrape_interval: 15s

scrape_configs:

  - job_name: "prometheus"
    static_configs:
      - targets:
          - localhost:9090

  - job_name: "node-exporter"
    static_configs:
      - targets:
          - node-exporter:9100

  - job_name: "cadvisor"
    static_configs:
      - targets:
          - cadvisor:8080
```

---

# Node Exporter

## Purpose

Node Exporter collects host-level Linux metrics.

### Metrics Available

* CPU usage
* Memory usage
* Disk utilization
* Filesystem statistics
* Network traffic

### Verification

```bash
curl http://localhost:9100/metrics | head -20
```

Prometheus Targets page should show:

```text
node-exporter   UP
```

---

# cAdvisor

## Purpose

cAdvisor monitors Docker containers and exposes metrics in Prometheus format.

### Metrics Available

* Container CPU usage
* Container memory usage
* Container network traffic
* Container filesystem usage

### Verification

Open:

```text
http://localhost:8080
```

Prometheus Targets page should show:

```text
cadvisor   UP
```

---

# Difference Between Node Exporter and cAdvisor

| Feature         | Node Exporter   | cAdvisor             |
| --------------- | --------------- | -------------------- |
| Monitors        | Linux Host      | Docker Containers    |
| CPU Metrics     | Host CPU        | Per Container CPU    |
| Memory Metrics  | Host Memory     | Per Container Memory |
| Disk Metrics    | Host Filesystem | Container Filesystem |
| Network Metrics | Host Network    | Container Network    |
| Metric Prefix   | node_           | container_           |

## When to Use Node Exporter

Use Node Exporter when monitoring:

* CPU usage of server
* Memory utilization
* Disk space
* Filesystem health
* Network interfaces

## When to Use cAdvisor

Use cAdvisor when monitoring:

* Docker container performance
* Container CPU usage
* Container memory consumption
* Container network traffic
* Container troubleshooting

---

# PromQL Queries

## CPU Metrics

```promql
node_cpu_seconds_total{mode="idle"}
```

### CPU Usage Percentage

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

---

## Memory Metrics

### Total Memory

```promql
node_memory_MemTotal_bytes
```

### Available Memory

```promql
node_memory_MemAvailable_bytes
```

### Memory Usage Percentage

```promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

---

## Disk Metrics

### Disk Usage Percentage

```promql
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

---

## Network Metrics

### Network Receive Rate

```promql
rate(node_network_receive_bytes_total[5m])
```

---

## Container Metrics

### Container CPU Usage

```promql
rate(container_cpu_usage_seconds_total{name!=""}[5m])
```

### Container Memory Usage

```promql
container_memory_usage_bytes{name!=""}
```

### Container Network Usage

```promql
rate(container_network_receive_bytes_total{name!=""}[5m])
```

### Top Memory Consuming Containers

```promql
topk(3, container_memory_usage_bytes{name!=""})
```

---

# Grafana Setup

## Login

URL:

```text
http://localhost:3000
```

Credentials:

```text
Username: admin
Password: admin123
```

---

# Prometheus Datasource Configuration

Datasource Type:

```text
Prometheus
```

URL:

```text
http://prometheus:9090
```

Verification:

```text
Successfully queried the Prometheus API
```

---

# Custom Dashboard

Dashboard Name:

```text
DevOps Observability Overview
```

## Panels

### CPU Usage %

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Visualization:

```text
Gauge
```

---

### Memory Usage %

```promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

Visualization:

```text
Gauge
```

---

### Container CPU Usage

```promql
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
```

Visualization:

```text
Time Series
```

---

### Container Memory Usage

```promql
container_memory_usage_bytes{name!=""} / 1024 / 1024
```

Visualization:

```text
Bar Chart
```

---

### Disk Usage

```promql
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
```

Visualization:

```text
Stat
```

---

# Grafana Datasource Provisioning

## Directory Structure

```text
grafana/
└── provisioning/
    ├── datasources/
    │   └── datasources.yml
    └── dashboards/
```

---

## datasources.yml

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```

---

# Why Provision Datasources Using YAML?

## Manual Configuration Problems

* Time consuming
* Human errors
* Difficult to reproduce
* Environment inconsistencies

## Benefits of Provisioning

* Infrastructure as Code
* Version controlled
* Repeatable deployments
* Faster setup
* Team consistency
* Production ready

---

# Community Dashboards Imported

## Dashboard ID 1860

Node Exporter Full

Provides:

* CPU metrics
* Memory metrics
* Disk metrics
* Network metrics
* Filesystem metrics

---

## Dashboard ID 193

Docker Monitoring via cAdvisor

Provides:

* Container CPU metrics
* Container memory metrics
* Container network metrics
* Container filesystem metrics

---

# Verification

## Running Containers

```bash
docker compose ps
```

Expected Output:

```text
prometheus      Up
node-exporter   Up
cadvisor        Up
grafana         Up
notes-app       Up
```

---

## Prometheus Targets

Open:

```text
http://localhost:9090/targets
```

Expected:

```text
prometheus      UP
node-exporter   UP
cadvisor        UP
```

---

# Key Learnings

* Node Exporter monitors host-level metrics.
* cAdvisor monitors container-level metrics.
* Prometheus collects and stores metrics.
* Grafana visualizes metrics through dashboards.
* Datasource provisioning enables Infrastructure as Code.
* Community dashboards accelerate observability setup.
* A complete observability stack improves troubleshooting and system reliability.

---

# Conclusion

Successfully implemented a production-style observability stack using Prometheus, Node Exporter, cAdvisor, and Grafana. Created custom dashboards, provisioned datasources using YAML, and explored community dashboards to gain deep visibility into both host and container performance.
