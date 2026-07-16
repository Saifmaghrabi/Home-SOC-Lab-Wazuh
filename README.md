# Home SOC Lab with Wazuh

This project documents a home SOC lab built to practice endpoint monitoring, alert analysis, custom correlation rules, and email-based escalation using Wazuh.

The lab was deployed as a single-node Wazuh environment with Docker on Windows 10. A Windows endpoint was connected to the manager so I could work with real Windows Event Logs and test common SOC investigation scenarios.

## Lab setup

- Wazuh 4.14.3
- Docker and Docker Compose
- Windows 10 endpoint
- Wazuh agent
- Windows Event Logs
- File Integrity Monitoring
- Postfix mail relay
- Gmail SMTP on port 587

## Work completed

- Deployed a single-node Wazuh environment using Docker Compose
- Connected and monitored a Windows endpoint
- Reviewed Windows authentication events, including Event IDs 4624, 4625 and 4740
- Created four custom XML correlation rules
- Tested rule behavior and alert severity
- Mapped detection scenarios to MITRE ATT&CK during the project
- Configured email notifications for alerts at level 10 and above
- Tuned rules to reduce unnecessary alerts during testing

## Detection scenarios

### Repeated failed logins

Multiple Windows failed-login events are correlated within a short time window to identify possible brute-force activity.

### File integrity changes

Wazuh File Integrity Monitoring is used to detect changes to monitored files and directories.

### Malware alert

A high-severity rule is used to escalate malware-related detections. Testing should be performed with a safe file such as EICAR inside an isolated lab.

### Network activity

A custom rule is used to identify suspicious network activity generated during controlled testing.

## Alert flow

```text
Windows endpoint
    |
    v
Wazuh agent
    |
    v
Wazuh manager and custom rules
    |
    +--> Wazuh dashboard
    |
    +--> Postfix --> Gmail alert for level 10+
```

## What I learned

This lab gave me hands-on practice with log collection, Windows authentication events, rule correlation, alert validation, false-positive reduction, email escalation, and the relationship between endpoint telemetry and SIEM detections.

## Notes

This repository contains the project documentation only. The original lab configuration included local credentials and environment-specific settings, so those files are not published.

The lab was built for authorized testing and learning. Network scans, malware simulations, and login tests should only be performed against systems you own or have permission to test.

## Author

Seif Ahmed Maghrabi
