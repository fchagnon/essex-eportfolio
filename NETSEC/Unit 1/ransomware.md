# 3. Ransomware

**Origin & History**

Ransomware traces to the 1989 AIDS Trojan, distributed by biologist Joseph Popp to attendees of a WHO AIDS conference via 20,000 infected floppy disks; it hid file directories and demanded payment to a Panama post office box for a repair tool (Varonis, 2023). The attack was crude by modern standards, using reversible symmetric encryption, but established the extortion model still in use today (Varonis, 2023). A more contemporary CI-relevant case is the 2024 Change Healthcare breach, where the ALPHV/BlackCat group encrypted systems and exfiltrated data affecting an estimated 100 million individuals; despite a reported $22 million ransom payment, the stolen data resurfaced when a second group attempted further extortion using the same data (Huntress, 2026).

**How the Attack Works**

Ransomware typically enters a system through malicious email attachments, links, or exploited software vulnerabilities, then encrypts the victim's files and displays a ransom note demanding cryptocurrency payment for the decryption key (Antelada Toledano, 2024). Modern ransomware, however, is rarely an availability attack alone. Most operations now follow a double extortion model: attackers exfiltrate sensitive data before encrypting it, then threaten to publish or sell that data if the ransom is not paid, adding a confidentiality threat on top of denial of access. Mandiant reports confirmed data theft in 77 percent of ransomware intrusions in 2025, up from 57 percent in 2024 (DeepStrike, 2026), and some groups now skip encryption entirely, relying on exfiltration and the threat of disclosure as their sole leverage (DeepStrike, 2026).

**Best Practice Mitigation Strategies**

Administratively, maintaining and regularly testing offline or immutable backups remains standard practice, but is no longer sufficient alone; double extortion holds stolen data hostage rather than only encrypted systems, so backups do nothing to prevent a threatened leak (Antelada Toledano, 2024). Technically, timely patch management and network segmentation limit both encryption spread and an attacker's ability to move laterally toward sensitive data stores in the first place.

**Modern Protection Tools & Techniques**

Modern defences pair endpoint detection and response (EDR), which flags rapid file-encryption behaviour, with data loss prevention (DLP) tooling and outbound traffic monitoring aimed at catching large or unusual data transfers before exfiltration completes. Immutable, air-gapped backups remain standard for CI operators, and threat intelligence sharing between public and private sectors, accelerated after Colonial Pipeline, now supports faster detection of both encryption payloads and exfiltration indicators of compromise (Antelada Toledano, 2024).

---

**References (running list)**

- Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May 2024 ed. Birmingham: Packt Publishing.
- DeepStrike (2026) *2026 Global Ransomware Statistics: Key Trends & Costs*. Available at: https://deepstrike.io/blog/ransomware-statistics-2025
- Huntress (2026) *Double Extortion Ransomware: Why Backups Aren't Enough*. Available at: https://www.huntress.com/ransomware-guide/double-extortion-ransomware
- Varonis (2023) *A Brief History of Ransomware*. Available at: https://www.varonis.com/blog/a-brief-history-of-ransomware
