---
type: CommandRun
title: Committed quick command argument substitution fix
description: terminal git commit in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt4j4vxz_70cf18d768ab
tags: ["quick commands", "slash command dispatch", "shell argument substitution", "shell quoting", "git commit", "commandrun"]
timestamp: 2026-08-22T15:25:03.284388+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

A terminal git commit fixed argument substitution for quick slash commands. The issue was that exec-type quick commands never received the user prompt because shell positional parameters were empty. The patch updates dispatch paths in CLI, gateway, and TUI methods so arguments are properly shell-quoted.

## Facts
- Commit 8630981 on main: fix(quick_commands): substitute $1/$@ args in slash command dispatch
- Git command succeeded with exit code 0 and changed 3 files: 73 insertions and 1 deletion
- Quick commands of type exec in config.yaml run shell snippets, but typed user args were not injected; $1/$@ expanded to empty in the subprocess shell, so /route, /classify, /optimize, and /am received no prompt
- Substitution was added in cli.py, gateway/run.py, and tui_gateway/methods_tools.py: $1 becomes the whole prompt as one shell-quoted argument, and $@ becomes each word as its own shell-quoted argument
- Quoted forms of $1 were handled first to avoid nesting shlex output inside literal quotes

## Concepts
- quick commands
- slash command dispatch
- shell argument substitution
- shell quoting
- git commit

## Files
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
