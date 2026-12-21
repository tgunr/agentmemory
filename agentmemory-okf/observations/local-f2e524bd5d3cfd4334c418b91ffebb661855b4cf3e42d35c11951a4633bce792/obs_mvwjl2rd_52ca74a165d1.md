---
type: CommandRun
title: Listed ~/.hermes/logs contents and sizes
description: Diagnostic directory listing of Hermes log files
resource: agentmemory://observation/obs_mvwjl2rd_52ca74a165d1
tags: ["log file inspection", "日志排查", "gateway error log growth", "Hermes log directory", "TUI gateway crash diagnostics", "commandrun"]
timestamp: 2026-10-31T15:14:36.211752+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 4
confidence: 1
---
# Summary

The agent enumerated the Hermes log directory to assess available diagnostics and their sizes. The striking finding is gateway.error.log at roughly 60 MB alongside errors.log and a tui_gateway_crash.log, suggesting repeated gateway errors and TUI gateway crashes worthy of investigation. Other component logs (agent, gui, webui, desktop, mcp-stderr) are small by comparison.

## Facts
- Command: ls -lat ~/.hermes/logs/ 2>/dev/null | head -12, exit code 0
- Total directory size shown: 223424 blocks
- agent.log: 2,262,354 bytes, modified Oct 31 10:14
- gateway.log: 1,458,525 bytes, modified Oct 31 10:13
- gateway.error.log: 62,597,528 bytes (~60 MB), modified Oct 31 10:11 — largest file by far
- errors.log: 1,702,116 bytes, modified Oct 31 10:11
- tui_gateway_crash.log: 302,906 bytes, modified Oct 31 10:11
- gui.log: 586,565 bytes, modified Oct 31 10:10
- webui.log: 1,203,858 bytes, modified Oct 31 10:10
- desktop.log: 3,403,943 bytes, modified Oct 31 10:10
- mcp-stderr.log: 187,976 bytes, modified Oct 31 09:49
- Directory contains 33 update_receipts entries (drwxr-xr-x@, modified Oct 31 10:13)
- Log owner/group: davec staff; most files have extended attributes (@)

## Concepts
- log file inspection
- 日志排查
- gateway error log growth
- Hermes log directory
- TUI gateway crash diagnostics

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/gateway.error.log`
- `~/.hermes/logs/errors.log`
- `~/.hermes/logs/tui_gateway_crash.log`
- `~/.hermes/logs/gui.log`
- `~/.hermes/logs/webui.log`
- `~/.hermes/logs/desktop.log`
- `~/.hermes/logs/mcp-stderr.log`

_Importance: 4 · Confidence: 1_
