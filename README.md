# Muhammad Suhaib

Software engineer and service desk analyst in Bristol, UK. I build Python and cloud services, support users and systems day to day, and I'm moving towards security operations.

- **Now:** Service Desk Analyst at Opus Apeiro. Freshdesk and Freshservice queues, SLAs, escalation to internal IT teams.
- **2024 to 2026:** IT Support Analyst at BCA UK. 30+ internal IT tickets a day in ServiceNow and Jira Service Management, Active Directory and Microsoft 365 account and access work, hardware and application faults.
- **2020 to 2023:** Software Engineer at Prismware Technologies. Python, Django REST Framework, Azure, GCP, Terraform, Jenkins, Kubernetes, Azure Data Factory.
- **Credentials:** MSc Cyber Security (Distinction, University of the West of England), CompTIA Security+, TryHackMe SAL1. Studying for Microsoft SC-200
- **Research:** [Exploring AES Encryption Implementation Through Quantum Computing Techniques](https://doi.org/10.11648/j.ajcst.20240704.12) (2024)

## Security projects

### Detection and SIEM

| Project | What it shows |
|---|---|
| [wazuh-siem-edr-lab](https://github.com/suhaibkhan916/wazuh-siem-edr-lab) | Wazuh SIEM and EDR in Docker. SSH brute force detected and blocked automatically, plus a custom rule for cron persistence |
| [splunk-rdp-bruteforce-detection](https://github.com/suhaibkhan916/splunk-rdp-bruteforce-detection) | Splunk lab with SPL detections on Windows EventCode 4625/4624 for RDP brute force and lateral movement |
| [sigma-detection-rules](https://github.com/suhaibkhan916/sigma-detection-rules) | ATT&CK-mapped Sigma rules converted to Splunk, Lucene and EQL, tested against a real Elasticsearch |
| [process-tree-hunting](https://github.com/suhaibkhan916/process-tree-hunting) | Sysmon process trees on Linux and Windows. ATT&CK lineage rules against baseline stacking, scored on a captured command-injection attack |
| [sysmon-linux-telemetry](https://github.com/suhaibkhan916/sysmon-linux-telemetry) | Sysmon for Linux in a container. Three configs measured for noise against what they actually detect |
| [network-traffic-analysis](https://github.com/suhaibkhan916/network-traffic-analysis) | Incident pcap walked through with tshark, plus custom Suricata rules validated in Docker |
| [usb-hid-attack-detection-mitre](https://github.com/suhaibkhan916/usb-hid-attack-detection-mitre) | USB HID attack analysis mapped to MITRE ATT&CK, with four detection approaches compared |

### Vulnerability management and controls

| Project | What it shows |
|---|---|
| [vuln-scan-lab](https://github.com/suhaibkhan916/vuln-scan-lab) | OpenVAS scan of Metasploitable 2, ranked triage and remediation tracker. Fixes verified by rescan: 66 findings down to 8 |
| [security-controls-metrics](https://github.com/suhaibkhan916/security-controls-metrics) | Lynis, Trivy and 12 control checks mapped to Cyber Essentials, CIS v8, NIST CSF 2.0 and ISO 27001, with a supplier risk assessment |

### Security tooling in Python

| Project | What it shows |
|---|---|
| [phishing-email-triage](https://github.com/suhaibkhan916/phishing-email-triage) | CLI that triages phishing emails: header checks, IOC extraction, risk score and a Markdown triage note |
| [ioc-toolkit](https://github.com/suhaibkhan916/ioc-toolkit) | Typed library and CLI to defang, refang, validate and extract IOCs. mypy strict, ruff, wheel tested in CI |
| [property-tests](https://github.com/suhaibkhan916/property-tests) | Hypothesis property tests, hand-made mutants and a coverage gate on the IOC toolkit |
| [sre-triage-agent](https://github.com/suhaibkhan916/sre-triage-agent) | Reads auth and app logs and produces a severity-ranked incident report with runbook steps. Deterministic rules, optional LLM summary |
| [security-log-parser](https://github.com/suhaibkhan916/security-log-parser) | CLI that flags SSH brute-force sources in Linux auth.log |

### Research

| Project | What it shows |
|---|---|
| [Hardware-Impact-on-BB84-Security](https://github.com/suhaibkhan916/Hardware-Impact-on-BB84-Security) | BB84 quantum key distribution on noisy quantum hardware, QBER analysis |

## Engineering projects

| Project | What it shows |
|---|---|
| [placement-log](https://github.com/suhaibkhan916/placement-log) | Django logbook with role-based sign-off and an audit trail. MySQL, Memcached, Apache mod_wsgi |
| [sql-reporting](https://github.com/suhaibkhan916/sql-reporting) | Service desk reporting in SQL: window functions, recursive CTEs, query plans and indexes, checked against a Python oracle |
| [suhaib-cv](https://github.com/suhaibkhan916/suhaib-cv) | React and TypeScript CV site behind muhammadsuhaib.com |

I also build websites for small businesses as freelance work (Next.js, Tailwind, Docker). Those repos are private.

## Stack

Python · Django REST Framework · Azure · Google Cloud · Terraform · Jenkins · Docker · Kubernetes · Splunk · SQL · ServiceNow · Active Directory · Microsoft 365 · Git

[muhammadsuhaib.com](https://muhammadsuhaib.com) · [LinkedIn](https://www.linkedin.com/in/muhsuhaib) · suhaibkhan916@gmail.com
