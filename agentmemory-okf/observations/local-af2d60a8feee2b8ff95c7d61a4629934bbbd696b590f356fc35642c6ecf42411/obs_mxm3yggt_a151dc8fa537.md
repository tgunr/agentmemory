---
type: CommandRun
title: Rebase continue hit unresolved conflicts on projects feature commit
description: Adding projects_db.py did not resolve all conflicts during rebase continuation
resource: agentmemory://observation/obs_mxm3yggt_a151dc8fa537
tags: ["git rebase", "merge conflict", "feature branch integration", "commandrun"]
timestamp: 2026-12-13T17:18:49.565563+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 6
confidence: 1
---
# Summary

The rebase continuation advanced through several automatic merges but stopped while applying the projects feature commit. The repository remains in a conflicted rebase state and needs manual resolution before continuing.

## Facts
- `git add hermes_cli/projects_db.py` completed before running `git rebase --continue`
- Rebase auto-merged ui-tui/src/app/overlayStore.ts, ui-tui/src/app/slash/canonicalSessionControls.ts, ui-tui/src/app/slash/registry.ts, ui-tui/src/components/appOverlays.tsx, and ui-tui/src/i18n/en/pickers.ts
- Commit be402c9c7f... titled "feat(projects): /projects lists and switches Projects on TUI, CLI and Desktop" could not be applied
- Git requires manual conflict resolution, then `git add/rm` followed by `git rebase --continue`, or `git rebase --skip`/`--abort`

## Concepts
- git rebase
- merge conflict
- feature branch integration

## Files
- `hermes_cli/projects_db.py`
- `ui-tui/src/app/overlayStore.ts`
- `ui-tui/src/app/slash/canonicalSessionControls.ts`
- `ui-tui/src/app/slash/registry.ts`
- `ui-tui/src/components/appOverlays.tsx`
- `ui-tui/src/i18n/en/pickers.ts`

_Importance: 6 · Confidence: 1_
