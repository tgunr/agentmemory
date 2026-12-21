---
type: Fact
title: # Research viable Amazon account access approaches and recommend one

source: he
description: # Research viable Amazon account access approaches and recommend one

source: hermes
session_id: local-dcd7d1fd31e7102b2430a704ec898eadc97eb1da843753758584f77d1ff7ea90
resource: hermes://session/local
resource: agentmemory://memory/mem_mxvmxant_37f3d97ac568
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_8c9c784f"]
timestamp: 2026-12-20T09:19:41.615Z
source: agentmemory
strength: 7
---
# Content

# Research viable Amazon account access approaches and recommend one

source: hermes
session_id: local-dcd7d1fd31e7102b2430a704ec898eadc97eb1da843753758584f77d1ff7ea90
resource: hermes://session/local-dcd7d1fd31e7102b2430a704ec898eadc97eb1da843753758584f77d1ff7ea90

# Conversation

- **Session ID:** `local-dcd7d1fd31e7102b2430a704ec898eadc97eb1da843753758584f77d1ff7ea90`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T12:23:03Z
- **Ended:** 2026-12-19T12:31:58Z
- **Messages:** 32
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_8c9c784f`
- **Tokens:** 88619 in / 7509 out

---

### 👤 User — 2026-12-19T12:23:58Z

# Kanban task t_8c9c784f: Research viable Amazon account access approaches and recommend one

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_8c9c784f

## Body
Goal: determine the most viable way to give the agent access to a user's Amazon account for (a) looking up past orders and (b) placing orders, and write a short recommendation.

Cover at least:
- Official Amazon APIs: check what exists for consumer accounts (e.g. Product Advertising API is catalog-only; note whether any order or checkout API is available to individuals, and what requires Seller/developer credentials).
- Browser automation against amazon.com with the user's own logged-in session (e.g. Playwright/Selenium), including MFA/OTP prompts, captchas, and session persistence.
- Data export routes for order history (Amazon's 'Request my data' / order history reports) as a read-only fallback.
- Third-party tools or libraries already doing this, and their maintenance status.
- Legal/ToS and account-safety risks (automated checkout, rate limits, account lockouts), plus mitigations.

Deliverable: a concise markdown recommendation with the chosen approach, rejected alternatives and why, required dependencies, and the highest-risk steps. Acceptance: a reader can pick up the doc and know exactly which technique the implementation tasks should use. Do not write production code beyond small proof-of-concept snippets.

## Recent work by @default
- t_056e2400 — Find referenced MacBook Pro model and port specifications (2026-12-19 06:22, just now): Identified the machine from session history as the 16-inch MacBook Pro with M5 Pro (2026, 24GB/2TB, Space Black, nano-texture; session local-041f87…, corroborated by the 16-inch order in mail triage) 
- t_68d87b6d — Scaffold PopClip extension bundle and settings (2026-12-19 05:34, 48m ago): Scaffolded the installable Hermes PopClip extension at Hermes.popclipext/ (Config.plist + hermes.js entry point + lib/hermes-client.js + README.md) and packaged it as Hermes.popclipext.zip. Config dec
- t_1d79f8ff — Define PopClip-to-Hermes integration contract (2026-12-19 05:17, 1h ago): Wrote popclip-hermes/INTEGRATION.md defining the PopClip→Hermes contract from the local Hermes source/docs: ingest is the API server (default 127.0.0.1:8642) with Bearer API_SERVER_KEY auth; default a
- t_f621ea90 — Outbound caller ID still 7269991835 on voipms trunk/route (and leftover CARLTON TC test context) (2026-12-18 19:14, 11h ago): Outbound caller ID now presents 9365043330 end to end. On the FreePBX VM: voipms trunk outcid, voipms-out route outcid and extensions 100/101 outbound CID all set to 9365043330 (plus the live astDB AM
- t_c0664614 — Fix dead inbound route for 7269991835 (TC1 points at nonexistent 'ivr' context) (2026-12-18 18:51, 11h ago): Fixed the dead 7269991835 inbound route: time condition 1's true destination was the legacy 'ivr,1,1' (no such context) and now points at IVR 1 ('ivr-1,s,1') like TC2 does for ivr-2; reloaded FreePBX.


work kanban task t_8c9c784f

### 🤖 Assistant — 2026-12-19T12:24:11Z

**Tool call: kanban_show**

```json
{}
```

### 🤖 Assistant — 2026-12-19T12:24:20Z

**Tool call: web_search**

```json
{
  "query": "Amazon API for personal orders checkout consumer account -seller central \"Order API\" individuals"
}
```

**Tool call: web_search**

```json
{
  "query": "Playwright Amazon automation order history checkout library github maintained"
}
```

**Tool call: web_search**

```json
{
  "query": "Amazon \"Request my data\" order history export download CSV privacy central"
}
```


