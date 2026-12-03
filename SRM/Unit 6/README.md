# Unit 6: The Role of AI in Risk Management

## Unit Topic

This unit focuses on how AI-based techniques can be integrated into
the risk management process, using a case study to discuss how this
can be achieved. It explores how Natural Language Processing (NLP)
improves the efficiency and accuracy of risk assessment, the role of
AI-powered data analytics in risk prediction and business continuity,
and why holistic risk management strategies need to integrate multiple
AI technologies beyond NLP. The unit closes with the submission of the
Mid-Module Assessment.

## Learning Outcomes

On completion of this unit, I should be able to:

- Analyze how NLP tools transform traditional risk assessment by
  automating data processing and improving decision-making accuracy.
- Evaluate the potential of AI-driven data analytics to predict
  emerging risks and ensure resilience in business operations.
- Appraise the need for multi-technology integration in AI risk
  management strategies, considering both opportunities and
  limitations.

## Formative Assignment

**Seminar.** Originally scheduled for Friday 27 November and postponed
to Tuesday 1 December 2026, when I was the only student in
attendance. Preparation was the Kalogiannidis et al.
(2024) case study of AI in predictive risk assessment for business
continuity in Greece. The seminar questions, with my prepared answers
to be recorded here, are:

1. How does NLP improve the efficiency and accuracy of risk assessment
   processes in businesses?

   NLP's clearest contribution is efficiency. It can read unstructured
   sources at a volume no risk team can match (incident reports,
   contracts, regulatory updates, threat intelligence, news) and apply
   the same criteria every time, which also improves consistency.
   Kalogiannidis et al.'s (2024) respondents agreed: 70.2% said NLP
   speeds up risk assessment, 79.2% that it identifies risks more
   accurately than traditional methods, and 83.1% that it improves
   consistency. But these are perceptions, not measurements. The study
   never compares NLP-assisted assessment against a baseline, so the
   accuracy claim rests on what respondents believe. In the paper's
   own regression, NLP was one of the weakest predictors of business
   continuity, and its reported t-value (1.104) doesn't support
   statistical significance. My answer is that NLP reliably improves
   efficiency, but improves accuracy only when its outputs are
   validated by people with context, the human-in-the-loop oversight
   Pattison (2025) calls for. Without that, faster assessment just
   means AI can "accelerate the speed of failure" (Pattison, 2025,
   Chapter 3).

2. In what ways can AI-powered data analytics enhance risk prediction
   and support business continuity in a dynamic corporate environment?

   This was the study's strongest finding. AI-powered data analytics
   had the largest standardized effect on business continuity
   (β = 0.650), and 70.1% of respondents said it identifies emerging
   risks more quickly. The mechanism is lead time.
   Continuous analysis of operational and security telemetry, with
   anomaly detection and correlation across sources, surfaces
   emerging risks earlier than periodic assessment can, and earlier
   warning gives more time to act before a disruption. That moves risk
   assessment from a scheduled exercise to the continuous monitoring
   Pattison (2025) describes. Two limits apply. First, analytics is
   only as good as the organization's data and inventory, and
   Pattison asks bluntly, "Do we know what data and Information we
   own, and do we know where it all is?" Second, prediction learns
   from history, so it's weakest against novel threats, the same
   problem we discussed with the Arup deepfake in Unit 2. Predictions
   also need business context to be useful. In our Part A report, we
   argued that findings should be weighted by asset criticality and
   business impact, and the same applies here: a predicted risk
   matters in proportion to the critical function it threatens.

3. Why is it important for businesses to integrate multiple AI
   technologies, beyond just NLP, into their risk management
   strategies?

   Because business continuity depends on the whole chain, not one
   link. Each technology in the study covers a different stage: NLP at
   intake, analytics at detection and prediction, predictive
   maintenance for operational assets, and AI in incident response for
   recovery. A strong early-warning capability doesn't help much if
   the response is still slow and manual, and in the study, AI in
   incident response planning was the most significant predictor
   (t = 11.03). The model also has a large intercept (61.35), which
   the authors read as other factors outside the model influencing
   business continuity. I'd go further: most of what keeps a business
   running is still people, process, and plans. So integration should
   mean bringing AI into the existing risk management system, in line
   with Pattison's (2025) advice to integrate an AI management system
   into existing management systems ("evolution, not revolution"),
   rather than stacking tools. Integration has limits as well. Each
   added technology expands the attack surface (data poisoning and
   adversarial inputs), adds cost and skills demands, and increases
   complexity. As Pattison (2025, Chapter 3) puts it, "The more
   complicated the plumbing, the harder it is to find a leak."

