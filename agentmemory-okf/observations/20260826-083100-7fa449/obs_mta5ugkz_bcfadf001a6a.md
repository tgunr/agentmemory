---
type: CommandRun
title: Memory updated with Hermes 2-Mac architecture and BlueBubbles removal
description: post_tool_call hook applied 3 memory operations
resource: agentmemory://observation/obs_mta5ugkz_bcfadf001a6a
tags: ["memory compression", "Hermes 2-Mac architecture", "macOS launchctl", "process management", "commandrun"]
timestamp: 2026-08-26T13:59:38.864004+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

The memory tool applied three operations: removed stale BlueBubbles delivery channel info, replaced the Hermes 2-Mac architecture description with updated gateway path and plist details, and added mini-suspend memory management guidance including safe apps to quit and PID-killing warnings. The write succeeded at 92% memory usage with 11 entries.

## Facts
- BlueBubbles removed from operation (user confirmed 2026-08-23); deliver:'bluebubbles' configs will fail, use deliver:'local' instead
- Hermes 2-Mac: viewer=pro.local (GUI); AGENT RUNTIME on mini.local (32GB)
- Gateway command: /opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry (PID ~31753, ~540MB) — DO NOT kill; it is the agent
- Plists: ai.hermes.gateway (default) + ai.hermes.gateway-ollama (ACTIVE profile for /tq14,/tq27)
- Restart mini gateway via launchctl; unload can cause I/O-error
- LOCAL APFS /Volumes/AI,/Volumes/work only via INTERACTIVE tab
- mini-suspend memory: wired ~9GB + gateway ~540MB + system daemons; safe background apps to quit listed
- Kill by EXACT PID only — never pkill -f in a loop (kills SSH session)
- Memory usage after update: 92% — 3,775/4,096 chars, 11 entries

## Concepts
- memory compression
- Hermes 2-Mac architecture
- macOS launchctl
- process management

## Files
- `memory`

_Importance: 5 · Confidence: 1_
