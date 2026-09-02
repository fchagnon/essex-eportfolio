# Unit 3: Vulnerability Assessments

## Unit Topic

This unit reviews the different approaches to vulnerability
assessments, from paper-based processes such as Cyber Essentials,
through a range of vulnerability assessment approaches, to CREST-based
and certified penetration tests. It focuses on a general vulnerability
assessment approach used to build a baseline audit document, intended
as the foundation for more in-depth penetration testing.

## Learning Outcomes

On completion of this unit, I should be able to:

- Select and explain which assessment regime to use based on the type
  and size of the target business.
- Utilize open-source scanning and testing tools to perform
  vulnerability tests and scans.
- Analyze scanning results and make recommendations to mitigate
  vulnerabilities.

## Formative Assignment

**Scanning Activities (traceroute, dig, nslookup).** Not completed. As
a career-long network admin, basic route tracing and DNS lookups
(hop count, nameservers, MX records, hosting location) aren't a skill
gap for me, and I'm here to learn, not to produce proof-of-skill
demonstrations of things I already do routinely.

## Assessed Component

**Mid Module Assignment: Security Risk Identification and Technical
Design Analysis** (Vulnerability Audit and Assessment: Baseline
Analysis and Plan). Weighting: 40%. Word count: 1,000 words.

Full report: [Security_Risk_Identification_and_Technical_Design_Analysis.docx](Security_Risk_Identification_and_Technical_Design_Analysis.docx)

Target site: Supercar Showdown (hack-yourself-first.com), Troy Hunt's
deliberately vulnerable training platform, treated for the purposes of
the assessment as a live business (a car sales and rating service) to
enable meaningful business-impact and regulatory analysis. Testing was
external, unauthenticated black box testing, scoped to reconnaissance
and vulnerability identification only, no exploitation, following
Lachkov, Tawalbeh and Bhatt's (2022) seven-phase assessment framework.
Tools: Nmap, Nikto, OWASP ZAP, and Nessus, run natively on Linux Mint
rather than a VM (Mint's apt-tooling compatibility as a Debian
derivative made the anticipated Kali VM unnecessary). An OpenVAS
deployment was attempted and documented as incomplete, per the
packaging and feed-sync issues worked through in Unit 2.

Ten findings were reported, three Critical: an unauthenticated admin
API endpoint disclosed via `robots.txt` returning plaintext
credentials, and two independently confirmed SQL injection points (a
vehicle filter parameter and the login form itself), plus a
column-based SQL injection via an `orderby` parameter that also leaked
a full stack trace through verbose error handling. Remaining findings
covered a vulnerable jQuery library (CVE-2020-11022), missing HSTS,
an insecure session cookie, missing anti-CSRF tokens, and missing
security headers. Mitigations were prioritized and mapped to
NIST SP 800-63B, OWASP references, and RFC 6797.

**Grade: 75.75% (Distinction band)**, averaged across four categories
each weighted 25%: Knowledge and Understanding 72%, Application of
Theory to Practice 78%, Criticality 75%, Structure and Presentation
78%. Tutor feedback praised the coherence of methodology, results, and
recommendations, and the clarity of the tool justification and
analysis; the main improvement area was more explicit engagement with
data protection and cybersecurity standards (e.g., GDPR) to identify
where vulnerabilities might lie, and expanding the timeline to mention
stakeholder liaison and business-impact considerations of running the
scans.

## Reading List

Orzach, Y. and Khanna, D. (2022) *Network Protocols for Security
Professionals*. Birmingham: Packt Publishing. Part 1, Chapter 5.

Knapp, E.D. (2024) *Industrial Network Security*. 3rd edn. [Online].
Syngress. Chapter 8.

Lachkov, P., Tawalbeh, L.A. and Bhatt, S. (2022) 'Vulnerability
assessment for applications security through penetration simulation
and testing', *Journal of Web Engineering*, 21(7), pp. 2187-2208.

## Reflection

**Selecting and explaining an assessment regime for the target.**
Framing Supercar Showdown as a live business rather than a training
sandbox was the choice that made the rest of the report work: it gave
me a reason to talk about regulatory exposure and business impact that
a bare "here are some vulnerabilities in a demo site" report wouldn't
have supported. Scoping the engagement as black box, unauthenticated,
reconnaissance-and-identification-only (no exploitation) followed
naturally from treating the brief's tool list and detection focus as a
consultant's scope of work rather than a license to actually break
things.

**Utilizing scanning tools to perform vulnerability tests.** The
groundwork from Unit 2, getting Nessus and OWASP ZAP working natively
on Linux Mint, and documenting OpenVAS as attempted but not completed,
paid off directly here. Nothing about running the actual assessment
required a VM or Kali; Mint's Debian lineage meant the tooling was
just already there. Nmap alone surfaced the most damaging single
finding of the whole report almost by accident, a `robots.txt` entry
meant to hide an admin path from web crawlers instead functioning as a
list of exactly where to look for one.

**Analyzing results and recommending mitigations.** Two of the ten
findings were flagged by an automated tool and then downgraded or
reclassified after manual verification, which is the finding I'd
point to as the real lesson of the exercise: a scanner's output is a
lead, not a report-ready conclusion. The SQL injection findings in
particular needed different remediation advice depending on where in
the query the injected input landed, standard parameterized queries
work for values, but the `orderby` clause needed a different fix
entirely (an allow-list of permitted column names) since column names
generally can't be parameterized the same way. That distinction
wouldn't have shown up if I'd treated "SQL injection" as one
undifferentiated finding rather than tracing each instance to its
actual mechanism.

The tutor feedback's point about GDPR and data-protection standards is
fair. I focused the report on technical vulnerability classification
(OWASP, CVSS, MITRE ATT&CK) and under-weighted the regulatory framing
I'd set up in Section 1 by treating the site as a live business in the
first place, that framing implies a GDPR conversation about the
exposed customer data in Finding 1 that I didn't fully follow through
on.
