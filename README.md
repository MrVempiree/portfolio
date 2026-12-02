# Lavish Gangwar — Portfolio

Personal portfolio site of **Lavish Gangwar** (VEMPIRE) — cybersecurity
researcher and web pentester based in India, open to remote work.

Live site: https://mrvempiree.github.io/portfolio/

## About

My ground is the OWASP Top 10 — the flaws that hide in how browsers trust
origins, how DNS records outlive the services they point at, and how input
becomes code. CORS misconfigurations, subdomain takeover and XSS are where
I spend most of my time. When a manual check proves itself, I automate it:
lightweight tools, full test suites. Test. Verify. Report.

## Flagship projects

Six flagship builds, chosen for the target roles — Junior Application
Security Engineer, Web & API Security, Python Security Automation (LLM
security secondary):

- [web-security-labs](https://github.com/MrVempiree/web-security-labs) —
  hands-on web security labs for practising the OWASP Top 10: vulnerable +
  secure pairs, 65/65 tests passing, zero runtime dependencies.
- [fang-sast](https://github.com/MrVempiree/fang-sast) — zero-dependency
  SAST-lite scanner for Python and JavaScript/TypeScript: regex rule
  engine, secret detection, CI exit codes. 120/120 tests passing. Regex
  only — no AST or data-flow analysis.
- [vulnledger](https://github.com/MrVempiree/vulnledger) — self-hostable
  vulnerability-findings platform: Express + Drizzle + PostgreSQL API,
  React + Vite UI, Docker Compose. Web suite 5/5 passing; API suite 12
  tests counted from source. CI is red at the API-test step only (missing
  `TEST_DATABASE_URL` secret) and a drizzle-orm SQL injection
  (GHSA-gpj5-g38j-94v9) is recorded with an approved upgrade still to land.
- [cors-hunter](https://github.com/MrVempiree/cors-hunter) — a CORS
  misconfiguration scanner for authorised web security testing. Seven targeted
  checks, with request/response evidence and a concrete fix for every
  finding. Zero dependencies, 40/40 tests on main (48/48 on the review
  branch fixing unreachable-target handling).
- [api-bola-scan](https://github.com/MrVempiree/api-bola-scan) — API
  security tester: finds BOLA/IDOR, broken auth and excessive data exposure
  with safe unauthenticated GET probes only. 12/12 tests passing.
- [prompt-shield](https://github.com/MrVempiree/prompt-shield) — LLM
  prompt-injection and jailbreak testing toolkit: 42 probes, canary leak
  detection, severity-weighted risk scoring, a fix for every failure.
  80/80 tests passing. Secondary specialisation.

Supporting work: [takeover-check](https://github.com/MrVempiree/takeover-check)
(subdomain-takeover checker, 45/45 tests on main),
[Aureluis-Ai](https://github.com/MrVempiree/Aureluis-Ai) (Telegram AI
assistant, built in TypeScript) and
[ClipForge](https://github.com/MrVempiree/ClipForge) (AI-agent skill for
long-form to short-form video clipping: 11-stage pipeline, editorial
scoring, ffmpeg rendering, captions, audio enhancement and automated
quality control. 49/49 unit tests + 20/20 self-test checks, verified
30 Nov 2026).

More on GitHub: https://github.com/MrVempiree?tab=repositories

## New — December 2026

Six new tools, shipped December 2026:

- [bundle-secrets](https://github.com/MrVempiree/bundle-secrets) — find
  hardcoded API secrets in shipped JavaScript bundles, and prove which ones
  the app actually uses.
- [mcp-vuln-scan](https://github.com/MrVempiree/mcp-vuln-scan) — live
  security scanner for MCP servers: prompt injection, tool poisoning,
  secret leaks and unsafe tools, tested against the running server.
- [jailbreak-harness](https://github.com/MrVempiree/jailbreak-harness) —
  red-team harness for LLM apps: run categorised jailbreak and
  prompt-injection campaigns against any OpenAI-compatible endpoint and get
  a graded report.
- [api-bola-scan](https://github.com/MrVempiree/api-bola-scan) — API
  security tester: finds BOLA/IDOR, broken auth and excessive data exposure
  with safe unauthenticated probes.
- [tlsgrade](https://github.com/MrVempiree/tlsgrade) — grade any site's TLS
  and security headers A–F: live handshake analysis, CSP parsing, cookie
  flags, exact fixes.
- [bounty-recon-kit](https://github.com/MrVempiree/bounty-recon-kit) —
  bug-bounty recon pipeline: subdomains, live hosts, tech detection and
  redirect-param discovery in one CLI.

## Skills

What the repositories above demonstrate:

- **Web application security** — OWASP Top 10, web penetration testing,
  CORS misconfigurations, XSS, subdomain takeover, dangling DNS, API
  security (BOLA / IDOR).
- **Security automation** — Python tooling, lightweight CLIs,
  unit-tested engines, reproducible test runs, fingerprint datasets, JSON and
  Markdown reporting.
- **AI application development** — TypeScript, AI agents and automation
  (Aureluis-Ai); LLM security as a secondary specialisation
  (prompt-shield).
- **Workflow and tools** — Burp Suite, Git and GitHub, evidence-first
  reporting, open-source collaboration, authorised testing only.

## This site

A static site: `index.html` plus `assets/`. No build step, no telemetry,
no tracking, no accounts. Open `index.html` in a browser, or serve the
folder with any static file server.

## Contact

- GitHub: https://github.com/MrVempiree
- Email: mrvempiree@gmail.com

## License

MIT — see [LICENSE](LICENSE).