**Critical appraisal of the case study.** While preparing, I found
several internal inconsistencies in Kalogiannidis et al. (2024) to
raise at the seminar:

- **Sample size.** The paper reports 360 respondents, but almost all
  of the percentages in Tables 2 and 3 are consistent with about 77
  respondents (multiples of 1/77, such as 1.3%, 2.6%, and 6.5%), not
  360.
- **Totals.** One row in Table 3 (AI supporting a proactive approach)
  sums to 109%, and Table 1 gives a total of 320 for two categories
  whose counts add up to 360.
- **Significance.** NLP (t = 1.104) and predictive maintenance
  (t = 1.17) are reported as significant at p = 0.002 and p = 0.011,
  but with roughly 355 degrees of freedom those t-values correspond
  to p ≈ 0.27 and p ≈ 0.24. By the paper's own 0.05 threshold,
  neither is significant.
- **Model fit.** With R² = 0.584, four predictors, and 360
  respondents, the adjusted R² should be about 0.58, not the 0.501
  reported.
- **Design.** Every finding comes from Likert-scale perceptions of
  technology specialists, not from measured outcomes, so the study
  shows that specialists believe AI improves risk assessment, not
  that it does.

None of this means the conclusions are wrong. It does mean the paper
supports a weaker claim than its abstract makes, which is itself a
risk assessment lesson: check the evidence behind a confident
finding before you build on it.

**Seminar takeaways (1 December 2026).** The tutor revisited the risk
management process through ISO 31000 (principles, framework, and
process), Deming's Plan-Do-Check-Act cycle, and Hopkin's RASP model
(architecture, strategy, and protocols), then traced the evolution of
risk management from classical, siloed practice to the current AI era
before turning to the case study and examples from each AI category.
Being the only student made it a two-way discussion, and my
contributions were:

- **Defining risk management.** ISO 31000's definition (coordinated
  activities to direct and control an organization with regard to
  risk) is clear. The hard part is what you do with it, starting with
  getting an organization to identify its own risk tolerance.
- **Risk appetite and AI.** Frameworks usually need an experienced
  practitioner to bring them into practice, and agreeing on a risk
  appetite is difficult when a leadership team ranges from a CEO who
  likes to move fast to a CFO who sees every risk as cost. That has a
  direct implication for AI: we can't train a model to apply a risk
  decision framework if we can't define that framework ourselves.
  Humans trusted with a decision have agency, and those who aren't
  trusted get procedures. Handing decisions to AI means writing the
  criteria down, which is why I'm cynical about how this is applied to
  models today.
- **Where traditional risk management falls down.** It tends to be
  static. The frameworks have the structure, but organizations rarely
  revisit their risk posture as fast as the environment changes, for
  example after economic shifts, political changes, or a sudden round
  of tariffs.
- **Evidence for investing in AI.** The strongest case is information
  volume. If a risk team can't keep up with what it needs to assess,
  AI is a good fit, but I'd want proof that it produces good summary
  output to support the decision.
- **The case study's evidence.** When the tutor presented the
  predictive maintenance results, I pointed out that they're
  perceptions, not measurements. They're still useful as a pulse
  check, and the interesting signal is where opinions split: the
  equipment lifespan item drew both the most strong disagreement and
  the most strong agreement, while no one strongly disagreed with
  being satisfied overall. Respondents seemed to accept AI in
  predictive maintenance without believing it ticks every box.
- **Automation versus AI.** Threshold-based maintenance alerts are
  deterministic automation, which has been called AI for twenty years.
  Real AI predictive maintenance weighs several factors and reaches a
  conclusion with a confidence level, and it's a genuine risk decision
  with two failure modes: a missed failure (false negative) or a
  technician sent out for nothing (false positive).
