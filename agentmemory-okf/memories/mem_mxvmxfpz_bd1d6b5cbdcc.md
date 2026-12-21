---
type: Fact
title: # PopClip Extension

source: hermes
session_id: local-e4572b5cd4dbc76cf77293b814
description: # PopClip Extension

source: hermes
session_id: local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee086daa72b9f11fb8c4
resource: hermes://session/local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee08
resource: agentmemory://memory/mem_mxvmxfpz_bd1d6b5cbdcc
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_025d5325"]
timestamp: 2026-12-20T09:19:48.137Z
source: agentmemory
strength: 7
---
# Content

# PopClip Extension

source: hermes
session_id: local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee086daa72b9f11fb8c4
resource: hermes://session/local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee086daa72b9f11fb8c4

# Conversation

- **Session ID:** `local-e4572b5cd4dbc76cf77293b814cda11d5f44715eb351ee086daa72b9f11fb8c4`
- **Source:** kanban
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T12:40:01Z
- **Ended:** 2026-12-19T12:47:11Z
- **Messages:** 17
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_025d5325`
- **Tokens:** 37585 in / 2607 out

---

### 👤 User — 2026-12-19T12:41:01Z

# Kanban task t_025d5325: PopClip Extension

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_025d5325

## Body
I want to build a PopClip extension that will take the current selection or clipboard and send it to Hermes as chat content

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_1d79f8ff (completed 1h ago)
Wrote popclip-hermes/INTEGRATION.md defining the PopClip→Hermes contract from the local Hermes source/docs: ingest is the API server (default 127.0.0.1:8642) with Bearer API_SERVER_KEY auth; default action is fire-and-forget POST /v1/runs (202, Idempotency-Key, optional X-Hermes-Session-Key), with synchronous /v1/chat/completions as the 'ask' mode and session endpoints for continuing a conversation. Documents the URL template, option/config keys, payload examples, the full status/error table with retry rules, clipboard fallback semantics (read-only, requirements: [] so the action appears with no selection), PopClip JS implementation notes, why hermes:// deep links cannot carry chat text today, security notes, and a checklist marking every unknown as configurable. Notably the API server is currently disabled on this host, so enabling it (API_SERVER_ENABLED/API_SERVER_KEY) is a documented deployment step, not an assumption.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_1d79f8ff/INTEGRATION.md"], "changed_files": ["popclip-hermes/INTEGRATION.md"], "decisions": {"auth": "Authorization: Bearer *** only; secret PopClip option stored in local keychain", "conversation": "X-Hermes-Session-Key header (stable) or session_id body; empty = new conversation", "deeplink": "not a chat-ingest channel today; hermes:// registers only known kinds and has no arbitrary composer prefill (hermes://launch is open-only)", "endpoint": "Hermes API server gateway platform (default http://127.0.0.1:8642)", "popclip_form": "JavaScript action with bundled axios, entitlements [network], requirements [] for clipboard fallback", "primary": "POST /v1/runs (202, fire-and-forget) for send; POST /v1/chat/completions for ask"}, "open_questions": ["API server is not enabled on this host yet; the deploy user must set API_SERVER_ENABLED/API_SERVER_KEY", "No arbitrary-text deep link kind exists in Hermes Desktop; would need a product change"], "sources_inspected": ["apps/docs/content/en/user-guide/api-server.md", "apps/docs/content/en/developer-guide/programmatic-integration.md", "gateway/platforms/api_server.py", "gateway/platforms/api_server_runs.py", "gateway/platforms/api_server_openai_routes.py", "apps/desktop/electron/main.ts (hermes:// handler)", "apps/desktop/src/lib/deeplink-routes.ts", "popclip.app developer docs"], "tests_run": 0, "worker_session_id": "local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d"}`

### t_68d87b6d (completed 1h ago)
Scaffolded the installable Hermes PopClip extension at Hermes.popclipext/ (Config.plist + hermes.js entry point + lib/hermes-client.js + README.md) and packaged it as Hermes.popclipext.zip. Config declares name/identifier/description/icon (symbol:paperplane)/action title/requirements [] and the requested settings: endpoint URL (default http://127.0.0.1:8642), API key as a keychain-backed secret, and clipboard-vs-error fallback; the thin entry point reads the options, resolves selection→clipboard, validates the endpo
