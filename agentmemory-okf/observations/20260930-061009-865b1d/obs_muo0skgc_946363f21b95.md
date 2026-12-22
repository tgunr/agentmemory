---
type: CommandRun
title: Git history shows project switcher feature added to desktop status bar
description: Working directory /Users/davec/.hermes/hermes-agent, HEAD commit 1885b3b5b1
resource: agentmemory://observation/obs_muo0skgc_946363f21b95
tags: ["git commit history inspection", "desktop status bar project switcher", "scope selector", "i18n localization keys", "commandrun"]
timestamp: 2026-09-30T11:26:41.289245+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Developer inspected git history and status in the hermes-agent repository. The most recent commit added a project switcher dropdown to the desktop status bar as a third scope selector alongside gateway and profile switchers. The working directory has one unstaged modification to package.json.

## Facts
- Latest commit 1885b3b5b1: feat(desktop): add project switcher to the status bar by Dave Carlton on 2026-09-30
- Project switcher is third scope selector beside gateway and profile switchers; lists active profile's projects from $projectTree; picking opens fresh session at project root; "All projects" exits scope; hides in All-profiles view
- Last commit changed 5 files with 186 insertions: project-dropdown-switcher.tsx (154 lines), use-statusbar-items.tsx (11 lines), i18n/en.ts (7), i18n/types.ts (7), locales/_keys.desktop.json (7)
- Working tree has one unstaged modification: package.json
- Previous commits: f591ff4500 feat(tui) Kilo usage meter in status bar; 6ce2d69d57 fix(kanban) installation-bound launcher fallback

## Concepts
- git commit history inspection
- desktop status bar project switcher
- scope selector
- i18n localization keys

## Files
- `/Users/davec/.hermes/hermes-agent/package.json`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`
- `/Users/davec/.hermes/hermes-agent/locales/_keys.desktop.json`

_Importance: 5 · Confidence: 1_
