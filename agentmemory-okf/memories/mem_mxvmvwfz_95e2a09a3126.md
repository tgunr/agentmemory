---
type: Fact
title: # Package the Amazon integration as a reusable skill with docs

source: hermes
s
description: # Package the Amazon integration as a reusable skill with docs

source: hermes
session_id: local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a
resource: hermes://session/local-0499b
resource: agentmemory://memory/mem_mxvmvwfz_95e2a09a3126
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_f7cbf429"]
timestamp: 2026-12-20T09:18:36.470Z
source: agentmemory
strength: 7
---
# Content

# Package the Amazon integration as a reusable skill with docs

source: hermes
session_id: local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a
resource: hermes://session/local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a

# Conversation

- **Session ID:** `local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T12:40:01Z
- **Ended:** 2026-12-19T13:21:22Z
- **Messages:** 201
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_f7cbf429`
- **Tokens:** 427793 in / 57127 out

---

### 👤 User — 2026-12-19T12:41:22Z

# Kanban task t_f7cbf429: Package the Amazon integration as a reusable skill with docs

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_f7cbf429

## Body
Goal: turn the completed lookup and ordering code into a clean, reusable skill the agent can load.

Scope:
- Skill entry point/manifest with a clear description, inputs, outputs, and when to use it.
- README covering: one-time setup (keychain entries, dependencies, browser install), how to authenticate, how to look up orders, how to dry-run and confirm an order, and how to revoke stored sessions.
- Combine the design docs into an 'architecture and risks' section (ToS, account lockout, MFA, secret handling).
- Run the full test suite; ensure no secrets or session cookies are committed (add .gitignore entries and scan the diff).
- Provide a short troubleshooting table for the common failure modes (expired session, captcha, layout change, OTP prompt).

Acceptance: a fresh checkout can install dependencies, run tests offline, and follow the README to complete a read-only lookup against a real account; the skill loads and is discoverable by the agent.

## Recent work by @default
- t_cfb53eb2 — Test PopClip extension end-to-end on macOS (2026-12-19 06:39, just now): Ran the PopClip→Hermes E2E matrix on both the Linux worker and the macOS host pro.local: 11/11 new E2E cases (selected text, clipboard fallback, empty clipboard, 100 KB text, unreachable endpoint, bad
- t_73196033 — Document installation, configuration, and troubleshooting (2026-12-19 06:39, just now): Wrote the user-facing README for the Hermes PopClip extension: requirements, an architecture/flow diagram, install steps, enabling the Hermes API server (including LAN/SSH-tunnel and multi-profile cas
- t_9f86a4a2 — Design credential, session, and safety guardrails for Amazon access (2026-12-19 06:31, 8m ago): Wrote the Amazon credential/session/safety design doc (secret inventory with all 5 named secrets, exact macOS `security` commands, one-time headed login + MFA with ephemeral-profile cleanup, sliding s
- t_b686a659 — Reseach accessory for Newe Macbook Pro (2026-12-19 06:30, 10m ago): All research is done and consolidated. The machine in your session history is the 16-inch MacBook Pro (2026), M5 Pro, 24GB/2TB: 3× Thunderbolt 5 (USB-C, DisplayPort 2.1), 1× HDMI 2.1-class (8K60/4K240
- t_965b505b — Synthesize final MacBook Pro accessory recommendation (2026-12-19 06:27, 12m ago): Wrote a one-page purchase recommendation combining the port fact sheet, 10GbE dock research and INNOCN connection plan. Primary pick is the Sonnet Echo 21 TB5 SuperDock (ECHO-DK21-T5, $499.99) - the o


work kanban task t_f7cbf429

### 🤖 Assistant — 2026-12-19T12:41:29Z

<details><summary>Reasoning</summary>

rt1.1.b2vGO1Jfy0QboF/7MaImBAJNlDkKn9AiEUZ08BgJYSKlwW6fZJ4vZbBvUZghZB8+znP/x8bZFOKTCoNRCI9R40kmwOKy+o/hL7C7MU3D3bnwWxVOOpvzkpfh7W1A2NH9iI8pO45MGu1vd87lBM4xT3SPi1+IEv/0GCgIU6g5x+2gO4i7TMUdCScRm2sgiCFjiPC1vwxwLU4QAi2e51TeXv2+5wbn58OhF1/uFVzb8YCQC1VE76hWkvLsP5uBZs3Xwna1l9ats66T2NsW/VsvMfS2EUYRpfnf3im6HCWiM4BnYIRpqykEJ6+YTa+1l/YEKkCt6NJ1D6SrRZCAfwldpUKcLFOjJuquaRNgGURWOf9+2KPArcp2JrE1f14pfzVOrUkFrtcoef83T5jw8axzFC4kkMTUMZsrsNOiAvOrDavS2m3n/3fFTBW6/RiKfJP20BSUH5aaPMVVxbE6x3eQrgg7nxyGEqU6ogNdXDiRlXmc04OVauKntsjT4B5toLB6f4cGNSYzJ0cbSudJDItBcTXG7dek9V8+QVm0v12qhg==

</details>

**Tool call: kanban_show**

```json
{}
```

**Tool call: terminal**

```json
{
  "command": "ls -la; echo ---; ls -la ~/.hermes/kanban/workspaces/ 2>/dev/null | head -40"
}
```

### 🤖 Assistant — 2026-12-19T12:41:37Z

<details><summary>Reasoning
