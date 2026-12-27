---
type: FileRead
title: Tail of gui.log showing TUI gateway activity
description: ~/.hermes/logs/gui.log last 60 lines (truncated)
resource: agentmemory://observation/obs_muo0nrto_63474fece240
tags: ["TUI gateway", "session lifecycle", "auto-continue marker ownership", "websocket reconnect", "fileread"]
timestamp: 2026-09-30T11:22:57.561422+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

Read the last 60 lines of the GUI log to inspect recent TUI gateway behavior. Shows normal prompt/turn lifecycle, a held-back auto-continue due to a live marker writer, websocket reconnects, and a new session created with an overridden model. Output was truncated.

## Facts
- Log covers 2026-09-29 14:16-15:05 TUI gateway server and websocket events
- Session 20260929_063744_ca6fb0 handled multiple prompts with durations 82.6s, 16.2s, 39.5s, 454.4s
- Auto-continue for session 20260929_130601_fe5560 held back: marker writer pid 79306 still alive (reader pid 15579)
- Session 20260929_130601_fe5560 turn finished after 6700.3s
- Websocket peers disconnected/reconnected around 14:56-14:57 (code 1006/1001)
- New session 20260929_150528_e8d109 created with model tencent/hy3:free (provider nous), overriding profile default kilo-auto/efficient
- Output truncated mid-line at 15:05:29

## Concepts
- TUI gateway
- session lifecycle
- auto-continue marker ownership
- websocket reconnect

## Files
- `~/.hermes/logs/gui.log`

_Importance: 3 · Confidence: 1_
