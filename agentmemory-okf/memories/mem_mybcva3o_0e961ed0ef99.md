---
type: Fact
title: # Kilo Usage Check

source: hermes
session_id: local-da4dfbd5a916ad40f60e7e6ccf0
description: # Kilo Usage Check

source: hermes
session_id: local-da4dfbd5a916ad40f60e7e6ccf0a17bff6eaf4b42e5b4f5f1f01311249d49272
resource: hermes://session/local-da4dfbd5a916ad40f60e7e6ccf0a17bff6eaf4b42e5b4f5f1
resource: agentmemory://memory/mem_mybcva3o_0e961ed0ef99
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/kanban/workspaces/t_ce3b03dd"]
timestamp: 2026-12-31T09:22:27.395Z
source: agentmemory
strength: 7
---
# Content

# Kilo Usage Check

source: hermes
session_id: local-da4dfbd5a916ad40f60e7e6ccf0a17bff6eaf4b42e5b4f5f1f01311249d49272
resource: hermes://session/local-da4dfbd5a916ad40f60e7e6ccf0a17bff6eaf4b42e5b4f5f1f01311249d49272

# Conversation

- **Session ID:** `local-da4dfbd5a916ad40f60e7e6ccf0a17bff6eaf4b42e5b4f5f1f01311249d49272`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T17:32:17Z
- **Ended:** 2026-12-30T23:36:56Z
- **Messages:** 13
- **CWD:** `/home/davec/.hermes/kanban/workspaces/t_ce3b03dd`
- **Tokens:** 23638 in / 2706 out

---

### 👤 User — 2026-12-30T17:32:46Z

# Kanban task t_ce3b03dd: Kilo Usage Check

Assignee: default
Status:   running
Workspace: scratch @ /home/davec/.hermes/kanban/workspaces/t_ce3b03dd

## Body
Verify that the Kilo usage is running correctly. I have not seen the amount change in the menu bar for some time now

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_772ef533 (completed 17m ago)
Kilo's own local usage store is NOT recording: ~/.local/share/kilo/kilo.db's newest record is 2026-12-18 07:02:55 CST, and a fresh `kilo -a` probe returned 401 "authentication token is invalid" and added no record or log line. Hermes' Kilo-gateway accounting IS live (state.db session_model_usage newest row 2026-12-30 11:14:47, 40 rows today, 2095 total). The menu-bar feeder cron runs every 5 min and refreshed status.json at 11:10:01, but its balance fetch fails with HTTP 403 "Bearer credential refused / insufficient_scope", so .kilo_balance_cache.json has been frozen since 2026-12-26 03:00 (displayed $132.78 is 104 h stale) — and the script hides the error.
_metadata_: `{"artifacts": ["/home/davec/.hermes/kanban/attachments/t_772ef533/kilo_usage_verification.md"], "balance_cache_stale_since": "2026-12-26T03:00:02CST (104 h)", "cron": "*/5 * * * * cd ~/.hermes && python3 scripts/kilo_usage.py >/dev/null 2>&1; status.json written 2026-12-30 11:10:01 (Kilo $132.78)", "data_integrity": "read-only sqlite connections; no Kilo data file modified or deleted", "disk": "/home/davec 13% used, 3.3T free; kilo dirs owned by davec and writable", "errors": ["AI_APICallError: Your authentication token is invalid. Please sign in again. (401, opencode.log 2026-12-18T13:02:56Z)", "HTTP 403 FORBIDDEN Bearer credential refused insufficient_scope on app.kilo.ai trpc user.getCreditBlocks/kiloPass.getState using KILOCODE_API_KEY", "opencode.log MCP server unavailable: zen, mac-router, atlassian (uvx --hash arg)"], "files_changed": ["/home/davec/.hermes/kanban/workspaces/t_772ef533/kilo_usage_verification.md"], "fresh_probe": "kilo -a -t 20 -w <ws> 'reply pong' -> Provider error: 401 token invalid; DB counts unchanged (24 sessions/604 messages/2457 parts/1375 events); opencode.log unchanged (mtime 2026-12-20 18:00:16)", "hermes_kilo_billed_newest_row": "2026-12-30T11:14:47CST in ~/.hermes/state.db session_model_usage (billing_base_url=https://api.kilo.ai/api/gateway)", "hermes_kilo_billed_rows": {"2026-12-26": 7, "2026-12-27": 61, "2026-12-28": 34, "2026-12-29": 6, "2026-12-30": 40, "total": 2095}, "kilo_cli_db": "/home/davec/.local/share/kilo/kilo.db", "kilo_cli_log": "/home/davec/.local/share/kilo/log/opencode.log", "kilo_cli_newest_record": "2026-12-18T07:02:55CST (ses_d76c20afbffexxRJPz6V6f6G7b)", "kilo_cli_newest_tokened_session": "2026-09-19T08:18:30CST (ses_f463839fdffeWHTBB2Zi321eIV, 178965 in / 1104 out, $0.1292)", "processes": "no kilo process, no systemd unit, no listening port; only the user cron feeder is alive", "worker_session_id": "local-b48c58632a636cbd067a3cd29bcadbf8fe4e504122f680d71edc597bdf6bb7b8"}`

### t_920eb8e8 (completed 16m ago)
Menu bar value is rendered by ~/.hermes/scripts/KiloUsageBar (Swift, LaunchAgent com.davec.kilousagebar, PID 21479) polling kilo_usage_status.json every 15s and spawning kilo_usage.py when the status is >45s old; it refreshes on schedule but shows a stale cached balance ($132.74, cache fetched 2026-12-26 04:42:45) because KILOCODE_API_KEY in
