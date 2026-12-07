# Phishing Analysis Tools & Investigation Workflow

## 1. Core Artifacts to Collect
Before jumping to conclusions, collect key indicators from both the **email header** and **email body** to guide reputation lookups, threat intelligence, and sandbox checks:

* **Header Artifacts**
  * **Sender email address:** Where the message claims to originate from.
  * **Sender IP address:** Source IP and what a reverse/reputation lookup reveals.
  * **Email subject line:** Urgency, fear, curiosity, or calls to action.
  * **Recipient email address:** Intended recipients (`To` / `CC` / `BCC`).
  * **Reply-To email address:** Where replies are actually routed if different from the sender.
  * **Date and time:** When the email was sent or relayed.
* **Body Artifacts**
  * **URLs and hyperlinks:** All links, including expanded destinations behind shortened/redirecting URLs.
  * **Attachment name(s):** Filenames and extensions (watch for risky or deceptive types).
  * **Attachment hash:** Cryptographic hash (e.g., SHA-256) used for safe threat intelligence lookups.

---

## 2. Header & Reputation Analysis Tools

### Email Header Analyzers
* **Google Admin Toolbox Messageheader:** [https://toolbox.googleapps.com/apps/messageheader/analyzeheader](https://toolbox.googleapps.com/apps/messageheader/analyzeheader) — Paste full headers to inspect source IP, hop/routing path, timestamps, and header details.
* **Message Header Analyzer (MHA):** [https://mha.azurewebsites.net/](https://mha.azurewebsites.net/) — Parses email headers into structured views of routing hops and key header fields.

![Messageheader Mail Header Analysis](../assets/Messageheader-Mail-Header-Analysis.png)

![MHA Mail Header Analysis](../assets/MHA-Mail-Header-Analysis.png)

### IP, Domain & URL Reputation
* **IPinfo:** [https://ipinfo.io/](https://ipinfo.io/) — Look up IP geolocation, ASN/organization, and ownership context.
* **URLScan.io:** [https://urlscan.io/](https://urlscan.io/) — Safely inspects URLs in a simulated browser session, capturing network activity, redirects, and a page screenshot without direct exposure.
* **Cisco Talos IP & Domain Reputation Center:** [https://talosintelligence.com/reputation_center/](https://talosintelligence.com/reputation_center/) — Checks reputation, threat categories, and activity history for IPs, domains, and file hashes.

![IPinfo Reputation Analysis](../assets/IPinfo-Reputation-Analysis.png)

![URLScan Reputation Analysis](../assets/URLScan-Reputation-Analysis.png)

![Talos Reputation Analysis](../assets/Talos-Reputation-Analysis.png)

---

## 3. Body, Link Extraction & Attachment Hashing

### Extracting URLs Safely
* Inspecting links directly or copying link addresses without visiting them immediately.
* **URL Extractor:** [https://www.convertcsv.com/url-extractor.htm](https://www.convertcsv.com/url-extractor.htm) — Parses embedded URLs from pasted/raw email content so hidden or overlooked links are caught.
* **CyberChef (Extract URLs):** [https://gchq.github.io/CyberChef/#recipe=Extract_URLs(false,false,false)](https://gchq.github.io/CyberChef/#recipe=Extract_URLs(false,false,false)) — Extracts URLs cleanly within a broader analysis recipe.

### Safe Attachment Handling & Hashing
* Only download suspicious attachments inside a **controlled lab or sandbox**—never on a production/personal host.
* Generate a **SHA-256** hash in Linux before looking up reputation:

```bash
sha256sum shady_attachment.pdf
# Example: 025ba9ce4a2118a9ca7b115c8869ff73bc16bad3732ba359cef1e60ad8f961f9  shady_attachment.pdf
```

* **VirusTotal:** [https://www.virustotal.com/gui/](https://www.virustotal.com/gui/) — Cross-checks file hashes, uploaded samples, URLs, IPs, and domains across multiple security engines and community context. Also re-check hashes in **Cisco Talos** ([https://talosintelligence.com/reputation_center/](https://talosintelligence.com/reputation_center/)) for reputation classifications.

---

## 4. Malware Sandboxes
Malware sandboxes execute or analyze suspicious files and URLs in isolated environments so you can observe behavior—such as network callbacks, downloaded stages, process activity, and IOCs—without risking local systems:

* **ANY.RUN:** [https://app.any.run/](https://app.any.run/) — Interactive cloud sandbox allowing real-time observation and interaction with processes, network traffic, and system behavior.
* **Hybrid Analysis:** [https://hybrid-analysis.com](https://hybrid-analysis.com) — Sandbox platform providing behavioral insights, network indicators, and threat reports for submitted samples.
* **JOESandbox:** [https://www.joesandbox.com/](https://www.joesandbox.com/) — Performs static and dynamic analysis with detailed behavioral and IOC reporting.

![ANY.RUN Sandbox](../assets/Any-Run.png)

![Hybrid Analysis Sandbox](../assets/Hybrid-Analysis.png)

![JOESandbox Analysis](../assets/JOESandbox.png)

---

## 5. End-to-End Investigation in PhishTool
**PhishTool** ([https://www.phishtool.com/](https://www.phishtool.com/)) centralizes email artifacts, authentication/routing views, URLs, attachments, threat intelligence, and case resolution in one SOC workflow:

* **Artifact & Message Views:** Inspect rendered HTML, raw HTML, and full message source side by side with extracted indicators.
* **Deep Inspection Tabs:** Review email authentication results, transmission hops, links, and attachments in one workspace.
* **VirusTotal Integration:** Check reputation and vendor detections directly inside the investigation flow.
* **Case Resolution:** Flag malicious indicators (sender addresses, originating IP, URLs), record clear analyst notes, and resolve/escalate the case according to SOC procedure.

![PhishTool Identifying Artifacts](../assets/PhishTool-Identifying-Artifacts.png)

![PhishTool Further Analysis](../assets/PhishTool-Further-Analysis.svg)

![PhishTool VirusTotal Integration](../assets/PhishTool-VirusTotal.png)

![PhishTool Resolving Case](../assets/PhishTool-Resolving-Case.png)

---

## 6. Hands-On Practice Notes (Tasks 7–9)
* **Task 7 — Your Account Is on Hold:** Practiced reviewing sandboxed/threat artifacts around credential/account-hold lures and checking indicator behavior.
* **Task 8 — Update Payment Details:** Practiced analyzing payment-update lures and associated indicators safely.
* **Task 9 — Excel Executable:** Practiced analyzing spreadsheet-to-executable behavior and indicators in sandbox/reputation context.