# Lavish Gangwar — Portfolio

Personal portfolio site of **Lavish Gangwar** (VEMPIRE) — Cybersecurity
Researcher based in India, open to remote work:
web & API security, Python security automation, LLM security secondary.

Live site: https://mrvempiree.github.io/portfolio/

## Proof first

- **External contribution, merged upstream:**
  [PR #1 adding CVE-2020-36170 (Ultimate Member)](https://github.com/gravion-ux/wp-cve-hunter/pull/1)
  to `gravion-ux/wp-cve-hunter`, merged 21 Nov 2026. This is currently my
  main third-party proof — I state that plainly rather than padding it.
  2 further upstream contributions open for review (CI green):
  [PR #26 adding CVE-2023-6553](https://github.com/gravion-ux/wp-cve-hunter/pull/26)
  and [PR #27 adding Bricks CVE-2024-25600](https://github.com/gravion-ux/wp-cve-hunter/pull/27)
  to `gravion-ux/wp-cve-hunter` — open, not merged yet.
- **1,213 automated tests passing across 20 of my own repos** — itemised
  below; latest addition vempire-bot published 19 Dec 2026.
- **Responsible disclosure as a habit:** findings are reproduced first,
  then reported privately to the owner with evidence, impact and a
  suggested fix. Authorised testing only. (No company names, no bounty
  amounts — private reports stay private.)
- **46 public repositories** (44 of my own, plus 2 forks), account
  created 29 May 2026.

## Responsible disclosure credits & acknowledgements

Recognition granted:

- **Catalogic** — confirmed a valid Medium-severity finding; advisory
  credit confirmed under the name Lavish Gangwar once the fix is live.
- **Events Manager** — confirmed finding recognised with a scoreboard
  point and listing.
- **TourConnect** — report resolved as Done, payment processed.
- **MedicarePro** — reflected-XSS report rewarded with $100.

Fixed or acknowledged by the vendor (no credit claimed):

- **Paytm** — open-redirect fix implemented by Paytm Security and
  re-tested/validated by me.
- **Systeo** — issue confirmed fixed, with thanks from the team.
- **DaySmart** — reported reflected XSS fixed and closed as resolved.
- **Corussoft** — issue fixed, exposed secrets rotated.
- **Lutice** — exposed test page disabled after my report.
- **HipermerCode (facilpyme.es)** — thanked for the report; to be
  considered in future security reviews.

## Flagship projects

Six builds carry the portfolio: web/API security first, Python automation
throughout, LLM security second. All six have a Demo section with actual
tool output (vulnledger's is illustrative — it is a tracker, not a
scanner).

| Project | What it does | Tests | Demo |
|---|---|---:|---|
| [fang-sast](https://github.com/MrVempiree/fang-sast) | Zero-dependency SAST-lite for Python & JS/TS — secrets, SQLi, XSS sinks, weak crypto, with evidence + fix per finding | 136/136 | [Demo](https://github.com/MrVempiree/fang-sast#demo) |
| [web-security-labs](https://github.com/MrVempiree/web-security-labs) | XSS, SQL injection, broken-access-control & SSRF labs — vulnerable and remediated code side by side, proven different by tests | 88/88 | [Demo](https://github.com/MrVempiree/web-security-labs#demo) |
| [vulnledger](https://github.com/MrVempiree/vulnledger) | Self-hostable findings-management platform (Express + PostgreSQL + React) — import, triage, assign, sanitised export. A tracker, not a scanner | API 12/12 · web 7/7 | [Demo](https://github.com/MrVempiree/vulnledger#demo) |
| [cors-hunter](https://github.com/MrVempiree/cors-hunter) | CORS misconfiguration scanner with correct browser semantics — reflected/null origins, wildcard-with-credentials, broken preflights | 69/69 | [Demo](https://github.com/MrVempiree/cors-hunter#demo) |
| [api-bola-scan](https://github.com/MrVempiree/api-bola-scan) | API tester for BOLA/IDOR, broken auth, excessive data exposure & unbounded-list enumeration — safe, read-only, unauthenticated probes only | 43/43 | [Demo](https://github.com/MrVempiree/api-bola-scan#demo) |
| [prompt-shield](https://github.com/MrVempiree/prompt-shield) | Prompt-injection & jailbreak testing for LLM apps — 42 probes, canary leak detection, graded report | 91/91 | [Demo](https://github.com/MrVempiree/prompt-shield#demo) |

Supporting work:
[takeover-check](https://github.com/MrVempiree/takeover-check)
(subdomain-takeover checker, 25 services, 88/88 tests),
[Aureluis-Ai](https://github.com/MrVempiree/Aureluis-Ai) (self-hosted
Telegram AI assistant, TypeScript monorepo, 80/80 tests, CI green) and
[ClipForge](https://github.com/MrVempiree/ClipForge) (AI-agent video
clipping skill, 50 unit + 20 self-test checks).

More on GitHub: https://github.com/MrVempiree?tab=repositories

## New tools — December 2026

Eleven new tools shipped in December 2026. Latest first:

- [vempire-bot](https://github.com/MrVempiree/vempire-bot) — security-first
  GitHub automation bot: PR risk scan, issue triage, CI diagnosis and
  community welcomes, running in GitHub Actions. 134 tests, CI green,
  v0.3.0 release.

Then five earlier tools:

- [bundle-secrets](https://github.com/MrVempiree/bundle-secrets) — find
  hardcoded API secrets in shipped JavaScript bundles, and prove which
  ones the app actually uses. 31 tests.
- [mcp-vuln-scan](https://github.com/MrVempiree/mcp-vuln-scan) — live
  security scanner for MCP servers: prompt injection, tool poisoning,
  secret leaks and unsafe tools, tested against the running server.
  18 tests.
- [jailbreak-harness](https://github.com/MrVempiree/jailbreak-harness) —
  red-team harness for LLM apps: run categorised jailbreak and
  prompt-injection campaigns against any OpenAI-compatible endpoint and
  get a graded report. 25 tests.
- [tlsgrade](https://github.com/MrVempiree/tlsgrade) — grade any site's
  TLS and security headers A–F: live handshake analysis, CSP parsing,
  cookie flags, exact fixes. 37 tests.
- [bounty-recon-kit](https://github.com/MrVempiree/bounty-recon-kit) —
  bug-bounty recon pipeline: subdomains, live hosts, tech detection and
  redirect-param discovery in one CLI. 11 tests.

Five more, published 17 Dec 2026: [oauth-audit](https://github.com/MrVempiree/oauth-audit)
(OAuth2/OIDC misconfiguration, 65 tests) ·
[graphql-audit](https://github.com/MrVempiree/graphql-audit) (GraphQL
security, 45) · [bucket-hunter](https://github.com/MrVempiree/bucket-hunter)
(cloud-storage exposure, 48) ·
[cart-logic-scan](https://github.com/MrVempiree/cart-logic-scan) (e-commerce
business-logic tampering, 45) ·
[agent-shield](https://github.com/MrVempiree/agent-shield) (AI-agent / MCP
tool abuse, 70).

## The numbers, itemised

1,213 tests passing across 20 of my own repos, latest addition
vempire-bot published 19 Dec 2026: fang-sast 136, web-security-labs 88,
prompt-shield 91, Aureluis-Ai 80, takeover-check 88, cors-hunter 69,
tlsgrade 37, api-bola-scan 43, jailbreak-harness 25, mcp-vuln-scan 18,
bundle-secrets 31, vulnledger 19 (API 12 + web 7), bounty-recon-kit 11,
ClipForge 70 (50 unit + 20 self-test), oauth-audit 65, graphql-audit 45, bucket-hunter 48, cart-logic-scan 45, agent-shield 70, vempire-bot 134. If a number here ever disagrees
with a repo README, the repo README wins and this page gets fixed.

## Skills

- **Web & API security:** OWASP Top 10 / OWASP API risks, XSS, SQL
  injection, broken access control & BOLA/IDOR, CORS & browser trust
  flaws, subdomain takeover, JWT/crypto misuse, security headers
- **Security automation:** Python (stdlib-first, zero-dependency where
  possible), CI gates with `--fail-on` exit codes, JSON/Markdown
  reporting, offline fixtures with planted vulnerabilities — clean
  fixtures must stay unflagged
- **AI security (secondary):** prompt-injection & jailbreak testing,
  canary leak detection, MCP/agent tool-abuse checks
- **Workflow & tools:** Burp Suite, Git/GitHub, evidence-first
  reporting, responsible disclosure, authorised testing only

## This site

A static site: `index.html` plus `assets/`. No build step, no telemetry,
no tracking, no accounts. Open `index.html` in a browser, or serve the
folder with any static file server.

## Contact

Hiring for a Cybersecurity Researcher role, or need an authorised web/API
assessment? Email is fastest: mrvempiree@gmail.com.

- GitHub: https://github.com/MrVempiree
- Portfolio: https://mrvempiree.github.io/portfolio/
- Fiverr: https://www.fiverr.com/mrvempiree
- Resume: [resume.html](resume.html)
- Email: mrvempiree@gmail.com

*Updated 19 Dec 2026. Test. Verify. Report.*

## License

MIT — see [LICENSE](LICENSE).
