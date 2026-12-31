---
type: Fact
title: # Restore Move to Profile menu with profile and project picker

source: hermes
s
description: # Restore Move to Profile menu with profile and project picker

source: hermes
session_id: local-187a5182e4339eb19e63264db5e2112bebd7ed35cef995ee78d6633b36928c74
resource: hermes://session/local-187a5
resource: agentmemory://memory/mem_my9xatqg_2e81dc71747b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-30T09:21:25.953Z
source: agentmemory
strength: 7
---
# Content

# Restore Move to Profile menu with profile and project picker

source: hermes
session_id: local-187a5182e4339eb19e63264db5e2112bebd7ed35cef995ee78d6633b36928c74
resource: hermes://session/local-187a5182e4339eb19e63264db5e2112bebd7ed35cef995ee78d6633b36928c74

# Conversation

- **Session ID:** `local-187a5182e4339eb19e63264db5e2112bebd7ed35cef995ee78d6633b36928c74`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T08:03:54Z
- **Ended:** 2026-12-30T08:28:31Z
- **Messages:** 243
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 175160 in / 61936 out

---

### 👤 User — 2026-12-30T08:04:39Z

# Kanban task t_e1644a13: Restore Move to Profile menu with profile and project picker

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
Restore the missing 'Move to Profile' action in the chat context menu alongside 'Move to Project'. The action should open a dialog that lists available profiles and, after a profile is chosen, offers an optional project selector filtered to that profile. Include a clear 'Default project' option so omitting a project moves the chat to the target profile's default project. Wire the dialog to the backend move API, show loading and error states, and refresh the chat list/current chat after a successful move. Acceptance criteria: the menu item appears for chats inside a profile, a chat can be moved to another profile with either the default project or an explicitly selected project, the UI reflects the new profile/project, and failures are surfaced without losing the user's selection.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_7f205532 (completed just now)
Investigation done and contract written: `/Users/davec/projects/Develop/MOVE-TO-PROFILE-CONTRACT.md` (33 kB) in the shared workspace, with implementation digests posted as comments on the three child cards (backend, UI, e2e). Move to Profile was never built in this tree (no key, item, store fn, route, RPC or test); only "Move to project" exists and it is single-store by construction (a profile is its own state.db with its own authority). The contract fixes one new route `POST /api/sessions/{id}/move`, its request/response shape, a 14-step validation order with an error-code table, the default-project rule (target profile's `project_active_by_profile` active pointer → cwd inference → auto), the per-store permission model, and a validate → export → one target txn → retire-source ordering with idempotent partial-retire reporting; it points at the already-tested but unrouted `lineage_adoption.adopt_session_lineage` as the move primitive. Note: kanban attachment [1] on this card is a 4-byte placeholder from a bad attach call — the real document is the workspace file.
_metadata_: `{"artifacts": ["/Users/davec/projects/Develop/MOVE-TO-PROFILE-CONTRACT.md"], "backend_files": ["hermes_cli/web_models.py", "hermes_cli/web_routers/sessions.py", "hermes_cli/web_server_sessions.py", "hermes_cli/session_move.py (new)", "persistence/conversation/sessions.py", "persistence/sqlite/housekeeping/_portability.py", "lineage_adoption.py", "gateway/session_authorities.py"], "caveats": ["kanban attachment id 1 on t_7f205532 is a 4-byte placeholder from a failed attach attempt; the real deliverable is the workspace file (CLI attach is blocked for agent contexts and the tool needs inline base64 for a 33 kB file).", "Card t_e1644a13 specifies a dialog; the contract specifies a nested submenu (parity with Move to project, and the Portal submenu is already profile-aware) with identical wire fields - flagged in the comment on that card."], "comments_posted": {"t_4e0fb6ea": 23, "t_7f205532": 22, "t_dbd7d134": 25, "t_e1644a13": 24}, "contract_decisions": ["Route: POST /api/sessions/{session_id}/move, source store in body.profile, target in body.target_profile, optional project_id plus target_project_mode default|auto.", "Default project = target profile active pointer, then project_for_path(cwd, profile=target), then auto.", "Members
