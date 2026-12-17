# Muhammad Suhaib

Security analyst in Bristol, UK, with a software engineering background. I build detection labs, write and test detection rules, triage vulnerabilities through to verified fixes, and write tooling in Python to make that work repeatable. MSc Cyber Security (Distinction), CompTIA Security+, studying for Microsoft SC-200.

Everything below runs in Docker or on synthetic data, and each repo shows how I tested it, not just what I built.

## Security projects

### Detection engineering and SIEM

| Project | What it shows |
|---|---|
| [wazuh-siem-edr-lab](https://github.com/suhaibkhan916/wazuh-siem-edr-lab) | Wazuh SIEM and EDR. SSH brute force detected and blocked with active response, plus a custom rule for cron persistence |
| [splunk-rdp-bruteforce-detection](https://github.com/suhaibkhan916/splunk-rdp-bruteforce-detection) | SPL detections on Windows EventCode 4625/4624 for RDP brute force and lateral movement, validated across two attack runs |
| [sigma-detection-rules](https://github.com/suhaibkhan916/sigma-detection-rules) | ATT&CK-mapped Sigma rules converted to SPL, Lucene and EQL, and tested against a real Elasticsearch |
| [process-tree-hunting](https://github.com/suhaibkhan916/process-tree-hunting) | Threat hunting on Sysmon process trees (Linux and Windows). ATT&CK lineage rules against baseline stacking, scored on a captured command-injection attack |
| [sysmon-linux-telemetry](https://github.com/suhaibkhan916/sysmon-linux-telemetry) | Three Sysmon for Linux configs measured for alert noise against what they actually detect |
| [network-traffic-analysis](https://github.com/suhaibkhan916/network-traffic-analysis) | Incident pcap investigated with tshark, and custom Suricata rules validated against it |
| [usb-hid-attack-detection-mitre](https://github.com/suhaibkhan916/usb-hid-attack-detection-mitre) | USB HID attack broken down step by step against MITRE ATT&CK, with four detection approaches compared |

### Vulnerability management and security controls

| Project | What it shows |
|---|---|
| [vuln-scan-lab](https://github.com/suhaibkhan916/vuln-scan-lab) | OpenVAS scan, triage ranked by real impact, remediation tracker, then fixes verified by rescan: 66 findings down to 8 |
| [security-controls-metrics](https://github.com/suhaibkhan916/security-controls-metrics) | Lynis, Trivy and 12 control checks mapped to Cyber Essentials, CIS v8, NIST CSF 2.0 and ISO 27001, with a metrics report and a supplier risk assessment |

### Incident triage and security tooling

| Project | What it shows |
|---|---|
| [phishing-email-triage](https://github.com/suhaibkhan916/phishing-email-triage) | Phishing triage CLI: header analysis, IOC extraction, risk score and an analyst-ready triage note |
| [sre-triage-agent](https://github.com/suhaibkhan916/sre-triage-agent) | Reads auth and application logs and produces a severity-ranked incident report with runbook steps. Rules are deterministic so results are reproducible |
| [ioc-toolkit](https://github.com/suhaibkhan916/ioc-toolkit) | Typed library and CLI to defang, refang, validate and extract IOCs, built and tested in CI |
| [property-tests](https://github.com/suhaibkhan916/property-tests) | Property-based tests, hand-made mutants and a coverage gate to prove the IOC parser holds up on hostile input |
| [security-log-parser](https://github.com/suhaibkhan916/security-log-parser) | Flags SSH brute-force sources in Linux auth.log over a configurable threshold |

### Research

| Project | What it shows |
|---|---|
| [Hardware-Impact-on-BB84-Security](https://github.com/suhaibkhan916/Hardware-Impact-on-BB84-Security) | BB84 quantum key distribution on noisy superconducting hardware, QBER under hardware noise and attack models |

Published paper: [Exploring AES Encryption Implementation Through Quantum Computing Techniques](https://doi.org/10.11648/j.ajcst.20240704.12) (2024)

## Engineering projects

| Project | What it shows |
|---|---|
| [placement-log](https://github.com/suhaibkhan916/placement-log) | Django app with role-based sign-off and an audit trail. MySQL, Memcached, Apache mod_wsgi |
| [sql-reporting](https://github.com/suhaibkhan916/sql-reporting) | Service desk reporting in SQL: window functions, recursive CTEs, query plans and indexes |

## Experience

- **Now:** Service Desk Analyst at Opus Apeiro. Freshdesk and Freshservice queues, SLAs, escalation to internal IT teams.
- **2024 to 2026:** IT Support Analyst at BCA UK. 30+ tickets a day in ServiceNow and Jira Service Management, Active Directory and Microsoft 365 identity and access work.
- **2020 to 2023:** Software Engineer at Prismware Technologies. Python, Django REST Framework, Azure, GCP, Terraform, Jenkins, Kubernetes.

## Credentials

MSc Cyber Security (Distinction, University of the West of England) · CompTIA Security+ · TryHackMe SAL1 · Microsoft SC-200 (in progress)

## Stack

**SIEM and detection:** Splunk (SPL) · Wazuh · Elasticsearch · Sigma · Sysmon (Windows and Linux) · Suricata · auditd<br>
**Analysis and investigation:** Wireshark / tshark · Nmap · MITRE ATT&CK · IOC extraction<br>
**Vulnerability and compliance:** OpenVAS / Greenbone · Trivy · Lynis · Cyber Essentials · CIS Controls v8 · NIST CSF 2.0 · ISO 27001<br>
**Attack simulation (lab only):** Kali Linux · Hydra · Metasploitable<br>
**Identity and IT:** Active Directory · Microsoft 365 · ServiceNow · Jira Service Management<br>
**Engineering:** Python · pytest · Hypothesis · mypy · ruff · GitHub Actions · SQL · Django · Docker · Kubernetes · Terraform · Azure · Google Cloud

[muhammadsuhaib.com](https://muhammadsuhaib.com) · [LinkedIn](https://www.linkedin.com/in/muhsuhaib) · suhaibkhan916@gmail.com
