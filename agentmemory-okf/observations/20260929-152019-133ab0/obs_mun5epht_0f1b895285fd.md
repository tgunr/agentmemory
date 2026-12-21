---
type: CommandRun
title: pytest kanban test failed: spawn refusal still charges card
description: Ran test_infrastructure_spawn_refusal_never_charges_the_card after git stash, then restored working tree
resource: agentmemory://observation/obs_mun5epht_0f1b895285fd
tags: ["pytest test failure", "kanban database infrastructure spawn refusal", "git stash workflow", "exit code masking by pipe", "commandrun"]
timestamp: 2026-09-29T20:48:06.542376+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A targeted pytest run was executed inside /Users/davec/.hermes/hermes-agent with the working tree stashed to isolate changes. The test asserting that infrastructure spawn refusal never charges the card failed with an AssertionError after ~1 second. The stash was then popped, restoring 6 modified files and 1 untracked file. The pipeline's exit_code 0 is misleading because it came from tail, not pytest.

## Facts
- Test tests/hermes_cli/test_kanban_db.py::test_infrastructure_spawn_refusal_never_charges_the_card FAILED with AssertionError in 1.00s
- kanban_db_workspace.py:408 warns scratch workspaces are ephemeral and deleted on task completion; use --workspace worktree or --workspace dir:/abs/path to preserve output (task t_4057e0ca)
- git stash pop succeeded; dropped refs/stash@{0} (73e9e9d6)
- 6 files modified: use-statusbar-items.tsx, en.ts, types.ts, gateway/run.py, hermes_cli/kanban_db_dispatch.py, package.json (91 insertions, 12 deletions)
- 1 untracked file: apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Branch main diverged from tg/main (20650 vs 1 commits)
- Reported exit_code 0 is from tail, not the pytest run; test must be treated as FAILED

## Concepts
- pytest test failure
- kanban database infrastructure spawn refusal
- git stash workflow
- exit code masking by pipe

## Files
- `tests/hermes_cli/test_kanban_db.py`
- `hermes_cli/kanban_db_workspace.py`
- `hermes_cli/kanban_db_dispatch.py`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `gateway/run.py`
- `package.json`
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 5 · Confidence: 1_
