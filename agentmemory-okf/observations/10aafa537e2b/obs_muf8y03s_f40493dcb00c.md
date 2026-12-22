---
type: discovery
title: Terminal tool selection skill viewed
description: skill_view for terminal-tool-selection
resource: agentmemory://observation/obs_muf8y03s_f40493dcb00c
tags: ["terminal tool selection", "command execution", "Desktop Commander", "MCP Router", "read_terminal", "execute_code", "discovery"]
timestamp: 2026-09-24T08:04:56.196845+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Viewed the terminal-tool-selection skill which documents how to properly select between read_terminal (viewer only), Desktop Commander via MCP Router, and execute_code for running shell commands. The skill warns against passing command= to read_terminal, which silently does nothing and returns stale output. This matters to avoid wasted turns and false hang appearances when attempting to execute shell commands.

## Facts
- read_terminal is viewer-only; its schema has only start_line/count, no command parameter
- Passing command to read_terminal silently does nothing and returns stale pane output
- Desktop Commander via MCP Router (mcp__mcp_router__start_process) is the primary shell executor; required args: command, timeout_ms; optional shell
- execute_code Python sandbox is the alternative; uses from hermes_tools import terminal then terminal("...") returning (stdout, stderr)
- Decision rule: RUN a command → start_process or execute_code; PEEK at pane → read_terminal (no command)
- start_process may keep shell alive; use trailing echo DONE_MARKER and/or force_terminate by PID
- Skill path: /Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md

## Concepts
- terminal tool selection
- command execution
- Desktop Commander
- MCP Router
- read_terminal
- execute_code

## Files
- `/Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md`

_Importance: 5 · Confidence: 1_
