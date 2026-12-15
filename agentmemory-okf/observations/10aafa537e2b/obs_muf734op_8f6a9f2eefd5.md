---
type: discovery
title: Terminal tool selection guidelines
description: Guidelines for distinguishing between terminal viewers and executors
resource: agentmemory://observation/obs_muf734op_8f6a9f2eefd5
tags: ["terminal execution", "MCP Router", "command execution pitfalls", "Desktop Commander", "discovery"]
timestamp: 2026-09-24T07:12:56.181608+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 7
confidence: 1
---
# Summary

The agent discovered critical documentation regarding how to execute shell commands. It clarifies that `read_terminal` is strictly for viewing and must not be used for execution, directing the agent to use `mcp__mcp_router__start_process` or `execute_code` instead.

## Facts
- `read_terminal` is a viewer only and does NOT accept a `command` parameter.
- `mcp__mcp_router__start_process` is the primary executor for running shell commands via Desktop Commander.
- `execute_code` can run commands using `from hermes_tools import terminal` in a Python sandbox.
- Passing a `command` to `read_terminal` is a common pitfall that results in stale output without execution.

## Concepts
- terminal execution
- MCP Router
- command execution pitfalls
- Desktop Commander

## Files
- `/Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md`

_Importance: 7 · Confidence: 1_
