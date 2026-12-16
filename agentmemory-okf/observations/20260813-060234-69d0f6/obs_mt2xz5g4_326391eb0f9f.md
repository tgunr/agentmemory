---
type: Error
title: Memory replacement failed
description: Attempted to update project workflow guidelines
resource: agentmemory://observation/obs_mt2xz5g4_326391eb0f9f
tags: ["MCP-server relocation", "directory structure", "symlink management", "error"]
timestamp: 2026-08-21T12:44:57.554131+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 3
confidence: 1
---
# Summary

An attempt was made to update the agent's memory regarding local project organization and MCP server relocation. The operation failed due to a malformed tool call missing the required content parameter.

## Facts
- The 'replace' action failed because the 'content' field was missing from the input.
- The intended update was to establish ~/MCP_Local/ as the canonical local directory for MCP-server repos.
- The goal is to avoid using ~/AI or ~/MCP symlinks that resolve to /Volumes/ to prevent clutter.

## Concepts
- MCP-server relocation
- directory structure
- symlink management

## Files
- `~/MCP_Local/`

_Importance: 3 · Confidence: 1_
