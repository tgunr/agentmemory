---
type: Observation
title: Memory Update Failure
description: Attempted to update volume and network configuration notes
resource: agentmemory://observation/obs_msrde9qf_8287c5bf0787
tags: ["macOS TCC Sandbox", "EPERM file access", "MCP connection errors", "Full Disk Access (FDA)", "observation"]
timestamp: 2026-08-13T10:23:23.065832+00:00
source: agentmemory
session_id: 20260813_045937_c89aee
importance: 7
confidence: 1
---
# Summary

The agent attempted to update the memory with critical diagnostic information regarding macOS TCC sandbox restrictions and volume mounting issues, but the operation failed because the new content exceeded the memory character limit.

## Facts
- /Volumes/AI causes EPERM (macOS TCC SANDBOX) for Hermes agent process tree (node/python), leading to 'Connection closed' MCP errors.
- Root cause is macOS TCC sandbox blocking the agent; fix requires granting Full Disk Access (FDA) to /opt/homebrew/bin/node and hermes venv python, or moving assets to /Users/davec.
- /Volumes/davec (SAMBA) causes SwiftPM failures; use --build-path /tmp.
- PVE network: 192.168.88.2==10.1.2.1==10.1.3.1.

## Concepts
- macOS TCC Sandbox
- EPERM file access
- MCP connection errors
- Full Disk Access (FDA)

## Files
- `/Volumes/AI`
- `/Volumes/davec`
- `/opt/homebrew/bin/node`

_Importance: 7 · Confidence: 1_
