# Automated SOC Alert Enrichment & Triage SOAR Pipeline

**Repository:** `automated-soc-soar-triage`  
**Stack:** n8n (Docker) • Python • AbuseIPDB v2 API • NIST NVD CVE v2 API • Discord Webhooks • MITRE ATT&CK

---

## Executive Overview
An automated Security Orchestration, Automation, and Response (**SOAR**) pipeline engineered to eliminate Tier 1 SOC alert fatigue and accelerate vulnerability triage. The workflow ingests simulated multi-stage SIEM/EDR JSON webhooks via Python, runs parallel threat-intelligence enrichment against the **AbuseIPDB v2 REST API** and **NIST National Vulnerability Database (NVD) CVE v2 API**, filters out benign network noise, and dispatches structured, MITRE ATT&CK-mapped escalation and patch tickets to a dedicated SOC triage channel.

---

## Parallel SOAR Architecture
```text
[ Python Live Intrusion & Telemetry Simulator ]
                     │  HTTP POST (JSON: Alert Type, Host, Source IP, CVE ID, MITRE ID)
                     ▼
[ n8n Webhook Trigger (/webhook/siem-alert) ]
         │                                       │
         ▼ (Branch 1: Threat Intel)              ▼ (Branch 2: Vulnerability Intel)
[ AbuseIPDB v2 API Lookup ]             [ NIST NVD CVE v2 API Lookup ]
         │                                       │
         ▼                                       ▼
[ Confidence Gate (>= 50%) ]            [ CVSS v3.1 Severity Enrichment ]
   ├── True  ──> [ Discord SOC BOT ] ◄───────────┘
   └── False ──> [ Quietly Suppressed (False Positive) ]
```

---

## Validation & Operational Metrics
* **76 Continuous Live Telemetry Events Processed:** Simulated a multi-stage intrusion targeting a Linux server (`KALI-SEC-SRV01.corp.local`) and Active Directory Domain Controller (`DC01.corp.local`), covering SSH brute-force attacks (`T1110`), SYN port scans (`T1046`), privilege escalation (`T1548.003`), reverse shells (`T1059.004`), Cobalt Strike C2 beaconing (`T1071.001`), and benign DNS/NTP traffic.
* **Automated False-Positive Noise Reduction:** Escalated 100% of verified high-confidence malicious indicators (`100%` AbuseIPDB confidence score) while automatically suppressing benign infrastructure traffic (`8.8.8.8`, `1.1.1.1`) without manual analyst intervention.
* **Real-Time CVE & Patch Enrichment:** Queried NIST NVD dynamically for detected vulnerabilities (`CVE-2021-34527`, `CVE-2024-21413`, `CVE-2020-1472`), appending CVSS v3.1 severity scores and remediation guidance directly to SOC escalation cards.

---

## Repository Structure
```text
automated-soc-soar-triage/
├── README.md
├── workflows/
│   └── automated-soc-soar-playbook.json
├── scripts/
│   └── simulate_live_intrusion.py
└── screenshots/
    ├── 01-soar-parallel-workflow.png
    ├── 02-n8n-executions-76-runs.png
    └── 03-discord-soc-bot-alerts.png
```

---

## Engineering Challenges & Lessons Learned
* **API Rate-Limit Pacing:** Tuned the Python telemetry generator (`6-second` interval) to respect public NIST NVD unauthenticated rate limits (`5 requests / 30 seconds`) and Discord webhook burst thresholds, achieving zero `HTTP 429` drops across 76 consecutive runs.
* **Container Resource & Storage Optimization:** Diagnosed root partition constraints and OpenSearch memory overhead on a Kali Linux VM, migrating the orchestration engine to a lightweight containerized **n8n** deployment (`<500 MB` footprint) with persistent SQLite volume mounting.
* **Secret Hygiene & Webhook Security:** Separated production (`/webhook/siem-alert`) and test endpoints, sanitized credentials out of exported JSON playbooks, and rotated API tokens post-validation.



All in all, it was a cool project to run using the n8n Docker container through Kali Linux on my virtual machine.
