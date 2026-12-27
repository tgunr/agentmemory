---
type: CommandRun
title: Inspected session resolution and TurnStatus enum
description: Read tui_gateway/server.py lines 1186-1235 and contracts/events.py TurnStatus class
resource: agentmemory://observation/obs_mun405cu_1c7ceec81e50
tags: ["session resolution / sid resolution", "non-blocking agent build warm-up", "TurnStatus enum", "attach RPCs", "commandrun"]
timestamp: 2026-09-29T20:08:47.644600+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Executed a Python snippet to read source code from the hermes-agent repository. Extracted the _sess/_sess_building functions that resolve sessions and warm agent builds without blocking, plus the TurnStatus enum values used for prompt turn results. This is reconnaissance of existing session lifecycle and event contract code.

## Facts
- _sess(params, rid) calls _sess_building then _wait_agent if no error; _sess_building uses _sess_nowait and starts agent build via _start_agent_build without waiting
- Non-blocking session warm-up is for attach RPCs (image/file/pdf, clipboard.paste, image.detach) that run inline on the socket reader thread to avoid stalling every RPC behind a cold build
- TurnStatus is a WireEnum in tui_gateway/contracts/events.py:137 with values: complete="complete", error="error", interrupted="interrupted"
- TurnStatus documents prompt_turn._result_status
- Dashboard process-isolation config defaults live in server.py (_DASHBOARD_TURN_ISOLATION_DEFAULT=False, heartbeat 15s, respawn max 3)

## Concepts
- session resolution / sid resolution
- non-blocking agent build warm-up
- TurnStatus enum
- attach RPCs

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`

_Importance: 4 · Confidence: 1_
