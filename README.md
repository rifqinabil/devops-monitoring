# DevOps Infrastructure Monitoring

Container-based infrastructure monitoring project using Prometheus, Grafana, and cAdvisor.

## Architecture

- **Prometheus:** Metrics collection and monitoring.
- **Grafana:** Dashboard visualization and alerting.
- **cAdvisor:** Container resource monitoring.
- **Docker Compose:** Container orchestration.
- **Telegram:** Alert notifications.

## Features

- Service availability monitoring.
- Container CPU usage monitoring.
- Container memory usage monitoring.
- Network receive and transmit monitoring.
- Grafana dashboards.
- Alert rules for target availability, CPU, and memory.
- Telegram notification integration.

## Technology Stack

| Technology | Purpose |
|---|---|
| Docker Compose | Container orchestration |
| Prometheus | Metrics collection |
| Grafana | Monitoring and visualization |
| cAdvisor | Container monitoring |
| Telegram | Notifications |

## Installation

### Prerequisites
- Docker Desktop
- Docker Compose
- Web browser

### 1. Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/devops-monitoring.git
cd devops-monitoring
```

### 2. Configure environment

```powershell
Copy-Item .env.example .env
```

Edit `.env` and configure your Grafana credentials.

### 3. Start services

```bash
docker compose up -d
```

### 4. Check containers

```bash
docker compose ps
```

## Access Services

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| cAdvisor | http://localhost:8080 |

## Grafana Dashboard

Dashboard: **DevOps Infrastructure Monitoring**

Available panels:

- Service Availability
- Container CPU Usage
- Container Memory Usage
- Network Receive
- Network Transmit

Dashboard JSON: `grafana/dashboard.json`

## Alerting

Configured alert rules:

- Prometheus Target Down
- Container CPU Usage High
- Container Memory Usage High

Telegram notifications are integrated through Grafana Contact Points and Notification Policies.

Configure your own Telegram credentials. Never publish bot tokens or private credentials.

## Useful Commands

```bash
docker compose up -d
docker compose down
docker compose ps
docker compose logs -f
docker compose restart
```

## Security

- Environment variables are stored locally in `.env`.
- `.env` is excluded from Git.
- Never publish passwords or Telegram bot tokens.
- Review container privileges before production deployment.

## Monitoring Scope

cAdvisor monitors container-level metrics. On Windows Docker Desktop, these primarily represent the Linux container environment, not complete Windows host telemetry.

Windows Exporter can be added for Windows host-level monitoring.

## Author

Muhammad Rifqi Nabil

DevOps Learning Project
