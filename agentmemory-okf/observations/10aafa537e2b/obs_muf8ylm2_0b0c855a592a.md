---
type: CommandRun
title: Updated terminal-tool-selection skill documentation
description: skill_manage tool applied two patches to terminal execution guidance
resource: agentmemory://observation/obs_muf8ylm2_0b0c855a592a
tags: ["terminal tool selection", "shell command execution", "Desktop Commander", "execute_code Python sandbox", "commandrun"]
timestamp: 2026-09-24T08:05:24.069350+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the terminal-tool-selection skill twice. The first patch elevated bare terminal as the primary shell executor and clarified that execute_code is for Python sandbox usage. The second patch added a requirement to verify available tools before declaring none exist, and warned that the Hermes CLI bang shell mode is for humans only, not agents.

## Facts
- Patch 1: Bare terminal tool is now PRIMARY executor when present; shell goes in command=, Python goes in execute_code(code=...)
- Patch 1: Desktop Commander mcp__desktop_commander__start_process is fallback when no bare terminal exists; older mcp__mcp_router__start_process routing is deprecated
- Patch 2: Agents must grep tool list for terminal / mcp__desktop_commander__start_process / execute_code before claiming no terminal tool is available
- Patch 2: Hermes CLI !<command> bang shell mode is human-only, not an agent tool
- Both operations applied successfully; file_path is null for both

## Concepts
- terminal tool selection
- shell command execution
- Desktop Commander
- execute_code Python sandbox

## Files
- `terminal-tool-selection`

_Importance: 5 · Confidence: 1_
