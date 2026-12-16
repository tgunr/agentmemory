---
type: Observation
title: Memory Update Error: Limit Exceeded
description: Attempted to update volume and permission metadata
resource: agentmemory://observation/obs_msrdeh4w_b8a33beacefd
tags: ["macOS TCC Sandbox", "EPERM error", "Full Disk Access (FDA)", "MCP connection stability", "SwiftPM build path", "observation"]
timestamp: 2026-08-13T10:23:32.666661+00:00
source: agentmemory
session_id: 20260813_045937_c89aee
importance: 5
confidence: 1
---
# Summary

The agent attempted to update its long-term memory with critical information regarding volume mount restrictions and macOS permission issues causing MCP server failures. The update failed because the proposed text exceeded the maximum character limit for the memory tool.

## Facts
- Attempted to add detailed volume mapping and macOS TCC/Sandbox troubleshooting info
- Memory limit is 2,200 chars; update would have reached 2,600 chars
- Identified root cause for MCP "Connection closed" bursts: macOS TCC sandbox blocking file access on /Volumes/AI
- Proposed fix for EPERM: Grant Full Disk Access to /opt/homebrew/bin/node and hermes venv python, or move assets to /Users/davec

## Concepts
- macOS TCC Sandbox
- EPERM error
- Full Disk Access (FDA)
- MCP connection stability
- SwiftPM build path

## Files
- `/Volumes/AI`
- `/opt/homebrew/bin/node`

_Importance: 5 · Confidence: 1_
