# 6. Cross-Site Scripting (XSS)

**Origin & History**

The term "cross-site scripting" was coined around 2000 by Microsoft security engineers investigating a vulnerability pattern first flagged internally the previous year, and it was formalized in a report published jointly with CERT (Huntress, n.d.). The most notable case is the 2005 Samy worm, a self-propagating stored XSS attack that exploited incomplete HTML filtering on MySpace profiles; it infected over one million user profiles within 20 hours, forcing MySpace offline entirely to contain the outbreak (Wikipedia, n.d.).

**How the Attack Works**

XSS occurs when a web application fails to validate or sanitize user input before including it in page output, allowing an attacker to inject a malicious script that executes in another user's browser under that trusted site's authority (Antelada Toledano, 2024). This breaks the browser's same-origin policy, letting the injected script access cookies, session tokens, or perform actions as the victim. XSS comes in three main variants: reflected (the payload rides in a request and is echoed back immediately), stored (the payload is saved server-side and served to every visitor, as with Samy), and DOM-based (the payload manipulates client-side code directly). The underlying vulnerability is the same design flaw Toledano identifies for SQL injection: inadequate input validation and sanitization (Antelada Toledano, 2024).

**Best Practice Mitigation Strategies**

Administratively, code review with a checklist specifically covering input validation and output encoding catches XSS flaws before deployment, the same practice recommended for SQL injection (Antelada Toledano, 2024). Technically, applying secure cookie attributes (such as HttpOnly, which blocks script access to cookies) alongside strict input validation directly mitigates XSS attacks targeting session data (Antelada Toledano, 2024).

**Modern Protection Tools & Techniques**

Modern protection centers on Content Security Policy (CSP) headers, which restrict which scripts a browser is allowed to execute on a page, substantially limiting what an injected script can do even if it slips past input filters. Automated penetration testing and static analysis tools now test for XSS alongside SQL injection and privilege escalation as standard practice in application security testing pipelines (Antelada Toledano, 2024). Modern JavaScript frameworks (React, Angular) also auto-escape output by default, reducing the surface for accidental XSS introduced by developers.

---

**References (running list)**

- Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May 2024 ed. Birmingham: Packt Publishing.
- Huntress (n.d.) *Cross-Site Scripting (XSS) Vulnerability: Analysis, Impact, Mitigation*. Available at: https://www.huntress.com/threat-library/vulnerabilities/cross-site-scripting-xss
- Wikipedia (n.d.) *Samy (computer worm)*. Available at: https://en.wikipedia.org/wiki/Samy_(computer_worm)
