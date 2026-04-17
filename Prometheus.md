## What is Prometheus?

An open-source monitoring and alerting toolkit. It scrapes metrics from targets at regular intervals, stores them as time-series data, and lets you query them.

**Pull-based** — Prometheus pulls metrics from targets (not the other way around).

---

## Architecture

```
Targets (apps, servers)
  └── expose metrics at /metrics endpoint
        ↑
  Prometheus server scrapes them
        ↓
  Time-series database (local storage)
        ↓
  PromQL queries
        ↓
  Grafana (visualization) or Alertmanager (alerts)
```

### Key components

|Component|Description|
|---|---|
|Prometheus server|Scrapes, stores, and serves metrics|
|Exporter|Agent that exposes metrics from a target|
|Node Exporter|Exposes Linux host metrics (CPU, RAM, disk)|
|Alertmanager|Handles alerts from Prometheus rules|
|Grafana|Dashboard UI — connects to Prometheus as data source|
|/metrics endpoint|HTTP endpoint where targets expose metrics|

---

## Installation

### Via Docker (easiest)

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

### Via binary on Ubuntu

```bash
# Download
wget https://github.com/prometheus/prometheus/releases/download/v2.45.0/prometheus-2.45.0.linux-amd64.tar.gz
tar xvf prometheus-2.45.0.linux-amd64.tar.gz
cd prometheus-2.45.0.linux-amd64

# Run
./prometheus --config.file=prometheus.yml
```

**Access UI:** `http://localhost:9090`

---

## prometheus.yml — config file

```yaml
global:
  scrape_interval: 15s         # how often to scrape targets
  evaluation_interval: 15s     # how often to evaluate rules

scrape_configs:

  # Prometheus scrapes itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Scrape Node Exporter
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']

  # Scrape a Flask app
  - job_name: 'myapp'
    static_configs:
      - targets: ['localhost:5000']
    metrics_path: /metrics      # default is /metrics

  # Scrape multiple EC2 instances
  - job_name: 'webservers'
    static_configs:
      - targets:
          - '10.0.1.10:9100'
          - '10.0.1.11:9100'
          - '10.0.1.12:9100'
```

---

## Node Exporter — host metrics

Exposes Linux OS metrics at port `9100`.

### Install on Ubuntu

```bash
# Download
wget https://github.com/prometheus/node_exporter/releases/download/v1.6.1/node_exporter-1.6.1.linux-amd64.tar.gz
tar xvf node_exporter-1.6.1.linux-amd64.tar.gz
cd node_exporter-1.6.1.linux-amd64

# Run
./node_exporter

# Or via Docker
docker run -d \
  --name node-exporter \
  -p 9100:9100 \
  prom/node-exporter
```

**Metrics available at:** `http://localhost:9100/metrics`

### What Node Exporter exposes

```
node_cpu_seconds_total          CPU usage
node_memory_MemAvailable_bytes  Available memory
node_disk_io_time_seconds_total Disk I/O
node_filesystem_avail_bytes     Disk space
node_network_receive_bytes_total Network traffic
node_load1                      1-minute load average
```

---

## PromQL — query language

Query metrics in the Prometheus UI at `http://localhost:9090`.

### Basic queries

```promql
# Instant vector — current value
node_memory_MemAvailable_bytes

# Filter by label
node_cpu_seconds_total{mode="idle"}
node_cpu_seconds_total{instance="localhost:9100", mode="user"}

# All labels for a metric
up

# Check if target is up (1=up, 0=down)
up{job="node"}
```

### Functions

```promql
# Rate — per-second rate over 5 min window
rate(node_cpu_seconds_total[5m])

# Average over time
avg_over_time(node_memory_MemAvailable_bytes[10m])

# Sum across all instances
sum(node_memory_MemAvailable_bytes)

# CPU usage percentage
100 - (avg by (instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Free memory in MB
node_memory_MemAvailable_bytes / 1024 / 1024

# Disk usage percentage
100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)
```

---

## Ports reference

|Service|Port|
|---|---|
|Prometheus UI|9090|
|Node Exporter|9100|
|Alertmanager|9093|
|Grafana|3000|

---

## Grafana integration

```bash
# Run Grafana
docker run -d \
  --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

```
Access: http://localhost:3000
Default login: admin / admin

Add data source:
  Configuration → Data sources → Add data source
  → Prometheus
  → URL: http://localhost:9090
  → Save & Test

Create dashboard:
  + → Dashboard → Add panel
  → Write PromQL query
  → Select visualization type (graph, gauge, stat)
  → Apply
```

---

## Docker Compose — full monitoring stack

```yaml
version: '3.8'

services:

  prometheus:
    image: prom/prometheus
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

```bash
docker compose up -d
```

---

## Key concepts for quiz

```
Pull-based         Prometheus pulls metrics, targets don't push
Scrape interval    How often Prometheus collects metrics (default 15s)
Exporter           Exposes metrics in Prometheus format from a system
/metrics           Standard HTTP endpoint all targets expose
Time-series        Metric name + labels + timestamp + value
Labels             Key=value pairs to filter/group metrics e.g. {job="web"}
PromQL             Prometheus Query Language for querying stored metrics
Grafana            Visualization layer — NOT part of Prometheus itself
Alertmanager       Handles alert routing, deduplication, notifications
```

---

## Monitoring flow summary

```
EC2 / App
  └── Node Exporter running on port 9100
        ↑ scrape every 15s
  Prometheus (port 9090)
        ↓ query with PromQL
  Grafana (port 3000)
        └── dashboards showing CPU, memory, disk, network
```