# DevOps Infrastructure Monitoring

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboard-F46800?logo=grafana&logoColor=white)
![cAdvisor](https://img.shields.io/badge/cAdvisor-Container%20Metrics-5B9BD5)

A local, container-based infrastructure monitoring lab built with **Prometheus, Grafana, cAdvisor, and Docker Compose**. It demonstrates metrics collection, dashboard visualization, and alert notification workflows.

## Table of contents

- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Features](#features)
- [Project structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting started](#getting-started)
- [Access the services](#access-the-services)
- [Grafana dashboard](#grafana-dashboard)
- [Alerting](#alerting)
- [Useful commands](#useful-commands)
- [Security notes](#security-notes)
- [Monitoring scope](#monitoring-scope)

## Architecture

```text
                 scrape metrics
    +-------------------------------------+
    |                                     |
+---v--------+                      +-----+------+
|  cAdvisor  +--------------------->| Prometheus |
|  :8080     |                      |   :9090    |
+------------+                      +-----+------+
                                          |
                                      PromQL
                                          |
                                    +-----v------+
                                    |  Grafana   |
                                    |   :3000    |
                                    +-----+------+
                                          |
                                    Alert rules
                                          |
                                    +-----v------+
                                    |  Telegram  |
                                    +------------+
```

Prometheus also scrapes its own metrics. Grafana queries Prometheus as its data source. Telegram delivery is configured in Grafana and requires a bot/contact point configured by the operator.

## Technology stack

| Technology | Role |
|---|---|
| Docker Compose | Runs and connects the monitoring services |
| Prometheus | Scrapes and stores time-series metrics |
| Grafana | Visualizes metrics and evaluates alert rules |
| cAdvisor | Exposes container resource metrics |
| Telegram | Receives alert notifications when configured |

## Features

- Service availability monitoring using Prometheus `up` metrics.
- Container CPU usage monitoring.
- Container memory usage monitoring.
- Container network receive and transmit monitoring.
- Grafana dashboard with exported JSON.
- Alert rules for target availability, CPU, and memory.
- Optional Telegram notification integration.

## Project structure

```text
devops-monitoring/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── README.md
├── grafana/
│   ├── dashboard.json
│   └── provisioning/
│       └── datasources/
│           └── prometheus.yml
└── prometheus/
    └── config.yml
```

## Prerequisites

- Docker Desktop on Windows, or Docker Engine and Docker Compose on Linux.
- A web browser.
- Internet access to pull the container images.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/rifqinabil/devops-monitoring.git
cd devops-monitoring
```

### 2. Create your local environment file

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
notepad .env
```

On Linux/macOS:

```bash
cp .env.example .env
```

Set your own Grafana admin username and password in `.env`. The `.env` file is intentionally excluded from Git.

### 3. Start the stack

```bash
docker compose config
docker compose up -d
```

### 4. Verify the containers

```bash
docker compose ps
```

## Access the services

| Service | Local URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| cAdvisor | http://localhost:8080 |

Sign in to Grafana using the credentials configured in your local `.env` file.

## Grafana dashboard

Dashboard title: **DevOps Infrastructure Monitoring**

The exported dashboard is available at `grafana/dashboard.json`. It includes:

- Service Availability
- Container CPU Usage
- Container Memory Usage
- Network Receive
- Network Transmit

To use the exported dashboard, open Grafana, navigate to **Dashboards → New → Import**, and upload `grafana/dashboard.json`. Select the provisioned Prometheus data source if Grafana asks you to map a data source.

## Alerting

The lab includes Grafana alert rules for:

- Prometheus Target Down
- Container CPU Usage High
- Container Memory Usage High

Telegram notifications are an optional integration. Configure a Telegram bot and chat destination in Grafana **Alerting → Contact points**, then create or update a notification policy to route the relevant alerts.

Do not store Telegram bot tokens, chat identifiers, or other secrets in this repository.

## Useful commands

```bash
# Start services
docker compose up -d

# Stop and remove containers (persistent named volumes are retained)
docker compose down

# Check service status
docker compose ps

# Follow logs
docker compose logs -f

# Restart services
docker compose restart

# Validate Compose configuration
docker compose config
```

## Security notes

- Keep your local `.env` file private; it is excluded by `.gitignore`.
- Use unique credentials instead of the example values.
- Never commit Telegram bot tokens or other secrets.
- cAdvisor is configured with privileged access and host mounts for this local lab. Review and reduce these permissions before using the stack in a production or shared environment.
- The published Compose file uses floating `latest` image tags. Pin tested versions before relying on this stack for repeatable production deployments.

## Monitoring scope

cAdvisor exposes container-level metrics. With Docker Desktop on Windows, these metrics primarily describe the Linux container environment managed by Docker Desktop; they are not a complete view of Windows host performance. For Windows host-level metrics, consider adding [windows_exporter](https://github.com/prometheus-community/windows_exporter) and a corresponding Prometheus scrape target.

## Author

**Muhammad Rifqi Nabil**  
DevOps Learning Project
