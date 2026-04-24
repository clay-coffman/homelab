# Monitoring stack

Prometheus + node_exporter + cAdvisor, scraped into a Grafana instance running
elsewhere on the same host.

Grafana itself is deployed via [Coolify](https://coolify.io) as a separate
service (not in this repo), exposed at `https://top.about-clay.com`. This stack
attaches to Grafana's Coolify-assigned docker network so Prometheus is reachable
at `http://prometheus:9090` from inside the Grafana container — no ports
published to the host, nothing exposed to the public internet.

## What's collected

- **node_exporter** — host metrics: per-core CPU, memory, disk I/O, filesystem
  usage, network, load average, uptime, process counts. Runs with `pid: host`
  and read-only host mounts.
- **cAdvisor** — per-container metrics: CPU, memory, network, disk I/O for
  every Docker container on the host.
- **Prometheus** — scrapes the two above every 15 s, keeps 30 days of history.

## Dashboards

Imported into Grafana from [grafana.com](https://grafana.com/grafana/dashboards/):

| ID | Name | Used for |
|---|---|---|
| [1860](https://grafana.com/grafana/dashboards/1860) | Node Exporter Full | host health (btop-style view) — set as Grafana home dashboard |
| [14282](https://grafana.com/grafana/dashboards/14282) | cAdvisor Exporter | per-container stats |
| [3662](https://grafana.com/grafana/dashboards/3662) | Prometheus 2.0 Overview | health of the metrics stack itself |

JSON copies under [`dashboards/`](./dashboards) for reproducibility if the
upstream IDs ever disappear. Imported via Grafana's API; currently the source
of truth is Grafana's own `grafana.db` (any in-UI edits live there, not here).

## Deploy

On the host this repo is checked out at `/data/homelab`, so the update loop is:

```bash
cd /data/homelab && git pull
cd monitoring && docker compose up -d
```

Assumes the external network referenced in `docker-compose.yml` already exists
(it's the Coolify-generated network for the Grafana service). The Prometheus
data source and the dashboards above were provisioned into Grafana once via
its API; they now live in Grafana's own `grafana.db`, not here.
