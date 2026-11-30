# Collaborative Discussion 1: Technology Built Without the Communities It Aims to Protect

**Case study:** Hancock, J., Hui, R., Singh, J. and Mazumder, A. (2024)
'Trouble at sea: data and digital technology challenges for maritime
human rights concerns' ([PDF](3630106.3658950.pdf)).

**Prompt:** One of the findings from Hancock et al. (2024) suggests
"uses of data and technology could introduce or aggravate risks to
fairness and accountability within human rights investigations."
What specific risks arise when technological solutions are developed
without direct input from the communities they aim to protect, and how
can these risks be mitigated in the design phase?

The discussion runs across Units 1 to 3: an initial post (Unit 1),
peer responses (Unit 2), and a summary post (Unit 3).

---

## Initial Post

*Posted 22 October 2026*

Hancock et al. (2024) find that data and technology built at a distance
from their affected communities can introduce or aggravate risks to
fairness and accountability. They do this through the lens of maritime
human rights, but the same risks could be drawn in other similar
scenarios; namely employer monitoring of remote white collar knowledge
workers. The stakes are far lower, but the risks look strikingly
similar when the people being monitored have no input.

**Proxies mistaken for outcomes.** Tools measure what is easy to
capture. AIS misses small vessels, and in the same way activity
telemetry from tools like Microsoft 365 Viva Insights, or Worktime
misses off-platform work such as reading, phone calls, and 1:1
mentoring. A missing signal gets read as missing value, which mirrors
the "false sense of bright spots" that maritime practitioners described
(Hancock et al., 2024, p. 8).

**Judgment without context.** Practitioners called context and human
expertise "indispensable" for interpretation (Hancock et al., 2024,
p. 8). A manager reading an idle-time graph cannot tell a deep work
session from a prolonged coffee break. Pattison (2025) warns that
automated outputs "may not consistently match the decisions a human
would make."

**Disconnected implementers.** Hancock et al. (2024) describe tool
developers and users who rarely communicate. In many enterprises, IT
deploys the tool vendor's defaults at HR's request without consulting
the employees who will be measured.

**Transparency without accountability.** Ontario requires larger
employers to disclose electronic monitoring (Employment Standards Act,
2000, s. 41.1.1), but the requirement creates no right to refuse
monitoring and places no limit on how the employer uses the data
collected.

### Design-phase mitigations

The reality is that full consultation is not always possible. Revealing
how and when people are watched changes their behavior, and some
monitoring, such as an insider-threat investigation, is legitimately
covert. Hancock et al. (2024, p. 7) note that consent-based monitoring
captures "only the vessels that are willing to install cameras," which
are rarely the worst offenders. Mitigations therefore have to work in
an imperfect environment:

**Consult on the rules, not the instance.** Employees, or a proxy such
as a works council or union, should help define what is collected and
why, without learning who is targeted (Pattison, 2025). German law
already requires this (Betriebsverfassungsgesetz, s. 87(1) no. 6).

**Treat data as a lead, not a verdict.** Investigators relied on local
partners to interpret remote data (Hancock et al., 2024, p. 8). In the
same way, telemetry should prompt a human review with context, and
covert analysis should require a documented justification.

**Assess what is already deployed.** Pattison (2025) warns that risk
frameworks cannot be implemented "after the fact," yet tools like
Microsoft Copilot often arrive through a license renewal. When that
happens, a retrospective impact assessment with scheduled reviews is
the practical fallback.

Pattison (2025) argues that decisions should be made "for the business
and for those affected." Monitoring designed without the monitored
tends to serve only the first group.

### References

Betriebsverfassungsgesetz (1972) *Works Constitution Act*. Germany,
s. 87.

Employment Standards Act, 2000, S.O. 2000, c. 41. Ontario.

Hancock, J., Hui, R., Singh, J. and Mazumder, A. (2024) 'Trouble at
sea: data and digital technology challenges for maritime human rights
concerns', *Proceedings of the 2024 ACM Conference on Fairness,
Accountability, and Transparency (FAccT '24)*. New York: ACM. Available
at: https://doi.org/10.1145/3630106.3658950

Pattison, A. (2025) *Managing AI Risk: A Practical Approach to
Responsibly Managing AI with ISO 42001*. Ely: IT Governance Publishing.

---

## Replies to My Initial Post

**Donald Duodu** (22 October 2026) found the proxies-versus-outcomes
point the strongest, from seeing activity dashboards treated as
performance measures in his own work. He built on the mitigations with
data minimization: a DPIA before monitoring starts and collection
limited to a stated purpose, per the ICO's guidance on monitoring
workers, plus team-level rather than individual reporting and
retention limits on raw data. He also suggested making human review a
mandatory process step and cited NIST SP 800-30 in support of
scheduled reassessment. He asked whether a works council model could
work without a strong union presence, or whether it would need to be
required by law.

**Oliver Springer** (27 October 2026) compared the difficulty of
turning individual data points into actionable insight with the
challenges faced by intelligence agencies, which have had to recognize
the value of localized insight (Kerr et al., 2005). He identified the
digital divide as a common thread: employees in the Global North are
often underinformed about workplace monitoring (Bunwaree et al.,
2025), while digital access at sea and in the Global South is limited.
He argued that participation and digital education are needed
alongside any technical solution.

## My Reply to Donald

*Posted 23 October 2026*

Hi Donald,

Thanks for this. Data minimization and team-level reporting are a
strong addition, because they reduce the harm before anyone interprets
the data. Retention limits matter too, since a graph that has been
deleted can't be misread six months later.

In my opinion a voluntary council would struggle to be effective. The
German model is strong because co-determination gives employees a say
that the employer cannot simply overrule. Without that right, the
council is purely advisory, much like the GRC function Pattison (2025)
describes, whose role is "to ensure that the business understands the
risk and makes an informed decision" while the business itself decides.
But such advice can be ignored when it is inconvenient. So without a
legal mandate with teeth, a realistic middle ground might be to make
consultation a documented step (a compliance mandate) in the DPIA you
mention, so that skipping it leaves an audit trail.

One small note: SP 800-30 was revised in 2012 as Guide for Conducting
Risk Assessments (Rev. 1). I checked, and the revision maintains the
assessment as a formal step, so your point holds with the newer
version too.

### References

Joint Task Force Transformation Initiative (2012) *Guide for
Conducting Risk Assessments*. NIST Special Publication 800-30
Revision 1. Gaithersburg, MD: National Institute of Standards and
Technology.

Pattison, A. (2025) *Managing AI Risk: A Practical Approach to
Responsibly Managing AI with ISO 42001*. Ely: IT Governance Publishing.
