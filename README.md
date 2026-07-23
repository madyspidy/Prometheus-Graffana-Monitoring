# Infrastructure Monitoring with Prometheus & Grafana

A complete infrastructure monitoring stack built using Docker Compose on an Ubuntu Virtual Machine. This project demonstrates real-time infrastructure monitoring, metric collection, dashboard visualization, and alerting using Prometheus, Grafana, Node Exporter, and Alertmanager.

---

## Architecture

```
                 Ubuntu VM
                     │
         ┌───────────┴───────────┐
         │                       │
     Node Exporter          Alertmanager
         │                       ▲
         ▼                       │
     Prometheus ─────────────────┘
         │
         ▼
      Grafana
```

---

## Technologies Used

- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Alertmanager
- Ubuntu Linux

---

## Features

- Deploy monitoring stack using Docker Compose
- Monitor Linux VM health
- Collect CPU, Memory, Disk and Network metrics
- Visualize metrics using Grafana dashboards
- Configure Prometheus scrape targets
- Create Prometheus alert rules
- Integrate Alertmanager for alert routing
- Persistent Grafana storage using Docker Volumes

---

## Project Structure

```
.
├── docker-compose.yml
├── prometheus
│   ├── prometheus.yml
│   └── alert.rules.yml
├── alertmanager
│   └── alertmanager.yml
└── README.md
```

---

## Deployment

Clone the repository

```bash
git clone https://github.com/<madyspidye>/prometheus-grafana-monitoring.git

cd prometheus-grafana-monitoring
```

Start the monitoring stack

```bash
sudo docker-compose up -d
```

Verify containers

```bash
sudo docker ps
```

---

## Access Applications

| Application | URL |
|------------|-------------------------|
| Prometheus | http://VM-IP:9090 |
| Grafana | http://VM-IP:3000 |
| Alertmanager | http://VM-IP:9093 |

---

## Grafana Login

Username

```
admin
```

Password

```
admin123
```

---

## Configure Grafana

1. Login to Grafana
2. Add Prometheus Data Source

```
http://prometheus:9090
```

3. Save & Test

4. Import Dashboard

```
1860
```

(Node Exporter Full Dashboard)

---

## Prometheus Configuration

Prometheus scrapes Node Exporter every 15 seconds.

Example scrape configuration

```yaml
scrape_configs:
  - job_name: node-exporter
    static_configs:
      - targets:
          - node-exporter:9100
```

---

## Alert Rule

Example CPU Alert

```yaml
groups:
- name: node_alerts

  rules:

  - alert: HighCPUUsage

    expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 80

    for: 1m

    labels:

      severity: warning

    annotations:

      summary: High CPU Usage
```

---

## Screenshots

### Grafana Dashboard

(Add Screenshot)

---

### Prometheus Targets

<img width="1906" height="922" alt="image" src="https://github.com/user-attachments/assets/33054ddd-ed0c-422b-adb2-0b3ed0885a6a" />


---

### Prometheus Alerts

<img width="1906" height="922" alt="image" src="https://github.com/user-attachments/assets/3afb31f1-41bb-4d1a-808d-d3a1a9cd0a4d" />

## Learning Outcomes

- Docker Compose networking
- Prometheus architecture
- Node Exporter metrics
- PromQL basics
- Grafana dashboards
- Infrastructure monitoring
- Alertmanager integration
- Linux monitoring

## Author

Madhu R

Azure Cloud Engineer
