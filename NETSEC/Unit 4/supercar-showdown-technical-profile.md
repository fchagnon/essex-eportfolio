# Supercar Showdown — Technical Profile

Based on findings from Nmap, Nikto, OWASP ZAP, and Nessus scans conducted against hack-yourself-first.com.

## What Operating System does the website utilise?

**Inferred: Windows Server.** Based on the `X-AspNet-Version: 4.0.30319` and `X-AspNetMvc-Version: 5.1` response headers (captured by both Nessus and Nmap), which only run on Windows/IIS. The exact Windows Server release (2012, 2016, 2019, etc.) is not directly disclosed by any collected evidence.

## What web server software is it running?

The origin server could not be directly fingerprinted — every probe was intercepted by Cloudflare's edge, which consistently returned `Server: cloudflare`. However, the `X-Powered-By: ASP.NET` header and the MVC version header strongly imply **IIS**, the standard host for ASP.NET MVC applications. This is inference, not direct confirmation.

## Is it running a CMS (WordPress, Drupal, etc.)?

No. This is a custom-built **ASP.NET MVC** application, confirmed via URL routing conventions (`/Account/Login`, `/Make/{id}`) and the MVC version header. It is not built on WordPress, Drupal, or any off-the-shelf CMS.

## What protection does it have (CDN, Proxy, Firewall)?

**Cloudflare**, confirmed via:
- `Server: cloudflare` header
- `CF-RAY` request-tracing header
- Direct evidence of active blocking: raw Nmap service-detection probes triggered Cloudflare's "1003: Direct IP Access Not Allowed" response rather than reaching the origin

This functions as both a CDN and a bot-detection/WAF layer at the network edge.

## Where is it hosted?

Not directly determinable. Cloudflare's proxying masks the true origin IP and hosting provider — all scans only reached Cloudflare's anycast edge (172.64.80.1), never the real server. Identifying the actual host (Azure, AWS, a private provider, etc.) would require techniques beyond this engagement's scope (e.g., DNS history, certificate transparency logs).

## Does it have any open ports? Which did you expect to be open?

Confirmed open: **80 (HTTP)** and **443 (HTTPS)** — both expected for a public web application. No other ports were found open, though scans were deliberately scoped to these two ports rather than a full 1–65535 sweep, so this reflects what was tested and confirmed, not an exhaustive statement that nothing else is open anywhere.

## Does the site have any known vulnerabilities?

One formally catalogued CVE: **CVE-2020-11022** (jQuery 2.1.1, XSS via HTML-handling methods). Beyond this, the application-specific findings (broken access control, SQL injection, missing security headers) are logic/configuration flaws unique to this application rather than CVE-tracked vulnerabilities in third-party components.

## What versions of software is it using? Are these patched and up to date?

| Component | Version | Current / Patched? |
|---|---|---|
| jQuery | 2.1.1 | No — vulnerable to CVE-2020-11022; current release is 3.7.x |
| ASP.NET MVC | 5.1 | Outdated — Microsoft's current recommended stack is ASP.NET Core |
| .NET Framework | 4.0.30319 (4.0) | Very outdated — 4.8 was the final release in this line; .NET Framework itself is legacy relative to modern .NET |
| SQL Server backend | Undetermined | Confirmed present (via successful `WAITFOR DELAY` MSSQL-specific syntax), but no version banner captured |
| IIS | Undetermined | Masked by Cloudflare |

**Summary:** every component that could be version-fingerprinted is outdated, jQuery notably so, given an active, named CVE against it. The dependency stack shows no evidence of active patch maintenance, consistent with a demonstration/training platform rather than a production system.
