---
type: Error
title: Terminal notify parameter validation error
description: String "True" rejected for notify field; must be boolean or list
resource: agentmemory://observation/obs_mua05kpm_223522dfc64e
tags: ["terminal tool parameter validation", "notify field schema", "error"]
timestamp: 2026-09-20T16:00:02.070598+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

A terminal tool call was rejected during parameter validation because the notify field contained the string "True" instead of a JSON boolean true/false or a list of strings. The intended operation was to generate a QuickLook thumbnail of Fixtures/Sample.dxf using qlmanage at 64px resolution, saving preview output to /tmp/qlout4 and logging results to /tmp/qlrun.log with exit code to /tmp/qlrun.rc. Since validation failed, no shell command ran.

## Facts
- Tool: terminal
- Command attempted: cd /Users/davec/Work/spotlights/DXF && timeout 20 qlmanage -t -v -s 64 -o /tmp/qlout4 Fixtures/Sample.dxf 2>&1 | tee /tmp/qlrun.log; echo "rc=$?" > /tmp/qlrun.rc
- Input parameter notify was set to string "True"
- System error: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)
- No command executed; validation failed before runtime
- Target output files: /tmp/qlrun.log, /tmp/qlrun.rc
- Target fixture: Fixtures/Sample.dxf under /Users/davec/Work/spotlights/DXF
- Background mode requested with 60 second timeout

## Concepts
- terminal tool parameter validation
- notify field schema

## Files
- `/tmp/qlrun.log`
- `/tmp/qlrun.rc`
- `/tmp/qlout4`
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`

_Importance: 2 · Confidence: 1_
