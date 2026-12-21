---
type: CommandRun
title: Moved four MCP server repos into ~/MCP_Local
description: Post-tool hook observation of a terminal command run in /Users/davec
resource: agentmemory://observation/obs_msrg5bca_0b2f4c8d0254
tags: ["MCP server local repository organization", "shell mv directory relocation", "MCP_Local workspace layout", "commandrun"]
timestamp: 2026-08-13T11:40:24.097964+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

The agent reorganized local MCP server source repositories by moving them into a dedicated MCP_Local folder under the home directory. This succeeded cleanly for all four projects, consolidating them for easier management and later referencing by path.

## Facts
- Command ran with cwd /Users/davec and created directory MCP_Local (mkdir -p).
- Successfully moved agentmemory, docmost-mcp, zen-mcp-server, and mcp-ollama-router into MCP_Local/; each printed "moved X -> MCP_Local/X".
- All four source directories existed in ~; no MISSING or MOVE FAILED lines were printed.
- Exit code 0; MCP_Local contains agentmemory (55 entries, Aug 13 05:26), docmost-mcp (23 entries, Jul 27 15:28), mcp-ollama-router (19 entries, Aug 13 06:35), zen-mcp-server (53 entries, Dec 4 2025).

## Concepts
- MCP server local repository organization
- shell mv directory relocation
- MCP_Local workspace layout

## Files
- `/Users/davec/MCP_Local`
- `/Users/davec/MCP_Local/agentmemory`
- `/Users/davec/MCP_Local/docmost-mcp`
- `/Users/davec/MCP_Local/zen-mcp-server`
- `/Users/davec/MCP_Local/mcp-ollama-router`

_Importance: 4 · Confidence: 1_
