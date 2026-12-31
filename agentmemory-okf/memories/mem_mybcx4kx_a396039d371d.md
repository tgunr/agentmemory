---
type: Fact
title: # Hermes profile movement

source: hermes
session_id: local-ef5be62b4b810c026702
description: # Hermes profile movement

source: hermes
session_id: local-ef5be62b4b810c02670247fbfb2ee9009f1db61ce9600a02c64e1b57a1e009ad
resource: hermes://session/local-ef5be62b4b810c02670247fbfb2ee9009f1db61ce9
resource: agentmemory://memory/mem_mybcx4kx_a396039d371d
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-31T09:23:53.875Z
source: agentmemory
strength: 7
---
# Content

# Hermes profile movement

source: hermes
session_id: local-ef5be62b4b810c02670247fbfb2ee9009f1db61ce9600a02c64e1b57a1e009ad
resource: hermes://session/local-ef5be62b4b810c02670247fbfb2ee9009f1db61ce9600a02c64e1b57a1e009ad

# Conversation

- **Session ID:** `local-ef5be62b4b810c02670247fbfb2ee9009f1db61ce9600a02c64e1b57a1e009ad`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T09:16:33Z
- **Ended:** 2026-12-30T09:27:00Z
- **Messages:** 21
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 26110 in / 4502 out

---

### 👤 User — 2026-12-30T09:17:10Z

# Kanban task t_75628d99: Hermes profile movement

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
At one time there was a menu option similar to "Move to Project" that was named "Move to Profile." It seems to be missing in action and I would like to have it back. The goal being: within a chat that is in a profile, I can move the chat to a different profile and project.  If the project is not specified it's just moved to the default for the profile.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_4e0fb6ea (completed 49m ago)
Implemented the backend Move-to-Profile API per MOVE-TO-PROFILE-CONTRACT.md: new authority-agnostic hermes_cli/session_move.py (plan/execute: target-project default ladder, zero-write validation in contract order, one target BEGIN IMMEDIATE via the new maintenance verb receive_moved_lineage, then source archive+hide end_reason='moved_profile'), POST /api/sessions/{id}/move on @manage_router with two-store owner resolution (composed gateway authorities or one offline exclusive_maintenance lock), SessionMove model, and 9 new refusal codes in _MUTATION_REFUSAL_STATUS. Verified: new tests/gateway/test_session_move_profile.py 16 passed (default-project fallback, explicit project, invalid profile/project, busy/children/collision/fence/revision, retire-failure partial + idempotent replay, compressed lineage, HTTP 403/404/409/422) and tests/contracts/housekeeping 328 passed; Move to project code paths untouched. The 7 failures in test_session_project_membership.py/test_session_policy_verbs.py and one ws test confirm pre-existing at HEAD (home_io_guard on ~/.hermes/manifest.json) — environmental, not from this change.
_metadata_: `{"artifacts": ["/home/davec/.hermes/hermes-agent/hermes_cli/session_move.py", "/home/davec/.hermes/hermes-agent/tests/gateway/test_session_move_profile.py"], "base_head": "4f19896848", "changed_files": ["hermes_cli/session_move.py", "hermes_cli/web_server_sessions.py", "hermes_cli/web_routers/sessions.py", "hermes_cli/web_models.py", "persistence/sqlite/housekeeping/_portability.py", "persistence/housekeeping/maintenance.py", "persistence/conversation/sessions.py", "tests/gateway/test_session_move_profile.py"], "contract_deviations": ["v1 movable-source check uses LEGACY_LOCAL_SOURCES | {'local'} (gui/cli/tui/desktop/local/oneshot/tool/acp) instead of the literal 'local', because desktop chats are stamped source='gui' in this tree — the moveable set is the local-surface set used by session_local_migration/session_history_mount; bot/messaging/api/cron/kanban rows still refuse with unsupported_source.", "expected_generation is fenced too (409 revision_mismatch), since the route does not go through the runtime's own generation fence.", "Replay detection keys on origin_json.moved_from.request_id in the target store (not store.runtime.has_mutation_receipt), so an exact retry of a partially retired move needs no extra receipt row and no epoch."], "endpoint": "POST /api/sessions/{session_id}/move", "error_codes": {"403": ["permission_denied", "profile_mismatch", "cross_host_move_unsupported"], "404": ["not_found", "target_profile_not_found"], "409": ["mutation_identity_required", "client_upgrade_required", "session_busy", "has_children", "revision_mismatch", "move_id_conflict"], "422": ["same_profile", "unsupported_source", "invalid_project", "session_retire
