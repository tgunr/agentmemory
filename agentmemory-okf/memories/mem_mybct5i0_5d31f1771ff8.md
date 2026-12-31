---
type: Fact
title: # Add end-to-end tests for cross-profile chat moves

source: hermes
session_id: 
description: # Add end-to-end tests for cross-profile chat moves

source: hermes
session_id: local-916632b1599c02fff3eee3be47dd9eacd7249cdab1714c27776822d8940e3d1a
resource: hermes://session/local-916632b1599c02ff
resource: agentmemory://memory/mem_mybct5i0_5d31f1771ff8
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-31T09:20:48.134Z
source: agentmemory
strength: 7
---
# Content

# Add end-to-end tests for cross-profile chat moves

source: hermes
session_id: local-916632b1599c02fff3eee3be47dd9eacd7249cdab1714c27776822d8940e3d1a
resource: hermes://session/local-916632b1599c02fff3eee3be47dd9eacd7249cdab1714c27776822d8940e3d1a

# Conversation

- **Session ID:** `local-916632b1599c02fff3eee3be47dd9eacd7249cdab1714c27776822d8940e3d1a`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T08:48:58Z
- **Ended:** 2026-12-30T09:21:07Z
- **Messages:** 205
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 121526 in / 56986 out

---

### 👤 User — 2026-12-30T08:49:32Z

# Kanban task t_dbd7d134: Add end-to-end tests for cross-profile chat moves

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
Create automated and/or scripted end-to-end coverage for the restored Move to Profile feature. Cover: moving a chat to another profile with no project selected and verifying it lands in that profile's default project; moving with an explicit project; rejecting an invalid profile or a project that does not belong to the target profile; permission enforcement; menu visibility for chats in a profile; and UI refresh after the move. Include a short manual verification checklist if full UI automation is not available. Acceptance criteria: tests pass against the implemented backend and UI, and the checklist confirms the original user scenario works end to end.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_4e0fb6ea (completed 21m ago)
Implemented the backend Move-to-Profile API per MOVE-TO-PROFILE-CONTRACT.md: new authority-agnostic hermes_cli/session_move.py (plan/execute: target-project default ladder, zero-write validation in contract order, one target BEGIN IMMEDIATE via the new maintenance verb receive_moved_lineage, then source archive+hide end_reason='moved_profile'), POST /api/sessions/{id}/move on @manage_router with two-store owner resolution (composed gateway authorities or one offline exclusive_maintenance lock), SessionMove model, and 9 new refusal codes in _MUTATION_REFUSAL_STATUS. Verified: new tests/gateway/test_session_move_profile.py 16 passed (default-project fallback, explicit project, invalid profile/project, busy/children/collision/fence/revision, retire-failure partial + idempotent replay, compressed lineage, HTTP 403/404/409/422) and tests/contracts/housekeeping 328 passed; Move to project code paths untouched. The 7 failures in test_session_project_membership.py/test_session_policy_verbs.py and one ws test confirm pre-existing at HEAD (home_io_guard on ~/.hermes/manifest.json) — environmental, not from this change.
_metadata_: `{"artifacts": ["/home/davec/.hermes/hermes-agent/hermes_cli/session_move.py", "/home/davec/.hermes/hermes-agent/tests/gateway/test_session_move_profile.py"], "base_head": "4f19896848", "changed_files": ["hermes_cli/session_move.py", "hermes_cli/web_server_sessions.py", "hermes_cli/web_routers/sessions.py", "hermes_cli/web_models.py", "persistence/sqlite/housekeeping/_portability.py", "persistence/housekeeping/maintenance.py", "persistence/conversation/sessions.py", "tests/gateway/test_session_move_profile.py"], "contract_deviations": ["v1 movable-source check uses LEGACY_LOCAL_SOURCES | {'local'} (gui/cli/tui/desktop/local/oneshot/tool/acp) instead of the literal 'local', because desktop chats are stamped source='gui' in this tree — the moveable set is the local-surface set used by session_local_migration/session_history_mount; bot/messaging/api/cron/kanban rows still refuse with unsupported_source.", "expected_generation is fenced too (409 revision_mismatch), since the route does not go through the runtime's own generation fence.", "Replay detection keys on origin_json.moved_from.request_id in the target store (not store.runtime.has_mutation_receipt), so an exact retry of a partially retired move needs no extra receipt row and no epoch."], "endpoint": "POST /api/sessions/{session_id}/move", "error_codes": {"403": ["permi
