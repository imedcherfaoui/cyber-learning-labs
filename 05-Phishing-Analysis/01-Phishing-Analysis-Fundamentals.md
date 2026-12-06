# Phishing Analysis Fundamentals: Email Anatomy, Delivery & Safe Triage

## 1. Email Address Anatomy
Every email address is split by the `@` symbol (popularized on ARPANET by Ray Tomlinson):
* **Username:** Identifies the specific mailbox/recipient on the mail server.
* **`@` Symbol:** Separates the user from the destination domain and guides routing.
* **Domain Name:** Identifies the mail server/organization receiving the message.

*Mental model:* Think of the **domain** as the building/street address and the **username** as the specific apartment/mailbox inside it.

---

## 2. How Emails Travel & Protocols (SMTP, POP3, IMAP)
Three core protocols handle sending and retrieving email:
* **SMTP (Simple Mail Transfer Protocol):** Sends emails out and transfers messages between mail servers.
* **POP3 (Post Office Protocol v3):** Downloads emails to a **single device** and typically deletes them from the server afterward (sent items stay on that device; accessed from one device).
* **IMAP (Internet Message Access Protocol):** Keeps emails on the server and **syncs across multiple devices** (sent items stay on the server; messages remain on the server unless explicitly deleted).

![Email Delivery Journey](../assets/Emails-Journey.svg)

### End-to-End Flow
1. Sender's email client submits the message to the sender's mail server via **SMTP**.
2. Sending server queries **DNS** for the recipient domain's mail server.
3. **DNS** responds with the destination mail server address.
4. Message is delivered across the Internet via **SMTP** to the recipient's mail server.
5. Recipient's mail client connects to the mail server.
6. Messages are retrieved via **POP3** (downloaded/removed) or **IMAP** (synced/stored on server).

---

## 3. Email Structure: Headers, Body & Attachments
Every email has two main parts: the **header** (delivery/routing metadata) and the **body** (plain text or HTML content).

![Email Headers Example](../assets/Email-headers-example-screenshot.png)

### Key Headers & Raw Message Source
* Common visible/core header fields include **From**, **To**, **Reply-To** (where replies go, which doesn't have to match `From`), **Subject**, and **Date**.
* **Raw Message Source:** Inspecting the full source (such as **View → Message Source** or `Ctrl + U` in Thunderbird) exposes full headers—including originating IP addresses and mail-hop details—that aren't visible in the basic inbox view.

![Email Raw Message Source](../assets/Email-message-source-screenshot.svg)

### Email Body & HTML Inspection
Emails can be plain text or **HTML** (supporting formatting, images, and links). Email clients like Thunderbird often block remote images by default, so viewing the raw HTML source helps reveal hidden links, tracking pixels, or deceptive markup behind what's rendered.

![Text vs Rendered HTML Email](../assets/screenshot-text-based-email-and-rendered-HTML-based-email.svg)

![Rendered HTML vs HTML Source](../assets/screenshot-comparison-rendered-HTML-message-source-HTML.svg)

### Reconstructing Base64 Attachments from Source
Attachments embedded inside raw message source often appear as **Base64**-encoded blocks alongside MIME headers:
* **`Content-Type`:** Shows the media/file type (e.g., `application/pdf`).
* **`Content-Disposition`:** Indicates an attachment and gives its filename.
* **`Content-Transfer-Encoding`:** Shows how the payload is encoded (e.g., `base64`).

You can decode the Base64 payload using tools like **CyberChef** or a Base64 decoder to inspect/reconstruct the file safely without clicking blind.

![Attachment Rendered View vs Base64 Source](../assets/screenshot-comparison-attachment-rendered-HTML-and-message-source-of-attachment-Base64-encoding.svg)

---

## 4. Phishing Types, Clues & Safe Analysis

### Common Social Engineering & Phishing Variants
| Variant | How It Works |
| :--- | :--- |
| **Spam / Malspam** | Unsolicited bulk messages sent broadly; *malspam* carries malicious links or payloads |
| **Phishing** | Impersonates a trusted entity to steal credentials, money, or access |
| **Spear Phishing** | Targeted at a specific individual or organization using tailored/contextual lures |
| **Whaling** | Spear phishing aimed at high-value executives (e.g., CEO, CFO) |
| **Smishing** | Phishing sent via SMS / text messages to mobile devices |
| **Vishing** | Voice/phone social engineering calls |

### Red Flags in Phishing Emails
* **Spoofed / Lookalike Senders:** `From` addresses mimicking brands (e.g., typos like `noreply@microsof.com`) or mismatched `Reply-To` addresses.
* **Urgency & Fear:** Pressure tactics like *"Your account will be locked in 24 hours."*
* **Brand Impersonation:** Copied logos, colors, or layouts pretending to be a known service.
* **Awkward Language or Generic Greetings:** Unusual phrasing (though AI makes grammar mistakes less reliable as a sole clue) or generic greetings like *"Dear Customer"* instead of the recipient's name.
* **Disguised / Shortened Links:** Links hiding real destinations (such as `bit.ly/...`) or double-extension/deceptive attachments (such as `invoice.pdf.exe`).

![Phishing Email Example](../assets/Phishing-Email-Example.svg)

### Defanging Indicators (Safe Handling)
Always **defang** URLs, domains, and emails in notes/tickets so nobody accidentally clicks a live link:
* Original: `http://www.suspiciousdomain.com`
* Defanged: `hxxp[://]www[.]suspiciousdomain[.]com`