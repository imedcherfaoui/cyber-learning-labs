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