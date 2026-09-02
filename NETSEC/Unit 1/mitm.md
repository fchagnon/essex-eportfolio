# 5. Man-in-the-Middle (MitM)

**Origin & History**

The concept traces to cryptographic literature following the 1976 introduction of the Diffie-Hellman key exchange, whose lack of built-in authentication was quickly recognized as vulnerable to an attacker impersonating both parties during the exchange (Fortinet, 2024). Network-based MitM became practical with techniques like ARP spoofing, which exploits the stateless nature of the Address Resolution Protocol to redirect local traffic through an attacker's machine (Invicti, n.d.). A well-documented case is the 2013 Snowden disclosures, which revealed that the NSA had intercepted traffic between users and Google by spoofing SSL certificates, illegally collecting the search records of American citizens (Fortinet, 2024). A CI-relevant case is Stuxnet (2010), which used a person-in-the-middle attack on Iran's OPC server to intercept and falsify communications between industrial controllers and monitoring systems, making sabotaged centrifuges appear to operate normally (Antelada Toledano, 2024).

**How the Attack Works**

An attacker positions themselves between two communicating parties, either intercepting and reading traffic (eavesdropping) or actively altering it before forwarding it on (Antelada Toledano, 2024). Common techniques include ARP spoofing on local networks, rogue Wi-Fi access points, and SSL stripping, which downgrades an encrypted connection to plaintext. The vulnerability exploited is typically an absence of mutual authentication between endpoints, allowing an attacker to impersonate one or both parties undetected.

**Best Practice Mitigation Strategies**

Administratively, staff and user education against connecting to unsecured or unfamiliar Wi-Fi networks reduces exposure to opportunistic MitM attacks. Technically, enforcing TLS/HTTPS across all communications encrypts session data end-to-end, protecting it from eavesdropping and interception even if traffic is redirected (Antelada Toledano, 2024).

**Modern Protection Tools & Techniques**

Modern protection includes certificate pinning, which prevents an application from trusting a fraudulent certificate even if a rogue certificate authority is compromised, and mutual TLS (mTLS), which authenticates both client and server rather than the server alone. HSTS (HTTP Strict Transport Security) policies prevent SSL-stripping downgrade attacks by forcing browsers to only connect over HTTPS.

Looking forward, quantum computing poses a specific threat to MitM defence. Shor's algorithm can theoretically break the RSA, elliptic curve, and Diffie-Hellman cryptography that authenticate TLS connections and secure key exchange today; once a cryptographically relevant quantum computer exists, an attacker able to break a private key could impersonate either party in a handshake, reopening the door to MitM attacks that authentication was designed to close (TheQuantumInsider, 2026). In response, NIST finalized its first post-quantum cryptography standards (FIPS 203, 204, and 205) in August 2024, and organizations handling long-lived sensitive data are beginning migration given "harvest now, decrypt later" attacks, where encrypted traffic intercepted today can be stored and decrypted retroactively once quantum capability matures.

---

**References (running list)**

- Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May 2024 ed. Birmingham: Packt Publishing.
- Fortinet (2024) *What Is a Man-in-the Middle (MITM) Attack? Types & Examples*. Available at: https://www.fortinet.com/resources/cyberglossary/man-in-the-middle-attack
- Invicti (n.d.) *ARP Spoofing | Man in the Middle Attack*. Available at: https://www.invicti.com/learn/mitm-arp-spoofing
- TheQuantumInsider (2026) *How Quantum Computing Affects Cryptography*. Available at: https://thequantuminsider.com/2026/04/06/how-quantum-computing-affects-cryptography/
