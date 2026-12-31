---
type: Fact
title: # Implement backend API for moving chats across profiles

source: hermes
session
description: # Implement backend API for moving chats across profiles

source: hermes
session_id: local-a1c7a2d9e2132e47e6356524270138fce0d0dd5d2ccd7bcad3d6146f64089c68
resource: hermes://session/local-a1c7a2d9e21
resource: agentmemory://memory/mem_my9xdar8_e9bc8a0c17e2
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-30T09:20:48.023Z
source: agentmemory
strength: 7
---
# Content

# Implement backend API for moving chats across profiles

source: hermes
session_id: local-a1c7a2d9e2132e47e6356524270138fce0d0dd5d2ccd7bcad3d6146f64089c68
resource: hermes://session/local-a1c7a2d9e2132e47e6356524270138fce0d0dd5d2ccd7bcad3d6146f64089c68

# Conversation

- **Session ID:** `local-a1c7a2d9e2132e47e6356524270138fce0d0dd5d2ccd7bcad3d6146f64089c68`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T08:03:54Z
- **Ended:** 2026-12-30T08:32:21Z
- **Messages:** 209
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 164857 in / 65706 out

---

### 👤 User — 2026-12-30T08:04:45Z

# Kanban task t_4e0fb6ea: Implement backend API for moving chats across profiles

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
Using the contract from the investigation task, add or restore backend support for moving a chat to a different profile with an optional project. If no project is supplied, resolve and assign the target profile's default project. Validate that the chat exists, the target profile exists, and any supplied project belongs to the target profile. Enforce existing authorization rules and perform the profile/project update atomically so the chat is never left with mismatched associations. Return the updated chat representation and clear error responses for invalid targets. Acceptance criteria: API endpoint/service is implemented, unit or integration tests cover default-project fallback, explicit project, invalid profile/project, and permission failures, and existing Move to Project behavior is not regressed.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_7f205532 (completed just now)
Investigation done and contract written: `/Users/davec/projects/Develop/MOVE-TO-PROFILE-CONTRACT.md` (33 kB) in the shared workspace, with implementation digests posted as comments on the three child cards (backend, UI, e2e). Move to Profile was never built in this tree (no key, item, store fn, route, RPC or test); only "Move to project" exists and it is single-store by construction (a profile is its own state.db with its own authority). The contract fixes one new route `POST /api/sessions/{id}/move`, its request/response shape, a 14-step validation order with an error-code table, the default-project rule (target profile's `project_active_by_profile` active pointer → cwd inference → auto), the per-store permission model, and a validate → export → one target txn → retire-source ordering with idempotent partial-retire reporting; it points at the already-tested but unrouted `lineage_adoption.adopt_session_lineage` as the move primitive. Note: kanban attachment [1] on this card is a 4-byte placeholder from a bad attach call — the real document is the workspace file.
_metadata_: `{"artifacts": ["/Users/davec/projects/Develop/MOVE-TO-PROFILE-CONTRACT.md"], "backend_files": ["hermes_cli/web_models.py", "hermes_cli/web_routers/sessions.py", "hermes_cli/web_server_sessions.py", "hermes_cli/session_move.py (new)", "persistence/conversation/sessions.py", "persistence/sqlite/housekeeping/_portability.py", "lineage_adoption.py", "gateway/session_authorities.py"], "caveats": ["kanban attachment id 1 on t_7f205532 is a 4-byte placeholder from a failed attach attempt; the real deliverable is the workspace file (CLI attach is blocked for agent contexts and the tool needs inline base64 for a 33 kB file).", "Card t_e1644a13 specifies a dialog; the contract specifies a nested submenu (parity with Move to project, and the Portal submenu is already profile-aware) with identical wire fields - flagged in the comment on that card."], "comments_posted": {"t_4e0fb6ea": 23, "t_7f205532": 22, "t_dbd7d134": 25, "t_e1644a13": 24}, "contract_decisions": ["Route: POST /api/sessions/{session_id}/move, source store in body.profile, target in body.target_profile, optional project_id plus target_project_mode default|auto.", "Default project = target profile active pointer, then project_for_path(cwd, profile=target), then 
