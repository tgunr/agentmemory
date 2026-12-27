---
type: CommandRun
title: Git history search for /shell command and shell hooks
description: Ran in /Users/davec/.hermes/hermes-agent; branch main, upstream tg/main
resource: agentmemory://observation/obs_muf7f46y_e3bb4ba7886d
tags: ["git log", "/shell slash command", "CommandDef("shell")", "shell hooks refactoring", "commandrun"]
timestamp: 2026-09-24T07:22:15.412503+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Inspected git history to trace the origin and evolution of the /shell slash command and shell hook handling. Found that /shell was introduced as a CLI-only feature in June 2026, with subsequent refactoring of shell_hooks modules and fixes allowing pre_tool_call hooks to escalate to the approval gate.

## Facts
- Current branch: main; upstream: tg/main
- /shell command added in commit cab55c2b83 (2026-06-15): "feat(cli): add /shell command for direct shell execution (CLI-only)"
- /route command added in commits c5d1091796 (2026-07-29) and 769ca57fd3 (2026-08-02)
- Commits touching CommandDef("shell") registry: cab55c2b83, c5d1091796, 769ca57fd3
- Multiple refactor(agent/shell_hooks) commits exist, folding wrappers, Popen error tables, and dialect tables
- fix(hooks): shell pre_tool_call hooks can escalate to approval gate with "approve" (30b38d139b)

## Concepts
- git log
- /shell slash command
- CommandDef("shell")
- shell hooks refactoring

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
