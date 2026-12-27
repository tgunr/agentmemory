---
type: CommandRun
title: Git show reveals session-context store and project switcher commits
description: Examined two desktop feature commits in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_muo7qvke_6e8ea564edf0
tags: ["session context store", "project switcher", "vitest", "RPC validation", "gateway profile project", "commandrun"]
timestamp: 2026-09-30T14:41:19.690895+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

A terminal git show command inspected two recent commits on the desktop feature branch. The first introduces a reusable session-context read model for gateway/profile/project state with degradation-to-null semantics and strict switchProject validation. The second adds a project switcher dropdown to the status bar, wired to the same $projectTree used by the grouped sidebar, with i18n support. Together they represent the project-scoping architecture for the desktop app.

## Facts
- Commit 15ad5abfd9 adds a session-context store (apps/desktop/src/store/session-context.ts, 144 lines) with 10 vitest tests (session-context.test.ts, 205 lines)
- The store combines $connection + connections registry (gateway), $activeGatewayProfile (profile), and $projectScope + $projectTree (project) into $sessionContext / useSessionContext read model
- All fields degrade to null/empty before stores publish so consumers render without availability checks
- switchProject() validates against the authoritative project tree; unknown ids and backends without projects.* RPC surface are rejected without side effects; Home bucket stays selectable on empty tree; success routes through goToProject
- Commit 1885b3b5b1 adds a project switcher to the status bar as a third scope selector beside gateway and profile switchers
- Project switcher lists active profile's projects from $projectTree; picking one opens a fresh session at the project root, "All projects" exits scope; hides in All-profiles view
- Project switcher files: project-dropdown-switcher.tsx (154 lines), use-statusbar-items.tsx (11 lines), plus i18n entries in en.ts, types.ts, locales/_keys.desktop.json

## Concepts
- session context store
- project switcher
- vitest
- RPC validation
- gateway profile project

## Files
- `apps/desktop/src/store/session-context.ts`
- `apps/desktop/src/store/session-context.test.ts`
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `locales/_keys.desktop.json`

_Importance: 5 · Confidence: 1_
