# homelab

Configuration for the services running on my personal home server.

The host runs Fedora + Docker, with [Coolify](https://coolify.io) as the
control plane for most services. This repo captures the configuration bits
that live outside Coolify's own database — declarative compose files,
Prometheus config, dashboard JSONs, etc. — so they're versioned, diffable, and
public.

## What's here

- [`monitoring/`](./monitoring) — Prometheus + node_exporter + cAdvisor stack
  feeding a Grafana dashboard at `top.about-clay.com`.
