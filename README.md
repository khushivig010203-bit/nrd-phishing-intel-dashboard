# NRD Phishing Intelligence Dashboard

A browser-based dashboard that turns a daily list of newly registered
domains (NRDs) into a phishing and brand-abuse briefing. Everything runs
locally in your browser. There is no backend, no lookups, and no domain is ever visited.

**Live demo:** https://khushivig010203-bit.github.io/nrd-phishing-intel-dashboard/

![Dashboard](screenshots/dashboard.png)

## What it does
- Normalizes raw NRD lists (refangs, dedupes, flags malformed lines)
- Detects possible brand impersonation (exact, typo and look-alike matches)
- Maps brands to industries
- Flags free hosting, dynamic DNS and other commonly abused infrastructure
- Analyzes TLDs, keywords, prefixes, suffixes and lexical clusters
- Gives each domain a transparent 0-100 lexical risk score
- Searchable, filterable tables with CSV export

## How to use
1. Download a daily NRD list as a .txt file (for example from whoisds.com)
2. Open the live demo or `index.html`
3. Drop the file onto the page

## Safety and limits
All domains are displayed defanged and are never linked or resolved.
The risk score is a lexical prioritisation heuristic, not proof of
malicious activity. No WHOIS, DNS or reputation data is used.

## Tech
HTML, CSS and vanilla JavaScript in a single file.

## Roadmap
- Larger brand dictionary
- Multi-day trend view
- Optional enrichment (WHOIS, certificate logs) kept separate from the passive analysis