---
type: CommandRun
title: Inspect git state and bang_shell/tui_gateway layout
description: Repository status, recent commits, and shell module locations
resource: agentmemory://observation/obs_mufmqyfg_4f4763e91f47
tags: ["git status", "git branch", "git log", "bang_shell", "TUI gateway", "shell command dispatch", "WebUI desktop dashboard integration", "commandrun"]
timestamp: 2026-09-24T14:31:22.054419+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The command inspected the hermes-agent repository to verify its working-tree cleanliness, branch, recent commits, and bang shell module locations. It shows a clean main branch with a recent gateway-dispatch feature for bang-shell commands and separate gateway/ and hermes_cli/ implementations of bang_shell.py.

## Facts
- git status --short produced no entries, indicating a clean working tree.
- Current branch is main, with HEAD at commit 41fd05565a: feat(bang_shell): support ! commands in WebUI/desktop/dashboard via gateway dispatch.
- Recent history includes 2e022adf93 (TUI provider usage meter in status bar), c4a8685991 (restore $1/$@ substitution at all three exec dispatch sites), eb8960fead (keep one memory provider per session across requests, #120116), and 89e63583b8 (manual /compress test under session cwd in tui_gateway).
- gateway/bang_shell.py is 4659 bytes, modified Sep 24 05:13; hermes_cli/bang_shell.py is 6026 bytes, modified Sep 22 11:51.
- tui_gateway contains many Python modules, including entry.py and host_supervisor.py, with the listing truncated after methods_complete.py.
- The terminal command exited with code 0.

## Concepts
- git status
- git branch
- git log
- bang_shell
- TUI gateway
- shell command dispatch
- WebUI desktop dashboard integration

## Files
- `~/.hermes/hermes-agent/gateway/bang_shell.py`
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_
