# Lavish Gangwar — Portfolio

Personal portfolio site of **Lavish Gangwar** (VEMPIRE) — Cybersecurity
Researcher based in India, open to remote work:
web & API security, Rust + Python security automation, LLM security secondary.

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
- **1,159 automated tests passing across 22 of my own repos** — itemised
  below; nine tools rebuilt in Rust, vempire-bot v0.9.0.
- **Responsible disclosure as a habit:** findings are reproduced first,
  then reported privately to the owner with evidence, impact and a
  suggested fix. Authorised testing only. Vendor credits are listed below; private report details stay private.
- **41 public repositories** (37 of my own, plus 4 forks), 41 stars on my own repos, account
  created 29 May 2026.

## Vendor credits — 28 vendor credits + Paytm certificate

Paytm certificate first; each credit below names Lavish Gangwar in the vendor's own changelog or GitHub Security Advisory — click and check:

1. Paytm — Certificate of Appreciation, 21 December 2026
2. [Presentero Gift Cards 1.4.3](https://propluginslab.io/shop/plugins/free-plugins/presentero-gift-cards-for-woocommerce-free/) — cash-on-delivery gift card could be created without payment, fixed 22 December 2026
3. [Events Manager 7.8](https://wp-events-plugin.com/blog/2026/12/01/7-8-and-3-13/) — authorization bypass in deleting repeating events, fixed 1 December 2026
4. [Events Manager 7.9](https://wp-events-plugin.com/blog/2026/12/04/7-9-and-3-14/) — information disclosure of password-protected locations, fixed 4 December 2026
5. [Events Manager 7.9](https://wp-events-plugin.com/blog/2026/12/04/7-9-and-3-14/) — access control flaw on repeating-event passwords, fixed 4 December 2026
6. [Events Manager 7.9](https://wp-events-plugin.com/blog/2026/12/04/7-9-and-3-14/) — authorization bypass deleting repeating events, fixed 4 December 2026
7. [WPC eGift Cards 2.0.1](https://wordpress.org/plugins/wpc-egift-cards/#developers) — partial refunds over-credited the gift card (cash refund plus full card credit), fixed 24 December 2026
8. [WPC Coupon Listing 1.4.3](https://wordpress.org/plugins/wpc-coupon-listing/#developers) — email-restricted coupon codes could be disclosed, fixed 25 December 2026
9. [WPS Hide Login 1.9.24](https://wordpress.org/plugins/wps-hide-login/#developers) — security fix, 22 December 2026
10. [MStore API 4.24.1](https://wordpress.org/plugins/mstore-api/#developers) — 2C2P payment amount and currency now verified against the order, 24 December 2026
11. [Easy Invoice 2.4.15](https://wordpress.org/plugins/easy-invoice/#developers) — privately disclosed with a working reproduction, 24 December 2026
12. [Direct Payments for WooCommerce 3.0.2](https://wordpress.org/plugins/direct-payments-for-woocommerce/#developers) — Stripe webhook secret handling fix
13. [Customer Wallet & Loyalty Points 1.1.1](https://wordpress.org/plugins/digages-customer-wallet/#developers) — wallet top-up payment completion fix
14. [Store Credit for WooCommerce 1.0.63](https://wordpress.org/plugins/store-credit-for-woocommerce/#developers) — coupon email verification issue
15. [HT Contact Form 2.11.2](https://wordpress.org/plugins/ht-contactform/#developers) — file upload fields now enforce allowed file types, maximum file size and file count on the server, fixed 20 December 2026
16. [CubeCart 6.8.8 — GHSA-86gf-px33-jc6x](https://github.com/cubecart/v6/security/advisories/GHSA-86gf-px33-jc6x) — gift-certificate / limited-coupon double-spend via pending orders, fixed 28 December 2026, advisory credit Lavish Gangwar
17. [CubeCart 6.8.8 — GHSA-r986-7rrg-373m](https://github.com/cubecart/v6/security/advisories/GHSA-r986-7rrg-373m) — coupon-per-customer limit never recorded, unlimited coupon reuse, fixed 28 December 2026, advisory credit Lavish Gangwar

18. [Re Gallery 1.20.30](https://wordpress.org/plugins/regallery/#developers) — REST API access to non-public and password-protected galleries restricted to authorized users, and capability and publish-status checks enforced when creating galleries via AJAX, fixed 29 December 2026
19. [Event Tickets with Ticket Scanner 3.6.2](https://wordpress.org/plugins/event-tickets-with-ticket-scanner/#developers) — congress section password attempt limit now locks after five wrong attempts, fixed 29 December 2026
20. [Vollstart Appointment Desk 1.1.2](https://wordpress.org/plugins/vollstart-appointment-desk/#developers) — cockpit access now requires a cockpit-scoped token, fixed 29 December 2026
21. [Registration Form for WooCommerce 1.1.7](https://wordpress.org/plugins/registration-form-for-woocommerce/#developers) — security fixes reported by Lavish Gangwar, fixed 22 December 2026
22. [Ultimate Addons for Elementor 2.9.10](https://wordpress.org/plugins/header-footer-elementor/#developers) — security fix responsibly disclosed to the Brainstorm Force team, fixed 28 December 2026
23. [Appointment Booking Calendar 1.4.15](https://wordpress.org/plugins/appointment-booking-calendar/#developers) — server-side validation for time-slot availability, booking quantities and pricing improved
24. [Bookyzo – Booking & Appointments 1.0.4](https://wordpress.org/plugins/bookyzo/#developers) — a new customer account now shows bookings only after its email address is confirmed, fixed 28 December 2026
25. [UserCraft Membership 1.2.6](https://wordpress.org/plugins/usercraft-membership/#developers) — restricted posts and pages no longer expose their content or excerpts through the REST API, feeds, excerpts or search, fixed 31 December 2026
26. [WPSchoolPress 2.3.0](https://wordpress.org/plugins/wpschoolpress/#developers) — security issue responsibly reported by Lavish Gangwar, fixed 1 January 2027
27. [Deposet 1.1.6](https://wordpress.org/plugins/deposet/#developers) — login and user-role deposit restrictions are now enforced on add to cart and at checkout, fixed in 1.1.6
28. [Pricing Table – Block 2.1.8](https://wordpress.org/plugins/b-pricing-table/#developers) — security issue reported by Lavish Gangwar, fixed in 2.1.8
29. [Invite Anyone 1.4.11](https://wordpress.org/plugins/invite-anyone/) — improved permission checks when inviting and uninviting group members via AJAX, discovered and privately reported by Lavish Gangwar, fixed in 1.4.11

Full proof list: [Security credits and proof](https://mrvempiree.github.io/portfolio/credits.html)

## Flagship projects

Six builds carry the portfolio: web/API security first, Rust and Python
automation throughout, LLM security second. All six have a Demo section with actual
tool output (vulnledger's is illustrative — it is a tracker, not a
scanner).

| Project | What it does | Tests | Demo |
|---|---|---:|---|
| [fang-sast](https://github.com/MrVempiree/fang-sast) | Zero-dependency Rust SAST-lite for Python & JS/TS — secrets, SQLi, XSS sinks, weak crypto, with evidence + fix per finding | 12/12 | [Demo](https://github.com/MrVempiree/fang-sast#demo) |
| [web-security-labs](https://github.com/MrVempiree/web-security-labs) | XSS, SQL injection, broken-access-control & SSRF labs — vulnerable and remediated code side by side, proven different by tests | 88/88 | [Demo](https://github.com/MrVempiree/web-security-labs#demo) |
| [vulnledger](https://github.com/MrVempiree/vulnledger) | Self-hostable findings-management platform (Express + PostgreSQL + React) — import, triage, assign, sanitised export. A tracker, not a scanner | API 12/12 · web 7/7 | [Demo](https://github.com/MrVempiree/vulnledger#demo) |
| [cors-hunter](https://github.com/MrVempiree/cors-hunter) | Rust CORS misconfiguration scanner with correct browser semantics — reflected/null origins, wildcard-with-credentials, broken preflights | 14/14 | [Demo](https://github.com/MrVempiree/cors-hunter#demo) |
| [api-bola-scan](https://github.com/MrVempiree/api-bola-scan) | Rust API tester for BOLA/IDOR, broken auth, excessive data exposure & unbounded-list enumeration — safe, read-only, unauthenticated probes only | 15/15 | [Demo](https://github.com/MrVempiree/api-bola-scan#demo) |
| [prompt-shield](https://github.com/MrVempiree/prompt-shield) | Prompt-injection & jailbreak testing for LLM apps — 42 probes, canary leak detection, graded report | 95/95 | [Demo](https://github.com/MrVempiree/prompt-shield#demo) |

Supporting work:
[takeover-check](https://github.com/MrVempiree/takeover-check)
(Rust subdomain-takeover checker, 25 services, 13/13 tests),
[Aureluis-Ai](https://github.com/MrVempiree/Aureluis-Ai) (self-hosted
Telegram AI assistant, TypeScript monorepo, 80/80 tests, CI green) and
[ClipForge](https://github.com/MrVempiree/ClipForge) (AI-agent video
clipping skill, 50 unit + 20 self-test checks).

More on GitHub: https://github.com/MrVempiree?tab=repositories

## New tools — December 2026

Twelve new tools shipped in December 2026. Latest first:

- [blanc-agent](https://github.com/MrVempiree/blanc-agent) — personal AI
  agent: any-model API with fallback, 10 specialist sub-agents,
  bug-bounty workflow, connectors, memory — fully terminal-based, no web UI.
  Published 21 Dec 2026.

- [vempire-bot](https://github.com/MrVempiree/vempire-bot) — security-first
  GitHub automation bot: PR risk scan, Qwen4 AI review, issue triage,
  CI diagnosis, community welcomes and `/vempire` commands, running in
  GitHub Actions. 263 tests, v0.9.0. Nine tools are now Rust-only in
  their original repos (122 Rust tests total).

Then five earlier tools:

- [bundle-secrets](https://github.com/MrVempiree/bundle-secrets) — find
  hardcoded API secrets in shipped JavaScript bundles, and prove which
  ones the app actually uses. Rust, 16 tests.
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

Five more, published 17 Dec 2026 and four rebuilt in Rust
19 Dec 2026 (cart-logic-scan stays Python): [oauth-audit](https://github.com/MrVempiree/oauth-audit)
(OAuth2/OIDC misconfiguration, Rust, 14 tests) ·
[graphql-audit](https://github.com/MrVempiree/graphql-audit) (GraphQL
security, Rust, 14) · [bucket-hunter](https://github.com/MrVempiree/bucket-hunter)
(cloud-storage exposure, Rust, 14) ·
[cart-logic-scan](https://github.com/MrVempiree/cart-logic-scan) (e-commerce
business-logic tampering, 45) ·
[agent-shield](https://github.com/MrVempiree/agent-shield) (AI-agent / MCP
tool abuse, Rust, 14).

## The numbers, itemised

1,159 tests passing across 22 of my own repos, recounted
27 Dec 2026 after the Rust rebuild and repo cleanup: fang-sast 12, web-security-labs 88, prompt-shield 95, Aureluis-Ai 80, takeover-check 13, cors-hunter 14, tlsgrade 37, api-bola-scan 15, jailbreak-harness 25, mcp-vuln-scan 18, bundle-secrets 16, vulnledger 19 (API 12 + web 7), bounty-recon-kit 11, ClipForge 70 (50 unit + 20 self-test), oauth-audit 14, graphql-audit 14, bucket-hunter 14, cart-logic-scan 45, agent-shield 14, vempire-bot 263, blanc-agent 267, pocket-agent 15. If a number here ever disagrees
with a repo README, the repo README wins and this page gets fixed.

## Skills

- **Web & API security:** OWASP Top 10 / OWASP API risks, XSS, SQL
  injection, broken access control & BOLA/IDOR, CORS & browser trust
  flaws, subdomain takeover, JWT/crypto misuse, security headers
- **Security automation:** Rust and Python (stdlib-first, zero-dependency where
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

*Updated 1 Jan 2027. Test. Verify. Report.*

## License

MIT — see [LICENSE](LICENSE).
