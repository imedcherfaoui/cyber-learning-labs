# The Pyramid of Pain: Detection Strategy & Adversary Cost

## 1. What the Pyramid of Pain Actually Means
Created by David Bianco, the **Pyramid of Pain** ranks Indicators of Compromise (IoCs) and behaviors from bottom to top based on **how much pain (time, effort, and cost) it causes an attacker when you detect and block them**.

![The Pyramid of Pain](../assets/pyramid-of-pain.png)

* **Bottom tiers (Hashes, IPs, Domains):** Easy to detect with blocklists, **but cheap/easy for attackers to rotate** (e.g., changing one byte in a file, spinning up a new IP, or using Fast Flux/URL shorteners).
* **Middle tiers (Host & Network Artifacts):** Harder for attackers to evade without changing how their malware behaves or communicates on the wire.
* **Top tiers (Tools & TTPs):** Highest impact for defenders. Forcing an attacker to abandon a tool or change their **Tactics, Techniques, and Procedures (TTPs)** slows them down dramatically or makes them move on to an easier target.

---

## 2. Tier-by-Tier Breakdown (Bottom to Top)

### Tier 1: Hash Values — *Trivial*
A **hash** is a fixed-length output produced by a one-way hashing algorithm (such as **MD5**, **SHA-1**, or **SHA-256**) that uniquely fingerprints data.
* **Defender use:** Look up file hashes on platforms like **VirusTotal** or **MetaDefender Cloud (OPSWAT)** to spot known malware files.
* **Why it's "Trivial" for attackers:** Changing even a single bit—or appending trailing data—completely changes the hash while leaving the payload working. For example, appending text to a file in PowerShell (`"AppendTheHash" >> file.msi`) changes its `Get-FileHash` output immediately.

![Hash Lookup on VirusTotal](../assets/hashvalues-virustotal.png)

![Hash Lookup on MetaDefender Cloud](../assets/hashvalues-MetaDefender.png)

### Tier 2: IP Addresses — *Easy*
Attackers use IP addresses for C2 servers, infrastructure, or scanning.
* **Defender use:** Block malicious IPs at perimeter firewalls or correlate them in SIEM/firewall logs.
* **Why it's "Easy" for attackers to bypass:** Attackers routinely swap IPs or use **Fast Flux**—rapidly rotating multiple IP addresses behind a domain (often using compromised hosts as proxies) to evade IP blocks and takedowns.

### Tier 3: Domain Names — *Simple*
Attackers register domains for phishing, malware delivery, or C2 infrastructure.
* **Watch-outs in logs (proxy / web / DNS):**
  * **Typosquatting & Punycode / IDN homographs:** Domains mimicking brands using Unicode lookalikes (e.g., `adıdas.de` / `xn--addas-o4a.de`), which convert Unicode characters into ASCII Punycode (`xn--`).
  * **URL shorteners:** Services like `bit.ly`, `tinyurl.com`, `ow.ly`, `t.co`/etc. mask final destinations (appending `+` on some shorteners can preview redirection info, though never visit untrusted links directly).
  * **Sandbox network telemetry:** Tools like **ANY.RUN** show **HTTP Requests**, **Connections**, and **DNS Requests** (including connectivity checks malware uses to see if it's running in a sandbox).

![URL Shortener Redirection Preview Example](../assets/example-tinyurl-redirection-content.png)

![ANY.RUN HTTP Requests Tab](../assets/anyrun-http-requests.png)

![ANY.RUN Connections Tab](../assets/anyrun-connections.png)

![ANY.RUN DNS Requests Tab](../assets/anyrun-dns-requests.png)

### Tier 4: Host Artifacts — *Annoying*
**Host artifacts** are traces left *on an endpoint* when an attack runs:
* Unusual **parent-child process chains** (e.g., `WINWORD.EXE` spawning a script/shell).
* **Registry modifications** (e.g., persistence keys).
* **Files created, modified, or dropped** on disk during staging or execution.
* **Why it's "Annoying":** Attackers can't just swap an IP—they have to alter how their execution chain, file drops, or persistence behave on the host.

![Suspicious Process Execution from Word](../assets/word-suspicious-process-exec.png)

![Suspicious Host Events](../assets/suspicious-events.png)

![Files Modified or Dropped by Malicious Actor](../assets/files-by-malicious-actor.png)

### Tier 5: Network Artifacts — *Annoying*
**Network artifacts** are observable patterns *in network traffic* (captured in PCAPs or flagged by an IDS like Snort):
* Abnormal **HTTP `POST` requests** or URI patterns.
* Unusual or out-of-profile **`User-Agent`** strings (such as known malware/Emotet `User-Agent` patterns).
* **TShark example:** Inspecting HTTP hosts and `User-Agent` headers in a PCAP:
  ```bash
  tshark -Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap
  ```
  *(Note: standard TShark syntax uses a single dash `-Y`, not `--Y`.)*

![Suspicious HTTP POST Requests](../assets/suspicious-http-post-reqs.png)

![TShark Command Example](../assets/tshark-command-example.png)

### Tier 6: Tools — *Challenging*
**Tools** are the specific utilities, builders, maldocs, backdoors, loaders, or credential-dumping/cracking tools attackers rely on.
* **Defender weapons:** Detection rules (SIEM/EDR/YARA/AV), threat feeds/samples (e.g., **MalwareBazaar**, **MalShare**, **SOC Prime**), and **fuzzy hashing** (**ssdeep**), which measures partial similarity between modified files rather than requiring an exact byte-for-byte hash match.
* **Why it's "Challenging":** If you detect and block their tooling reliably, they must build, buy, or learn a different tool.

![SSDeep Fuzzy Hash Example on VirusTotal](../assets/SSDeep-example-VirusTotal.png)

### Tier 7: TTPs (Tactics, Techniques & Procedures) — *Tough*
**TTPs**—mapped cleanly in the **MITRE ATT&CK** framework—represent *how* an adversary plans and executes an intrusion from initial access to persistence, privilege escalation, lateral movement, and exfiltration (for example, detecting **Pass-the-Hash** lateral movement through Windows authentication logs).
* **Why it's the Apex:** Detecting behavior/TTPs forces attackers to overhaul their tradecraft and operational methods—often making another target much easier than fighting through your detections.

---

## 3. Quick Cheat Sheet: Matching Concepts to the Pyramid
| Concept | Pyramid Tier | One-Line Memory Hook |
| :--- | :--- | :--- |
| **Hash Values** | Hash Values (Trivial) | Exact file fingerprint; changes with 1 bit |
| **IP Addresses** | IP Addresses (Easy) | Attacker host/C2 address; easy to rotate or Fast Flux |
| **Domain Names** | Domain Names (Simple) | Registered name; watch for typosquatting, Punycode, shorteners |
| **Host Artifacts** | Host Artifacts (Annoying) | Footprints on the machine (processes, files, registry) |
| **Network Artifacts** | Network Artifacts (Annoying) | Footprints on the wire (URIs, `User-Agent`, C2 traffic patterns) |
| **Tools** | Tools (Challenging) | Software/payloads/utilities used; spot via rules, YARA, `ssdeep` |
| **TTPs** | TTPs (Tough) | Adversary behavior & attack lifecycle (MITRE ATT&CK) |