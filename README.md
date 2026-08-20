Network Monitoring & Security Dashboard

A lightweight Flask-based network operations dashboard for device availability, latency monitoring, TCP service checks, alerting, and historical network health analysis.




Overview

Network Monitoring & Security Dashboard is a web-based monitoring application for tracking the availability, performance, and service health of authorized network devices.

The system provides a centralized interface for:

Registering and managing monitored devices
Tracking device availability and response time
Monitoring TCP services and ports
Detecting outages and service state changes
Generating operational alerts
Reviewing historical monitoring data
Exporting monitoring records as CSV
Visualizing latency and device health trends

The application combines a Flask web interface, SQLAlchemy data models, background monitoring, network checks, alert logic, and browser-based visualization into a single monitoring platform.

⚠️ Authorized Use Only
Monitor only systems, devices, and networks that you own or have explicit permission to monitor.

Features
Area	Capability
🔐 Authentication	Administrator login with session-based access
🖥️ Device Management	Add, edit, delete, inspect, enable, and pause monitored devices
📡 Availability Monitoring	Ping-based device reachability checks
⚡ Latency Monitoring	Response-time collection, averages, thresholds, and historical trends
🔌 TCP Monitoring	Monitor SSH, HTTP, HTTPS, MySQL, and custom TCP services
🚨 Alerting	Offline, recovery, high-latency, and TCP state-change alerts
📊 Historical Analysis	Searchable monitoring logs and device health history
📁 Reporting	CSV export for monitoring data
⏱️ Automation	Background monitoring cycle every 30 seconds
🎨 Dashboard	Responsive interface with status cards, charts, tables, and alerts
🧪 Demo Data	Safe local data seeder for development and demonstrations
Dashboard

The dashboard provides a consolidated view of the network environment.

A typical dashboard view includes:

Device availability statistics
Average latency
Online/offline status
Recent alerts
Monitored TCP services
Latency trends
Device-level health information
Historical monitoring activity
Preview

Add a current dashboard screenshot here:

docs/dashboard-preview.png


A recommended screenshot should show the primary status cards, latency chart, device inventory, alerts, and monitored services together.

Architecture
Administrator
Flask Web UI
Application Routes
SQLAlchemy Models
Logs & CSV Reports
30-Second Scheduler
Monitoring Engine
Ping Check
TCP Port Check
(SQLite Database)
Alert Engine
Monitoring workflow
Scheduler
    │
    ▼
Monitoring Engine
    │
    ├── Device Reachability Check
    │
    ├── Latency Measurement
    │
    └── TCP Service Check
            │
            ▼
      Monitoring Results
            │
            ├── Database
            ├── Alert Evaluation
            └── Dashboard


The monitoring engine periodically evaluates enabled devices, records the results, detects relevant state changes, and makes the latest information available through the web dashboard.

Technology Stack
Backend
Python 3.10+
Flask 3.x
Flask-SQLAlchemy
SQLite
APScheduler
Network Monitoring
Operating-system ping command
Python TCP sockets
Configurable latency thresholds
Scheduled monitoring cycles
Frontend
HTML5
CSS3
Bootstrap
JavaScript
Chart.js
Testing
pytest
Getting Started
Requirements

Before running the project, install:

Python 3.10 or newer
Git
Network access to the devices you are authorized to monitor
1. Clone the repository
git clone <your-repository-url>
cd network-monitoring-dashboard

2. Create a virtual environment
python -m venv venv


Activate it:

.\venv\Scripts\Activate.ps1

3. Install dependencies
pip install -r requirements.txt

4. Start the application
python app.py


Open the dashboard at:

http://127.0.0.1:5000

Development credentials
Username: admin
Password: admin


These credentials are intended for local development only. Configure secure credentials before deploying the application to a shared or production environment.

Demo Data

The project includes a demo-data seeder for quickly populating a fresh installation with realistic monitoring information.

Run:

venv\Scripts\python.exe seed_demo.py
python app.py


The seeder can create sample:

Devices
TCP services
Monitoring history
Alerts
Health statistics

The seeder only runs when no devices exist and does not perform network checks.

This makes it suitable for local development, UI testing, screenshots, and demonstrations.

Configuration

Create a .env file using .env.example as a reference, or configure the variables through your environment.

PowerShell:

