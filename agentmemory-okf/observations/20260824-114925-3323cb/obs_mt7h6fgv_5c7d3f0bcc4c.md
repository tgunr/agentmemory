---
type: discovery
title: Terminal tool selection skill retrieved
description: skill_view for terminal-tool-selection explains shell execution tools
resource: agentmemory://observation/obs_mt7h6fgv_5c7d3f0bcc4c
tags: ["terminal tool selection", "Desktop Commander MCP Router start_process", "read_terminal viewer only", "execute_code Python sandbox", "discovery"]
timestamp: 2026-08-24T16:53:34.539253+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The agent viewed the terminal-tool-selection skill, which clarifies that read_terminal cannot execute commands and documents Desktop Commander via MCP Router as the primary shell executor, with execute_code as a sandboxed Python alternative. This matters to prevent the agent from incorrectly passing command parameters to read_terminal and mistaking stale pane output for command results.

## Facts
- read_terminal is a viewer only; its schema has ONLY start_line/count, no command parameter
- Passing command to read_terminal silently does nothing and returns stale pane output
- Desktop Commander via MCP Router (mcp__mcp_router__start_process) is the primary shell executor; required args are command and timeout_ms, optional shell
- execute_code Python sandbox is an alternative; uses hermes_tools.terminal() returning (stdout, stderr) and needs user consent
- Decision rule: RUN commands via start_process or execute_code; PEEK at pane via read_terminal with no command
- start_process may keep shell alive; use trailing echo DONE_MARKER and/or force_terminate by PID
- Skill path: /Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md; category: devops; readiness: available

## Concepts
- terminal tool selection
- Desktop Commander MCP Router start_process
- read_terminal viewer only
- execute_code Python sandbox

## Files
- `/Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md`

_Importance: 5 · Confidence: 1_
