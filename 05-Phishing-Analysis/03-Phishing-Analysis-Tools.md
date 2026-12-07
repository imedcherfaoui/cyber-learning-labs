# Phishing Analysis Tools & Investigation Workflow

## 1. Core Artifacts to Collect First
Before jumping into tools, gather baseline **header** and **body** artifacts so you know what to investigate and can pivot cleanly on indicators:

* **Header Artifacts**
  * **Sender email address:** Where the message claims to originate from.
  * **Sender IP address:** Source IP and what a reverse/reputation lookup reveals.
  * **Email subject line:** Urgency, lures, or calls to action.
  * **Recipient email address:** Intended target (`To`, `CC`, `BCC`).
  * **Reply-To email address:** Where replies actually go (often differs from `From`).
  * **Date and time:** When the message was sent/transmitted.
* **Body Artifacts**
  * **URLs and hyperlinks:** Every link (visible and hidden/HTML), expanding shorteners or inspecting destinations safely.
  * **Attachment name(s):** Filenames and extensions (watch for double extensions, archives, scripts, or unexpected formats).
  * **Attachment hash:** Cryptographic hash (such as SHA-256) generated in a safe environment for threat intelligence lookups.

---

## 2. Email Header & Reputation / URL Tools

| Tool | Link | Primary Use in Phishing Triage |
| :--- | :--- | :--- |
| **Google Admin Toolbox Messageheader** | https://toolbox.googleapps.com/apps/messageheader/analyzeheader | Paste full raw headers to extract sender IP, hop/routing path, and header/config details. |
| **Message Header Analyzer (MHA)** | https://mha.azurewebsites.net/ | Parse and inspect email headers, routing hops, and key header fields cleanly. |
| **IPinfo** | https://ipinfo.io/ | Check IP geolocation, ASN/organization, and context around a source/infrastructure IP. |
| **URLScan.io** | https://urlscan.io/ | Safely inspect a URL via simulated browsing, recorded activity, screenshots, and page behavior without visiting it directly in your browser. |
| **Cisco Talos Reputation Center** | https://talosintelligence.com/reputation_center/ | Check reputation and classification for IPs, domains, networks, and file hashes. |

![Messageheader Mail Header Analysis](../assets/Messageheader-Mail-Header-Analysis.png)

![MHA Mail Header Analysis](../assets/MHA-Mail-Header-Analysis.png)

![IPinfo Reputation Analysis](../assets/IPinfo-Reputation-Analysis.png)

![URLScan Reputation Analysis](../assets/URLScan-Reputation-Analysis.png)

![Talos Reputation Analysis](../assets/Talos-Reputation-Analysis.png)

---

## 3. Body Link Extraction & Attachment Intelligence
* **Safe Link Inspection:** Copy link addresses rather than clicking blindly, or parse raw email/HTML content using a [URL Extractor](https://www.convertcsv.com/url-extractor.htm) or [CyberChef (Extract URLs)](https://gchq.github.io/CyberChef/#recipe=Extract_URLs(false,false,false)) so hidden/obfuscated links are not missed.
* **Safe Attachment Handling & Hashing:** Never open or download suspicious attachments directly on a personal/production host. In a controlled lab/sandbox environment, compute a hash (for example with `sha256sum`):

```bash
sha256sum shady_attachment.pdf
# 025ba9ce4a2118a9ca7b115c8869ff73bc16bad3732ba359cef1e60ad8f961f9  shady_attachment.pdf
```

* **Reputation & Multi-Vendor Lookups:** Check hashes, URLs, domains, and IPs against [Cisco Talos Reputation Center](https://talosintelligence.com/reputation_center/) and [VirusTotal](https://www.virustotal.com/gui/) to see vendor detections and threat classifications.

---

## 4. Malware Sandboxes (Dynamic & Interactive Behavior)
Sandboxes execute suspicious files or URLs in isolated environments so you can observe real behavior—processes spawned, network connections/DNS/HTTP requests, system changes, and IOCs—without risking your own machine:

* **[ANY.RUN](https://app.any.run/):** Interactive sandbox where analysts can interact with the environment in real time (moving the cursor, clicking, opening files) to encourage evasive malware to reveal its behavior, monitor live processes and network activity, and review IOCs.
* **[Hybrid Analysis](https://hybrid-analysis.com/):** Free malware analysis sandbox providing behavior reports, system changes, network activity, and IOCs.
* **[JOESandbox](https://www.joesandbox.com/):** Combines static and dynamic analysis to generate detailed threat classifications, behaviors, and IOC reports.

![ANY.RUN Sandbox](../assets/Any-Run.png)

![Hybrid Analysis Sandbox](../assets/Hybrid-Analysis.png)

![JOESandbox](../assets/JOESandbox.png)

### Supplemental Notes: Hands-On ANY.RUN Walkthrough ([Rajneesh Gupta Video](http://www.youtube.com/watch?v=xaIzf6kXHTI))
* **Why Sandboxes Matter Beyond Hashes:** Signature/hash detection matches known fingerprints, but modern/polymorphic malware can alter its code/fingerprint across samples, and sandbox-aware samples may stay quiet unless they see realistic user/environment activity [00:00:05], [00:01:32]. Interactive sandboxes like ANY.RUN let you interact during execution to surface real process and network behavior [00:01:48].
* **Process vs. Network Clues:** When analyzing samples (such as archive-extracted binaries, info-stealers, dropped executables, scheduled tasks, or browser credential access), benign-looking network traffic (like legitimate cloud/Microsoft endpoints or benign destination IPs) can appear alongside clearly malicious child processes or execution chains—so inspect process trees, execution actions, and IOCs together rather than relying on one signal alone [00:03:45], [00:05:18], [00:06:18], [00:07:20].
* **Pro Mode, Threat Intel, Public Submissions, Suricata & MITRE ATT&CK:** ANY.RUN's Pro mode adds customization options (such as start location/directory, command line, extended duration, and network routing/proxy options), while Threat Intelligence lookups, public submissions, Suricata IDS rules, and MITRE ATT&CK tactic/technique mapping help connect observed behavior to detections and incident reporting [00:07:42], [00:09:26], [00:12:08], [00:13:20], [00:14:05].

---

## 5. Centralized Triage with PhishTool
[PhishTool](https://www.phishtool.com/) centralizes email artifacts, metadata, OSINT/threat intelligence, and SOC case workflows in one interface:

* **Identifying Artifacts:** Upload an email to inspect the rendered HTML view alongside raw HTML and full message source[cite: 1].
* **Further Analysis & VirusTotal Integration:** Navigate top tabs to review authentication results, transmission paths, embedded URLs, attachments, and integrated VirusTotal intelligence without switching tools[cite: 1].
* **Resolving the Case:** Flag malicious verdicts and key IOCs (sender addresses, originating IP, embedded URLs), document investigation notes, and resolve the ticket following SOC workflow standards[cite: 1].

![PhishTool Identifying Artifacts](../assets/PhishTool-Identifying-Artifacts.png)

![PhishTool Further Analysis](../assets/PhishTool-Further-Analysis.svg)

![PhishTool VirusTotal Integration](../assets/PhishTool-VirusTotal.png)

![PhishTool Resolving Case](../assets/PhishTool-Resolving-Case.png)