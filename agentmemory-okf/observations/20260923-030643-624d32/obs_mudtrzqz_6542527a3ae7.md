---
type: CommandRun
title: grep locates NOUS managed gateway logic in browser provider
description: Searched use_gateway / managed_nous_tools_enabled / tool_gateway_entitled_for across browser tool files
resource: agentmemory://observation/obs_mudtrzqz_6542527a3ae7
tags: ["NOUS gateway provider", "browser tool selection", "managed tools gating", "commandrun"]
timestamp: 2026-09-23T08:12:35.384767+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

A recursive grep across Hermes browser agent source files located the NOUS managed gateway provider selection logic in browser_use/provider.py. The code enforces that strict "nous" mode or legacy use_gateway:true forces managed-only provider selection, while other stored selections bypass management. This confirms where gateway entitlement and tool gating decisions are made for browser tools.

## Facts
- grep searched /Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py among other paths
- Found matches at provider.py lines 95, 105, and 117
- Line 95 comment: strict "nous" or legacy use_gateway: true routes to managed provider only; any other stored selection does not
- Line 117 calls managed_nous_tools_enabled()
- Exit code 0, no error

## Concepts
- NOUS gateway provider
- browser tool selection
- managed tools gating

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/browser/browser_use/provider.py`

_Importance: 4 · Confidence: 1_
