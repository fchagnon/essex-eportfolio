# Unit 2: Understanding AI and Organisational Risk

## Unit Topic

This unit focuses on how AI interacts with organizations and the risk
that comes with it. It covers why AI and risk management matter, how
risk should be defined in the age of AI, and the opportunities and
challenges the AI revolution presents for organizations. The seminar
reviews how AI is shaping organizational processes and how that, in
turn, affects risk.

## Learning Outcomes

On completion of this unit, I should be able to:

- Understand why AI and risk management matter in today's digital
  environment.
- Analyze the opportunities and challenges presented by the AI
  revolution for organizations.

## Formative Assignment

**Collaborative Discussion 1 (continued).** Peer responses to
classmates' initial posts, focused on the measures that could have
prevented the incidents they highlighted. The prompt and my initial
post are in [Unit 1](../Unit%201/README.md).

**Peer Response 1: Amanda Gravesen.** Amanda argued that the Wi-Fi
mandate and reporting apps described by Hancock et al. (2024) failed
because fishers weren't involved in designing them. She pointed to an
asymmetry: organizations carry responsibility for the tools, while
victims carry the consequences when they fail. I proposed two
design-phase measures that might have prevented those failures. The
first was to start from the need, not the tool. Both interventions
began with a solution and worked backward, reflecting the
techno-optimism Hancock et al. describe, and asking fishers first
would likely have surfaced the Wi-Fi problem immediately. The second
was to build on what already works by funding the local organizations
that already produce the most useful information and hold the trust
that outside developers lack. I agreed with her that consulting
intermediaries still doesn't center the people affected, and pointed
to the Participatory Action Research approach the paper recommends.
Amanda's summary post later drew on both measures.

**Peer Response 2.** Not completed. I misread the requirement as a
single peer response and only caught the error after the unit had
closed. By then the thread had moved on to summary posts, so a late
second response would have added little to the discussion. I chose
to put that effort into the Unit 3 summary post instead.

Full responses and thread summaries:
[collaborative_discussion_1_peer_responses.md](collaborative_discussion_1_peer_responses.md)

**Seminar (30 October 2026).** A review of, and reflection on, how AI
is shaping organizational processes and how that affects risk,
prepared by reading Pattison (2025) Chapters 1 and 2. The tutor worked
through case studies tied to ideas from Pattison's first chapter, and
I contributed to each:

- **Defining risk.** I argued that Pattison's definition (anything
  that could stop an organization reaching its objectives) frames risk
  as purely negative, which conflicts with the book's own call to
  weigh risk against opportunity. ISO 31000's "effect of uncertainty
  on objectives" fits the argument better.
- **The CIA triad and AI.** AI blurs the three tenets because a single
  system can affect confidentiality (training data and outputs) and
  integrity (untrue outputs) at once, so AI risk doesn't box neatly
  into one category.
- **CrowdStrike (2024).** An operational risk more than a technology
  one, because the failed machines had operational roles, with
  financial consequences on top. I also pointed out that a security
  control was the source of the disruption, and classed the supply
  chain angle as third-party risk management.
- **Arup deepfake fraud (2024).** Primarily a financial risk enabled
  by technology. On assessing emerging risks without historical data,
  I argued that a new vehicle like deepfakes changes likelihood, not
  impact, so organizations should control for what they can: make
  large transfers harder, or cap transfer authority to reduce impact.
- **Replit AI agent (2025).** Not a new risk. Swap the agent for an
  untrained human and the missing controls (backups, least privilege,
  blast radius analysis of a non-human identity) are the same. Agents
  can work in production, but only with the safeguards we already
  apply to error-prone humans and a proper software engineering
  pipeline.

Full notes: [seminar_notes.md](seminar_notes.md) ·
Slides: [Unit_2_SRM_October_2026_A.pdf](Unit_2_SRM_October_2026_A.pdf)

## Reading List

Pattison, A. (2025) *Managing AI Risk: A practical approach to
responsibly managing AI with ISO 42001*. Ely: IT Governance Publishing.
Chapter 2, "Building a Risk-Aware AI Strategy" (seminar preparation).

## Reflection

**Understanding why AI and risk management matter.** Nothing in this
unit challenged my thinking. It mostly confirmed what I already see in
advisory work. The clearest example is likelihood. When I ask
organizations how likely an AI-related risk is, they usually can't
answer, because they don't know what the technology is capable of. The
picture only sharpens once incidents like the Arup deepfake make the
news. That's why AI risk management matters now rather than later: an
organization that waits for historical data to assess likelihood will
always be assessing last year's threat. The approach I argued for in
the seminar, controlling for the impact and the ease of a harmful
action rather than trying to predict the next attack vehicle, is the
same one I'd give a client.

My objection to Pattison's (2025) definition of risk also held up
after the seminar. A definition built around what stops an
organization reaching its objectives treats risk as purely negative,
and that doesn't sit well with the book's own case for weighing risk
against opportunity. ISO 31000's "effect of uncertainty on objectives"
makes room for both, so it's the definition I'd rather work from.

**Analyzing the opportunities and challenges of the AI revolution.**
The case studies confirmed a view I came in with: most AI incidents
are old risks arriving through a new vehicle. Replit's agent deleting
live data is a least privilege and backup failure, and it would have
been the same failure with an untrained human in the agent's place.
The Arup fraud is a payment authorization control failure. Even
CrowdStrike, which had nothing to do with AI, shows a risk control
becoming the source of disruption, a trade-off that applies just as
much to AI-based security tooling. The challenge for organizations
isn't usually that AI creates new categories of risk. It's that they
don't apply the controls they already have, because they assume the AI
won't do what an error-prone human might. The opportunity is real,
which is why I argued for adopting autonomous coding tools widely, but
only inside the same engineering discipline (testing, staging,
rollbacks, and human oversight) that we already expect of human
developers.

Where the CIA triad discussion left me is the one place AI does feel
different. A single AI system can affect confidentiality and integrity
at the same time, through its training data and its outputs, which
makes AI risk harder to categorize than risk in a traditional system.
That's a classification problem more than a control problem, and it's
why AI-specific references such as the OWASP Top 10 for LLM
Applications exist.
