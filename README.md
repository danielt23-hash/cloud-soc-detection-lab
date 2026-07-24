# Cloud SOC Detection Lab

## Overview

This project demonstrates the design and operation of a cloud-based Security Operations Center environment using Microsoft Azure and Microsoft Sentinel.

The lab focuses on collecting security logs, simulating common attacks, creating KQL detection rules, investigating alerts, and documenting incidents.

## Project Objectives

- Deploy a secure Azure lab environment
- Collect Windows security logs
- Centralize logs in Microsoft Sentinel
- Simulate realistic attacker activity
- Create custom KQL detection rules
- Investigate alerts using SOC analyst procedures
- Map detections to the MITRE ATT&CK framework
- Document findings through incident reports

## Technologies Used

- Microsoft Azure
- Microsoft Sentinel
- Log Analytics Workspace
- Windows Virtual Machine
- Microsoft Defender for Cloud
- Kusto Query Language
- MITRE ATT&CK
- Git and GitHub

## Detection Scenarios

- Repeated failed login attempts
- Password spraying
- Suspicious PowerShell activity
- Administrative account creation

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

## Project Status

Currently building the Azure environment and configuring log collection.

## Disclaimer

This project is performed in an isolated lab environment for educational and defensive security purposes only.
