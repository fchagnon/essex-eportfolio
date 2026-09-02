# Unit 2: Advanced Persistent Threats: Applying the Cyber Kill Chain Model to a Case Study

## Unit Topic

This unit revisits the Cyber Kill Chain model and applies it to a
modern case study, the SolarWinds exploit (Temple-Raston, 2021), to
explore whether the well-known model still holds up for analyzing
modern Advanced Persistent Threats (APTs).

## Learning Outcomes

On completion of this unit, I should be able to:

- Describe the Cyber Kill Chain model.
- Apply the model to analyze a well-known APT.
- Describe possible mitigations to avoid a similar exploit.

## Formative Assignment

**Collaborative Discussion 1 (Week 2, continued):** Digitalisation, what
are the security implications of the digital economy? Covered under
[Unit 1](../Unit%201), since the discussion opened there.

**Case study: applying the Cyber Kill Chain to the SolarWinds exploit.**
Read Temple-Raston (2021) in full and worked through the actual
mechanics of the attack against the Kill Chain model, correcting an
initial assumption along the way (see Reflection).

**Vulnerability Analysis – Literature Review activity.** The brief
asked for a literature search/audit on assigned websites and the
National Vulnerabilities Database to build a baseline vulnerability
audit. I did not produce a literature review as such; instead I used
the time to get vulnerability scanning tools installed and working on
my Linux Mint laptop (Nessus, OWASP ZAP, and an attempted OpenVAS/GVM
install), as groundwork for the Unit 3 graded assessment. See
Reflection for why, and for the tool setup detail.

**Seminar (SolarWinds/APT discussion).** Not attended. See Reflection.

## Reading List

Orzach, Y. and Khanna, D. (2022) *Network Protocols for Security
Professionals*. Birmingham: Packt Publishing. Part 2, Chapter 8.

Knapp, E.D. (2024) *Industrial Network Security*. 3rd edn. [Online].
Syngress. Chapter 10.

Alshamrani, A. et al. (2019) 'A survey on advanced persistent threats:
Techniques, solutions, challenges, and research opportunities', *IEEE
Communications Surveys & Tutorials*, 21(2), pp. 1851-1877.

NCSC (2017) *Advice on how to get the most from penetration testing*.
National Cyber Security Centre.

Kidd, C. (2024) 'Cyber kill chains: Strategies & tactics', *Splunk*.

EIP Networks (2024) 'Case study: The SolarWinds supply chain attack, a
wake-up call for supply chain security', *EIP Networks*.

## Reflection

**Describing the Cyber Kill Chain model, and applying it to a
well-known APT.** Working through SolarWinds against the Kill Chain
stage by stage, the model strains. MITRE's framework is fundamentally
linear, built around a single adversary moving through stages against
a single target. SolarWinds multiplexed the moment the trojanized
update was distributed: one weaponized artifact went out through a
routine software channel to roughly 18,000 organizations at once, each
of whom then deployed it across their own networks, some with hundreds
or thousands of endpoints. From an attack perspective that's
exponential, not linear, and target selection didn't happen before
delivery the way the model assumes, it happened after, using the
DNS-based victim profiling system the attackers built to pick targets
from among everyone who had already been infected.

I also want to correct something on the record. I initially referenced
MITRE ATT&CK techniques T1608 (Stage Capabilities) and T1659 (Content
Injection) as the two stages I thought mapped onto the CPU-check
proof-of-concept and the build-time code injection. On checking both
technique pages directly, neither describes what actually happened.
T1608 covers staging tools or malware on infrastructure the adversary
controls; T1659 covers injecting content into live network traffic.
The correct mapping, per MITRE's own SolarWinds Compromise campaign
page (C0024), is **T1195.002 (Supply Chain Compromise: Compromise
Software Supply Chain)** for the trojanized update itself, and
**T1553.002 (Subvert Trust Controls: Code Signing)** for how APT29 got
the malicious SUNBURST backdoor signed with SolarWinds' own
certificate by injecting it into the build process before signing. The
specific mechanism, the CPU-architecture check followed by the
last-second build-time file swap, is documented separately as the
**SUNSPOT** implant rather than being its own technique ID. This is
also a good example of correcting my own initial read of the article:
I had assumed, at the time this was in the news, that a human plant
inside SolarWinds was manually slipping code into the repo before
compile. Rereading the full mechanics now, that wasn't it at all;
SUNSPOT is software that monitored the build server and made the swap
automatically at the last possible moment, no insider required.

