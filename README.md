# EC2 Observability Lab

Prometheus, Grafana, and Node Exporter deployed on a single EC2 instance.

## Run It

```bash
git clone <repo-url>
cd ec2-observability
docker-compose up -d
```

- Prometheus: `http://<instance-ip>:9090`
- Grafana: `http://<instance-ip>:3000` (use default login on first run, you'll be prompted to change it)

Add Prometheus as a Grafana data source: `http://prometheus:9090`

CPU query:

100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

Memory query:
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes * 100

## Alert Rule

`HighCPUUsage` fires if CPU exceeds 80% for 5 minutes, defined in `alert.rules.yml`.

## Next Steps

Terraform for the infra, persistent storage, Grafana auth, app-level metrics, Alertmanager routing.

## Screenshots

See `/screenshots`.