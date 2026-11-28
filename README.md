# Uptime Kuma — POC

Proof of concept for the ARDOT Consulting blog post: **[Building a Self-Hosted Monitoring Stack with Uptime Kuma and Grafana](https://www.ardotconsulting.com/blog/2026/10/24/self-hosted-monitoring-stack-uptime-kuma-grafana-replace-statuspage-and-datadog/)**

## What This Is

A live demo of [Uptime Kuma](https://github.com/louislam/uptime-kuma) — an open source, self-hostable website uptime monitor. It's a single-container application that uses SQLite internally (no external database needed).

## Try It Live

🟢 **Live demo:** [https://uptime-kuma.poc.ardotconsulting.com](https://uptime-kuma.poc.ardotconsulting.com)

## Run Locally

```bash
docker build -t uptime-kuma-poc .
docker run -d --name uptime-kuma -p 3001:3001 -v uptime-kuma-data:/app/data --restart unless-stopped uptime-kuma-poc
```

Then open `http://localhost:3001` in your browser.

## Why Uptime Kuma?

- **Open source** (MIT license)
- **No external database** — uses SQLite
- **No cookies, no tracking**
- **Single container** — easy to deploy
- **Monitors HTTP(s), TCP, DNS, ping, Docker containers**
- **Notifications** via Telegram, Slack, Discord, email, and 90+ other providers

## Source

- [Blog post](https://www.ardotconsulting.com/blog/2026/10/24/self-hosted-monitoring-stack-uptime-kuma-grafana-replace-statuspage-and-datadog/)
- [Uptime Kuma on GitHub](https://github.com/louislam/uptime-kuma)
- [POC source code](https://github.com/ardotconsulting/poc-uptime-kuma)

---

*Part of ARDOT Consulting's "eat our own dog food" series — we implement the open source tools we write about.*
