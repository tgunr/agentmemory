---
type: CommandRun
title: BetterTouchTool MCP and HTTP server preferences inspected
description: Read BTT defaults and checked PID 3550 TCP listeners
resource: agentmemory://observation/obs_mwcm1oo4_06a7573cfebd
tags: ["BetterTouchTool MCP server", "macOS defaults command", "lsof TCP listeners", "local service port configuration", "commandrun"]
timestamp: 2026-11-11T21:07:49.142505+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

The command inspected macOS defaults for both BetterTouchTool bundle domains, confirming the external MCP server is enabled on port 64832 in each and the HTTP server is enabled and encrypted on port 8002 in the Setapp domain. The follow-up lsof check against PID 3550 did not show any matching TCP sockets, so PID 3550 is not currently holding those listeners (or is not the BTT process).

## Facts
- com.hegenberg.BetterTouchTool has BTTExternalMCPServerEnabled = 1 and BTTExternalMCPServerPort = 64832
- com.hegenberg.bettertouchtool-setapp also has BTTExternalMCPServerEnabled = 1 and BTTExternalMCPServerPort = 64832
- Setapp domain has BTTHTTPServerEnabled = 1, BTTHTTPServerEncrypted = 1, BTTHTTPServerPort = 8002
- Setapp domain has SUFeedURL = https://updates.folivora.ai/setapp_new.xml, BTTFormRollout.unsupportedFallback = 5, checkForCrashreports = 1
- lsof -nP -p 3550 -iTCP returned no listing for a BTT process; output showed rapportd (PID 3493) listeners/connections and Mail (PID 3502) TLS connection
- Command exit_code was 0

## Concepts
- BetterTouchTool MCP server
- macOS defaults command
- lsof TCP listeners
- local service port configuration

_Importance: 5 · Confidence: 1_
