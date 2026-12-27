---
type: file_write
title: Memory entry replaced for Hermes 2-Mac system config
description: post_tool_call hook via memory tool; store at 93% usage
resource: agentmemory://observation/obs_mthg0pt8_ec202d20a8be
tags: ["memory store", "launchd plist", "distributed agent runtime", "file_write"]
timestamp: 2026-08-31T16:18:50.152821+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The memory store was updated with a replaced entry condensing the Hermes 2-Mac architecture: GUI viewer on pro.local, 32GB agent runtime on mini.local, critical gateway PID ~31753 that must not be killed, active launchd plists for profiles /tq14 and /tq27, and INTERACTIVE-tab-only access to /Volumes/AI and /Volumes/work. The store is now at 93% capacity across 11 entries, so further writes may need compaction.

## Facts
- Memory replace action succeeded; target=memory, entry_count=11, usage 3,830/4,096 chars (93%)
- Hermes 2-Mac: viewer=pro.local (GUI); agent runtime on mini.local (32GB)
- Gateway PID ~31753 (~540MB) must not be killed; it is the agent process
- Plists: ai.hermes.gateway (default) and ai.hermes.gateway-ollama (ACTIVE for /tq14,/tq27)
- Restart via launchctl on mini.local; unload can cause I/O errors
- Local APFS volumes /Volumes/AI and /Volumes/work accessible only via INTERACTIVE tab

## Concepts
- memory store
- launchd plist
- distributed agent runtime

## Files
- `memory`

_Importance: 5 · Confidence: 1_
