---
type: Error
title: Memory replacement failed
description: Attempt to update workspace preferences
resource: agentmemory://observation/obs_mt2xytbf_26ffb5163d88
tags: ["MCP-server relocation", "directory structure", "workspace organization", "error"]
timestamp: 2026-08-21T12:44:41.830687+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

An attempt was made to replace outdated context compression error notes with new guidelines for MCP server relocation. The operation failed due to a malformed tool call missing the required content field.

## Facts
- Action 'replace' failed because 'content' parameter was missing from the tool call.
- Attempted to update memory regarding MCP-server repo organization.
- Target directory for local MCP projects is ~/MCP_Local/.

## Concepts
- MCP-server relocation
- directory structure
- workspace organization

## Files
- `~/MCP_Local/`

_Importance: 3 · Confidence: 1_
