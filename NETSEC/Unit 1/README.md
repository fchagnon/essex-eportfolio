# Unit 1: History of Network Security, Vulnerabilities and Approaches

## Unit Topic

This unit reviews the history of network security and vulnerabilities
and relates it to the modern landscape. It covers security best
practices and the Cyber Kill Chain model proposed by Lockheed Martin
(Hutchins et al., 2011), developed from a study of contemporary breach
approaches, alongside a number of modern scanning and attack
techniques.

## Learning Outcomes

On completion of this unit, I should be able to:

- Explain the origins of a number of common attacks.
- Recommend a best practice approach to mitigate attacks.
- Discuss a number of modern protection techniques.

## Formative Assignment

**Collaborative Discussion 1: Digitalisation, What Are the Security
Implications of the Digital Economy?** This discussion opens in Unit 1
and continues into Unit 2. The prompt, based on Doroiman and Sirghi
(2024), asked students to define a fully digital enterprise, identify
its cybersecurity challenges, and assess the distinct challenges facing
a bricks-and-mortar SME moving toward digital operations.

My initial post argued that a fully digital enterprise is one where
digital integration shows up in actual output, not just technology
spend, drawing on Doroiman and Sirghi (2025) to make the point that
labor productivity, not AI adoption alone, is what converts
digitalization into real growth. I connected that to security by
arguing that the same integration driving competitiveness also
concentrates risk, using the SolarWinds breach (Temple-Raston, 2021) as
the supply-chain example, and Kaufman et al. (2022) for the
foundational role of authentication and access control underneath it
all. For the SME question, I argued the real gap is usually the absence
of a strategic ecosystem approach: SMEs bolt on tools as needs arise
rather than standardizing on one platform, which distributes risk
across more baskets than a small team can secure rather than reducing
it.

Replying to classmate Favour Ori, I pushed back gently on the
"budget and expertise" framing to add a third factor, the lack of a
strategic ecosystem approach, and noted that NIST CSF doesn't scale
down to SME size the way CIS Controls do with their Implementation
Groups, a distinction I don't think gets discussed enough.

Full post: https://github.com/fchagnon/essex-eportfolio/tree/main/NETSEC/Unit%201

**Cyberattack Report (individual assignment).** A structured
investigation of six common cyberattacks, phishing, SQL injection,
ransomware, DoS, MitM, and XSS, each addressed through a four-part
template: Origin & History, How the Attack Works, Best Practice
Mitigation Strategies, and Modern Protection Tools & Techniques,
grounded primarily in Antelada Toledano's (2024) *Critical
Infrastructure Security*.

Full write-ups: [phishing.md](phishing.md) ·
[sql_injection.md](sql_injection.md) · [ransomware.md](ransomware.md)
· [dos.md](dos.md) · [mitm.md](mitm.md) · [xss.md](xss.md)

Each profile ties its attack to a documented incident (AOHell and the
1995 AOL phishing wave; the 2008 Heartland breach for SQL injection;
the 1989 AIDS Trojan for ransomware; the 1996 Panix SYN flood and 2016
Dyn/Mirai attack for DoS; the 2013 Snowden SSL-spoofing disclosures and
Stuxnet for MitM; the 2005 Samy worm for XSS), and each closes by
tracking how the threat has evolved since: AI-assisted phishing content
eroding the grammar/phrasing tells defenders used to rely on, double
extortion turning ransomware into a confidentiality threat as much as
an availability one, and post-quantum cryptography standards (NIST
FIPS 203/204/205) as a looming shift in how MitM defenses will need to
work once "harvest now, decrypt later" attacks against today's
encrypted traffic become viable.

## Reading List

*(To be added, per the Unit 1 reading page and Talis module reading
list)*

Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May
2024 ed. Birmingham: Packt Publishing. Part 1, Chapters 1-3.

## Reflection

**Identifying and analysing security threats and vulnerabilities.** The
lecturecast's history of network security starts in 1965, which is 30
years before I have any personal frame of reference for it, but the
back half of that timeline is basically my own career. I got my CCNA in
1997 while finishing my Comp Sci undergrad, my first professional
certification and, looking at that number now, almost 30 years ago.
Before that I was already hacking as a teenager, more rebellion than
career interest at the time, reading 2600 magazine and tracking things
like AOHell in 1995 as they happened rather than as history. By the
time Melissa and ILOVEYOU hit the news, I was already working as a
network admin, so those weren't case studies to me, they were Tuesday.

The timeline stops in 2007, calling it the unofficial birth of
cybercrime, and skips Heartbleed, WannaCry, and Log4j. My first instinct
was to flag that as a gap, but on reflection it's the right call
pedagogically. You can't fit the last two decades of cybercrime onto
the same timeline as the previous forty years without losing the plot,
and the module picks some of that back up later regardless (Log4j
resurfaces as a Unit 4 discussion topic).

**Articulating professional issues in information security.** The more
interesting shift for me was around the Cyber Kill Chain model. That
term didn't enter my vocabulary as a network security admin; it showed
up once I moved into consulting. That's when I started thinking about
defense strategically rather than tactically, closer to a wargames
mindset, which is exactly what frameworks like MITRE ATT&CK are for.
Looking back, that's a clean way to describe the difference between the
two halves of my career: as an admin, I was a soldier fighting attacks
as they came; as a researcher, consultant, and advisor, I'm now the one
thinking about strategy.

I did complete the formative Collaborative Discussion 1 activity for
this unit, since it was original written work rather than something my
professional background could substitute for. I also completed the
Cyberattack Report in full; unlike some of the scanning-tool exercises
elsewhere in this module, researching and writing up six distinct
attacks against current sources wasn't something my professional
background alone could substitute for either.
