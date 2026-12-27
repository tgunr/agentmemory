---
type: FileRead
title: Read methods_tools.py (lines 14-73): quick command arg substitution, battery, process control
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mtfb9w75_17cec6cf008d
tags: ["quick commands", "shlex quoting", "process registry", "battery status", "fileread"]
timestamp: 2026-08-30T04:30:27.891930+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

Read a slice of methods_tools.py covering quick command argument substitution logic, battery status endpoint, and process stop/list endpoints. The substitution helper carefully handles quoted and bare placeholder forms to avoid nested quoting issues with shlex.quote output.

## Facts
- File is 2662 lines total; this read covers lines 14-73 (60 lines shown, truncated)
- _substitute_quick_command_args(cmd, arg) replaces $1/$@ placeholders with shlex-quoted args, handling quoted forms first then bare
- $1 substitutes the whole arg as one argument; $@ splits arg into separate words
- system.battery method returns availability, percent, plugged, category via agent.battery
- process.stop method kills all processes via process_registry.kill_all()
- process.list method begins at line 72 (truncated in this read)

## Concepts
- quick commands
- shlex quoting
- process registry
- battery status

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
