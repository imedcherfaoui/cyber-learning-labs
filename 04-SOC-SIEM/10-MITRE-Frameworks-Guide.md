# MITRE Frameworks: ATT&CK, CAR, D3FEND & Companion Projects

## 1. Why This Room Feels Like an Overview (And How to Use It)
An introductory MITRE room gives you a **map of the ecosystem**, not deep hands-on mastery yet. You won't remember every technique ID or framework detail from a single read—and you shouldn't try to.

As a SOC analyst, you use MITRE in two practical ways:
1. **During investigations & reporting:** Naming the exact behavior you observed (e.g., *Scheduled Task/Job* or *Access Token Manipulation*) so L2 analysts, incident responders, and engineers share the exact same language.
2. **When building or checking detections:** Looking up what logs/telemetry indicate a technique and what mitigations or analytics exist to catch it.

---

## 2. MITRE ATT&CK®: How Attackers Operate

### Tactic vs. Technique vs. Sub-Technique vs. Procedure
To stop mixing these up, anchor each one to a simple question:
* **Tactic (`TAxxxx`) — *Why?*:** The adversary's objective or goal at that point in an attack (for example, *Reconnaissance* or *Credential Access*).
* **Technique (`Txxxx`) — *How?*:** The specific method used to achieve that goal (for example, *Active Scanning*).
* **Sub-Technique (`Txxxx.xxx`) — *How, more specifically?*:** A narrower variation of a technique (for example, *Scanning IP Blocks*, *Vulnerability Scanning*, or *Wordlist Scanning* under *Active Scanning*).
* **Procedure — *What was the exact real-world implementation?*:** How a specific threat group or piece of software carried out that technique in an actual incident (for example, a group using a specific tool or script to execute it).

![MITRE ATT&CK Matrix Example](../assets/ATT&CK-Matrix-1.svg)

![MITRE ATT&CK Technique Details View](../assets/ATT&CK-Matrix-2.svg)

### Matrices, Navigator & Threat Group Research
* **Matrices:** ATT&CK started with a Windows focus and grew into the **Enterprise** matrix (Windows, macOS, Linux, cloud, containers, network devices) alongside specialized matrices like **Mobile** and **ICS**.
* **ATT&CK Navigator:** An interactive tool for viewing, coloring, and annotating matrices—useful for mapping a threat group's known TTPs (such as **Mustang Panda / G0129** or **APT33**), visualizing an incident timeline, or spotting gaps in your detection coverage.
* **What each technique page gives you:** Description, sub-techniques, real-world procedure examples (groups, software, campaigns), mitigations, and detection guidance/strategies.

![Mustang Panda ATT&CK Matrix Example](../assets/MITRE-ATT&CK-matrix-Mustang-Panda-G0129.svg)

---

## 3. CAR, D3FEND & Other MITRE Projects (In Plain English)

### Cyber Analytics Repository (CAR)
If **ATT&CK** tells you *what attackers do*, **CAR** gives you *detection ideas and query logic* to spot those behaviors.
* Entries (like `CAR-2020-09-001`) explain the detection rationale, map to ATT&CK, and often show **pseudocode** (plain-English logic), tool-specific queries (such as Splunk or EQL/LogPoint), and sometimes unit tests to validate the logic.

![MITRE CAR Analytic Example](../assets/CAR-2020-09-001.svg)

![MITRE CAR Implementations View](../assets/CAR-2020-09-001-Implementations.svg)

### MITRE D3FEND™
If **ATT&CK** is the *offensive* behavior catalog, **D3FEND** is the *defensive countermeasure* knowledge graph.
* It organizes defensive techniques across **seven tactics** (*Model, Harden, Detect, Isolate, Deceive, Evict, Restore*) and links defensive concepts (such as **Credential Rotation — `D3-CRO`**) to digital artifacts and ATT&CK techniques so you see how a defense counters an adversary action.

![MITRE D3FEND Matrix Tactics](../assets/MITRE-D3FEND-matrix-tactics.svg)

![MITRE D3FEND Credential Rotation Technique](../assets/MITRE-D3FEND-technique-Credential-Rotation.svg)

### Emulation, Caldera & Emerging Frameworks
* **Adversary Emulation Library & Caldera:** Emulation plans describe step-by-step how a specific threat group operates, while **Caldera** is an automated adversary emulation platform used to test detections and response readiness safely.
* **ATLAS & AADAPT:** Specialized ATT&CK-style matrices for emerging domains—**ATLAS** focuses on threats to AI/ML systems, while **AADAPT** focuses on digital asset / payment / blockchain technologies.

---

## 4. Quick Cheat Sheet: Which MITRE Resource Does What?
| Resource / Project | Core Question It Helps Answer | When You'll Actually Touch It |
| :--- | :--- | :--- |
| **MITRE ATT&CK** | *How are attackers executing this behavior?* | Triaging alerts, writing incident reports, researching threat groups |
| **ATT&CK Navigator** | *Where do behaviors overlap or where are our gaps?* | Mapping a group's TTPs, post-incident review, coverage checks |
| **MITRE CAR** | *How could a detection rule look for this behavior?* | Brainstorming SIEM queries or detection logic for a technique |
| **MITRE D3FEND** | *What defensive countermeasure or hardening applies?* | Pairing detections/hardening controls with observed techniques |
| **Caldera / Emulation** | *Can we test if our controls actually catch this?* | Adversary simulation and detection validation exercises |
| **ATLAS / AADAPT** | *What threats apply to AI systems or digital assets?* | Specialized threat modeling in AI or digital-asset environments |