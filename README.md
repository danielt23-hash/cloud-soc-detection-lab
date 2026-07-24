# SOC Detection Engineering and Incident Response Lab

## Overview

This project documents the development of a local Security Operations Center lab using Wazuh, Windows, Sysmon, PowerShell, Ubuntu, and VirtualBox.

The lab focuses on collecting endpoint security data, simulating common attack techniques, creating custom detections, investigating alerts, mapping activity to MITRE ATT&CK, and documenting incident-response findings.

## Project Objectives

- Deploy a local Wazuh SIEM/XDR environment
- Monitor a Windows endpoint using the Wazuh agent
- Collect Windows Security, PowerShell, and Sysmon logs
- Simulate realistic attacker behavior in an isolated lab
- Create and test custom detection rules
- Investigate alerts using SOC analyst procedures
- Map detections to the MITRE ATT&CK framework
- Document evidence, containment, and remediation actions
- Build security dashboards and incident reports

## Lab Architecture

```text
Windows 11 Endpoint
   |
   |-- Windows Security Events
   |-- PowerShell Logs
   |-- Sysmon Logs
   |
   v
Wazuh Agent
   |
   v
Wazuh Server
   |
   |-- Alert Detection
   |-- Log Analysis
   |-- MITRE ATT&CK Mapping
   |-- File Integrity Monitoring
   |
   v
Wazuh Dashboard
   |
   |-- Alert Triage
   |-- Threat Investigation
   |-- Security Dashboards
   |-- Incident Documentation
```

## Technologies Used

- Wazuh SIEM/XDR
- Windows 11
- Ubuntu Linux
- VirtualBox
- Sysmon
- PowerShell
- Windows Event Viewer
- MITRE ATT&CK
- Git
- GitHub

## Detection Scenarios

The lab will include detections for:

- Repeated failed login attempts
- Password spraying behavior
- Suspicious PowerShell execution
- Local user account creation
- Local administrator account changes
- Windows security log clearing
- Unauthorized scheduled task creation
- Suspicious process execution
- File integrity changes

## Investigation Workflow

Each detection scenario will follow this process:

1. Generate controlled activity inside the isolated lab.
2. Collect endpoint telemetry with the Wazuh agent.
3. Review the generated Wazuh alert.
4. Analyze the affected user, host, process, command, and timestamp.
5. Map the activity to MITRE ATT&CK.
6. Determine whether the alert is a true positive or false positive.
7. Document containment and remediation recommendations.
8. Create an incident-response report.

## Repository Structure

```text
cloud-soc-detection-lab/
├── architecture/
├── attack-simulations/
├── dashboards/
├── detection-rules/
├── incident-reports/
├── screenshots/
└── README.md
```

## Planned Incident Reports

- Repeated Failed Login Investigation
- Suspicious PowerShell Investigation
- Unauthorized Administrator Account Creation
- Windows Security Log Clearing
- Suspicious Scheduled Task Creation

## Project Status

- [x] GitHub repository created
- [x] Repository structure created
- [ ] Ubuntu Wazuh server deployed
- [ ] Wazuh dashboard configured
- [ ] Windows endpoint deployed
- [ ] Wazuh agent installed
- [ ] Sysmon installed and configured
- [ ] PowerShell logging enabled
- [ ] Security telemetry validated
- [ ] Detection rules developed
- [ ] Attack simulations completed
- [ ] Incident reports completed
- [ ] Security dashboard completed

## Disclaimer

This project is performed in an isolated lab environment for educational and defensive security purposes only. All simulated activity is conducted on systems owned and controlled by the project author.
