---
type: CommandRun
title: Git show commit 9704ed86c1 — bang shell mode feature
description: Inspected in ~/.hermes/hermes-agent repository
resource: agentmemory://observation/obs_mugd3nnr_82a17a808878
tags: ["shell mode", "CLI feature", "command execution", "! shell mode", "commandrun"]
timestamp: 2026-09-25T02:49:04.644727+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

The user ran git show on commit 9704ed86c1 to inspect its contents. The commit implements a "!" shell mode feature in the Hermes CLI agent, allowing shell commands to run without consuming a model turn. It introduces a new hermes_cli/bang_shell.py module, modifies cli.py, adds comprehensive tests, and updates CLI documentation.

## Facts
- Commit hash: 9704ed86c13d0b14a1fe9294636ef6b91fb3e934
- Author: teknium1 <127238744+teknium1@users.noreply.github.com>
- Date: Sun Jul 26 14:34:14 2026 -0700
- Commit message: feat(cli): ! shell mode — run a command without spending a model turn
- Files changed: cli.py (94 insertions), hermes_cli/bang_shell.py (212 insertions), tests/cli/test_bang_shell_mode.py (313 insertions), website/docs/user-guide/cli.md (20 insertions)
- Total: 4 files changed, 638 insertions(+), 1 deletion(-)

## Concepts
- shell mode
- CLI feature
- command execution
- ! shell mode

## Files
- `cli.py`
- `hermes_cli/bang_shell.py`
- `tests/cli/test_bang_shell_mode.py`
- `website/docs/user-guide/cli.md`

_Importance: 5 · Confidence: 1_
