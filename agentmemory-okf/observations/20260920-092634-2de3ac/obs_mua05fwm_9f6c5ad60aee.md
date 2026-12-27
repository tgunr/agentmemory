---
type: CommandRun
title: Terminal rejected backgrounded DXF thumbnail command
description: Attempt to stream Quick Look logs while generating a thumbnail for Sample.dxf
resource: agentmemory://observation/obs_mua05fwm_9f6c5ad60aee
tags: ["qlmanage", "Quick Look", "DXF thumbnail generation", "system log inspection", "shell backgrounding restrictions", "commandrun"]
timestamp: 2026-09-20T15:59:55.843828+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 2
confidence: 1
---
# Summary

A terminal command tried to trigger a DXF thumbnail with qlmanage while capturing Quick Look and system logs in parallel. The tool rejected it because the command used backgrounding, so no logs or output were produced. The retry should use a background terminal job without the backgrounding operator, followed by separate health and log checks.

## Facts
- The terminal tool rejected the command because it used a backgrounding operator in the foreground.
- The command intended to run from /Users/davec/Work/spotlights/DXF with qlmanage -t -v -s 64 -o /tmp/qlout4 Fixtures/Sample.dxf under a 20-second timeout, capturing verbose output and tailing 30 lines.
- It also intended to query log show for the last 30 seconds filtering eventMessage for DXF, quicklookd, or pluginkit while qlmanage ran.
- The tool returned empty output and exit_code -1, instructing a resend without the backgrounding operator using the terminal tool with background=true and notify_on_complete=true for bounded jobs.
- It instructed health checks and tests to be run in follow-up terminal calls after the background job.

## Concepts
- qlmanage
- Quick Look
- DXF thumbnail generation
- system log inspection
- shell backgrounding restrictions

## Files
- `/Users/davec/Work/spotlights/DXF/Fixtures/Sample.dxf`
- `/tmp/qlout4`

_Importance: 2 · Confidence: 1_
