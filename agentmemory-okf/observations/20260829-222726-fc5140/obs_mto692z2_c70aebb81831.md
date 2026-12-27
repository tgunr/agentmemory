---
type: Search
title: Quick command arg substitution with shell=True
description: In tui_gateway/methods_tools.py around quick command execution
resource: agentmemory://observation/obs_mto692z2_c70aebb81831
tags: ["command injection", "subprocess shell=True", "quick command substitution", "arg quoting", "search"]
timestamp: 2026-09-05T09:19:47.530832+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 7
confidence: 1
---
# Summary

Search found 11 matches in methods_tools.py. The key code path runs quick commands by substituting $1/$@ placeholders into a command string, then executing via subprocess.run with shell=True. This is a potential command injection vector since substituted args flow into a shell-interpreted command without apparent quoting.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Line 472: cmd = qc.get("command", "") retrieves the quick command template
- Line 474-475: if arg exists, cmd = _substitute_quick_command_args(cmd, arg) expands $1 / $@ placeholders
- Line 476: subprocess.run(cmd, shell=True, env=env, ...) executes with shell=True
- env built via tools.environments.local.build_subprocess_env()
- Output redacted via agent.redact.redact_sensitive_text; truncated to 4000 chars

## Concepts
- command injection
- subprocess shell=True
- quick command substitution
- arg quoting

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 7 · Confidence: 1_
