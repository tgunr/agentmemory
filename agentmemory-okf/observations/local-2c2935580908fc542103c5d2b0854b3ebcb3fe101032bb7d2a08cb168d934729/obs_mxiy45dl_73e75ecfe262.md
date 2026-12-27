---
type: CommandRun
title: Git rebase --continue halted by merge conflicts
description: Reverting specific files to main during rebase in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiy45dl_73e75ecfe262
tags: ["git rebase", "merge conflict", "version control", "commandrun"]
timestamp: 2026-12-11T12:11:58.905376+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A git rebase continuation was attempted after restoring five project-related files from main. The rebase hit merge conflicts on three desktop sidebar/statusbar files while several i18n and projects-db files auto-merged cleanly. The rebase is now paused and requires manual resolution before it can proceed.

## Facts
- Command checked out 5 files from main: apps/desktop/src/lib/desktop-slash-registry.json, gateway/run_busy.py, gateway/session_commands.py, ui-tui/src/__tests__/projectsSlashCommand.test.ts, ui-tui/src/domain/projects.ts
- Rebase could not apply commit 799482227f (feat(desktop): archive Projects from the sidebar and switch them from the statusbar)
- 8 files auto-merged successfully including i18n files (fr.ts, ru.ts, types.ts, zh.ts, overlay-gaps.json), apps/desktop/src/store/projects.ts, hermes_cli/projects_db.py, tests/tui_gateway/test_projects_rpc.py
- 3 files remain conflicted (UU): apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx, apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx, apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Command exit code was 0; rebase is paused awaiting manual conflict resolution via git add and git rebase --continue
- Task ID: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729; duration 3503ms

## Concepts
- git rebase
- merge conflict
- version control

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/lib/desktop-slash-registry.json`
- `gateway/run_busy.py`
- `gateway/session_commands.py`
- `ui-tui/src/__tests__/projectsSlashCommand.test.ts`
- `ui-tui/src/domain/projects.ts`

_Importance: 5 · Confidence: 1_
