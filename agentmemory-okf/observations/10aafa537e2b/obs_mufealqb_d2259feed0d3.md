---
type: CommandRun
title: Git commit: bang_shell support for ! commands across surfaces
description: post_tool_call hook in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mufealqb_d2259feed0d3
tags: ["git commit", "bang_shell", "gateway dispatch", "approval-safe local execution", "commandrun"]
timestamp: 2026-09-24T10:34:42.172567+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

The agent committed a feature enabling "!" shell commands across WebUI, desktop, and dashboard surfaces via gateway dispatch. It introduced gateway/bang_shell.py for shared approval-safe local execution, wired _hm_dispatch_bang_shell into idle-command dispatch, added tests, and updated docs describing cross-surface behavior.

## Facts
- Commit hash: 41fd05565a on branch main
- Commit message: feat(bang_shell): support ! commands in WebUI/desktop/dashboard via gateway dispatch
- 4 files changed, 245 insertions, 2 deletions
- Created gateway/bang_shell.py (shared approval-safe local execution)
- Created tests/gateway/test_bang_shell.py
- Wired _hm_dispatch_bang_shell into gateway idle-command dispatch
- Exit code: 0, no errors

## Concepts
- git commit
- bang_shell
- gateway dispatch
- approval-safe local execution

## Files
- `gateway/bang_shell.py`
- `tests/gateway/test_bang_shell.py`

_Importance: 6 · Confidence: 1_
