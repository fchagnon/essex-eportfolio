# Unit 1: An Introduction to Security and Risk Management

## Unit Topic

This unit provides the foundational vocabulary for studying security
risk management. It compares a number of definitions of risk, sets out
how threats and vulnerabilities relate to risk, gives an overview of the
risk management process, and introduces the distinction between
qualitative and quantitative risk assessment, both of which later units
develop in more depth.

The unit reviews common definitions of security and risk management,
introduces core security and risk management concepts, and discusses
the risk management process. A lecturecast covers the same ground,
including an overview of common risk standards and how to choose among
them for a given situation.

## Learning Outcomes

On completion of this unit, I should be able to:

- Discuss the various definitions of risk.
- Explain how to assess, qualify, and mitigate risks.
- Describe various approaches to quantify and qualify risks.
- List common security and risk standards and select the appropriate
  one(s) for a given situation.

## Formative Assignment

**Collaborative Discussion 1: Technology Built Without the Communities
It Aims to Protect.** This discussion opens in Unit 1 and runs through
Unit 3 (initial post, peer responses, summary post). The case study is
Hancock et al.'s (2024) study of data and digital technology in
maritime human rights investigations, which found that these tools
could introduce or aggravate risks to fairness and accountability. The
prompt asked what specific risks arise when technological solutions
are developed without direct input from the communities they aim to
protect, and how those risks can be mitigated in the design phase.

My initial post carried the paper's findings over to a parallel
setting: employer monitoring of remote knowledge workers. I identified
four risks that map across from the maritime case. The first is
proxies mistaken for outcomes, where activity telemetry misses
off-platform work just as AIS misses small vessels. The second is
judgment without context. The third is disconnected implementers,
where IT deploys vendor defaults at HR's request without consulting
the people being measured. The fourth is transparency without
accountability, illustrated by Ontario's electronic monitoring
disclosure rule (Employment Standards Act, 2000, s. 41.1.1), which
creates no right to refuse and no limit on use. Because full
consultation isn't always possible (some monitoring is legitimately
covert), the mitigations I proposed were built for an imperfect
environment: consult on the rules rather than the instance, as German
works council law already requires; treat data as a lead, not a
verdict; and run a retrospective impact assessment for tools that
arrive through a license renewal, drawing on Pattison's (2025) point
that risk frameworks can't be bolted on after the fact.

Donald Duodu replied with data minimization (a DPIA before
monitoring, team-level reporting, and retention limits) and asked
whether a works council could work without a legal mandate. I argued
that a voluntary council would be purely advisory, much like the GRC
function Pattison (2025) describes, and suggested making consultation
a documented step in the DPIA so that skipping it leaves an audit
trail. I also pointed out that the NIST SP 800-30 version he cited had
been superseded by Rev. 1 (2012), and confirmed that his point still
held. Oliver Springer added the digital divide as a common thread
between the two settings.

Full post and replies: [collaborative_discussion_1.md](collaborative_discussion_1.md)

**Mid-Module Assessment: team formation.** Teams were formed in this
unit for the Part A group research report due in Unit 6. My group was
Reem Al Emadi, Oliver Annett, and me, with me as group leader. We
connected on Telegram and used it for all our communication. We didn't
draw up a formal team contract. The assignment wasn't modular enough
to assign specific roles or self-contained pieces, so it came down to
dividing up the work, which I did as group leader.

## Reading List

Pattison, A. (2025) *Managing AI Risk: A practical approach to
responsibly managing AI with ISO 42001*. Ely: IT Governance Publishing.
Chapter 1, "Understanding AI and Organisational Risk."

Hancock, J., Hui, R., Singh, J. and Mazumder, A. (2024) 'Trouble at
sea: data and digital technology challenges for maritime human rights
concerns', *Proceedings of the 2024 ACM Conference on Fairness,
Accountability, and Transparency (FAccT '24)*. New York: ACM.
Available at: https://doi.org/10.1145/3630106.3658950
([PDF](3630106.3658950.pdf))

## Reflection

**Discussing the various definitions of risk.** Workplace monitoring
made a useful parallel to the maritime case because it shows how much
a definition of risk depends on whose objectives you start from. From
the employer's side, monitoring is a response to a risk: staff who
aren't productive. From the employee's side, the monitoring is the
risk. Pattison's (2025) point that decisions should be made "for the
business and for those affected" is the bridge between the two, and
it's the line I closed my initial post on.

**Explaining how to assess, qualify, and mitigate risks.** My view on
workplace monitoring didn't shift over the discussion. I believe
workplaces should be outcomes-focused. Monitoring what staff are doing
manages people rather than work, and work is measured in output and
outcomes. In many cases the means don't matter if the ends are
achieved. That's really the "proxies mistaken for outcomes" risk from
my initial post, turned into a position: activity telemetry fails as a
risk measure because it assesses the wrong thing. There are
exceptions. Some work has procedures that have to be followed, and
there the means do matter. But adherence to a procedure can be
monitored without spying on which websites people visit. That
distinction is what makes my "consult on the rules, not the instance"
mitigation workable, because the rules can target the procedure, not
the person.

Donald's reply reinforced the position rather than challenging it.
Data minimization, team-level reporting, and retention limits all
reduce harm by collecting less in the first place, which is the same
instinct pointed at the data instead of the measure.

**Common security and risk standards.** The discussion pulled in more
regulation than standards: Ontario's electronic monitoring disclosure
rule, Germany's works council co-determination, and the UK ICO's
expectation of a DPIA. Comparing them sharpened the difference between
transparency and accountability. Ontario requires employers to tell
staff they're being monitored, but gives them no say in it, while the
German model gives employees a voice the employer can't simply
overrule. Checking Donald's NIST SP 800-30 citation and finding it had
been superseded by Rev. 1 was a small reminder that standards are
versioned documents, and that citing the current version matters even
when the substance hasn't changed.
