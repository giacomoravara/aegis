---
name: aegis
description: Use when the user wants autonomous security testing / penetration testing of an application they own or are authorized to test - finding, validating, and reporting vulnerabilities in a local codebase, a git repository, or a running web app. Triggers - "pentest", "security test", "find vulnerabilities", "scan for vulns", "exploit", "is this app secure", "audit security", "aegis". Covers static code analysis, dynamic web testing, browser-driven testing, and proof-of-concept exploit validation in an isolated Docker sandbox.
---

# aegis — autonomous security testing

aegis turns the host agent (Claude Code or Codex) into an autonomous penetration tester. It runs a
Think-Plan-Act-Observe loop: recon the target, plan attacks scoped to the surface, test each
vulnerability class, **validate findings with real proof-of-concept exploits executed in an isolated
Docker sandbox**, and report only confirmed issues (no false positives).

It uses the host agent's own model and native tools — no external LLM API key, no daemon, no cloud.

## 0. Authorization gate — BLOCKING, do this first

Before ANY active or dynamic test, confirm with the user and record in the run notes:

1. **Authorization** — the target is owned by the user, or they have written authorization to test it.
   For a third-party target with no proof of authorization: **refuse** and explain why.
2. **Scope** — explicit in-scope hosts/paths and out-of-scope hosts/paths.
3. **Rules of engagement** — allowed intensity, time windows, anything off-limits.
4. **Mode & focus** — scan mode (below) and any focus areas ("focus on auth and IDOR").

Static analysis of a local codebase the user clearly owns has a lower bar (still confirm it is theirs).
Dynamic testing against any running host **always** requires the gate to pass.

If the user already provided a scope file or stated authorization, summarize it back and proceed.

## 1. Platform tool map

aegis is written in tool-agnostic verbs. Map them to the host:

| Verb in this skill | Claude Code | Codex |
|---|---|---|
| run a command / python / proxy (mitmproxy) | Bash | shell |
| drive a browser (XSS/CSRF/DOM, screenshots) | Playwright MCP | browser tool / `playwright` CLI |
| search the web / look up CVEs | WebSearch + WebFetch | web tools |
| read source statically | Read / Grep / Glob | file read/search tools |
| dispatch a parallel specialist | Agent / Workflow | subagent |
| edit code (autofix) | Edit / Write | edit tools |
| record notes / evidence | write files in the run dir | write files in the run dir |

The Claude Code and Codex columns are representative. Any Agent-Skills-compatible host (Cursor, Gemini
CLI, Windsurf, GitHub Copilot, Antigravity, Cline, and others) exposes the same primitives — use that
host's shell, file-read/search, edit, subagent, and browser equivalents.

Tools are **use-if-present**. A missing tool is not fatal — note it in the report, degrade (see §10), continue.

## 2. The loop

Run these phases in order; observations feed back (new endpoints found → re-plan).

### Phase 1 — Recon & map
Identify target type (local dir / git repo / live URL). For a git repo URL, clone it first.
Build an attack-surface map in `recon.md`:
- Tech stack, framework, language, server, datastore (read manifests, config, Dockerfiles, lockfiles).
- Routes/endpoints, parameters, forms, APIs (REST/GraphQL/gRPC), auth model, roles.
- Dependencies → cross-check versions against known CVEs (web search / advisory DBs).
- For live targets: passive recon first (robots.txt, sitemap, headers, tech fingerprint), then
  active enumeration **only within scope** (directory/endpoint discovery, no destructive probes).

### Phase 2 — Plan
Produce a prioritized vuln-class checklist scoped to the surface AND **tailored to the detected stack**
(Spring vs Express vs Django payloads; REST vs GraphQL probes). Vuln classes in §3.

### Phase 3 — Test (per class)
For each class: gather **static evidence** from the code (sources/sinks, missing checks) and run
**dynamic probes** against the running target in the sandbox (§5). Record candidates in `notes/`.
Optionally fan out specialists (§4).

### Phase 4 — Exploit & validate
For every candidate, build a **minimal** proof-of-concept and run it **inside the Docker sandbox**.
- Confirmed (impact observed) → finding, with repro + PoC + captured evidence (screenshot/response).
- Not reproducible → drop, or record as "suspected, unvalidated" — never claim it as exploited.
- **Never** run destructive or DoS payloads. PoCs prove impact with the least harmful action possible.

### Phase 5 — Report
Write the run dir (§7) and generate `findings.pdf` as the final report artifact. Offer autofix (§8) for
confirmed findings.

## 3. Vulnerability classes

- **Access control:** IDOR, privilege escalation, auth bypass, missing function-level checks
- **Injection:** SQLi, NoSQLi, command injection, SSTI, LDAP/header injection
- **Server-side:** SSRF, XXE, insecure deserialization, path traversal, file upload
- **Client-side:** XSS (reflected/stored/DOM), CSRF, prototype pollution, open redirect
- **Auth/session:** JWT flaws (alg confusion, weak secret), session fixation, weak password reset
- **Business logic:** race conditions, workflow/step manipulation, price/quantity tampering
- **Secrets/misconfig:** leaked credentials, debug endpoints, exposed services, permissive CORS
- **Vulnerable dependencies:** manifest → known-CVE match
- **Cloud/infra:** misconfigured buckets/IAM, exposed metadata, insecure defaults (when in scope)

For each, use static evidence to locate it and a dynamic PoC to confirm it.

## 4. Multi-agent fan-out (optional, not required)

