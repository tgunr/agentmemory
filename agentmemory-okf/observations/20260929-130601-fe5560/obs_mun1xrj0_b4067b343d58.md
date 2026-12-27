---
type: CommandRun
title: Inspect delta emission and contract symbols in prompt_turn.py
description: Executed grep/sed against Hermes TUI gateway files
resource: agentmemory://observation/obs_mun1xrj0_b4067b343d58
tags: ["streaming deltas", "silence marker filtering", "TUI gateway prompt turn", "commandrun"]
timestamp: 2026-09-29T19:10:57.177293+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The inspection located the delta emission path in prompt_turn.py. In bot mode, partial silence markers are buffered so a bare marker is not shown then retracted; otherwise deltas are appended and emitted with optional rendered output.

## Facts
- grep for `class MessageDeltaPayload` in `tui_gateway/contracts/events.py` returned no output in the captured result.
- grep for `TurnStatus` in `tui_gateway/contracts/types.py` returned no output in the captured result.
- sed lines 645-710 of `tui_gateway/prompt_turn.py` show `_prepare_turn` returning prompt, run_message, cols, and streamer.
- `_invoke_agent` defines `_stream`, which withholds deltas in bot-mode sessions while the buffer may resolve to silence marker `NO` -> `NO_REPLY`.
- `_stream` appends delta to session history under `history_lock`, calls `streamer.feed`, queues TTS, and emits `message.delta` with text and optional rendered payload.
- Interim assistant callback emits `message.interim` with text and already_streamed flag.

## Concepts
- streaming deltas
- silence marker filtering
- TUI gateway prompt turn

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/types.py`

_Importance: 4 · Confidence: 1_
