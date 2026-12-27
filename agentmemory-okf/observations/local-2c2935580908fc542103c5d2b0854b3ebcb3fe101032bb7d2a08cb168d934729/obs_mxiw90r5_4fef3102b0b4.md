---
type: CommandRun
title: Git stash show command failed with too many revisions
description: Terminal command attempted to view stashed diff of use-statusbar-items.tsx
resource: agentmemory://observation/obs_mxiw90r5_4fef3102b0b4
tags: ["git stash", "command line", "version control", "commandrun"]
timestamp: 2026-12-11T11:19:46.961288+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The agent tried to inspect the stashed version of use-statusbar-items.tsx via git stash show with a file path argument, but git rejected the syntax as too many revisions. The command exited with code 0, so no stash diff was retrieved and the inspection did not succeed.

## Facts
- Command ran in directory ~/.hermes/hermes-agent
- Command: git stash show -p stash@{0} -- apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx | head -80
- Error output: "Too many revisions specified: 'stash@{0}' 'apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx'"
- Exit code was 0 despite the error message; is_error was false
- Command duration was 110 ms; tool_name was terminal

## Concepts
- git stash
- command line
- version control

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
