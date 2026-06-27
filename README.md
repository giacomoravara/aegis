<div align="center">

<img src="assets/avatar.png" alt="aegis" width="108" height="108" />

# aegis

**Autonomous security testing as a portable agent skill.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/type-agent_skill-3ddc84)](skills/aegis/SKILL.md)
[![Works with](https://img.shields.io/badge/works_with-Claude_·_Cursor_·_Codex_·_Gemini_·_Copilot_·_Windsurf-000)](#install)
[![Authorized use only](https://img.shields.io/badge/use-authorized_targets_only-red)](#safety)

[Website](https://giacomoravara.github.io/aegis/) · [Install](#install) · [How it works](docs/ARCHITECTURE.md)

</div>

aegis turns your coding agent into an autonomous penetration tester. It recons a target, plans attacks
scoped to the surface, tests each vulnerability class, and **validates findings with real proof-of-concept
exploits in an isolated Docker sandbox**, reporting only confirmed issues with no false positives.

It is a single `SKILL.md` your agent loads. No Python package, no daemon, no separate model API key, no
SaaS. Your agent's own model is the reasoning loop. The steps are tool-agnostic, so the same skill runs in
Claude Code and Codex.

> ⚠️ **Authorized testing only.** aegis is offensive-capable. Use it solely on systems you own or are
> explicitly authorized to test. It enforces an authorization gate and refuses unauthorized targets.

## Install

The fastest path, with the [`skills`](https://github.com/vercel-labs/skills) CLI, which supports 70+ agents:

```bash
npx skills add giacomoravara/aegis
# or target specific agents:
npx skills add giacomoravara/aegis -a claude-code -a cursor -a codex
```

It detects your agent and installs `SKILL.md` to the right place. To do it by hand, drop the file in the
host's skills directory:

| Agent | Path |
|---|---|
| Claude Code | `~/.claude/skills/aegis/SKILL.md` |
| Cursor | `~/.cursor/skills/aegis/SKILL.md` |
| Codex | `~/.codex/skills/aegis/SKILL.md` |
| Gemini CLI | `~/.gemini/skills/aegis/SKILL.md` |
| GitHub Copilot | `~/.copilot/skills/aegis/SKILL.md` |
| Windsurf | `~/.codeium/windsurf/skills/aegis/SKILL.md` |
| Antigravity | `~/.gemini/antigravity/skills/aegis/SKILL.md` |
| Cline | `~/.agents/skills/aegis/SKILL.md` |

> The skill is plain `SKILL.md` with YAML frontmatter, so it runs in any agent that supports the open
> Agent Skills format. A `.claude-plugin/` manifest is included for the Claude Code plugin marketplace.

## Usage

Ask your agent, in plain language:

```text
pentest the app in ./my-service. I own it, scope is localhost:3000, focus on auth and IDOR.
```

aegis runs the authorization gate, recons, plans, tests, validates PoCs in a sandbox, and writes a report
under `aegis_runs/`.

## Features

- **Targets:** local codebase, git repo, or a running web app, plus multi-target and authenticated testing.
- **Coverage:** access control / IDOR, injection (SQL / NoSQL / command / SSTI), SSRF, XXE, deserialization,
  XSS (reflected / stored / DOM), CSRF, prototype pollution, JWT / session flaws, business-logic and race
  conditions, secrets / misconfig, vulnerable dependencies, cloud / infra misconfig.
- **Validation:** builds and runs minimal PoCs in a Docker sandbox to confirm impact.
- **Scan modes:** `full`, `quick` (light / PR), `diff` (changed code only).
- **Output:** `aegis_runs/<run>/` with `findings.md` plus `findings.json`, recon map, PoCs, screenshot evidence.
- **Autofix:** generate remediation patches or open a fix PR on request.
- **CI mode:** non-interactive run, non-zero exit on findings, with an example GitHub Action included.

## Requirements

- A host agent: **Claude Code** or **Codex**.
- **Docker** for dynamic testing and PoC validation. Without it, aegis degrades to static and passive recon.
- Optional: a Playwright / browser tool for client-side classes (XSS / CSRF / DOM).

## Safety

aegis enforces an authorization gate before active testing, strict scope checks on every active action, no
destructive payloads or denial-of-service or mass-targeting, sandbox-only PoC execution, and secret
redaction in reports. See [`skills/aegis/SKILL.md`](skills/aegis/SKILL.md) sections 0 and 10. You are
responsible for staying within scope and the law.

## How it works

The Think-Plan-Act-Observe loop, components, and sandbox model are described in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Repository layout

```text
skills/aegis/SKILL.md        the skill (primary artifact)
.claude-plugin/              plugin manifest for the Claude Code marketplace
docs/ARCHITECTURE.md         design and internals
.github/workflows/aegis.yml  example CI security scan
index.html                   project website (GitHub Pages)
```

## License

[Apache-2.0](LICENSE).
