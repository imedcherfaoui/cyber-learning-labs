# The Unified Kill Chain (UKC): End-to-End Attack Lifecycle Guide

## 1. Threat Modelling & Why the UKC Exists

### What is Threat Modelling?
**Threat modelling** is a structured process used to identify risks across an organization's IT assets (software and hardware) and put defenses in place before an attack happens. In practice, it comes down to four steps:
1. **Identify critical assets:** Determine which systems and applications need protection and what business function or sensitive data (e.g., payment details, addresses) they hold.
2. **Assess vulnerabilities:** Evaluate weaknesses in those systems and how attackers could realistically exploit them.
3. **Create an action plan:** Prioritize and implement fixes to secure the exposed assets.
4. **Enforce preventative policies:** Put ongoing controls in place so flaws don't reappear—such as adopting a Secure Software Development Life Cycle (SDLC) or running phishing awareness training.

*(Common threat-modelling and scoring frameworks include **STRIDE**, **DREAD**, and **CVSS**.)*

### Why the Unified Kill Chain (UKC) Improves on Older Models
Published by Paul Pols in 2017 (and updated in 2022), the **Unified Kill Chain** complements the Lockheed Martin Cyber Kill Chain and **MITRE ATT&CK** by mapping **18 detailed attack phases** organized around three core adversary goals: **In**, **Through**, and **Out**.

![Unified Kill Chain Overview](../assets/unified-kill-chain.png)

| Advantage of the UKC | How Older / Traditional Frameworks Compare |
| :--- | :--- |
| **Modern scope (2017 / 2022)** | Older frameworks (like early models from 2013 or traditional perimeter kill chains) reflect a simpler threat landscape. |
| **18 granular phases** | Traditional kill chains rely on only a small handful of broad stages. |
| **Full lifecycle + motive** | Covers reconnaissance, initial compromise, internal post-exploitation, and the attacker's strategic motivation. |
| **Non-linear / looping reality** | Models how real attackers loop back and forth—for instance, exploiting one machine and running fresh reconnaissance to pivot deeper. |

---

## 2. Goal 1: IN (Initial Foothold)
The **In** goal covers everything an adversary does to investigate a target, gain initial access, establish persistence, evade defenses, and set up remote control.

![UKC Goal: In - Initial Foothold](../assets/In-diagram.png)

1. **Reconnaissance (`TA0043`):** Gathering intelligence passively (OSINT, public records) or actively (scanning) to map exposed services, employee contacts for phishing, potential credentials, and network topology for later pivoting.
2. **Weaponization (`TA0001`):** Preparing attack infrastructure and payloads—such as setting up C2 servers, reverse-shell listeners, or payload delivery servers.
3. **Social Engineering (`TA0001`):** Manipulating people into helping the attack—getting users to open malicious attachments, enter credentials on spoofed login pages, or fall for phone/in-person impersonation (e.g., fake IT password resets or fake utility engineers).
4. **Exploitation (`TA0002`):** Abusing software or application vulnerabilities to achieve code execution—such as uploading/running a web reverse shell, tampering with an automated script, or exploiting a web app flaw.
5. **Persistence (`TA0003`):** Maintaining long-term access after initial entry—creating rogue services, enrolling the host into a C2 server, or planting triggers/backdoors (e.g., firing a reverse shell when an admin logs in).
6. **Defence Evasion (`TA0005`):** Bypassing or blinding security controls—Web Application Firewalls (WAFs), network firewalls, antivirus/EDR, and Intrusion Detection Systems (IDS). Studying evasion reveals gaps defenders must harden.
7. **Command & Control (`TA0011`):** Linking the compromised host back to the C2 infrastructure built during weaponization so the attacker can issue commands, steal data/credentials, and use the machine as a launchpad.
8. **Pivoting (`TA0008`):** Using an exposed compromised system (like a public-facing web server) as a bridge to reach internal systems that are not directly accessible from the internet.

---

## 3. Goal 2: THROUGH (Network Propagation)
Once inside, if the primary target isn't immediately reachable, the **Through** goal describes how the adversary expands their access, elevates privileges, and moves across the internal network.

![UKC Goal: Through - Network Propagation](../assets/Through-diagram.png)

9. **Pivoting (`TA0008`):** Turning the compromised host into an internal staging site and traffic tunnel between the attacker's C2 and the victim's internal network to distribute additional payloads.
10. **Discovery (`TA0007`):** Mapping the internal environment—enumerating active user accounts, permissions, installed software, browser history, files/directories, network shares, and system configurations.
11. **Privilege Escalation (`TA0004`):** Exploiting local vulnerabilities or misconfigurations to jump from a standard user to **SYSTEM / root**, **Local Administrator**, or a specialized high-privilege account.
12. **Execution (`TA0002`):** Deploying and running additional malicious tooling from the pivot host—such as remote trojans, C2 scripts, malicious links, or scheduled tasks to sustain access.
13. **Credential Access (`TA0006`):** Harvesting usernames and passwords via keylogging or credential dumping so the attacker can blend in using legitimate accounts rather than noisy exploits.
14. **Lateral Movement (`TA0008`):** Using stolen credentials and elevated privileges to stealthily jump from system to system toward high-value assets.

---

## 4. Goal 3: OUT (Action on Objectives)
The **Out** goal represents the endgame—where the adversary holds access to critical assets and compromises **Confidentiality, Integrity, or Availability (the CIA triad)** to fulfill their mission.

![UKC Goal: Out - Action on Objectives](../assets/Out-diagram.jpg)

15. **Collection (`TA0009`):** Gathering target data of value from file drives, browsers, email, audio, or video—directly impacting **confidentiality** ahead of theft.
16. **Exfiltration (`TA0010`):** Packaging data (often with compression and encryption to evade detection) and stealing it out of the network over the established C2 channel or tunnel.
17. **Impact (`TA0040`):** Compromising **integrity** and **availability** to disrupt operations—revoking account access, wiping disks, deploying ransomware encryption, defacing sites, or launching Denial-of-Service (DoS) attacks.
18. **Objectives:** Realizing the attacker's strategic motive—such as extorting ransom payments via encryption, leaking confidential data to damage reputation, or achieving espionage/sabotage goals.

---

## 5. Quick Cheat Sheet: UKC at a Glance
| Overarching Goal | Core Objective | Key Phases Included |
| :--- | :--- | :--- |
| **1. IN (Initial Foothold)** | Break in, stay hidden, establish remote control & bridge inward | Recon, Weaponization, Social Engineering, Exploitation, Persistence, Defence Evasion, C2, Pivoting |
| **2. THROUGH (Network Propagation)** | Expand visibility, gain admin power, spread across internal hosts | Pivoting, Discovery, Privilege Escalation, Execution, Credential Access, Lateral Movement |
| **3. OUT (Action on Objectives)** | Collect/steal data or disrupt systems to achieve final motive | Collection, Exfiltration, Impact, Strategic Objectives |