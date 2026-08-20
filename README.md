# Network Monitoring and Security Dashboard

> A practical Flask dashboard for device availability, network latency, TCP service monitoring, alerting, and historical health analysis.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Tests](https://img.shields.io/badge/tests-5%20passing-15803D)](test_app.py)
[![License](https://img.shields.io/badge/license-academic%20project-64748B)](#project-scope)

## Overview

Network Monitoring and Security Dashboard is a BSCS portfolio project that turns basic network checks into a small operations console. An administrator can register authorized devices, measure reachability and response time, monitor TCP ports, investigate alerts, and review historical results from one web interface.

The project demonstrates practical skills across Python, Flask, SQLAlchemy, SQLite, HTML/CSS, JavaScript, networking fundamentals, monitoring, logging, and data visualization.

> **Important:** Use this project only on systems and networks you are authorized to monitor.

## What It Does

| Area | Capability |
| --- | --- |
| Access | Administrator login and session-based access |
| Devices | Add, edit, delete, inspect, and pause monitored devices |
| Availability | Windows/Linux ping checks with online/offline status |
| Performance | Response-time recording, averages, uptime estimate, and Chart.js trend |
| TCP services | Monitor ports such as SSH, HTTP, HTTPS, MySQL, and custom services |
| Alerts | Device offline, recovery, high latency, and port state-change alerts |
| History | Filterable monitoring logs and CSV export |
| Automation | Background checks for enabled devices every 30 seconds |
| Presentation | Responsive dashboard and safe demo-data seeder |

## Dashboard Preview

Add a screenshot or short GIF to the repository here after capturing the dashboard with demo data:

```text
/docs/dashboard-preview.png
```

A strong screenshot should show the status cards, latency chart, device table, alerts, and monitored ports in one view.

## Architecture

```mermaid
flowchart LR
    Admin[Administrator] --> UI[Flask Web UI]
    UI --> Routes[Application Routes]
    Routes --> Models[SQLAlchemy Models]
    Routes --> Reports[Logs and CSV Reports]
    Scheduler[30-second Scheduler] --> Engine[Monitoring Engine]
    Engine --> Ping[ICMP Ping Check]
    Engine --> Ports[TCP Port Check]
    Ping --> Models
    Ports --> Models
    Models --> DB[(SQLite Database)]
    Models --> Alerts[Alert Rules]
    Alerts --> UI
```

## Technology Stack

- **Backend:** Python, Flask, Flask-SQLAlchemy
- **Database:** SQLite
- **Monitoring:** OS ping command and Python TCP sockets
- **Frontend:** HTML, CSS, Bootstrap, JavaScript, Chart.js
- **Scheduling:** APScheduler
- **Testing:** pytest

## Run Locally

### 1. Create the environment

PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Start the application

```powershell
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000).

Development login:

```text
Username: admin
Password: admin
```

### 3. Load presentation data

For a fresh local database, create realistic sample devices, ports, logs, and alerts before starting the app:

```powershell
venv\Scripts\python.exe seed_demo.py
python app.py
```

The seeder is safe for demonstrations: it only runs when no devices exist and never performs network checks.

## Configuration

Copy `.env.example` to `.env`, or set variables in the shell:

```powershell
$env:SECRET_KEY = "change-this-for-your-local-copy"
$env:ADMIN_USERNAME = "admin"
$env:ADMIN_PASSWORD = "admin"
$env:LATENCY_THRESHOLD = "200"
python app.py
```

| Variable | Purpose | Default |
| --- | --- | --- |
| `SECRET_KEY` | Flask session signing key | Development value |
| `ADMIN_USERNAME` | Dashboard username | `admin` |
| `ADMIN_PASSWORD` | Dashboard password | `admin` |
| `LATENCY_THRESHOLD` | High-latency alert threshold in milliseconds | `200` |

Never commit `.env`, local SQLite files, or the `venv` directory.

## Verify the Project

Run the automated tests:

```powershell
venv\Scripts\python.exe -m pytest -q
```

The test suite covers login protection, invalid credentials, authenticated page rendering, CSV access, inventory search, and missing-device handling.

## Project Structure

```text
network-monitoring-dashboard/
├── app.py                 # Flask routes, auth, scheduler, dashboard logic
├── seed_demo.py           # Optional local demo-data generator
├── requirements.txt       # Runtime and test dependencies
├── test_app.py            # Route and authentication tests
├── models/                # Device, port, log, alert, and database models
├── monitoring/            # Ping, TCP port, and monitoring engine logic
├── templates/             # Dashboard, forms, logs, and detail views
├── static/                # CSS and latency chart JavaScript
├── instance/              # Local SQLite database, ignored by Git
└── .env.example           # Configuration reference
```

## Interview Summary

> I developed a web-based Network Monitoring and Security Dashboard using Python and Flask. It allows an administrator to register devices, monitor availability and latency, check TCP ports, store historical results in SQLite, and generate alerts for outages, high latency, and port state changes. I also built a dashboard with charts, logs, CSV reporting, and device-level uptime analysis.

This project provides discussion points for:

- ICMP and TCP differences
- Network latency and availability
- Client-server architecture
- Flask routing and sessions
- SQLAlchemy relationships
- Scheduled monitoring
- Alert state transitions
- Data visualization and operational reporting

## Project Scope

This is a portfolio and academic project designed for local demonstration. Production hardening is intentionally deferred, including stronger identity management, CSRF protection, HTTPS, database migrations, audit logging, and a production WSGI server.

## GitHub Presentation Checklist

- Add `docs/dashboard-preview.png` or a short demo GIF.
- Keep the README screenshot current when the UI changes.
- Run the test suite and include the result in the project description.
- Explain the authorized-monitoring limitation in the repository description.
- Replace the development credentials before presenting the project publicly.
