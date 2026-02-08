# Host Security Monitoring System (HBSM)

## Overview
The Host Security Monitoring System is a Python-based defensive security project that monitors system activity to detect potential security threats on a host machine.

It simulates the core functionality of host-based intrusion detection tools by performing file integrity monitoring, log analysis, and alert generation without relying on third-party libraries or cloud services.

---

## Key Features
- File Integrity Monitoring using cryptographic hashes
- Detection of unauthorized file modifications
- Log analysis for brute-force login attempts
- Severity-based security alerts
- JSON security report generation
- Modular and extensible architecture

---

## Project Architecture
host_security_monitor/
├── monitor/
│ ├── file_monitor.py
│ ├── log_monitor.py
│ ├── alert_manager.py
│ └── utils.py
├── data/
│ ├── baseline.json
│ └── sample_auth.log
├── reports/
│ └── security_report.json
├── main.py
└── README.md


---

## How It Works

### File Integrity Monitoring
- Generates cryptographic hashes of monitored files
- Stores a baseline on first run
- Detects changes in subsequent scans

### Log Monitoring
- Analyzes authentication logs
- Detects repeated failed login attempts
- Flags potential brute-force attacks

### Alerting
- Generates timestamped alerts
- Assigns severity levels based on risk
- Consolidates alerts into a single report

---

## Technologies Used
- Python
- hashlib
- os
- json
- datetime
- collections

All components use the Python standard library only.

---

## How to Run

```bash
python main.py


