# SOC Investigation Lab

**Status: Work in Progress**

## Overview

A hands-on cybersecurity project focused on Security Operations Center (SOC) fundamentals, security log analysis, threat detection, and event correlation using Azure Data Explorer and Kusto Query Language (KQL).

The purpose of this project is to develop practical cybersecurity investigation skills through a simulated security incident in a controlled environment.

## Technologies & Tools

- Microsoft Azure Data Explorer
- Kusto Query Language (KQL)
- Windows Security Events
- JSON and CSV log formats
- Git & GitHub

## Security Log Sources

| Log Source | Description |
|---|---|
| Authentication Logs | Successful and failed logins, account creation and security events |
| Endpoint Logs | Process execution and suspicious endpoint activity |
| Firewall Logs | Network connections and traffic activity |

All logs are synthetic and created exclusively for educational purposes.

## Implemented Features

- Security log ingestion into Azure Data Explorer
- Windows authentication event analysis
- Brute force detection using KQL
- Threshold-based detection and rule tuning
- Correlation of failed and successful authentication attempts
- Identification of potential account compromise

## Investigation Scenario

The simulated scenario involves multiple failed authentication attempts targeting an administrator account, followed by a successful login from the same IP address.

The investigation focuses on identifying suspicious authentication patterns and correlating security events to detect potential account compromise.

### Failed Login Analysis

![Failed Login Analysis](screenshots/failed-logins-analysis.png)

### Brute Force Detection

![Brute Force Detection](screenshots/brute-force-detection.png)

### Account Compromise Correlation

![Account Compromise Correlation](screenshots/account-compromise-correlation.png)

## Learning Objectives

- Understand SOC investigation workflows.
- Develop practical KQL query skills.
- Analyze and correlate security events.
- Understand detection thresholds and their impact on false positives and false negatives.
- Develop a foundation in security monitoring and incident investigation.

## Roadmap

- [x] Synthetic security log generation
- [x] Azure Data Explorer configuration
- [x] Security log ingestion
- [x] Authentication log analysis
- [x] KQL detection and correlation queries
- [ ] Cross-source log correlation
- [ ] Threat intelligence enrichment
- [ ] MITRE ATT&CK mapping
- [ ] Sigma detection rules
- [ ] Incident response documentation

## Disclaimer

This project is an educational cybersecurity lab using synthetic data. It does not represent a production SOC environment or a real security incident.

## Author

**Anastasios Eleftheriadis**

Computer Science Graduate | IT Infrastructure | Cloud | DevOps | Cybersecurity

GitHub: https://github.com/a-elef93