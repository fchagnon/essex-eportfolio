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
[Security_Risk_Identification_-_Executive_Summary.docx](Security_Risk_Identification_-_Executive_Summary.docx)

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
requirement for the recommended pen-testing partner, and EDI (diverse
developer perspectives catching injection flaws a homogeneous team
might miss).

### Part B: Critical Reflection — complete

Full document:
[End_Module_Reflection.docx](End_Module_Reflection.docx)

Structured around Gibbs' (1998) reflective cycle. See Reflection below
for the substance.

### Seminar: The Debate, Generative AI and its Impact on Network
Security

Attended, the only one of the module's six seminars I made it to.
Only two students were present. See Reflection below.

## Reading List

Panek, C. (2019) *Security Fundamentals*. Indianapolis: Sybex. Lessons
4 and 5.

## Reflection

Structured around Gibbs' (1998) reflective cycle, per the EMA brief.

**Description.** This module moved me from having almost no
background (as with AOODP's object-oriented programming) to a subject
built on a 30-year career. Three moments stood out: finding Supercar
Showdown's exposed admin endpoint, working through the SolarWinds case
study informed by having advised MSP owners through that actual
period, and realizing, while drafting the EMA, that my own view on
agentic technology working alongside humans in cyber defense is
emerging thinking I had no established academic way to express or
cite.

**Feelings.** Finding the admin endpoint was genuinely exciting, like
finding a golden egg, while Nessus was still struggling with
CDN-induced scan delays. That excitement carried real tension: the
1990s teenage hacker in me wanted to actually test the exposed
credentials and see how far access went, tempered by the professional
who understood exactly which boundary that would cross. The SolarWinds
unit mixed enlightenment with nostalgia, retelling an incident I'd
lived through professionally, advising MSP owners through the sudden
loss of client trust. The self-citation question, whether I could cite
my own forthcoming, unpublished research, was the single most
uncomfortable moment of the module. Underneath all three sits a regret
that's sharper now than it was before the Unit 6 seminar: I missed
every seminar but this last one. With only two students in the room, I
got a small taste of the pushback I'd have valued throughout, which
made the sessions I missed feel like an actual loss rather than a
schedule inconvenience I'd successfully worked around.

**Evaluation.** Refusing to test the found credentials was the right
call. The engagement was scoped to reconnaissance only, and
authenticating with a discovered password would have crossed into
exploitation the brief never authorized (Lachkov, Tawalbeh and Bhatt,
2022). Treating the discovery as evidence of a broken boundary rather
than an opportunity is what let Finding 1 stand up under Part A's
legal reasoning. Working through the SolarWinds case study despite an
inaccurate initial memory of the mechanics also paid off: engaging
with the case study's actual record, rather than defending my own
recollection, meant admitting that my memory of a period I'd lived
through professionally wasn't as reliable as I'd assumed. The
self-citation approach held up under scrutiny I hadn't previously had:
raising it directly with my tutor confirmed that citing my own
forthcoming research is not only permitted but encouraged, and that
scoping the citation narrowly to the diagram it originated (Figure 1
in the Executive Summary) was the right call.

**Analysis.** My professional background is an asset that also creates
problems a typical student wouldn't face. It let me recognize Finding
1's severity immediately and shaped how closely I checked the
SolarWinds record against memory, but it also generated the temptation
to test the found credentials, which had to be consciously overridden.
Traceroute and nslookup exercises build a skill I already have, so
completing them wouldn't represent actual learning, which meant
choosing deliberately where my limited time went across the module
rather than completing every formative activity by default. Citing my
own emerging research sits at the opposite end of that same asset: it
is exactly the kind of contribution a module like this should welcome,
yet there's no well-known convention for backing a claim with a source
that is still unfinished thinking, a gap my tutor helped close.

**Conclusion.** The self-citation experience taught me something more
general than the specific answer I got: when a genuinely novel
academic-integrity question doesn't fit any category I already
recognize, asking directly beats guessing alone. The seminar time
zone conflict (UK evenings landing at my midday, Eastern Canada) was
structural, not something better planning would have fixed, and the
Unit 6 seminar confirmed the real cost of that: even a two-person
session was genuine engagement, not a lesser substitute for what I
missed.

**Action Plan.** My proposed operating model for running security
operations as a continuous, autonomous engineered system is a
genuinely novel position I can't yet lean on established literature to
defend. That means continuing to seek out places where it can actually
be argued with, not just written about: conference panels, peer
review, my own firm's advisory practice, wherever it gets real
pushback rather than polite agreement, the kind even a two-person
seminar room managed to offer.
