# 4. Denial-of-Service (DoS)

**Origin & History**

Denial-of-Service attacks emerged in the mid-1990s; the 1996 SYN flood against Panix, a New York ISP, is widely cited as one of the first documented cases, knocking the provider offline for roughly 36 hours (Cybersecurity Magazine, 2021). The technique escalated in February 2000, when 15-year-old Michael Calce ("Mafiaboy") used a distributed botnet to take down Yahoo, Amazon, eBay, and CNN within days of each other (Cybersecurity Magazine, 2021). The most CI-relevant case is the 2016 Dyn attack, in which the Mirai botnet, built from hijacked IoT devices using default credentials, flooded Dyn's DNS servers and disrupted access to Twitter, Netflix, and Reddit (Antelada Toledano, 2024).

**How the Attack Works**

DoS refers broadly to any attack that denies legitimate users access to a service, whether through resource exhaustion, a crash, or traffic flooding, from a single source. DDoS is the distributed variant, achieving the same outcome via a coordinated flood from numerous compromised sources (a botnet) simultaneously, exhausting bandwidth or server resources until the service becomes unavailable (Antelada Toledano, 2024). DDoS attacks fall into three broad categories: volumetric (overwhelming bandwidth, e.g. UDP floods), protocol-based (exploiting the TCP handshake, e.g. SYN floods), and application-layer (targeting a specific service or database with resource-intensive requests) (Antelada Toledano, 2024). Notably, the taxonomy is not siloed by attack type: as covered in the SQL Injection section, an injected query crafted to overload or crash a database is itself classified as an application-layer DoS technique, since it denies availability without requiring a botnet at all (Antelada Toledano, 2024). Mirai, by contrast, exploited unchanged default logins on IoT devices such as routers and cameras to recruit its botnet for a distributed attack (Antelada Toledano, 2024).

**Best Practice Mitigation Strategies**

Administratively, an incident response plan with a pre-established traffic baseline helps distinguish an attack from a legitimate demand spike, allowing faster activation of mitigation (Antelada Toledano, 2024). Technically, rate limiting and traffic filtering at the network edge blocks malformed or excessive requests before they reach core infrastructure (Antelada Toledano, 2024).

**Modern Protection Tools & Techniques**

Modern defence relies heavily on cloud-based traffic scrubbing services and content delivery networks (CDNs), which absorb and filter volumetric traffic across globally distributed infrastructure before it reaches the target. Anycast routing spreads incoming traffic across multiple data centres, reducing any single point of failure. Following Dyn, IoT security standards and mandatory default-credential changes have gained traction as a preventative measure aimed at shrinking the pool of exploitable devices available for botnet recruitment (Antelada Toledano, 2024).

---

**References (running list)**

- Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May 2024 ed. Birmingham: Packt Publishing.
- Cybersecurity Magazine (2021) *The History and Future of DDoS Attacks*. Available at: https://cybersecurity-magazine.com/the-history-and-future-of-ddos-attacks/
