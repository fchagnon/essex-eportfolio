# Unit 4: Auditing AI Systems

## Unit Topic

This unit explores the evolving world of IT and AI audits, comparing
traditional approaches with emerging practices to understand their
risks, challenges, and opportunities. It covers the scope and methods
of traditional IT audit, the unique challenges and scope of AI audit,
and the evolving practices and competencies in AI auditing.

## Learning Outcomes

On completion of this unit, I should be able to:

- Differentiate between traditional IT audits and AI audits.
- Evaluate risks and considerations in auditing IT and AI systems.
- Apply critical thinking to emerging audit practices.

## Formative Assignment

**Seminar (13 November 2026).** I wasn't able to attend because of a
work commitment at the same time. The seminar questions were:

- How can organizations effectively align their AI strategy with
  governance frameworks to ensure ethical, transparent, and compliant
  AI deployment when integrating AI across diverse functions?
- What best practices and tools can organizations adopt to identify,
  assess, and mitigate risks related to bias, privacy, and
  explainability throughout the AI lifecycle?

The slides revisited the Arup deepfake and the limits of the CIA
triad from Unit 2, this time asking which dimensions are missing for
AI (bias, fairness, explainability, accountability, and safety) and
whether organizations should adapt existing frameworks or build new
ones. They then covered the gap between confidence and maturity in AI
governance (Schellman research finding that 74% of enterprises say
they're ready for an AI governance audit, but only 27% report fully
matured programs), and three audit case studies: the New York State
Comptroller's finding that enforcement of New York City's Local Law
144 on AI hiring audits was ineffective, the Mobley v. Workday
discrimination claims (with the lesson that vendor compliance isn't
organizational compliance), and Deloitte Australia's partial refund
for a government report containing AI-generated errors it hadn't
disclosed. The second half compared traditional IT audit with AI
audit, drawing on Sayles (2024) Chapter 18.

I reviewed the session afterward from the transcript. The tutor's
framing of the comparison was that AI audit extends traditional IT
audit rather than replacing it. Traditional audit covers
infrastructure, access and asset controls, reliability, integrity,
availability, and compliance, using checklists, policy and
documentation review, interviews, and configuration testing. AI audit
keeps all of that, then adds algorithmic bias, fairness,
explainability, data quality, and ethical implications, assessed with
statistical analysis of outputs, model performance and robustness
testing (including model drift), bias detection, adversarial testing,
and explainability techniques. He illustrated the last of these with
a SHAP-based explanation from his own dementia risk prediction
research, which showed why the model assigned each patient their risk
score. His key takeaway was that AI audit adds continuous oversight of
model behavior, ethical risk, and societal impact across the AI
lifecycle (data, model development, deployment, and impact), because
an AI system makes decisions in a way that a traditional system like
payroll does not.

Slides: [Unit_4_SRM_October_2026_A.pdf](Unit_4_SRM_October_2026_A.pdf)

**Suggested reading change.** While preparing for the seminar, I read
the assigned Chapter 22 of Sayles (2024). It offers a useful view of
how non-technical business leaders approach AI adoption, which fit the
first seminar question on integrating AI across functions. But I found
that Chapter 18, "Auditing AI Systems," lined up much more closely
with the unit's objectives. It compares traditional IT audit programs
with AI audit programs, covers the AI auditor skillset, and goes into
detail on bias, explainability, and remediation practices across the
AI lifecycle, which speaks directly to the second seminar question. I
emailed the tutor on 11 November suggesting Chapter 18 as recommended
prep for future cohorts, either alongside Chapter 22 or in its place.
He replied that he would ask the team to add Chapter 18, and that the
seminar itself was partly based on it.

## Reading List

Sayles, J. (2024) *Principles of AI Governance and Model Risk
Management: Master the Techniques for Ethical and Transparent AI
Systems*. Sebastopol, CA: O'Reilly Media.

- Chapter 22, "AI Through the Lens of Non-technical Business Leaders:
  Embracing AI with Caution" (required reading for the Unit 4
  seminar).
- Chapter 18, "Auditing AI Systems" (additional reading I proposed to
  the tutor; see below).

## Reflection

**Differentiating between traditional IT audits and AI audits.** I
agree with the tutor's framing. An AI audit isn't just another IT
application audit. We don't audit a payroll system for fairness, bias,
or explainability, because those have always been what we'd jokingly
call "layer 8" problems, harking back to the OSI model: the human
layer that sits above the application, where people make judgments
and decisions. Traditional IT audit has never had to reach that layer,
because the applications it covers don't operate there. Sayles (2024,
Chapter 18) draws the same line. Traditional IT audit assesses data
integrity, confidentiality, cybersecurity, system reliability, and
compliance, while AI audit has to add algorithmic bias, explainability,
data quality, and unintended consequences, because AI systems learn
from data and can change their behavior over time. The challenge
with AI is that it does operate at layer 8. When a screening tool
shortlists candidates or a model scores someone's dementia risk, the
system is making the kind of judgment we used to leave to people, so
the audit has to follow it up there.

**Evaluating risks and considerations in auditing IT and AI systems.**
The case studies show what happens when organizations audit AI as
though it were still a layer 7 application. Workday's customers relied
on the vendor's assurances about its screening tool, yet the claims
against it are about discrimination, which is a layer 8 failure, and
the liability doesn't stop at the vendor. The
Local Law 144 findings make the same point from the other direction:
the audits were mandatory, but the city's enforcement found one
violation where the Comptroller's review found seventeen. The layer 8
checks existed on paper, with little substance behind them.

**Applying critical thinking to emerging audit practices.** The most
practical thing I did in this unit happened before the seminar. The
assigned Chapter 22 of Sayles (2024) was useful background on how
business leaders approach AI adoption, but it didn't address auditing.
Chapter 18 did, directly, so I suggested it to the tutor as better
preparation. He agreed, said it would be added for future cohorts,
and noted that the seminar was already partly based on it. Judging
whether a source actually fits the question being asked is the same
skill an auditor needs, and the one that was missing from the Local
Law 144 enforcement.
