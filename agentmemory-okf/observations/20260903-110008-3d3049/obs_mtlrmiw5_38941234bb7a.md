---
type: CommandRun
title: Test BetterTouchTool MCP Server Integration
description: Testing tool activation and variable management via MCP
resource: agentmemory://observation/obs_mtlrmiw5_38941234bb7a
tags: ["Model Context Protocol (MCP)", "BetterTouchTool (BTT)", "JSON-RPC", "Tool capability restriction", "commandrun"]
timestamp: 2026-09-03T16:54:48.093961+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 6
confidence: 1
---
# Summary

The user attempted to initialize an MCP session and test BTT assistant capabilities. While assistant activation worked, standard BTT variable tools are restricted for this specific assistant, requiring JavaScript execution instead.

## Facts
- MCP session initialized successfully with ID E61DFF5A-C487-4AA2-B1A4-5F6E01F8B84A.
- Activated BetterTouchTool assistant 'New AI Assistant' (gpt-4o) via activate_btt_assistant.
- Tools 'set_variable_value' and 'get_variable_value' failed with error -32602.
- Error message indicates these tools are not available for the active assistant; usage must go through run_javascript with ai.* prefix.

## Concepts
- Model Context Protocol (MCP)
- BetterTouchTool (BTT)
- JSON-RPC
- Tool capability restriction

_Importance: 6 · Confidence: 1_
