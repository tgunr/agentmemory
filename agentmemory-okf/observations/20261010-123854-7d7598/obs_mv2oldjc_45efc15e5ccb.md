---
type: discovery
title: Terminal tool selection: read_terminal is view-only
description: Skill guidance for choosing between terminal execution and pane inspection
resource: agentmemory://observation/obs_mv2oldjc_45efc15e5ccb
tags: ["terminal tool selection", "read_terminal pane viewer", "Desktop Commander start_process", "execute_code hermes_tools terminal", "shell command execution", "discovery"]
timestamp: 2026-10-10T17:41:42.982241+00:00
source: agentmemory
session_id: 20261010_123854_7d7598
importance: 5
confidence: 1
---
# Summary

A skill view clarified how to select terminal execution tools in Hermes agents. It warns that read_terminal is only a viewer and can create misleading stale output if used with a command. The guidance emphasizes using the correct executor for actual command runs and verifying available tools before claiming none exist.

## Facts
- read_terminal is a pane viewer only; its schema has only start_line and count, no command parameter, so passing command silently does nothing and can echo stale output.
- To run shell commands, use a bare terminal tool with terminal(command=...) when present; do not pass code= to it because it rejects that and asks for execute_code(code=...) for Python.
- Desktop Commander executor is mcp__desktop_commander__start_process with required command and timeout_ms and optional shell; older setups may use mcp__mcp_router__start_process, so check the actual tool list.
- execute_code is a Python sandbox that can call from hermes_tools import terminal and get (stdout, stderr), but needs user consent and should not be retried if blocked.
- Decision rule: run commands with bare terminal if available, otherwise Desktop Commander or execute_code; inspect embedded pane only with read_terminal without a command.
- start_process may keep the shell alive, so send a trailing echo DONE_MARKER and/or force_terminate the PID when done.
- Hermes CLI's human-only !command bang shell mode is for the user at the composer, not an agent tool.

## Concepts
- terminal tool selection
- read_terminal pane viewer
- Desktop Commander start_process
- execute_code hermes_tools terminal
- shell command execution

## Files
- `/Users/davec/.hermes/skills/terminal-tool-selection/SKILL.md`

_Importance: 5 · Confidence: 1_
