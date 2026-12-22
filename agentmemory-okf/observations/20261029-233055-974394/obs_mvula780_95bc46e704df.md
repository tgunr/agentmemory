---
type: CommandRun
title: Git diff stat shows project/session feature across 13 files
description: Ran in /Users/davec/.hermes/hermes-agent; also listed profiles and project count
resource: agentmemory://observation/obs_mvula780_95bc46e704df
tags: ["git diff", "projects feature", "session controls", "i18n", "gateway contract", "TUI gateway", "SQLite database", "profiles", "commandrun"]
timestamp: 2026-10-30T06:26:35.659198+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

A terminal command inspected pending changes in the hermes-agent repo via git diff --stat, listed available profiles, and counted projects in the local SQLite database. The diff reveals a cross-cutting projects/session-controls feature spanning React chat sidebar components, desktop i18n and store, shared gateway contract (TypeScript + OpenRPC JSON), Python backend session controls, locales, and TUI gateway session contracts/methods. Seven profiles exist and 21 projects are tracked in the database.

## Facts
- git diff --stat: 13 files changed, 385 insertions(+), 1 deletion(-)
- Frontend changes: apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx (+60), session-actions-menu.test.tsx (+44), session-row-actions.test.tsx (+3), session-row-rename-drag.test.tsx (+3)
- i18n/store changes: apps/desktop/src/i18n/en_projects.ts (+3), types_projects.ts (+3), apps/desktop/src/store/projects.ts (+32)
- Shared gateway contract: apps/shared/src/gateway-contract.generated.ts (+14), gateway-contract.openrpc.json (+74)
- Backend changes: gateway/session_controls.py (+73), locales/_keys.desktop.json (+3)
- TUI gateway changes: tui_gateway/contracts/sessions.py (+19), tui_gateway/methods_session.py (+55)
- Available profiles: ai, cc, default, designer, ollama, systems, worker
- Projects count in ~/.hermes/projects.db: 21
- Command exit code: 0, no error

## Concepts
- git diff
- projects feature
- session controls
- i18n
- gateway contract
- TUI gateway
- SQLite database
- profiles

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`
- `apps/desktop/src/app/chat/sidebar/session-row-actions.test.tsx`
- `apps/desktop/src/app/chat/sidebar/session-row-rename-drag.test.tsx`
- `apps/desktop/src/i18n/en_projects.ts`
- `apps/desktop/src/i18n/types_projects.ts`
- `apps/desktop/src/store/projects.ts`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `gateway/session_controls.py`
- `locales/_keys.desktop.json`
- `tui_gateway/contracts/sessions.py`
- `tui_gateway/methods_session.py`
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
