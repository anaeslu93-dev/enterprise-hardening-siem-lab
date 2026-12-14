# Enterprise Infrastructure Hardening, SIEM/HIDS Monitoring & Vulnerability Assessment

End-to-end defensive security and auditing lab simulating a hardened hybrid corporate environment (Linux & Windows Server), centralized monitoring (Wazuh SIEM/HIDS & Suricata IDS/IPS), automated hardening/analysis scripts (Bash & Python), and pre/post-hardening vulnerability assessments (OpenVAS & Kali Linux).

## Repository Structure
- `docs/architecture/` – Network topology, host specifications, and security controls mapping.
- `docs/audit-reports/` – Pre-hardening and post-hardening vulnerability reports and remediation plans.
- `scripts/linux/` – CIS-aligned hardening and verification Bash scripts for Ubuntu Server.
- `scripts/windows/` – PowerShell hardening and audit baseline scripts for Windows Server.
- `scripts/python/` – Automation scripts for vulnerability report parsing and alert analysis.
- `configs/wazuh/` – Custom detection rules and agent/SIEM configuration templates.
- `configs/suricata/` – Custom IDS/IPS rules and network monitoring templates.