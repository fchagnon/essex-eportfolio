# Unit 4: Breach Analysis and Mitigation

## Unit Topic

This unit applies techniques from earlier units to review and evaluate
security breaches and formulate responses to typical attacks. It also
reviews the suite of tools in the Kali Linux distribution focused on
security assessment and testing.

## Learning Outcomes

On completion of this unit, I should be able to:

- Describe a typical breach attack.
- Suggest suitable mitigations against typical attacks.
- Evaluate and select appropriate tools from the Kali Linux
  distribution.

## Formative Assignment

**Collaborative Discussion 2 (Week 1): The pros and cons of logging,
the impact of Log4j.** Not completed. I was on vacation during this
unit, running on "essential work only," and while I did the assigned
reading (Berger, 2024; Nyangaresi et al., 2024) since that fit around
vacation time, collaborative discussion posting didn't.

**Scanning and Collaborative Wiki Activity.** Completed the technical
assessment individually; I was unable to locate the actual course
wiki this activity was meant to use, unlike every other formative
activity in the module, which ran through the standard Moodle forum
format. Findings are recorded in
[supercar-showdown-technical-profile.md](supercar-showdown-technical-profile.md),
profiling Supercar Showdown (hack-yourself-first.com) against the
assigned questions (OS, web server, CMS, protection layer, hosting,
open ports, known vulnerabilities, software versions), drawing on the
Nmap, Nikto, ZAP, and Nessus scan data already gathered for the Unit 3
graded assessment.

**Seminar prep (Breach Analysis Case Study).** I read Swinhoe in full.
Note: the syllabus links to "The 15 Biggest Data Breaches of the 21st
Century," but that page has since been updated and retitled "The 20
biggest data breaches of the 21st century" (dated June 2025, now
crediting Leyden, Swinhoe, and Hill), so the syllabus link is
pointing at content that has moved on from what it describes. I did
not complete the formal breach checklist or attend the seminar,
again due to being on vacation, but see Reflection for the case I'd
have chosen regardless, since I lived through its operational
fallout firsthand.

## Reading List

McNab, C. (2017) *Network Security Assessment: Know Your Network*.
3rd edn. Beijing: O'Reilly Media. Chapters 1, 2, 6, and 7.

Orzach, Y. and Khanna, D. (2022) *Network Protocols for Security
Professionals*. Birmingham: Packt Publishing. Part 2, Chapter 9.

Bhingardeve, N. and Franklin, S. (2018) 'A comparison study of open
source penetration testing tools', *International Journal of Trend
in Scientific Research and Development*, 2(4), pp. 2595-2597.

Ajiga, D. et al. (2024) *Designing cybersecurity measures for
enterprise software applications to protect data integrity*.

Swinhoe, D. (2020) *The 15 Biggest Data Breaches of the 21st Century*.
CSO Online. Note: this source has since been updated and expanded;
see Formative Assignment above.

TutorialsPoint (no date) *Kali Linux installation and configuration*.

## Reflection

**Describing a typical breach attack.** If I'd completed the formal
breach checklist, I'd have picked Marriott/Starwood (2018), not for
its scale, but because I was inside its operational fallout as it
happened. I was checking into the Cosmopolitan Las Vegas the week the
breach broke, hosting a conference there. The hotel couldn't check me
in at first, and when they finally did, they put me in a room someone
else was already staying in, because guests weren't actually checking
out; they knew the systems were down and had no reason to rush. That's
a security consequence I hadn't considered before living it: a breach
degrading the operational systems built on top of the compromised
data doesn't just leak information, it breaks the basic mechanics
(checkout, room assignment) that the business runs on, creating its
own secondary physical-security exposure (a guest handed a room key to
an occupied room). We'd also been told, sensibly, to stay off the
conference Wi-Fi, which meant scrapping a planned in-session MS Forms
survey and running the breakout on a low-tech show of hands instead.
Reading about a breach afterward and being inside its blast radius
are genuinely different kinds of understanding.

**Suggesting suitable mitigations.** The Unit 1 history lecturecast
stopped at 2007, and this unit picks up almost exactly where that left
off, breaches like Marriott, Equifax, and the Log4j ecosystem risk in
this unit's own Collaborative Discussion. That continuity across the
module structure is a good design choice I didn't fully appreciate
until reaching Unit 4.

**Evaluating and selecting Kali Linux tools.** Consistent with every
prior unit, I didn't run Kali at all, native Linux Mint with the same
Nmap/Nikto/ZAP/Nessus toolchain covered everything this activity
needed. The technical profile work for Supercar Showdown didn't
surface anything Kali-specific that native tooling couldn't already
answer.
