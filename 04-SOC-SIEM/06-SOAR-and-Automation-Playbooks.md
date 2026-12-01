# Security Orchestration, Automation & Response (SOAR) Guide

## 1. What is SOAR & Why SOCs Use It
**Security Orchestration, Automation, and Response (SOAR)** unifies disparate security tools (SIEM, EDR, Firewalls, Threat Intelligence, IAM, Email Gateways) into a single operational interface with built-in ticketing and case management. Instead of manually pivoting across five browser tabs for every alert, analysts investigate, document, and execute containment from one central console.

![What is SOAR](../assets/what-is-soar.png)

### The Three Core Capabilities of SOAR

#### 1) Orchestration
Coordinates multiple vendor tools together inside a unified interface using structured workflows called **Playbooks**—predefined conditional steps (`if/else` logic) that govern how an investigation proceeds.
* **Example (VPN Brute Force Orchestration):**
  1. Receive alert from SIEM.
  2. Query SIEM for user's historical login IPs.
  3. Check Threat Intelligence (TI) platforms for source IP reputation.
  4. Query SIEM for any successful logins following the brute-force attempts.
  5. Escalate to containment actions (or close early if the IP is benign/expected and attempts were minimal).

#### 2) Automation
Executes repetitive playbook steps automatically without manual clicks, accelerating triage and reducing analyst alert fatigue.
* **Example (Automated VPN Brute Force Flow):**
  1. SOAR ingests the SIEM alert automatically.
  2. Queries historical login baselines and TI reputation in the background.
  3. If the IP is confirmed malicious and login succeeded, automatically disables the account in IAM.
  4. Opens a pre-populated incident ticket with all gathered context for analyst review.

#### 3) Response
Enables single-console or automated remediation across integrated tools—such as blocking an IP on the perimeter firewall, disabling a compromised user in IAM, isolating a host in EDR, and logging the ticket.

![Before and After SOAR in the SOC](../assets/before-after-soar.png)

---

## 2. Building Operational SOAR Playbooks
SOAR playbooks use conditional branching (`if this happens, do X; else, do Y`) to handle high-volume, recurring workflows while keeping human analysts in the loop for critical decisions and approvals.

### Phishing Triage & Remediation Playbook
Phishing investigations typically require repetitive checks on headers, URLs, and attachments. A SOAR phishing playbook automates initial enrichment and routing:
* Receives the suspicious email alert and automatically creates an incident ticket.
* Checks whether the email contains URLs or attachments (if neither is present, notifies the user/closes accordingly).
* Automatically detonate/scans attachments and queries URLs against Threat Intelligence feeds.
* Routes confirmed malicious emails for automated remediation (quarantining messages, blocking sender/URLs) while flagging edge cases for human analyst verification.

![SOAR Phishing Workflow Flowchart](../assets/Flowchart-process-automating-phishing-workflow-SOAR.png)

### CVE Vulnerability & Patching Playbook
Tracking newly disclosed **CVEs (Common Vulnerabilities and Exposures)** manually creates patching backlogs and leaves systems exposed. A SOAR vulnerability playbook streamlines triage:
* Ingests new CVE advisories and checks asset/vulnerability scanners to verify if affected software exists in the environment.
* Evaluates risk severity/thresholds and creates a structured patching ticket.
* Coordinates patch testing in staging before deployment to production, involving human analysts/engineers at key approval checkpoints.

![SOAR CVE Patching Workflow Flowchart](../assets/Flowchart-process-automating-CVE-patching-workflow-SOAR.png)

---

## 3. Block 3.1 Quick Summary: Core SOC Solutions
| Tool | Primary Role in the SOC | Key Analyst Workflow |
| :--- | :--- | :--- |
| **EDR** | Deep host visibility, process trees, behavioral detection, and endpoint containment | Inspect parent/child processes, command lines, and isolate compromised hosts |
| **SIEM (Splunk / ELK)** | Centralized log ingestion, parsing/normalization, correlation, and search | Query logs (SPL / KQL), correlate events across sources, build dashboards |
| **SOAR** | Cross-tool orchestration, playbook automation, case management, and unified response | Review enriched tickets, approve high-impact containment, build/tune playbooks |