---
type: Error
title: Memory Update Failed: Entry Not Found
description: Attempted to replace old context compression error with new MCP directory preference
resource: agentmemory://observation/obs_mt2xz0h5_d05866f92dd9
tags: ["memory management", "MCP server relocation", "TCC-blocked volumes", "error"]
timestamp: 2026-08-21T12:44:51.110064+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

The agent attempted to update its long-term memory by replacing a stale error message with a new behavioral preference for MCP project locations. However, the `memory` tool returned an error because the exact string to be replaced was not found in the current state.

## Facts
- The replacement action failed because the 'old_text' provided did not match any existing entry in memory.
- The user intended to update a note about context compression timeouts with a new rule regarding MCP-server repository management.
- Current memory contains specific hardware and environment constraints (Mac mini, TCC-blocked volumes, local MCP configuration).

## Concepts
- memory management
- MCP server relocation
- TCC-blocked volumes

## Files
- `~/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