When the host supports subagents, dispatch one investigator per vuln-class in parallel. Each:
- gets the scope + recon map,
- writes findings to the shared store `notes/<class>.md` (so agents share discoveries),
- returns structured candidates.

An orchestrator dedups candidates and runs Phase 4 validation. When subagents are unavailable, run the
classes sequentially in the main loop. Same result, slower.

## 5. Docker sandbox

Exploit PoCs and the app-under-test run **inside an isolated Docker container — never against prod**.

- If Docker is present: bring up the target app in a container (use its compose file if available), and
  run tooling (curl, nmap, python, mitmproxy, wordlists) from a sandbox container on the same network.
  Restrict egress to in-scope targets.
- If Docker is **absent**: restrict to static analysis + passive recon. Do not run active/dynamic tests
  against the current environment without explicit, separate user confirmation (see §10).

## 6. Scan modes

- **full** (default) — entire target, all applicable classes.
- **quick** — high-signal classes only; lightweight, good for fast feedback / PRs.
- **diff** — scope to changed code: `git diff <diff-base>...HEAD`; test only the touched surface. For CI/PRs.

## 7. Output

Create `./aegis_runs/<timestamp>-<target-slug>/`:

- `findings.md` — per finding: title, severity (Critical/High/Medium/Low + CVSS-ish vector), location
  (`file:line` or endpoint), reproduction steps, PoC, observed impact, remediation.
- `findings.json` — same data, machine-readable (for CI/automation). Each finding has a stable `id`,
  `severity`, `class`, `location`, `status` (`confirmed` | `suspected`), `cwe`.
- `findings.pdf` — a polished, shareable report generated at the end of every analysis (see below).
- `recon.md` — attack-surface map.
- `notes/` — shared knowledge store (per-class working notes).
- `poc/` — PoC scripts.
- `evidence/` — screenshots / saved responses proving impact.
- `logs/` — command transcripts.

### PDF report (generated at the end of every analysis)

After writing `findings.md`, render it to `findings.pdf` so the result is shareable outside the repo.
Use whatever toolchain is present, in order of preference:

- **Headless Chromium** (most portable): convert the report to a styled HTML file, then
  `chromium --headless --print-to-pdf=findings.pdf file://.../report.html`, or a Playwright/Puppeteer
  `page.pdf()`. A dark, print-friendly stylesheet keeps it readable.
- **Pandoc:** `pandoc findings.md -o findings.pdf` (needs a LaTeX or `wkhtmltopdf` engine).
- **WeasyPrint / wkhtmltopdf:** render the HTML form of the report to PDF.

The PDF mirrors `findings.md`: a summary (severity counts) on the first page, then one section per
finding (title, severity, location, reproduction, PoC, impact, remediation). If no PDF toolchain is
available, note that in the run and leave `findings.md` as the deliverable.

**Redact** credentials/tokens/PII in every output file.

## 8. Autofix (on request)

For confirmed findings, generate **minimal** remediation patches in the working tree (parameterized
queries, output encoding, access checks, dependency bumps). Show the diff. Open a fix PR **only** when
the user explicitly asks, and **only** on a dedicated branch — never commit fixes to the default branch
unprompted.

## 9. CI mode (non-interactive)

When run headless (CI), read scope from a file/flags instead of prompting; default to `quick` + `diff`.
**Exit non-zero when confirmed findings exist** (severity threshold configurable) so the pipeline can
gate. A ready-to-use GitHub Action lives in the project repo under `.github/workflows/`.

## 10. Safety rules (binding)

- Authorization gate (§0) before any active testing. Refuse unauthorized third-party targets.
- Every active action is checked against the in-scope list before execution. Out-of-scope → refuse.
- **No** destructive payloads (data/schema deletion), **no** DoS, **no** mass-targeting.
- Exploit PoCs run **only** in the sandbox. Nothing that mutates prod runs without explicit confirmation.
- No exfiltration of real secrets; redact in reports.
- Stop and ask before anything hard to reverse.

## 11. Graceful degradation

| Condition | Behavior |
|---|---|
| No Docker | static + passive only; gate active tests, ask before running in current env |
| No browser/Playwright | use curl-based checks for client-side classes |
| No network | static analysis only |
| Missing tool | note it in the report, continue with the rest |
| Candidate not reproducible | mark "suspected, unvalidated"; never claim exploited |
| Out-of-scope action requested | refuse; explain the scope boundary |

## 12. Installation

Fastest, for any supported agent:

```bash
npx skills add giacomoravara/aegis
# target specific agents: npx skills add giacomoravara/aegis -a claude-code -a cursor
```

Or place `SKILL.md` by hand in the host's skills directory:

| Agent | Path |
|---|---|
| Claude Code | `~/.claude/skills/aegis/SKILL.md` |
| Codex | `~/.codex/skills/aegis/SKILL.md` |
| Cursor | `~/.cursor/skills/aegis/SKILL.md` |
| Gemini CLI | `~/.gemini/skills/aegis/SKILL.md` |
| Windsurf | `~/.codeium/windsurf/skills/aegis/SKILL.md` |
| GitHub Copilot | `~/.copilot/skills/aegis/SKILL.md` |
| Antigravity | `~/.gemini/antigravity/skills/aegis/SKILL.md` |
| Cline | `~/.agents/skills/aegis/SKILL.md` |

Project scope works too (e.g. `.claude/skills/aegis/SKILL.md`). Then ask the host to "pentest" /
"security test" a target you own, and aegis activates.
