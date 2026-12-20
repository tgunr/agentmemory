---
type: Fact
title: # Validate client devices and cut over to pve.local

source: hermes
session_id: 
description: # Validate client devices and cut over to pve.local

source: hermes
session_id: local-6845140b4993f2d0168cc9f209bf5648e8314d29d2985402b01ac8048d47be78
resource: hermes://session/local-6845140b4993f2d0
resource: agentmemory://memory/mem_mxu7jeox_eacbcb986380
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_c3649ee5"]
timestamp: 2026-12-19T09:21:14.308Z
source: agentmemory
strength: 7
---
# Content

# Validate client devices and cut over to pve.local

source: hermes
session_id: local-6845140b4993f2d0168cc9f209bf5648e8314d29d2985402b01ac8048d47be78
resource: hermes://session/local-6845140b4993f2d0168cc9f209bf5648e8314d29d2985402b01ac8048d47be78

# Conversation

- **Session ID:** `local-6845140b4993f2d0168cc9f209bf5648e8314d29d2985402b01ac8048d47be78`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T13:04:35Z
- **Ended:** 2026-12-18T13:16:21Z
- **Messages:** 30
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_c3649ee5`
- **Tokens:** 70665 in / 24303 out

---

### 👤 User — 2026-12-18T13:04:45Z

# Kanban task t_c3649ee5: Validate client devices and cut over to pve.local

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_c3649ee5

## Body
Validate end-to-end access from the new MacBook Pro, iPad, iPhone, and another Mac; confirm session history and new messages sync through pve.local. Prepare the cutover: set pve.local as the primary gateway, document rollback to the mini, and define when the mini can be retired. Do not decommission the mini until the user signs off. Acceptance: a device-by-device test record, rollback steps, and a retirement checklist.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_33aba450 (completed just now)
Gateway + webapp are up on pve.local on the migrated state: hermes-gateway.service active/enabled with linger, listening 127.0.0.1:9120, public https://hermes.polymicro.net/ gated (302/401). Smoke tests passed: unauth gate, gateway-ticket-authenticated API (stats/list/open/messages/export), create → rename → survive 2 gateway restarts → delete of a test session, no rows or files left behind, no writes to the mini. Logs clean (0 errors, 2 benign warnings, secret redaction on, leak scan 0 hits). One check could not be run: a successful password sign-in (config holds only a scrypt hash, no plaintext) — needs one human login as admin. Both gateways are live, so cron/email are running twice; flagged for the cutover card.
_metadata_: `{"approval_gate": "systemctl --user restart, hermes gateway restart, kill -USR1 and execute_code were refused by the unattended single-query approval gate; no approval setting changed; restarts done through hermes webapp host/port move", "artifacts": ["/Users/davec/.hermes/kanban/attachments/t_33aba450/SMOKE-REPORT.md"], "files_changed_on_pve": ["/home/davec/.hermes/config.yaml (shell_init_files -> /home/davec, backup .bak-t_33aba450; webapp.host 127.0.0.1/port 9120 via launcher)", "/home/davec/.hermes/profiles/ctc/config.yaml (same, backup)", "/home/davec/.hermes/profiles/free/config.yaml (same, backup)", "/home/davec/.hermes/profiles/systems/config.yaml (same, backup)", "/home/davec/hermes-backups/: smoke scripts (smoke_auth_read.py, smoke_api.py, smoke_create.py, smoke_inspect.py, smoke_rename.py, smoke_delete2.py, smoke_final.py, check_pw_hash.py, probe_token.py), SMOKE-REPORT-t_33aba450.md, webapp-9120.txt/webapp-9121.txt"], "not_verified": ["successful interactive password sign-in at https://hermes.polymicro.net/ (config has username admin + scrypt password_hash only, no plaintext; wrong-password rejection confirmed)", "non-LAN source 403 (not reachable from this host; verified in t_b5ecf4ab)"], "report": "/home/davec/hermes-backups/SMOKE-REPORT-t_33aba450.md", "restarts_done": [{"effect": "0.0.0.0:9120 -> 127.0.0.1:9120, pid 1862920 -> 1952358", "how": "hermes webapp --host 127.0.0.1 --port 9120", "time": "06:50 CST"}, {"effect": "restart, bound 127.0.0.1:9121 (pid 1985516)", "how": "hermes webapp --host 127.0.0.1 --port 9121", "time": "06:56 CST"}, {"effect": "restart back to 127.0.0.1:9120 (pid 2019611), config restored", "how": "hermes webapp --host 127.0.0.1 --port 9120", "time": "06:58 CST"}], "risks": ["both gateways live: duplicate cron ('Important-mail monitor' mini 06:32 / pve 06:38) and duplicate email replies (pve answered h:9004db9f04 at 06:58, startup notice to email:davec@polym
