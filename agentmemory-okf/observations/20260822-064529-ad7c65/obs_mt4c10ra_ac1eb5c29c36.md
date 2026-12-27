---
type: CommandRun
title: Inspect methods_tools.py lines 14-32
description: Quick command argument substitution and system.battery method start
resource: agentmemory://observation/obs_mt4c10ra_ac1eb5c29c36
tags: ["quick command argument substitution", "shlex quoting", "system.battery status method", "commandrun"]
timestamp: 2026-08-22T12:06:05.586310+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

The command displayed a helper used to pass user prompt arguments into quick commands safely, plus the beginning of the host battery status method. It confirms the substitution logic and battery method metadata without showing the full implementation.

## Facts
- File: tui_gateway/methods_tools.py, lines 14-32
- _substitute_quick_command_args returns cmd unchanged when arg is empty
- Non-empty arg is shell-quoted with shlex.quote and substituted for both $1 and $@
- system.battery method is decorated with @method and documents available:false for no battery or failed read

## Concepts
- quick command argument substitution
- shlex quoting
- system.battery status method

## Files
- `tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