**Describing possible mitigations, from an MSP-advisory vantage
point.** At the time of the breach I was advising Managed Service
Provider customers, many of whom ran Orion to manage their own
customers' networks at scale. That vantage point changes the takeaway
from how the article frames it, which is mostly SolarWinds' and the US
government's side. One MSP owner put it to me plainly: he was in IT
system management, but what he actually sold was trust, and the
incident took that away. For a number of MSPs the only path back to
that trust was migrating off Orion entirely, to alternatives like
ConnectWise or Kaseya. There's a bitter irony there: Kaseya's own VSA
platform suffered a major supply chain-adjacent ransomware attack in
July 2021, about six months after SolarWinds went public, when the
REvil group exploited a zero-day in VSA to push ransomware to
downstream MSP customers. Different mechanism (an exploited
vulnerability rather than a trojanized build), same underlying lesson:
concentrating trust in a single management platform concentrates risk
right alongside it.

SolarWinds itself rebranded its MSP product line as N-able, a name
recycled from a company it had acquired back in 2013. It's tempting to
read that purely as an attempt to distance the MSP business from the
Orion bad press, and industry coverage at the time noted the timing
overlap, but to be accurate, the rebrand was announced in December
2020, the same month the breach became public, and SolarWinds has
maintained (backed by an internal audit) that the MSP business and its
software were not part of the Orion compromise. The optics and the
substance may not be the same thing here, worth noting rather than
flattening into a single tidy narrative.

**Tool setup for the Vulnerability Analysis activity.** I didn't
produce a literature review for this activity. Vulnerability analysis
isn't new to me professionally, and I used the time instead to get
scanning tools running on my Linux Mint laptop, deliberately skipping
a Kali Linux VM since I run Linux natively and expected to get most of
what Kali would have given me, or a reasonable substitute, without it.

- **OWASP ZAP**: `snapd` installation failed via apt with "no
  installation candidate." This wasn't a bug, Mint ships a pinning
  file (`/etc/apt/preferences.d/nosnap.pref`) that deliberately blocks
  snap as a matter of project philosophy. Switched to the direct
  installer (`ZAP_2_16_0_unix.sh`), which then failed on a Java
  version mismatch (needed 17+, had 11). Installed `openjdk-17-jre`
  and pointed `INSTALL4J_JAVA_HOME` at it, which resolved it.
- **Nessus**: straightforward `.deb` install and activation via Nessus
  Essentials. The real issue was time, first-run plugin compilation
  (300,000+ plugins) took a long time, and the target being
  Cloudflare-fronted likely meant many plugin checks were hitting WAF
  timeouts rather than completing.
- **OpenVAS/GVM**: three separate failures. Running `openvas` directly
  failed on a missing shared library (`libopenvas_nasl.so.21`), since
  that package is now just a legacy transitional stub; the real
  architecture is `openvas-scanner` + `ospd-openvas` + `gvmd`. Once I
  found the right services, `ospd-openvas` crash-looped because the
  library existed but was installed to `/usr/lib64`, a Red Hat-style
  path the Debian/Ubuntu linker doesn't search by default, a packaging
  mismatch I fixed by registering the path via `/etc/ld.so.conf.d/`
  and running `ldconfig`. Once the service finally started, the
  vulnerability feed sync (`greenbone-nvt-sync`) failed outright with
  a connection timeout to Greenbone's feed server, an outbound
  rsync/port 873 block I never resolved. OpenVAS was never fully
  working; I documented that honestly rather than papering over it,
  with Nessus serving as the working substitute.

On the literature review itself: skipping it does carry real risk, of
missing the right categories of vulnerability to look for rather than
just the ones I already know to check. But I'd already done the
reading, and I already had a working scope in mind: a vulnerability
scan (Nessus standing in for OpenVAS), Nmap, Nikto (all tools I've
used many times before), and manual testing for SQL injection. I was
mildly concerned that skipping Kali would leave me short of expected
tooling, but decided that running natively and getting roughly 90% of
what's expected, or a reasonable facsimile of it, was a defensible
trade against the time cost of standing up and maintaining a VM.

**On the missed seminar.** I have not attended a single NETSEC
seminar. They run in the evening UK time, which lands at midday for me
in Eastern Canada and conflicts directly with my regular work day.
This has been a recurring issue across the whole module, not specific
to this unit. The Unit 6 seminar, the last one, is coming up and I
might actually make that one.
