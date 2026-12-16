---
type: file_edit
title: Update MCP troubleshooting guide
description: Patching skill 'mcp-troubleshooting' with connection error triage logic
resource: agentmemory://observation/obs_msrdh5a7_4b1829040f8d
tags: ["MCP troubleshooting", "JSON-RPC protocol corruption", "macOS TCC sandbox", "EPERM permission errors", "stdio reader errors", "file_edit"]
timestamp: 2026-08-13T10:25:37.255310+00:00
source: agentmemory
session_id: 20260813_045937_c89aee
importance: 5
confidence: 1
---
# Summary

The troubleshooting skill was updated to include a detailed triage ladder for 'Connection closed' errors. This helps distinguish between configuration mistakes, protocol violations, and macOS security restrictions (TCC).

## Facts
- `hermes mcp test` generic `Connection closed` error has three distinct root causes.
- Cause 1: Invalid configuration (bad path or YAML list instead of string for command).
- Cause 2: Protocol corruption caused by non-JSON stdout banners.
- Cause 3: macOS TCC sandbox permissions (EPERM) preventing agent-spawned processes from accessing specific volumes.
- A diagnostic test involves comparing `ls` (shell access) against `node -e "require('fs').openSync..."` (process tree access) to detect EPERM issues.

## Concepts
- MCP troubleshooting
- JSON-RPC protocol corruption
- macOS TCC sandbox
- EPERM permission errors
- stdio reader errors

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
