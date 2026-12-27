---
type: Search
title: Search for quick command arg substitution and shlex quoting
description: In tui_gateway; found usage in methods_tools.py
resource: agentmemory://observation/obs_mto69b2f_8c80b5f8a143
tags: ["shell injection", "quick command", "subprocess shell=True", "argument substitution", "search"]
timestamp: 2026-09-05T09:19:58.019624+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

Search located the quick-command execution path in methods_tools.py, where user-supplied arg is substituted into a shell command string before running with shell=True. This is a potential injection surface; the substitution helper definition was not found by this pattern search.

## Facts
- File /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py around lines 470-480 handles quick command execution
- cmd = qc.get("command", "") retrieved from quick command config
- If arg provided, cmd = _substitute_quick_command_args(cmd, arg) to expand $1/$@ placeholders
- Command executed via subprocess.run(cmd, shell=True, env=env, ...) with 30s timeout capture
- Output redacted via agent.redact.redact_sensitive_text and truncated to 4000 chars
- Non-zero exit returns error 4018 with output or failure message
- No shlex.quote or "No closing quotation" matches found in this search scope

## Concepts
- shell injection
- quick command
- subprocess shell=True
- argument substitution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
