---
type: CommandRun
title: Restarted QuickLook and checked DXF/QuickLook diagnostics
description: macOS terminal troubleshooting for a stuck preview/extension state
resource: agentmemory://observation/obs_mu9zv9qn_82a3cecddc87
tags: ["macOS QuickLook", "DXF Quick Look extension", "unified logging", "DiagnosticReports", "process termination", "commandrun"]
timestamp: 2026-09-20T15:52:01.293263+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 4
confidence: 1
---
# Summary

QuickLook processes were terminated to clear a potentially stuck preview state, then crash and system logs were inspected for DXF thumbnail/QuickLook activity. Recent crashes were unrelated agent-related processes, and no relevant DXF QuickLook extension events appeared in the last five minutes.

## Facts
- Ran pkill -f "qlmanage -t" and killall quicklookd to terminate QuickLook preview and daemon processes.
- Listed ~/Library/Logs/DiagnosticReports/, showing recent crashes including nsattributedstringagent at 10:38 and 09:18 and textunderstandingd at 06:07 on 2026-09-20.
- Queried unified logs for the last 5 minutes with predicate eventMessage CONTAINS "DXFQuickLook" OR eventMessage CONTAINS "DXFThumbnail".
- The log query returned only the log command invocation itself, with no DXFQuickLook or DXFThumbnail extension events.
- Command exited with code 0.

## Concepts
- macOS QuickLook
- DXF Quick Look extension
- unified logging
- DiagnosticReports
- process termination

## Files
- `~/Library/Logs/DiagnosticReports/`

_Importance: 4 · Confidence: 1_
