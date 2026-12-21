---
type: Fact
title: # Implement selection/clipboard capture and Hermes send

source: hermes
session_
description: # Implement selection/clipboard capture and Hermes send

source: hermes
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
resource: hermes://session/local-04cb204837b3
resource: agentmemory://memory/mem_mxvmvydk_2922454fb801
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_910c8483"]
timestamp: 2026-12-20T09:18:38.834Z
source: agentmemory
strength: 7
---
# Content

# Implement selection/clipboard capture and Hermes send

source: hermes
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
resource: hermes://session/local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3

# Conversation

- **Session ID:** `local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-19T11:34:53Z
- **Ended:** 2026-12-19T12:32:38Z
- **Messages:** 191
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_910c8483`
- **Tokens:** 245124 in / 93371 out

---

### 👤 User — 2026-12-19T11:35:52Z

# Kanban task t_910c8483: Implement selection/clipboard capture and Hermes send

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_910c8483

## Body
Implement the PopClip action using the contract from task 0 and the scaffold from task 1. If PopClip provides selected text, send that; otherwise read the macOS clipboard via `pbpaste`. POST the text to the configured Hermes chat-ingest endpoint with the documented auth header and JSON body. Handle timeouts, non-2xx responses, empty input, and missing config. On success, give brief feedback (notification or PopClip HUD); on failure, show an actionable error and preserve the original text. Acceptance: the action works from both selected text and clipboard-only invocation against a mock endpoint; no secrets are logged; code is documented. Use `curl`, JavaScript, or AppleScript according to PopClip's supported interpreter, whichever is most reliable.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_1d79f8ff (completed 17m ago)
Wrote popclip-hermes/INTEGRATION.md defining the PopClip→Hermes contract from the local Hermes source/docs: ingest is the API server (default 127.0.0.1:8642) with Bearer API_SERVER_KEY auth; default action is fire-and-forget POST /v1/runs (202, Idempotency-Key, optional X-Hermes-Session-Key), with synchronous /v1/chat/completions as the 'ask' mode and session endpoints for continuing a conversation. Documents the URL template, option/config keys, payload examples, the full status/error table with retry rules, clipboard fallback semantics (read-only, requirements: [] so the action appears with no selection), PopClip JS implementation notes, why hermes:// deep links cannot carry chat text today, security notes, and a checklist marking every unknown as configurable. Notably the API server is currently disabled on this host, so enabling it (API_SERVER_ENABLED/API_SERVER_KEY) is a documented deployment step, not an assumption.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_1d79f8ff/INTEGRATION.md"], "changed_files": ["popclip-hermes/INTEGRATION.md"], "decisions": {"auth": "Authorization: Bearer *** only; secret PopClip option stored in local keychain", "conversation": "X-Hermes-Session-Key header (stable) or session_id body; empty = new conversation", "deeplink": "not a chat-ingest channel today; hermes:// registers only known kinds and has no arbitrary composer prefill (hermes://launch is open-only)", "endpoint": "Hermes API server gateway platform (default http://127.0.0.1:8642)", "popclip_form": "JavaScript action with bundled axios, entitlements [network], requirements [] for clipboard fallback", "primary": "POST /v1/runs (202, fire-and-forget) for send; POST /v1/chat/completions for ask"}, "open_questions": ["API server is not enabled on this host yet; the deploy user must set API_SERVER_ENABLED/API_SERVER_KEY", "No arbitrary-text deep link kind exists in Hermes Desktop; would need a product change"], "sources_inspected": ["apps/docs/content/en/user-guide/api-server.md", "apps/docs/content/en/developer-guide/programmatic-integration.md", "gateway/platforms/api_server.py", "gateway/platforms/api_server_runs.py", "gateway/platforms/api_server_openai_routes.py", "apps/desktop/electron/main.ts (hermes:// handler)", "apps/desktop/src/lib/deeplink-routes.ts", "popclip.app de
