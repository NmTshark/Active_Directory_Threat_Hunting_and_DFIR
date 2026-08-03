# Active Directory Threat Detection Lab with Splunk

A portfolio-ready SOC/Blue Team lab that builds an isolated Active Directory environment, forwards Windows Security, PowerShell, Directory Service, DNS Server, and Sysmon logs to Splunk, and validates detections using SPL queries, dashboards, alerts, and incident reports.

## Lab Overview

- DC01: Windows Server 2019 Domain Controller and DNS
- SPLUNK-SRV: Ubuntu Splunk Enterprise Server
- Domain: cerulean.local
- Splunk index: ad_win
- Splunk Web: http://192.168.28.20:8000
- Splunk receiving port: 9997

## Planned Detection Use Cases

- Brute force detection
- Password spraying detection
- New domain user creation
- Domain Admins membership change
- Privileged logon
- Suspicious PowerShell execution
- Remote logon / lateral movement basics

## Repository Structure

- architecture/: topology, data flow, and diagrams
- configs/: Splunk, Windows logging, and Sysmon configurations
- detections/: SPL detection queries
- lab-guides/: step-by-step implementation guides
- simulations/: safe test commands for generating events
- reports/: incident report templates and findings
- screenshots/: evidence for each phase
- test-cases/: validation checklist for each scenario

## Safety Notice

This lab is for controlled educational use only. Do not upload real credentials, tokens, Splunk licenses, private IP screenshots with sensitive data, or production artifacts.
