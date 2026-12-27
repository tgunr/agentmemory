---
type: discovery
title: Terminal tool selection skill documentation
description: Skill viewed: terminal-tool-selection explains shell execution tooling
resource: agentmemory://observation/obs_mt7hj5rv_0d3005ff428a
tags: ["terminal tool selection", "mcp__mcp_router__start_process", "read_terminal", "execute_code", "hermes_tools", "discovery"]
timestamp: 2026-08-24T17:03:28.498800+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the terminal-tool-selection skill documentation, which clarifies that read_terminal is a pane viewer only and cannot execute commands. It identifies mcp__mcp_router__start_process and execute_code as the actual command executors, with guidance on when to use each and pitfalls like stale output and lingering shell processes.

## Facts
- read_terminal is a viewer-only tool; its schema has only start_line and count, with no command parameter
- Passing command to read_terminal silently does nothing and returns the stale pane
- Primary shell executor is mcp__mcp_router__start_process (Desktop Commander via MCP Router), requiring command and timeout_ms
- execute_code Python sandbox can run terminal("...") via hermes_tools returning (stdout, stderr)
- start_process may keep the shell alive; use echo DONE_MARKER and/or force_terminate by PID
- Skill source path: /Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md

## Concepts
- terminal tool selection
- mcp__mcp_router__start_process
- read_terminal
- execute_code
- hermes_tools

## Files
- `/Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md`

_Importance: 5 · Confidence: 1_
