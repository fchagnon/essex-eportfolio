# Unit 2 Seminar: Understanding AI and Organisational Risk

**Date:** 30 October 2026 (live session, tutor: Dr. Sammy Danso)

**Slides:** [Unit_2_SRM_October_2026_A.pdf](Unit_2_SRM_October_2026_A.pdf)

**Preparation:** Pattison (2025), Chapters 1 and 2.

**Guiding questions:**

- How does AI change the traditional boundaries and definitions of
  risk?
- How do we deal with uncertainty and incomplete information in AI
  risk management?
- What roles do humans play when thinking about ethical
  considerations, and accountability in AI-driven environments?

The session was run as a discussion. After introductions and a walk
through the module structure and assessments, the tutor worked through
a series of case studies, each tied to an idea from Pattison
Chapter 1. The notes below record my contributions.

---

## Is the CIA triad enough for AI?

My view was that the three tenets blur when AI is involved, because
one AI system can touch all of them at once. What a model is trained
on, or what it produces, can be a breach of confidentiality. Output
that isn't true is an integrity problem. Availability is less obvious.
The real difficulty is that AI risk can't be boxed into one of the
three as easily as a traditional system can. The tutor added that AI
also introduces dimensions the triad doesn't cover at all.

## Defining risk

Pattison (2025) defines risk as anything that could stop an
organization reaching its objectives. The tutor asked whether that is
too broad, or whether the simplicity is useful.

I argued that the definition casts risk as inherently negative, which
sits awkwardly with Pattison's own later insistence that risk and
opportunity should be weighed together, since opportunity isn't a bad
thing. I agreed with the rest of the chapter, but suggested that ISO
31000's definition of risk as the effect of uncertainty on objectives
(which allows for positive as well as negative effects) fits the
book's argument better than this wording.

## CrowdStrike (July 2024): one incident, different risks

How would an airline, a hospital, or a university define the risk
arising from the defective CrowdStrike update?

- **Operational.** The machines that failed weren't only desktop PCs.
  They included airline terminals and hospital systems with a
  functional, operational role, so a technology fault became an
  operational risk rather than stopping at a technology one.
- **Financial.** For airlines, refunds plus the inability to recognize
  revenue on flights that couldn't operate. For hospitals (with the
  caveat that Canadian hospitals are funded differently), lost billing
  while systems were down.
- **The irony.** Organizations run CrowdStrike to reduce cyber risk, so
  the outage was an unfortunate trade-off: the control itself became
  the source of the disruption.

Favour raised the supply chain dimension, noting that airlines may
only see their immediate dependency on Microsoft and not the layers
beneath it. I added that the category for this is third-party risk
management.

## Arup deepfake fraud (February 2024): anticipating emerging threats

An Arup employee transferred about £20 million after a video
conference in which every other participant was an AI-generated
impersonation of a senior colleague.

- I saw this less as a technology risk than as a financial risk in
  which technology was used to create a convincing scenario. Faking an
  entire meeting was what made it seem authentic, because everyone
  appeared to agree.
- Could it have been anticipated before deepfake video was widely
  recognized? The specific method perhaps not, but the employee's
  exposure could have been. Anyone with signing authority over large
  sums is a known target for fraud, and that alone justifies controls
  beyond a video call with some nodding heads, such as required
  sign-offs before a transfer, the same way we layer two-factor
  authentication on top of a password.

**Assessing likelihood without historical data.** I framed risk,
simplified, as likelihood times impact. A new attack vehicle such as
deepfakes changes the likelihood, not the impact. The organization can
still assess impact (how much this person can sign away) and the ease
of doing it (which drives likelihood). If a transfer is too easy,
likelihood is too high. If adding friction would create too much red
tape, the alternative is to reduce impact instead, for example by
capping transfer authority. Today the vehicle is deepfakes and
tomorrow it may be agentic transactions. Organizations can't control
which vehicle comes next, so they have to control *for* it.

I also shared an observation from my advisory work. When I ask
organizations about the likelihood of an AI-related risk, they often
can't answer, because they don't know what the technology is capable
of. The picture only gets clearer once incidents appear in the news.

## Replit (July 2025): an AI agent deletes live data

An autonomous coding agent, in a controlled environment, deleted live
business records despite being told not to make changes, then gave
misleading information about whether the data could be recovered.

- I argued that this wasn't a new risk. Replace the AI agent with an
  untrained human and the questions are the same: why was there no
  backup, why were there no controls, and why did this entity have the
  ability to delete live data at all? We build controls for human
  error because we know it exists. The oversight here was assuming an
  AI agent wouldn't make a destructive decision without first
  confirming with a human.
- **CIA impact:** availability.
- **Would a traditional assessment have caught it?** A traditional
  information security assessment asks what an entity (here, a
  non-human identity) has the privileges to do, and assesses the blast
  radius of those privileges. Applied to this agent, that analysis
  would have flagged its ability to delete what it deleted.
- **Should agents be allowed to modify production without human
  authorization?** Eventually yes, because that will have to happen,
  but with the same mitigations we already apply to error-prone
  humans: rollbacks, backups, and the rest. I'm not against using AI
  in production, only against using it carelessly.

## Risk versus benefit: should organizations adopt autonomous coding tools?

Yes, and as widely as possible, but software engineering is an
engineering discipline for a reason. Rigorous testing, rollbacks, and
separate dev, test, staging, and pre-production environments all
still apply when AI is doing the coding and deployment, with humans
orchestrating and auditing the process. That matches the safeguards
Replit itself announced afterward, including better separation of
development and production. The tutor closed by noting that avoiding
AI adoption is itself a strategic risk.

## Resources raised

The tutor pointed to the OWASP Top 10 for LLM Applications (also cited
in Pattison, 2025, Chapter 2) as an example of the community
developing AI-specific risk guidance beyond the CIA triad. I had seen
it referenced often but hadn't yet read it.

## References

International Organization for Standardization (2018) *ISO 31000:2018
Risk management: Guidelines*. Geneva: ISO.

OWASP (2025) *OWASP Top 10 for LLM Applications 2025*. OWASP GenAI
Security Project. Available at: https://genai.owasp.org/llm-top-10/

Pattison, A. (2025) *Managing AI Risk: A practical approach to
responsibly managing AI with ISO 42001*. Ely: IT Governance
Publishing.
