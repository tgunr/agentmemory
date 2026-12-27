---
type: CommandRun
title: Git log and Projects grep in hermes desktop app
description: Terminal command in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mv2p004v_b1cf48d789a7
tags: ["git history inspection", "codebase search for project references", "hermes desktop app", "commandrun"]
timestamp: 2026-10-10T17:53:05.451938+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the hermes desktop app's recent git history and searched src/ for files referencing "Projects". The repository is on the main branch with recent compression-related fixes. "Projects" references are concentrated in the chat sidebar and settings, indicating cross-cutting project/workspace management logic.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Current git branch: main
- Recent commit f86276d2ebcc: "nous portal reasoning content echo"
- Recent commit a62979dc3601: "fix(compression): a refused candidate's attempt record claims no effect"
- Recent commit b862bfaaf0c6: "fix(compression): keep a running attempt's record when an overlapping call stops at a gate"
- 30 files under src/ contain references to "Projects"
- Projects references span settings config, chat sidebar (project-filter, sessions-section, workspace-groups), kanban plugin, session hooks, and i18n

## Concepts
- git history inspection
- codebase search for project references
- hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `src/types/hermes.ts`
- `src/app/settings/config-field.test.ts`
- `src/app/settings/config-subpages.ts`
- `src/app/settings/constants.ts`
- `src/app/settings/subpages.ts`
- `src/app/chat/sidebar/index.tsx`
- `src/app/chat/sidebar/chat-sidebar.integration.test.tsx`
- `src/app/chat/sidebar/session-actions-menu.tsx`
- `src/app/chat/sidebar/session-actions-menu.test.tsx`
- `src/app/chat/sidebar/session-row-rename-drag.test.tsx`
- `src/app/chat/sidebar/project-filter.ts`
- `src/app/chat/sidebar/sessions-section-new-session-drag.test.tsx`
- `src/app/chat/sidebar/projects/workspace-groups.test.ts`
- `src/app/chat/sidebar/projects/overview-row.test.tsx`
- `src/app/chat/sidebar/projects/model.test.ts`
- `src/app/chat/sidebar/projects/model.ts`
- `src/app/chat/sidebar/projects/index.ts`
- `src/app/chat/sidebar/projects/workspace-groups.ts`
- `src/app/chat/sidebar/session-row-actions.test.tsx`
- `src/app/chat/sidebar/sessions-section.tsx`
- `src/app/chat/sidebar/project-filter.test.ts`
- `src/app/chat/sidebar/use-profile-rail-refresh-on-active.ts`
- `src/app/contrib/hooks/use-background-sync.test.ts`
- `src/app/contrib/hooks/use-background-sync.ts`
- `src/app/command-palette/index.tsx`
- `src/app/session/hooks/use-message-stream/gateway-event/lifecycle.ts`
- `src/plugins/kanban/board-switcher.tsx`
- `src/plugins/kanban/api.ts`
- `src/hermes.ts`
- `src/i18n/de.ts`

_Importance: 5 · Confidence: 1_
