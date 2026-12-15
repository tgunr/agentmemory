---
type: discovery
title: Discovery of Desktop Commander MCP tools
description: Searching for process management capabilities
resource: agentmemory://observation/obs_mvl1f0f7_9ece869f7399
tags: ["process management", "terminal REPL", "MCP tools", "Desktop Commander", "discovery"]
timestamp: 2026-10-23T14:00:32.224304+00:00
source: agentmemory
session_id: local-af505ef9ec2cd91bc1d1d8bc394e081f1da28f1ebe13c6e29491d70c50c6225c
importance: 5
confidence: 1
---
# Summary

The user searched for how to start and run commands using Desktop Commander. The search revealed a suite of MCP tools for controlling terminal processes, including capabilities for both one-off commands and interactive REPL sessions.

## Facts
- The mcp-desktop-commander toolset allows for process management on macOS.
- Available tools include list_processes, start_process, kill_process, interact_with_process, and list_sessions.
- start_process requires 'command' and 'timeout_ms' arguments.
- interact_with_process is designed for interactive REPLs (Python, Node, etc.) using a PID.
- The default shell is /bin/zsh.

## Concepts
- process management
- terminal REPL
- MCP tools
- Desktop Commander

_Importance: 5 · Confidence: 1_