- **Integrating multiple AI technologies.** Each technology is good at
  some things and poor at others. Analytics learns from history but
  struggles with novel threats, so something else, often a human, has
  to cover the gap. Asking whether to use AI for risk management is
  like asking whether to use transportation to get to work: it depends
  on the problem you're trying to solve, and an organization with
  several risk management problems may need several AI use cases.

## Assessed Component

**Mid-Module Assessment** (due 30 November 2026; submitted 29 November
2026), in two parts, assessed against two module learning outcomes:
critically analyzing security risks, threats, and vulnerabilities,
accounting for the current threat landscape and the role of AI in
enhancing risk detection; and synthesizing information from multiple
sources, including AI-driven risk analysis tools and online security
resources. Both parts follow the same structure: case study context,
threat landscape review, AI-driven risk detection (at least two AI
tools or approaches), synthesis, and recommendations.

**Part A: Group research report.** Weighting: 20%. Word count: 1,000
words.

Full report: [Part A - Group A Research Report.docx](Part%20A%20-%20Group%20A%20Research%20Report.docx)

*Proactive Cybersecurity Risk Management in the Finance Sector:
Evaluating AI-Driven Vulnerability Discovery and AI-Assisted Attack
Path Analysis.* Written with Reem Al Emadi and Oliver Annett, with me
as group leader. Most banks already use AI to detect attacks in
progress, so we focused on the step before a breach: finding and
fixing the most dangerous weaknesses first. The threat landscape
review argued that AI mainly increases the speed and scale of existing
attacks (ransomware, vulnerability exploitation, social engineering)
while making defensive AI itself a target for data poisoning and
evasion. The two approaches we evaluated were AI-driven vulnerability
discovery, using Anthropic's Claude Mythos through Project Glasswing,
and AI-assisted attack path analysis, drawing on Song, Choi and Kim's
(2025) graph attention network research and Tenable One. Our synthesis
was that the two reinforce each other. Discovery finds weaknesses
(including in-house zero-days that have no CVE data), and attack paths
show which of them chain into routes to critical systems, in line with
Reason's Swiss cheese model. CISA's SSVC then turns that into
consistent remediation decisions. The five recommendations covered
governance under ISO/IEC 42001 and DORA, predefined decision criteria,
human oversight and ethics, asset data quality, and piloting before
scaling. The closing argument was that AI doesn't speed up
remediation; it makes it risk-aware.

As group leader, I divided up the work and coordinated the group on
Telegram. The draft went through several rounds of shared editing to
bring it within the 1,000-word limit while keeping the critical
analysis.

*(Grade and feedback to be added)*

**Part B: Individual report.** Weighting: 20%. Word count: 1,000
words.

Full report: [Part B - Individual Research Report.docx](Part%20B%20-%20Individual%20Research%20Report.docx)

*Proactive Cybersecurity Risk Management in the Higher Education
Sector: Evaluating AI-Driven Vulnerability Discovery and AI-Assisted
Attack Path Analysis.* Part B applies the group's two approaches to a
different sector, so I took them into higher education, where
education ransomware attacks hit a record in October 2026 and
Vanderbilt University was attacked in November. Universities that
receive US federal student aid must also comply with the GLBA
Safeguards Rule. Peer-reviewed research on the sector is scarce, so
the report draws on industry and incident data. The threat landscape
centered on identity: phishing and compromised credentials start most
higher education ransomware incidents, and agentic offensive
frameworks such as ARTEX now chain stolen credentials and exploits at
machine speed.

The evaluation was more skeptical than in Part A. Mythos is now open
to universities through Anthropic's Cyber Verification Program, but no
university has published results, thinly staffed campus teams lack the
expertise to validate its findings, and its phishing-resistant MFA
requirement is a barrier where weaker MFA predominates. For attack
path analysis, I found that Song, Choi and Kim's accuracy fell from
93% to 63% as networks grew denser, and that Tenable markets its
attack path capability as AI-powered while its documentation
describes graph analytics, the gap between AI marketing and capability
that Pattison (2025) warns about. The synthesis applied SSVC, using
Vanderbilt's restoration priorities (payroll, admissions, course
registration, and public safety) to define mission impact, and
concluded that AI doesn't shorten the remediation queue, it orders it.
The six recommendations put identity first and added shared or
managed services to supply the validation expertise campuses lack.

