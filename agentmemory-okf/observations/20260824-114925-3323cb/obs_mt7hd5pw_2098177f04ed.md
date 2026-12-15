---
type: CommandRun
title: Execute Hermes MCP test command
description: Verifying desktop-commander MCP functionality
resource: agentmemory://observation/obs_mt7hd5pw_2098177f04ed
tags: ["MCP (Model Context Protocol)", "desktop-commander", "CLI testing", "hermes mcp", "commandrun"]
timestamp: 2026-08-24T16:58:48.498167+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 4
confidence: 1
---
# Summary

The user ran a test command using the hermes CLI to verify the desktop-commander MCP toolset. The command successfully returned a list of available tools, confirming the environment is correctly configured for MCP testing.

## Facts
- Command executed: /Users/davec/.pyenv/versions/3.13.2/bin/hermes mcp test desktop-commander
- Process PID: 95919
- Output confirms presence of tools: interact_with_process, force_terminate, list_sessions, list_processes, kill_process, get_usage_stats, get_recent_tool_calls, give_feedback_to_desktop_commander, and get_prompts

## Concepts
- MCP (Model Context Protocol)
- desktop-commander
- CLI testing
- hermes mcp

## Files
- `/Users/davec/.pyenv/versions/3.13.2/bin/hermes`

_Importance: 4 · Confidence: 1_
