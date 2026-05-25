[README.md](https://github.com/user-attachments/files/28202316/README.md)
# Network Defense Home Lab

A blue-team cybersecurity home lab project focused on detection engineering, log analysis, incident response, and network defense documentation.

## Purpose

This repository demonstrates practical cybersecurity skills that can be reviewed by recruiters, hiring managers, or technical interviewers. It is structured like a professional lab notebook with architecture, detections, scripts, and incident writeups.

## Lab Goals

- Build a small enterprise-style network lab
- Generate realistic security events
- Analyze logs and packet captures
- Write detection rules
- Document findings clearly
- Practice incident response workflows

## Suggested Lab Architecture

```text
Attacker VM: Kali Linux
        |
        v
Firewall / Router: pfSense
        |
        v
Windows Server / Active Directory ---- Windows Workstation
        |
        v
SIEM: Wazuh, Splunk, or Elastic
```

## Repo Structure

```text
network-defense-homelab/
├── detections/
├── incident-reports/
├── scripts/
├── diagrams/
└── README.md
```

## Example Detection Topics

- Failed login brute force
- Suspicious PowerShell execution
- Port scanning
- New local administrator account
- Malware-like persistence behavior
- DNS tunneling indicators

## Skills Demonstrated

- Network defense
- SIEM analysis
- Log correlation
- Detection engineering
- Threat documentation
- Incident response communication
- Python and PowerShell automation

## Future Enhancements

- Add screenshots of SIEM dashboards
- Add packet capture examples
- Add Sigma rules
- Add MITRE ATT&CK mapping
- Add a full incident response report
