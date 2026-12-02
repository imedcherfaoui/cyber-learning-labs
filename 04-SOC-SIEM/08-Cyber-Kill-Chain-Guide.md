# The Cyber Kill Chain: Attack Stages & Where Defenders Spot Them

## 1. What is the Cyber Kill Chain?
Developed by Lockheed Martin, the **Cyber Kill Chain** breaks a cyberattack down into **7 sequential phases**—from early research ("Megatron" scoping out a target) all the way to achieving the attacker's final goal.

Why does a SOC analyst care? Because you don't need to stop an attacker at *every* step—you only need to **detect and break the chain** at one stage to stop the breach from progressing.

---

## 2. The 7 Stages in Plain English

### Stage 1: Reconnaissance (Research & Planning)
Before launching an attack, the adversary gathers information about the target—infrastructure, employees, exposed services, or public records. Good recon makes attacks targeted and believable; sloppy recon leads to noisy, obvious mistakes.

* **Passive Reconnaissance:** Gathering public info **without** touching the target directly (WHOIS lookups, public breach data, social media/search engines, public records).
* **Active Reconnaissance:** Interacting **directly** with the target (port scanning, banner grabbing, probing services, social engineering).
* **Email Harvesting & Recon Tools:** Collecting contact details or subdomains/IPs from public sources (for example, `theHarvester`, `Hunter.io`, or browsing categories via the OSINT Framework).

### Stage 2: Weaponization (Building the Payload)
The attacker turns reconnaissance findings into an actionable attack package—combining **malware** (software designed to disrupt, damage, or gain unauthorized access), **exploits** (code that abuses a flaw/vulnerability), and a **payload** (the malicious code executed on the target).

Attackers may write custom code (common for sophisticated groups/APTs), buy off-the-shelf malware/payloads on dark web markets, or use automated builders. Common weaponization actions include:
* Embedding malicious macros / VBA scripts in Office documents.
* Preparing malicious files/worms on USB drives.
* Setting up **Command and Control (C2)** infrastructure or backdoors.
* Crafting believable phishing templates or rogue OAuth consent apps.

### Stage 3: Delivery (Sending the Payload to the Target)
Delivery is how the weaponized payload actually reaches the victim or target environment:
* **Phishing / Spearphishing Emails:** Sending malicious links or attachments to broad users or specific individuals.
* **USB Drops:** Leaving infected USB drives in public areas or mailing branded USBs disguised as gifts/customer items.
* **Watering Hole Attacks:** Compromising a site the target group regularly visits so visitors get redirected or tricked into a drive-by download (such as a fake browser extension prompt).

### Stage 4: Exploitation (Triggering the Code)
Exploitation happens when the payload executes on the target by taking advantage of a flaw—such as a user running a malicious macro, an attacker abusing a known **CVE** (unpatched vulnerability), or hitting a **zero-day** (a previously unknown flaw with no patch yet, making early detection harder).

* **What to watch for as an analyst:** Unexpected child processes (like Office spawning a shell/script), new services or registry edits, and suspicious command-line arguments.

### Stage 5: Installation (Establishing Persistence)
Once inside, an attacker doesn't want to lose access if a connection drops, a session is killed, or a patch is applied later—so they set up **persistence** (a way back in):
* **Web Shells:** Malicious scripts (`.php`, `.asp`, `.aspx`, `.jsp`) placed on a web server to maintain remote command access.
* **Backdoors / Interactive Shells:** Tools or payloads (like Meterpreter) giving ongoing remote control.
* **Windows Services (`T1543.003`):** Creating or modifying services—sometimes using `sc.exe` or registry edits and naming them like legitimate system/vendor services to blend in.
* **Run Keys & Startup Folders:** Adding entries to Registry `Run` keys or user/system Startup folders so malware runs automatically at logon.

### Stage 6: Command & Control — C2 (Remote Steering)
With persistence in place, the compromised host opens a **C2 (or C&C)** channel to an attacker-controlled server (or another compromised host acting as a relay). Often the malware **beacons**—checking in at regular intervals for instructions or to send data.

* **Why old channels faded:** Traditional IRC C2 is easily spotted by modern security tools.
* **Common modern C2 channels:**
  * **HTTP / HTTPS (ports 80 / 443):** Blends malicious traffic into normal web browsing to slip past basic perimeter rules.
  * **DNS Tunneling:** Encoding commands or data inside DNS queries/responses to an attacker-controlled DNS server.

### Stage 7: Actions on Objectives (Achieving the Goal)
This is the payoff stage where the attacker executes their real mission with hands-on access:
* Harvesting credentials and escalating privileges (e.g., reaching admin/domain-level access via misconfigurations or flaws).
* Conducting internal reconnaissance and moving laterally across internal systems.
* Staging and **exfiltrating** sensitive data.
* Sabotage/ransomware impact—such as deleting backups/Volume Shadow Copies or overwriting/corrupting data.

---

## 3. Quick Cheat Sheet: Kill Chain at a Glance
| Phase | What the Attacker Does | Example Artifact / Clues |
| :--- | :--- | :--- |
| **1. Reconnaissance** | Researches target & gathers info | WHOIS/OSINT lookups, port scans, harvested emails |
| **2. Weaponization** | Prepares exploit + payload/malware | Macro doc, backdoor, C2 setup, phishing lure |
| **3. Delivery** | Transmits payload to target | Phishing email/link/attachment, USB drop, watering hole |
| **4. Exploitation** | Executes code via flaw or macro | Malicious macro run, CVE/zero-day hit, odd child process |
| **5. Installation** | Sets up persistence/backdoor | Web shell, new/modified Windows service, Run key/Startup |
| **6. Command & Control** | Opens remote control / beaconing | HTTP/HTTPS or DNS tunneling C2 traffic |
| **7. Actions on Objectives** | Steals data, pivots, or disrupts | Credential theft, lateral movement, exfil, shadow-copy deletion |