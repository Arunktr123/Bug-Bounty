# Zoho Bug Bounty — Beginner's Field Guide

A practical, beginner-friendly knowledge base for ethical security research against
[Zoho's Vulnerability Reward Program](https://bugbounty.zoho.com/).

> **Important**: All testing must be performed only on accounts you own or have
> explicit permission to test. Never attempt to access other users' data. Follow
> Zoho's Responsible Research and Disclosure guidelines at all times.

---

## Contents

| Document | Description |
|---|---|
| [docs/tools.md](docs/tools.md) | Essential tools — what each one does, Ubuntu install commands, browser setup |
| [docs/vulnerabilities.md](docs/vulnerabilities.md) | 5 beginner-friendly in-scope vulnerability types with step-by-step manual testing guides |
| [docs/bug-report-template.md](docs/bug-report-template.md) | Professional bug report template with CVSS scoring guide and OWASP categories |

## Quick Start

1. Read through [docs/tools.md](docs/tools.md) and install the tools in the order listed.
2. Pick one vulnerability type from [docs/vulnerabilities.md](docs/vulnerabilities.md) and follow its testing steps on your own Zoho account.
3. When you find something, fill in [docs/bug-report-template.md](docs/bug-report-template.md) and submit it via Zoho's bug submission portal.

## Programme Scope (summary)

- **In scope**: All Zoho-branded products at zoho.com, ManageEngine products at manageengine.com, Site24x7, Qntrl, TrainerCentral, Vani, Arattai, Ulaa Browser, Zoho POS, and Zoho Corporation owned assets.
- **Key exclusions**: Self-XSS, open redirects, logout CSRF, HTML injection, missing security headers (without direct impact), email enumeration, DDoS testing, social engineering. See Zoho's programme page for the full list.

## Reward Tiers

| Severity | Bounty (USD, up to) |
|---|---|
| Low | $50 |
| Medium | $200 |
| High | $800 |
| Critical | $3,000 |

---

*Always test responsibly. When in doubt, stop and check Zoho's programme rules.*
