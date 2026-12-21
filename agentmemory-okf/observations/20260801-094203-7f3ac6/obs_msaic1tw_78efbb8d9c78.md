---
type: CommandRun
title: git show --stat for commit adding CLI "!" shell mode
description: Inspected the file-level diff stats of commit 9704ed86 in hermes-agent
resource: agentmemory://observation/obs_msaic1tw_78efbb8d9c78
tags: ["git commit inspection", "CLI shell escape mode", "bang shell command", "token/turn-saving CLI feature", "commandrun"]
timestamp: 2026-08-01T15:09:32.604952+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

The agent inspected the stats of the commit that introduced the CLI "!" shell mode, which lets a user run a shell command without consuming a model turn. The change spans the CLI entry point, a new bang_shell module, a dedicated test file, and user-guide documentation.

## Facts
- Command: git show --stat 9704ed86c13d0b14a1fe9294636ef6b91fb3e934 | head -30, run in /Users/davec/.hermes/hermes-agent
- Commit author: teknium1 <127238744+teknium1@users.noreply.github.com>, date Sun Jul 26 14:34:14 2026 -0700
- Commit message: "feat(cli): ! shell mode — run a command without spending a model turn"
- Files changed: cli.py (+94/-), hermes_cli/bang_shell.py (new, 212 lines), tests/cli/test_bang_shell_mode.py (new, 313 lines), website/docs/user-guide/cli.md (+20)
- Total: 4 files changed, 638 insertions(+), 1 deletion(-)
- Exit code 0; benign notice "Popping nested shell level 2-->1"

## Concepts
- git commit inspection
- CLI shell escape mode
- bang shell command
- token/turn-saving CLI feature

## Files
- `cli.py`
- `hermes_cli/bang_shell.py`
- `tests/cli/test_bang_shell_mode.py`
- `website/docs/user-guide/cli.md`

_Importance: 4 · Confidence: 1_
