---
type: CommandRun
title: Apple Notes MCP command not found
description: Attempted to search notes via mcp__apple_mcp__notes tool in terminal
resource: agentmemory://observation/obs_mu5raevg_87f232f1e4e9
tags: ["Model Context Protocol (MCP)", "Apple Notes integration", "shell command not found", "commandrun"]
timestamp: 2026-09-17T16:40:46.528710+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to invoke the Apple Notes MCP tool to search for notes containing "Rents Due & Paid", but the shell could not find the command, indicating the MCP Apple Notes integration is not installed or not available on the system PATH.

## Facts
- Command executed: mcp__apple_mcp__notes operation=search searchText="Rents Due & Paid"
- Error returned: bash: line 5: mcp__apple_mcp__notes: command not found
- Exit code: 0

## Concepts
- Model Context Protocol (MCP)
- Apple Notes integration
- shell command not found

_Importance: 2 · Confidence: 1_
