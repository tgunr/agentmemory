---
type: Error
title: Memory write failed: actions parsed as None
description: post_tool_call hook, memory tool
resource: agentmemory://observation/obs_mta5u5dv_bf4d69c0e9d4
tags: ["memory tool", "Hermes 2-Mac architecture", "agent runtime", "launchctl", "pkill safety", "error"]
timestamp: 2026-08-26T13:59:24.352690+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

A memory update operation through the memory tool failed because the actions parameter arrived as an unparsed string, resulting in an "Unknown action 'None'" error. The payload contained architectural documentation for Hermes 2-Mac, including gateway process details, venv requirements, launchctl restart guidance, and memory-safe applications to quit on mini.local. No memory changes were applied.

## Facts
- Tool: memory, invoked via post_tool_call hook
- Error: "Unknown action 'None'. Use: add, replace, remove", success: false
- Actions payload was passed as a JSON string rather than a parsed array, causing action value 'None'
- Intended replace: updated gateway runtime description to `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry` (PID ~31753, ~540MB RSS, conda launcher parent, DO NOT kill)
- Intended add: mini-suspend memory note listing safe apps to quit (Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, Paste) and warning against `pkill -f` in bash loops (self-matches argv, kills SSH session)
- Hermes 2-Mac context: viewer=pro.local, agent runtime on mini.local (32GB), plists `ai.hermes.gateway` + `ai.hermes.gateway-ollama` (ACTIVE for /tq14,/tq27), `hermes computer-use install` must target venv on mini

## Concepts
- memory tool
- Hermes 2-Mac architecture
- agent runtime
- launchctl
- pkill safety

## Files
- `memory`

_Importance: 3 · Confidence: 1_
