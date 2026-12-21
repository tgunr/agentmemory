---
type: FileRead
title: Read English i18n status bar and gateway strings
description: Partial read of desktop app localization file lines 4655-4709
resource: agentmemory://observation/obs_mun4cujx_5a6a59015ee6
tags: ["i18n localization", "TypeScript translation module", "status bar toggles", "gateway status labels", "memory graph/starmap", "system resources", "fileread"]
timestamp: 2026-09-29T20:18:40.162368+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A read of the English desktop app localization file returned a slice of status-bar and gateway UI strings plus agents, cron, webhooks, memory graph, context usage, and system-resource labels. The file is large at 5625 lines, and the read ended at line 4709, so later localization entries remain unread.

## Facts
- Read /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts with offset 4655 and limit 55, returning lines 4655-4709 of 5625 total lines.
- File size is 267159 bytes; content is not binary or image.
- Localization includes status-bar toggle keys such as closeCommandCenter, openCommandCenter, toggleTerminal, toggleApprovalMode, toggleBackendVersion, toggleCacheHitRate, toggleTokensPerSecond, toggleContextUsage, toggleSessionTimer, and toggleWorkspace.
- Gateway-related strings include gateway, gatewayReady, gatewayNeedsSetup, gatewayUnavailable, gatewayChecking, gatewayConnecting, gatewayOffline, gatewayRestarting, and gatewayTitle.
- Other entries include Agents/subagent counts, failed and running counts, cron, webhooks, Memory Graph/starmap, context usage, and system resources with GPU utilization, GPU memory, RAM, and a unified-memory note.
- The read result was truncated and advised continuing with offset=4710.

## Concepts
- i18n localization
- TypeScript translation module
- status bar toggles
- gateway status labels
- memory graph/starmap
- system resources

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 3 · Confidence: 1_
