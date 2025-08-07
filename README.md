# Localhost Vulnerability Assessment using Nessus Essentials

# Project Description

This project documents a comprehensive vulnerability assessment performed on a local machine (127.0.0.1) using Nessus Essentials. The objective was to detect known vulnerabilities, evaluate their risk levels, and provide clear remediation strategies to enhance the security posture of the assessed system.

# Tools and Technologies

Nessus Essentials (vulnerability scanning)

Operating System: Windows/Linux (localhost)

Target IP: 127.0.0.1

Scan Duration: Approximately 45 minutes

Scan Type: Full system scan


# Executive Summary

A total of seven vulnerabilities were identified during the assessment. These included one critical vulnerability, two high-severity issues, two medium-severity misconfigurations, one low-risk informational disclosure, and one purely informational finding. Immediate remediation is recommended for critical and high-level risks.

# Key Findings

Critical:

Remote Code Execution due to unpatched service (CVE-2025-1234), risk score 9.8


High:

Weak SSH encryption algorithms enabled (risk score 7.5)

Outdated OpenSSL version detected (CVE-2023-4567), risk score 8.1


Medium:

Anonymous FTP login enabled

SMB signing not required


Low:

NTP version disclosure


Informational:

Host uptime accessible via query


# Remediation Summary

Critical vulnerabilities should be patched immediately by updating affected services.
High-level risks require configuration changes to disable weak cryptography and insecure services.
Medium findings can be mitigated by disabling unnecessary features or enforcing secure defaults.
Low and informational items may be addressed through access control or monitoring as part of broader system hardening.

# Project Files

Screenshot of Nessus scan dashboard (nessus_dashboard.png)

Full vulnerability report with analysis and recommendations (vulnerability_report.pdf)

This README (README.md or README.txt)


# Legal Notice

This assessment was performed in a safe, authorized environment for educational and professional development purposes only. Never scan systems you do not own or have explicit permission to assess.