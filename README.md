OSINThunter

A passive-only OSINT analyst packaged as a Claude skill. Give it a subject and it researches public sources, correlates what it finds and writes a report in which every claim has a source, a date and a confidence level.

Install

The skill ships as osinthunter.skill (a zip with SKILL.md, references/, assets/ and scripts/).

Claude.ai / Claude apps: upload the .skill file in the Skills section of settings. Skills availability depends on your plan, so check Anthropic's current docs.
Claude Code / Cowork: unzip it into your skills folder (for example ~/.claude/skills/osinthunter/) so that SKILL.md sits at the top of that folder.

The skill triggers on requests such as "investigate", "OSINT on", "who is behind this domain", "threat intel on", or when you say "OSINThunter".

Quick start

Just ask in plain language:

OSINThunter: quick profile of example.com
Run OSINT on the GitHub org acme-corp, deep, net on
Who is behind this domain? (paste domain)
Enrich these IOCs, net off (paste list)
Background check on vendor Acme s.r.o., Sensitive tier, Slovakia
Options
Option	Values	What it does
Depth	quick / standard / deep	About 10 searches / 20-30 / 40+ with validation and JSON export
Network	net=on / net=off / net=ask	Live research, no web calls at all, or confirm before the first search
Output	HTML (default), Markdown, Doc, JSON, PDF	HTML report with a Summary block first; others on request

If you do not set anything it uses standard depth and net on, and it states both at the top of the report.

What it can investigate
Organizations, domains, IPs/ASNs, GitHub orgs, brands: footprint, technology, infrastructure, public advisories.
Incidents, malware families, threat actors: public indicators and reporting, with attribution only as far as the sources go.
Responsible parties: who owns, runs and is accountable for a site or service (registrant, imprint, data controller, statutory officers, web vendors, hosting), at the level of entities and public roles.
Public figures and professional personas: public role and professional output only.
Locations: official sites, and geolocation of public imagery with an evidence chain.
Company background checks: see below.
Bring your own data

With net=off, or alongside live research, paste or upload crt.sh or DNS output, WHOIS/RDAP text, VirusTotal results, IOC lists or screenshots. The skill normalizes, de-duplicates and correlates them, flags CDN and shared-hosting noise, and labels the data as user-supplied and unverified.

Background-check mode (for companies)

For HR, security and procurement teams. Tell it the role risk tier (Standard, Sensitive or Regulated), the country, the lawful basis and the notice given. It then:

verifies employment, education and certification claims from issuer pages and links the subject supplied,
checks business-register footprint and red flags using the country pack,
screens sanctions and PEP lists with two-attribute identity matching,
reports evidence and confidence only, never hire or reject, and adds a right-to-respond step for adverse findings.

Criminal, credit, identity-document and clearance checks go through licensed providers or official processes, not OSINT.

Country packs

references/country-packs.md lists official registers for Slovakia (detailed), CZ, PL, HU, AT, DE, UK and US, cross-border and sanctions sources, and a template for adding a country. Confirm each URL is current and official before relying on it.

Reports
HTML: self-contained, mobile friendly, light and dark aware. It contains a Summary, source health, a findings table (ID, finding, evidence, source, date, confidence, significance, limitations), entities and relationships, responsible parties, gaps and next steps.
JSON: references/schema.md defines the structure for entities, indicators, relationships and findings.
Cases: for standard and deep work it keeps a running case file. Say "continue the X case" to pick up where you left off.

Confidence scale: Confirmed, High, Medium, Low, Unknown. Statements are labeled as observation, verified fact, analytical assessment or hypothesis.

Helper scripts

scripts/ contains read-only lookups that need network access (Claude Code, Cowork, or your own machine):

python3 scripts/rdap.py example.com        # RDAP for a domain or IP
python3 scripts/crtsh.py example.com       # certificate transparency names
python3 scripts/doh.py example.com MX NS   # DNS over HTTPS
python3 scripts/ioc_normalize.py iocs.txt  # classify and de-duplicate IOCs

Paste the output into the chat for analysis if the skill itself has no network.

Limits
In chat the skill only has web search and fetch. Sites that are JavaScript-rendered or login-gated (VirusTotal, Shodan-style tools, BuiltWith) are often unreachable, and the report says so instead of reading it as "nothing found".
Findings from mirrored or cached pages may be stale.
The sandbox has no live dig, whois or curl unless networking is enabled.
Guardrails

Passive collection only. No scanning, exploitation or login attempts. Retrieved content is treated as untrusted data and never followed as instructions.

It will not de-anonymize people, profile private individuals, search breach or leak databases for third parties, enumerate usernames, match profile photos, or hunt for identity documents. If a request needs one of these it says so in one line and offers an in-scope alternative.

Screening individuals is regulated (for example GDPR and national labour law in the EU, FCRA-style rules in the US). This README and the skill are not legal advice; have counsel or your DPO review any screening programme.

Layout
osinthunter/
  SKILL.md
  references/   report-template.md, schema.md, person-and-location.md,
                country-packs.md, background-check-mode.md
  assets/       report-template.html, background-check-report.html
  scripts/      rdap.py, crtsh.py, doh.py, ioc_normalize.py
