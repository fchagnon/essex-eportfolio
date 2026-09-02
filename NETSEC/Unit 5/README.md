# Unit 5: System Logging, Forensic Analysis, and Technological Futures – From Internet Evolution to Generative AI

## Unit Topic

This unit explores the potential future of the internet, examining
current limitations and alternative solutions across technical,
security, social, legal, and privacy dimensions, alongside the growing
influence of generative AI in network security.

## Learning Outcomes

On completion of this unit, I should be able to:

- Describe alternative solutions for the future of the internet,
  focusing on their operation, key features, and potential impact.
- Evaluate the challenges faced by current internet technologies in
  terms of security, privacy, and performance, and explain how
  next-generation solutions aim to overcome them.
- Analyze the social, legal, and ethical implications of
  next-generation internet technologies, proposing integrated
  solutions to address privacy, security, and governance challenges.
- Critically debate the role of generative AI in shaping network
  security, recognizing both its benefits and risks in the context of
  future internet infrastructure.

## Formative Assignment

**Collaborative Discussion 2 (spans Units 4-5): The pros and cons of
logging, the impact of Log4j.** Not completed, in either week. Week 1
fell during my Unit 4 vacation ("essential work only"), and I did not
catch up with the initial post or peer responses during Week 2 either.

**Case Study: Reviewing an Assessment Reporting Template.** Completed.
Reviewed PurpleSec's sample vulnerability assessment report against
three questions: whether it meets NCSC's baseline-for-future-pen-tests
requirement, its two best features, and two things it does poorly. See
Reflection for the full review.

**Seminar prep for Unit 6 (The Debate: Generative AI and its Impact on
Network Security).** This unit's formative activities ask students to
begin preparing for *next* unit's seminar, a team PowerPoint debate
held in Unit 6. Not yet started; will be addressed when reaching Unit
6.

## Reading List

Hertzog, R., O'Gorman, J. and Aharoni, M. (2017) *Kali Linux Revealed*.
Cornelius: Offset Press.

Ding, W., Yan, Z. and Deng, R. (2016) 'A survey on future internet
security architectures', *IEEE Access*, 4, pp. 4374-4393.

## Reflection

**Describing alternative solutions, and evaluating the challenges
facing current internet technologies.** I submitted direct feedback on
this unit's lecturecast, which covered why and how organizations
gather logs, and the security features that can make logs hard to
interpret, but only briefly touched SIEM and didn't cover a trend I
see constantly in my advisory work: SIEM's own billing model is
breaking under its weight. Ingestion fees scale with telemetry volume,
and telemetry volume keeps rising, so organizations I speak with daily
are increasingly priced out of ingesting everything into the SIEM
itself. The architectural response is to shunt event data judged
non-essential for real-time threat detection into a separate security
data lakehouse (tools like Cribl for the routing layer, Snowflake as a
lakehouse destination), which means analysts, and increasingly
agentic tools acting on their behalf, now need to query both the SIEM
and the lakehouse to correlate, enrich, and do root cause analysis.
That's spawned a new category of agentic log intelligence tooling
built specifically to bridge that split. This felt like a meaningful
gap in "why and how we gather logs" content that stops at SIEM as a
single, unified store, when the economics have already pushed the
architecture elsewhere.

**Evaluating and critiquing an assessment reporting template.**
Reviewing PurpleSec's sample report against the NCSC's
baseline-for-future-pen-tests standard, I found it immediately
reusable, structure, methodology, severity-ranked findings, and a full
remediation list all present. There's a genuinely funny bit of timing
here: this case study lands right after our own Unit 3 graded
assignment, and if I'd tried to actually follow this report's format
for that assignment, I'd have blown well past the word count, which is
a recurring tension I hit with academic assignments generally, real
consultancy deliverables and word-count-constrained coursework pull in
opposite directions.

The two things the report does best: the structure and executive
summary are genuinely good (a non-technical reader gets the shape of
the risk in one page), and the remediation section frames
recommendations by impact rather than just severity, "take these
actions across 9 hosts and resolve 20% of all vulnerabilities" is a
much more actionable framing than a flat severity-sorted list, because
it tells the reader where the effort-to-payoff ratio is best.

Two things done poorly: the Security Policy & Configuration section is
a hanging chad, it's not connected to any actual finding in the
report. A policy section is genuinely warranted in a template like
this, since policy failures (poor patch management process, missing
security awareness training, insecure development practices) are
often the root cause behind a list of individual technical findings.
But this version just drops in generic best-practice password and
lockout settings with no link back to what was actually found; if the
engagement had turned up evidence of weak account policy contributing
to exploitation, this section should say so and recommend closing that
specific gap, not float free as boilerplate. Second, the report drowns
in raw tabular data, pages and pages of individual KB-article rows.
I'd summarize those tables in the body and move the full raw listing
to an appendix, which would also better model the presentation
standard our own Unit 3 assignment brief explicitly asked for
(concise, standalone reports, appendices for supplementary detail
only, not to extend the core report).
