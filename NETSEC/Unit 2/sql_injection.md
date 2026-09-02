# 2. SQL Injection

**Origin & History**

SQL injection was first publicly documented in December 1998 by security researcher Jeff Forristal, writing under the alias Rain Forest Puppy, in the hacker journal Phrack (Malwarebytes, 2024). The vulnerability arises from a web application's failure to properly filter or validate user input before passing it into a database query (Computerworld, 2009). The 2008 Heartland Payment Systems breach, in which attackers used SQL injection to plant packet-sniffing malware and steal roughly 130 million card numbers, remains one of the most consequential cases (Computerworld, 2009).

**How the Attack Works**

An attacker inserts malicious SQL statements into input fields, such as search or login forms, that are used to construct database queries (Antelada Toledano, 2024). These injected queries can be crafted to retrieve excessive data, perform resource-intensive operations, or exploit flaws in the database management system directly, in some cases delaying, crashing, or denying access to legitimate users (Antelada Toledano, 2024). The underlying vulnerability is a design flaw: inadequate input validation and sanitization (Antelada Toledano, 2024).

**Best Practice Mitigation Strategies**

Administratively, structured code review with security checklists specifically targeting input validation is standard practice for catching SQL injection flaws before deployment (Antelada Toledano, 2024). Technically, parameterized queries (prepared statements) prevent user input from being interpreted as executable SQL and remain the single most effective defence, alongside enforcing least-privilege database accounts so a compromised application account cannot access or modify data beyond its function.

**Modern Protection Tools & Techniques**

Static analysis tools integrated into CI/CD pipelines now catch injection flaws automatically at every code commit, well before code reaches production (Antelada Toledano, 2024). Web application firewalls filter malicious query patterns at runtime, and automated penetration testing tools simulate SQL injection attempts alongside manual testing to validate defences (Antelada Toledano, 2024). Object-relational mapping (ORM) frameworks, which abstract raw SQL construction, have also reduced injection risk by design in many modern web stacks.

---

**References (running list)**

- Antelada Toledano, S. (2024) *Critical Infrastructure Security*. May 2024 ed. Birmingham: Packt Publishing.
- Computerworld (2009) *SQL injection attacks led to Heartland, Hannaford breaches*. Available at: https://www.computerworld.com/article/1555445/sql-injection-attacks-led-to-heartland-hannaford-breaches.html
- Malwarebytes (2024) *What is SQL injection - Examples & prevention*. Available at: https://www.malwarebytes.com/sql-injection
