---
type: FileRead
title: Read prompt_turn.py agent turn processing logic
description: Lines 640-703+ of tui_gateway/prompt_turn.py
resource: agentmemory://observation/obs_mun1o0pu_ea827e166d41
tags: ["context reference preprocessing", "streaming response filtering", "bot mode silence marker handling", "TTS integration in agent turns", "fileread"]
timestamp: 2026-09-29T19:03:22.526029+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a section of prompt_turn.py showing how agent turns process @-mentions, resolve model context length, block unsafe context injections, and stream responses with bot-mode silence marker suppression. This reveals the core turn execution and streaming pipeline for the TUI gateway agent.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py (offset 640, limit 70, output truncated)
- Lines 641-656 preprocess context references when prompt contains "@", using preprocess_context_references with model context length from agent attributes
- Blocked context injections emit an error and return None; otherwise prompt is replaced with ctx.message
- Lines 657-668 handle per-turn notes: TTS queue start, speech interrupted note, pending reaction notes, and HUD surface note
- _invoke_agent (lines 671+) wires streaming callbacks into st.result; holds deltas in bot mode sessions using is_partial_silence_marker from gateway.response_filters to suppress NO/NO_REPLY markers
- Streaming callback appends inflight deltas under session["history_lock"], feeds streamer, puts to TTS queue, and emits message.delta events

## Concepts
- context reference preprocessing
- streaming response filtering
- bot mode silence marker handling
- TTS integration in agent turns

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