*(Grade and feedback to be added)*

## Reading List

Popov, G., Lyon, B.K. and Hollcroft, B.D. (2022) *Risk Assessment*.
2nd edn. London: Routledge. Chapter 3, "Risk Assessment Fundamentals"
(review).

Kalogiannidis, S., Kalfas, D., Papaevangelou, O., Giannarakis, G. and
Chatzitheodoridis, F. (2024) 'The role of artificial intelligence
technology in predictive risk assessment for business continuity: a
case study of Greece', *Risks*, 12(2), p. 19. Available at:
https://doi.org/10.3390/risks12020019 (seminar preparation;
[PDF](risks-12-00019.pdf)).

## Reflection

**Working with the group.** Each member completed their assigned
part, and the collaboration that shaped the final report came largely
from Reem. She was very productive and worked well with others. Her
professional background in vulnerability management showed in the
supporting material she brought to Part A, including the FINRA and
Song, Choi and Kim sources that strengthened our evidence. Her edits
to cut the draft to 1,000 words kept the original arguments intact,
and when I proposed cutting the integration proposal from the
synthesis, she made a good case for keeping it as the core of our
critical analysis. She also made sure that the whole document, not
just the citations, followed Harvard formatting, and she did me the
favor of checking that my Part B followed the same convention, which
I appreciated. Leading a group where the work couldn't be split into
self-contained roles meant relying on that kind of initiative, and I'd
be happy to work with Reem again. At the Unit 6 seminar, the tutor mentioned
complaints from other groups about members not contributing equally.
I was glad to be able to report that ours had gone well.

**Taking the group's work into a new sector.** Part B was where the
group's conclusions got tested. In finance, the two approaches looked
strong. Banks have the staff, budgets, and regulatory pressure to act
on what AI discovery and attack path analysis find. Moving the same
approaches into higher education exposed how much of that strength
came from the sector rather than the tools. Universities have open
networks, decentralized IT, thin security teams, and weaker MFA, and
each of those undercuts a tool that depends on reliable inventories
and expert validation. The tools didn't change between the two
reports, but my assessment of them did, which is a good illustration
of the point that risk is always contextual.

Researching Part B also sharpened my skepticism about vendor claims.
Tenable markets its attack path analysis as AI-powered, but its own
documentation describes graph analytics mapped to MITRE ATT&CK, not
the learned approach in the research literature. Pattison (2025)
warns about exactly this gap between AI marketing and capability, and
for a sector where most of the evidence is vendor-published, checking
what a product actually does became part of the risk assessment
itself.

**A live case study.** From Friday 27 November to the time of writing,
Turnitin, the module's submission tool, has been out of commission
because of a cyber attack. So the week I was writing a report on cyber
risk in higher education, that risk showed up in a system I depended
on. It reinforced Part B's argument from the user's side: an outage at
a single third-party platform was enough to disrupt the university's
assessment process, with very little warning.
The same concentration of dependency on a few widely used platforms
is what makes AI-driven discovery in shared software, like the
Microsoft and Linux Foundation code Glasswing partners maintain,
valuable to institutions that could never run it themselves.

**The seminar.** The session sharpened a theme that has run through
the whole module for me. Every time the discussion reached the point
of handing a decision to AI, it came back to the same prerequisite:
the organization has to know its own risk criteria first. Risk
appetite is hard enough to agree on among humans, and a model can
only apply the criteria it's given. That's why my prepared answers
and my seminar comments both ended up in the same place. NLP and
analytics clearly add speed and scale, but whether they add value
depends on the problem, the data, and human validation of the output.
The case study reinforced the point from the evidence side: a survey
of perceptions can show that practitioners are comfortable with AI,
but it can't show that AI made their risk decisions better.
