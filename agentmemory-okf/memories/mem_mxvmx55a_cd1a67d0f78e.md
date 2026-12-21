---
type: Fact
title: # Design credential, session, and safety guardrails for Amazon access

source: h
description: # Design credential, session, and safety guardrails for Amazon access

source: hermes
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
resource: hermes://session/loca
resource: agentmemory://memory/mem_mxvmx55a_cd1a67d0f78e
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_9f86a4a2"]
timestamp: 2026-12-20T09:19:34.215Z
source: agentmemory
strength: 7
---
# Content

# Design credential, session, and safety guardrails for Amazon access

source: hermes
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
resource: hermes://session/local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60

# Conversation

- **Session ID:** `local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T12:24:06Z
- **Ended:** 2026-12-19T12:37:12Z
- **Messages:** 56
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2`
- **Tokens:** 112369 in / 28817 out

---

### 👤 User — 2026-12-19T12:25:05Z

# Kanban task t_9f86a4a2: Design credential, session, and safety guardrails for Amazon access

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_9f86a4a2

## Body
Goal: specify how the Amazon integration authenticates and stays safe, based on the approach chosen in the research task.

Requirements:
- Never store Amazon passwords, cookies, or OTP secrets in plaintext files or in the repo. Use macOS Keychain (or an equivalent secret store) and document the exact commands/API used to read and write entries.
- Define how an interactive login + MFA is performed once by the user and how the resulting session/cookies are persisted, refreshed, and invalidated.
- Define guardrails for purchasing: no order may be submitted without an explicit per-order confirmation containing item, quantity, price, shipping address, and total; a dry-run mode that stops at the checkout summary; a hard cap on spend per order; and a full audit log of every action.
- Read-only order lookup must never mutate account state.

Deliverable: a design doc plus the minimal skeleton module for secret storage (e.g. a keychain-backed helper with get/set/delete and tests using a mocked backend). Acceptance: the skeleton's tests pass and the doc lists every secret name, guardrail, and failure mode.

## Recent work by @default
- t_307545a4 — Research 10GbE, USB, and display accessory options (2026-12-19 06:23, just now): Researched 10GbE docks and modular 10GbE+hub combos for a MacBook Pro with an HDMI/DP-only Innicon monitor, writing a full comparison document. Five viable options with a must-have checklist: Sonnet E
- t_056e2400 — Find referenced MacBook Pro model and port specifications (2026-12-19 06:22, 1m ago): Identified the machine from session history as the 16-inch MacBook Pro with M5 Pro (2026, 24GB/2TB, Space Black, nano-texture; session local-041f87…, corroborated by the 16-inch order in mail triage) 
- t_68d87b6d — Scaffold PopClip extension bundle and settings (2026-12-19 05:34, 49m ago): Scaffolded the installable Hermes PopClip extension at Hermes.popclipext/ (Config.plist + hermes.js entry point + lib/hermes-client.js + README.md) and packaged it as Hermes.popclipext.zip. Config dec
- t_1d79f8ff — Define PopClip-to-Hermes integration contract (2026-12-19 05:17, 1h ago): Wrote popclip-hermes/INTEGRATION.md defining the PopClip→Hermes contract from the local Hermes source/docs: ingest is the API server (default 127.0.0.1:8642) with Bearer API_SERVER_KEY auth; default a
- t_f621ea90 — Outbound caller ID still 7269991835 on voipms trunk/route (and leftover CARLTON TC test context) (2026-12-18 19:14, 11h ago): Outbound caller ID now presents 9365043330 end to end. On the FreePBX VM: voipms trunk outcid, voipms-out route outcid and extensions 100/101 outbound CID all set to 9365043330 (plus the live astDB AM


work kanban task t_9f86a4a2

### 🤖 Assistant — 2026-12-19T12:25:27Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_9f86a4a2"
}
```

**Tool call: kanban_list**

```json
{}
```

### 🤖 Assistant — 2026-12-19T12:25:35Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_792c9df4"
}
```

**Tool call: skill_view**

```json
{
  "name": "kanban-worker"
}
```

### 🤖 Assistant — 2026-12-19T12:25:43Z

**Tool call: kanban_show**

```json
{
  "task_id": "t_8c9c784f"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_e9953b8d"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_f40bd249"
}
```

**Tool call: kanban_show**

```json
{
  "task_id": "t_f7cbf429"
}
```

### 🤖 Assistant — 2026-12-19T12:25:49
