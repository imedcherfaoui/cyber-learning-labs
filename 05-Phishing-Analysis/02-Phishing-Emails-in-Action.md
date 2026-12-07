# Phishing Emails in Action: Case Studies & Red Flags

## 1. Fake Receipt & Shortened Link ("Cancel Your Order")
* **Techniques:** Spoofed sender identity, URL shortening/redirection, branded HTML (fake PayPal gift card receipt).
* **Key Observations:**
  * Urgent/fake transaction subject line designed to rush a click.
  * Sender display/details (`service@paypal.com`) do not match the actual address (`gibberish@sultanbogor.com`), plus an unusual recipient address.
  * Only interactive element is a **Cancel the order** button pointing to a shortened URL in the raw source.
* **Safe Check:** Never click shortened links blindly; use URL-inspection/redirect-checking tools (such as WhereGoes) or inspect raw HTML first, and defang indicators in notes.

![Phishing Header](../assets/PEA-Phishing-Header.png)

![Phishing Body Analysis](../assets/PEA-Phishing-Body-Analysis.svg)

![Phishing Button Raw Source](../assets/PEA-Phishing-Button-raw.png)

---

## 2. Shipping Lure & Tracking Pixel ("Track Your Package")
* **Techniques:** Spoofed sender (`Distribution Center` vs. `contact@beginpro.club`), link manipulation with a fake tracking number, tracking pixel (`Tracking.png`).
* **Key Observations:**
  * Fake tracking number in the subject and body lures the recipient to check status.
  * Mail clients (like Yahoo) often block external images and disable/alter link behavior by default—inspecting the raw source reveals hidden tracking images (`Tracking.png`) used to confirm email opens/activity back to attacker infrastructure.

![First Observations](../assets/PEA-First-Observations.png)

![Hyperlink Tracking Source](../assets/PEA-Hyperlink-Tracking.svg)

---

## 3. Multi-Stage Redirect & Credential Harvesting ("Download Document Here")
* **Techniques:** Same-day expiration urgency, layered brand impersonation (fax lure → OneDrive-style page → Adobe-style page → fake login portal), credential harvesting.
* **Key Observations:**
  * Short expiration window (same-day fax expiration) pressures immediate action.
  * Multi-step redirects obscure the real destination and end on a fake sign-in page (e.g., Outlook credential harvest) that captures credentials and returns a generic error rather than authenticating legitimately.
  * *Analyst note:* Obvious typos/formatting flaws appear here, but AI-generated phishing is increasingly polished—never rely on bad grammar alone.

![Download First Observations](../assets/PEA-Download-First-Observations.png)

![Download Redirect Mimics](../assets/PEA-Download-mimics.svg)

![Download Fake Login](../assets/PEA-Download-login.svg)

---

## 4. Malicious Attachment & Lookalike Branding ("Your Account Is on Hold")
* **Techniques:** Spoofed display name (`Netllx billing`), billing-suspension urgency, brand impersonation, typos, malicious PDF attachment.
* **Key Observations:**
  * Claims the account is on hold/suspended and directs the user to open an attached PDF and click an **Update Payment Account** link leading off-domain.
  * Watch for subtle traps like atypical phone number formats or mixing a real help-center reference with an attacker-controlled action link.

![Account Hold First Observations](../assets/PEA-Account-Hold-First-Observations.png)

![Account Hold Body and Attachment](../assets/PEA-Account-Hold-Email-Body-Attachment-Analysis.svg)

---

## 5. Blank Body, BCC & Word Template ("Your Recent Purchase")
* **Techniques:** Spoofed `Apple Support` display name, `BCC` recipient hiding, unauthorized-purchase urgency, header typos, `.dot` (Microsoft Word Template) attachment.
* **Key Observations:**
  * Completely blank email body with an unusual `.dot` template attachment for a "receipt."
  * Interacting with the embedded image inside the document redirects to a long, complex URL mimicking familiar brand/platform terms (`apps`, `ios`).

![Recent Purchase First Observations](../assets/PEA-Purchase-First-Observations.png)

![Recent Purchase Attachment](../assets/PEA-Purchase-Attachment.svg)

---

## 6. Malicious Spreadsheet & Payload Execution ("Scheduled Shipment")
* **Techniques:** Spoofed `DHL Express` display name, DHL-styled HTML, `.xlsx` attachment leading to an executable (`regasms.exe`).
* **Key Observations:**
  * Conflicting geographic markers: German sender domain, invoice addressed to a city in India, and Mandarin text inside the spreadsheet.
  * Clicking the link inside the `.xlsx` file attempts to download/run `regasms.exe` (which hit a system error in the sample environment).
* **Potential Post-Execution Impact:** If a payload like this succeeds, attackers commonly aim for **persistence** (backdoors, scheduled tasks), **data/credential exfiltration**, or **ransomware**.

![Scheduled Shipment First Observations](../assets/PEA-Shipment-First-Observations.png)

![Scheduled Shipment Attachment](../assets/PEA-Shipment-Attachment.svg)

![Scheduled Shipment Executable](../assets/PEA-Shipment-Executable.svg)