---
type: CommandRun
title: Terminal command failed due to invalid notify parameter
description: qlmanage DXF thumbnail generation command
resource: agentmemory://observation/obs_mua05yil_9223dfcd58d9
tags: ["terminal command execution", "parameter validation", "notify parameter", "qlmanage", "commandrun"]
timestamp: 2026-09-20T16:00:19.961883+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

A terminal command was issued to generate a thumbnail for a DXF fixture file using qlmanage, but the call failed immediately because the notify parameter was passed as the string "True" instead of a boolean or list of strings. The error was returned before the command executed.

## Facts
- Tool: terminal
- Command: cd /Users/davec/Work/spotlights/DXF && timeout 20 qlmanage -t -v -s 64 -o /tmp/qlout4 Fixtures/Sample.dxf > /tmp/qlrun.log 2>&1; echo "rc=$?" > /tmp/qlrun.rc
- Parameter error: notify="True" (string) rejected; expected boolean true/false or list of strings
- Output error: "notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)."
- Intended operation: generate thumbnail of Sample.dxf using qlmanage

## Concepts
- terminal command execution
- parameter validation
- notify parameter
- qlmanage

## Files
- `/tmp/qlrun.log`
- `/tmp/qlrun.rc`
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`
- `/tmp/qlout4`

_Importance: 2 · Confidence: 1_
