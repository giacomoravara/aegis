# aegis architecture

aegis is a single `SKILL.md` loaded by a host agent (Claude Code or Codex). There is no separate
runtime: the host agent's model is the reasoning loop, and the host's native tools provide capabilities.

## Design principles

- **Skill, not a product.** One file, no Python package, no daemon, no LiteLLM, no per-token API key.
- **Portable.** Steps are written in tool-agnostic verbs with a per-platform tool map, so the same skill
  works in Claude Code and Codex.
- **Local + privacy-preserving.** No cloud platform, no telemetry, no third-party integrations.
- **Validation over volume.** Findings are confirmed with real PoCs in a sandbox; unconfirmed candidates
  are reported as "suspected", never as exploited.

## The loop (Think-Plan-Act-Observe)

```
0. Authorize & scope   (blocking gate — ownership/authorization, in/out scope, RoE, mode, focus)
1. Recon & map         (tech stack, endpoints, deps, auth model → recon.md)
2. Plan                (vuln-class checklist scoped to surface AND tailored to detected stack)
3. Test (per class)    (static evidence from code + dynamic probing in sandbox)
4. Exploit & validate  (minimal PoC run in Docker sandbox → confirm impact, capture evidence)
5. Report              (findings.md + findings.json + evidence; optional autofix)
```

Observations from phases 3–4 feed back into the plan.

## Components

| Component | Responsibility |
|---|---|
| Authorization gate | Refuse unauthorized targets; record scope and rules of engagement |
| Recon mapper | Build the attack-surface map; fingerprint stack; CVE-match dependencies |
| Planner | Produce a prioritized, stack-tailored vuln-class checklist |
| Class testers | Per vuln class: static evidence + dynamic probes (optionally parallel subagents) |
| Validator | Build and run minimal PoCs in the Docker sandbox; confirm or drop |
| Reporter | Write the run dir; redact secrets |
| Autofixer (opt-in) | Generate remediation patches; open a fix PR on request |

## Sandbox model

The app-under-test and all exploit PoCs run inside an isolated Docker container, never against prod.
Egress is restricted to in-scope targets. Without Docker, aegis degrades to static + passive recon and
gates any active test behind explicit confirmation.

## Multi-agent fan-out

When the host supports subagents, one investigator per vuln class runs in parallel, sharing discoveries
through a common `notes/` store (coordination). An orchestrator dedups and validates. Without subagents,
the same classes run sequentially.

## Positioning

aegis covers the capability surface of a full autonomous pentest tool — recon, dynamic web testing,
browser automation, PoC validation, agent fan-out, scan modes (full/quick/diff), autofix, and CI — but
ships as a portable skill running on an existing coding agent rather than a standalone tool with its own
model API key. SaaS/enterprise features (a hosted platform, continuous monitoring, ticketing/chat
integrations, BYOK/SSO, telemetry) are intentionally out of scope: aegis stays local, single-file, and
privacy-preserving.
