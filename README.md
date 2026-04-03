# Advanced SOC Operations Project

## Overview
This project demonstrates practical implementation of SOC operations including log analysis, threat intelligence, incident response, and full attack simulation.

## Tools Used
- Elastic Security
- Wazuh SIEM
- TheHive
- Velociraptor
- Metasploit
- CrowdSec

## Key Modules

### 1. Log Analysis
- Log correlation (Event ID 4625)
- Anomaly detection rule
- GeoIP enrichment

### 2. Threat Intelligence
- OTX integration
- IOC enrichment
- Threat hunting (MITRE T1078)

### 3. Incident Escalation
- Tier-based escalation
- SITREP documentation

### 4. Alert Triage
- PowerShell attack detection
- IOC validation (VirusTotal + OTX)

### 5. Evidence Collection
- Memory acquisition
- Hash verification (SHA256)

### 6. Capstone Project
- Simulated Samba exploit (T1210)
- Detection via Wazuh
- Response using CrowdSec
- Case management via TheHive

## Outcome
Successfully implemented complete SOC workflow:
Detection → Triage → Response → Escalation → Reporting
