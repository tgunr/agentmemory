---
type: FileRead
title: Read quick_commands arg substitution fix diff
description: /tmp/qc_fix.diff — commit 5dd05917 by Dave Carlton
resource: agentmemory://observation/obs_mu6wtdx8_f9f05933a456
tags: ["shell argument substitution", "quick_commands exec dispatch", "$1/$@ placeholder injection", "shlex.quote / shlex.split", "fileread"]
timestamp: 2026-09-18T12:03:16.022759+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 7
confidence: 1
---
# Summary

Read a git diff patch that fixes a bug where quick command arguments were not injected into exec-type slash commands, causing $1/$@ to expand to empty. The patch adds shlex-based substitution across three files (cli.py, gateway/run.py, tui_gateway/methods_tools.py), handling both quoted and bare placeholder forms before falling back to bare replacement.

## Facts
- Fix substitutes $1/$@ placeholders in slash command dispatch for quick_commands (type: exec) so user args reach shell scripts
- Before fix, $1/$@ expanded to empty in subprocess shell; /route, /classify, /optimize, /am received no prompt
- Three dispatch paths patched: cli.py, gateway/run.py, tui_gateway/methods_tools.py
- $1 replaced with whole prompt as one shell-quoted arg; $@ replaced with each word as its own shell-quoted arg
- Quoted forms "$1" / '$1' handled first to avoid nesting shlex.quote() output inside literal quotes
- Uses shlex.split() and shlex.quote(); shell=True intentional because quick_commands are user-defined snippets from config.yaml

## Concepts
- shell argument substitution
- quick_commands exec dispatch
- $1/$@ placeholder injection
- shlex.quote / shlex.split

## Files
- `/tmp/qc_fix.diff`
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`

_Importance: 7 · Confidence: 1_
