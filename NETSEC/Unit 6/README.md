# Unit 6: Secure Network Management

## Unit Topic

This unit covers the essential strategies and tools for managing
secure networks in a complex digital environment: centralized
administration and threat detection, firewall management, Software
Defined Perimeter (SDP) tools, and automation of application updates.
It addresses risk assessment, access management, and the design of
security management strategies that protect both traditional and
cloud-based assets while ensuring compliance with industry standards.

## Learning Outcomes

On completion of this unit, I should be able to:

- Identify and explain the essential components of secure network
  management solutions.
- Analyze and compare security tools such as firewalls, Software
  Defined Perimeter (SDP), and detection systems for protecting
  diverse digital environments.
- Apply automation techniques to ensure the timely deployment of
  updates and patches across networked systems.
- Evaluate the role of access control, monitoring, and reporting in
  safeguarding assets and ensuring compliance.
- Design and justify a comprehensive network security management
  strategy tailored to organizational needs and regulatory standards.

## Assessed Component

**End of Module Assessment: Executive Summary and Reflection**
(Vulnerability Audit and Assessment: Results and an Executive Summary,
plus an Individual Reflective Piece). Weighting: 60%. Word count:
1,500 words, split into Part A (Executive Summary, 900 words) and
Part B (Critical Reflection, 600 words).

### Part A: Executive Summary — complete

Full document:
[Security_Risk_Identification_-_Executive_Summary.odt](Security_Risk_Identification_-_Executive_Summary.odt)

Builds directly on the Unit 3 technical analysis, condensing the three
critical findings (the exposed admin endpoint, the two SQL injection
points) into an executive-level summary, then proposing technical
fixes (access restriction, salted password hashing, parameterized
queries with a column allow-list for the vulnerable ORDER BY clause,
reduced error verbosity) and policy/procedure changes (formal incident
response with the GDPR 72-hour notification timeline, secure coding
training, a recurring external penetration-testing partner).

A further strategic recommendation proposes adopting continuous,
autonomous security operations, citing real agentic offensive tools
(XBOW, CodeAnt AI) and defensive tooling (Tenable One) as evidence this
is already operationally real rather than speculative, while framing
human review as a mandatory audit function rather than optional
oversight, illustrated by curl's HackerOne bug bounty program being
overwhelmed by a flood of AI-generated reports through 2025 into early
2026 (the confirmed-vulnerability rate fell from historically above
15% to under 5%), a cautionary example of what happens when that audit
function is skipped.

Recommendations are then tied to specific legal obligations (GDPR
Articles 32/33/83), the Computer Misuse Act's authorization
requirement for the recommended pen-testing partner, EDI (diverse
developer perspectives catching injection flaws a homogeneous team
might miss), and sustainability (scoping autonomous tooling's
token-driven cost and environmental footprint to what genuinely needs
continuous coverage).

### Part B: Critical Reflection — not yet started

Will be written last, using all six unit READMEs as source material,
per plan.

### Seminar: The Debate, Generative AI and its Impact on Network
Security

*(Pending — status to be confirmed)*

## Reading List

Panek, C. (2019) *Security Fundamentals*. Indianapolis: Sybex. Lessons
4 and 5.

## Reflection

*(To be completed following unit work — Part B of the EMA above will
serve as the substantive module-wide reflection)*