$env:SECRET_KEY = "change-this-for-your-local-copy"
$env:ADMIN_USERNAME = "admin"
$env:ADMIN_PASSWORD = "admin"
$env:LATENCY_THRESHOLD = "200"

python app.py

Environment variables
Variable	Description	Default
SECRET_KEY	Flask session-signing key	Development value
ADMIN_USERNAME	Administrator username	admin
ADMIN_PASSWORD	Administrator password	admin
LATENCY_THRESHOLD	High-latency threshold in milliseconds	200

Security: Never commit .env, credentials, local SQLite databases, or the venv directory to Git.

Monitoring
Device Availability

Configured devices can be checked for network reachability.

The system records the device's current availability state and monitoring history.

Supported states include:

Online
Offline
Enabled
Paused
Latency

Successful reachability checks can record response time.

The collected data supports:

Current latency
Average latency
Historical latency
High-latency detection
Trend visualization
Approximate uptime analysis
TCP Services

Individual TCP ports can be configured for service-level monitoring.

Common examples:

22      SSH
80      HTTP
443     HTTPS
3306    MySQL


Custom TCP ports can also be monitored.

The monitoring engine can detect transitions such as:

Reachable → Unreachable
Unreachable → Reachable


These transitions can generate corresponding alerts.

Alerting

The alert system identifies important operational events instead of treating every monitoring result as an independent incident.

Supported alert scenarios include:

Device alerts
Device becomes unavailable
Device recovers
Latency exceeds the configured threshold
Service alerts
TCP service becomes unavailable
TCP service recovers

This approach allows the dashboard to surface meaningful events while maintaining the underlying monitoring history.

Historical Data

Monitoring results are persisted in SQLite, allowing the application to provide historical visibility rather than displaying only the current state.

Historical records can be used to investigate:

Connectivity interruptions
Latency spikes
Device availability
Service outages
Recovery events
Recurring network issues
Approximate uptime

Monitoring records can also be exported as CSV for external analysis.

Testing

Run the automated test suite:

venv\Scripts\python.exe -m pytest -q


The current tests cover core application behavior including:

Authentication protection
Invalid credentials
Authenticated page rendering
CSV access
Inventory search
Missing-device handling

Expected result:

5 passed

Project Structure
network-monitoring-dashboard/
│
├── app.py                 # Flask routes, authentication, scheduler, dashboard logic
├── seed_demo.py           # Demo-data generator
├── requirements.txt       # Runtime and test dependencies
├── test_app.py            # Application and authentication tests
│
├── models/
│   └── ...                # Device, port, log, alert, and database models
│
├── monitoring/
│   └── ...                # Ping, TCP checks, and monitoring engine
│
├── templates/
│   └── ...                # Dashboard, forms, logs, and detail views
│
├── static/
│   └── ...                # CSS and JavaScript/chart assets
│
├── docs/
│   └── dashboard-preview.png
│
├── instance/
│   └── ...                # Local SQLite database
│
└── .env.example           # Configuration reference

Security Considerations

The application is designed to operate in controlled environments and should not be considered production-hardened by default.

Before production deployment, consider implementing:

Secure password hashing
CSRF protection
HTTPS/TLS
Secure session configuration
Strong secret management
Role-based access control
Audit logging
Strict input validation
Database migrations
Production database configuration
Production WSGI deployment
Monitoring-engine isolation
Rate limiting and abuse controls

The monitoring system should also be deployed only where the operator has appropriate authorization to access and monitor the target infrastructure.

Roadmap

Potential improvements include:

 Password hashing and improved authentication
 CSRF protection
 Role-based access control
 PostgreSQL support
 Database migrations
 Configurable monitoring intervals
 Email notifications
 Webhook notifications
 SLA and uptime reporting
 Additional service/protocol checks
 Audit logging
 Docker deployment
 CI/CD integration
 Expanded automated test coverage
 Production deployment configuration
Project Scope

The current implementation focuses on the core monitoring workflow:

Configure → Monitor → Record → Evaluate → Alert → Analyze

It provides a practical foundation for network health monitoring while keeping the architecture lightweight and easy to extend.

The project is intended for authorized environments, development systems, and controlled deployments. Production use requires additional security, reliability, authentication, database, and deployment hardening.

License

This project is provided for authorized use and development purposes. Add the appropriate license file and license badge here when a specific open-source license has been selected.
