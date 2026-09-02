# 1. Phishing

**Origin & History**

Phishing dates to the mid-1990s, when hackers targeted America Online (AOL) users, impersonating staff to harvest login credentials and payment details (Rekouche, 2020). The term is generally traced to AOHell, a 1994 hacking tool that automated AOL credential theft (Rekouche, 2020). A CI-relevant case is the 2015 Ukrainian power grid attack, where spear-phishing delivered BlackEnergy 3 malware, contributing to a blackout affecting roughly 230,000 customers (Antelada Toledano, 2024).

**How the Attack Works**

Phishing impersonates a trusted source, typically by email, to manipulate a target into a harmful action (Antelada Toledano, 2024). Attackers combine urgency, authority (posing as a senior figure), and a plausible pretext to lower the target's guard, then deliver malware or harvest credentials through malicious links or attachments (Antelada Toledano, 2024). Critically, phishing exploits human trust rather than a software flaw, which is why it persists even as technical defences improve (Antelada Toledano, 2024).

**Best Practice Mitigation Strategies**

Best practice separates administrative controls, policies shaping staff judgement, from technical controls, enforceable system safeguards. Administratively, security awareness training with simulated phishing exercises builds recognition of red flags like urgency and spoofed senders (Antelada Toledano, 2024). Technically, gateway-level email filtering intercepts malicious content before delivery (Antelada Toledano, 2024). Neither is sufficient alone: Toledano's account of the Ukraine grid attack shows a technically hardened target still falling to spear-phishing, underscoring the need for layered, administrative-plus-technical defence.

**Modern Protection Tools & Techniques**

Current defences layer email authentication (SPF, DKIM, DMARC), behavioural analytics for anomalous logins, phishing simulation platforms, and user-report functionality that crowdsources monitoring. Zero-hour auto purge (ZAP), a Microsoft Defender for Office 365 capability, retroactively removes already-delivered messages once reclassified as malicious (Microsoft, 2026). This layering matters more as generative AI erodes the grammar and phrasing tells training once relied on: detected phishing sites rose 138 percent the year ChatGPT launched (Proofpoint, 2023, cited in McKinsey & Company, 2024), pushing defence toward behavioural rather than surface-level signals.

---

**References (running list)**

- Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May 2024 ed. Birmingham: Packt Publishing.
- McKinsey & Company (2024) *Phishing with AI is cybersecurity's new hook*. Available at: https://www.mckinsey.com/featured-insights/week-in-charts/phishing-with-ai-is-cybersecuritys-new-hook
- Microsoft (2026) *Zero-hour auto purge in Microsoft Defender for Office 365*. Available at: https://learn.microsoft.com/en-us/defender-office-365/zero-hour-auto-purge
- Rekouche, K. (2020) 'Early Phishing'. Available at: https://arxiv.org/abs/1106.4692
