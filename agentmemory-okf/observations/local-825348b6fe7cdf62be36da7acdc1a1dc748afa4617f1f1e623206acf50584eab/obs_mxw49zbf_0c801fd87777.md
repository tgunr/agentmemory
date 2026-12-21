---
type: FileRead
title: Read src/freefall/live/base.py shared live session types
description: Terminal sed command viewing first 120 lines of the file
resource: agentmemory://observation/obs_mxw49zbf_0c801fd87777
tags: ["live session types", "multimodal model backend", "token usage cost tracking", "Protocol interface", "fileread"]
timestamp: 2026-12-20T17:25:28.971420+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The agent read the first 120 lines of src/freefall/live/base.py via a terminal sed command. The file defines shared types for persistent realtime multimodal live sessions, including a pricing table, a Usage dataclass with cost calculation, LiveEvent definitions, and the LiveBackend Protocol interface. This establishes the core type system and cost model for the live agent backend.

## Facts
- File src/freefall/live/base.py defines shared types for always-on live sessions with a multimodal model
- PRICES dict maps model names to per-1M-token costs by modality (in_text, in_audio, in_image, out_text, out_audio)
- Priced models include gemini-live-1, gemini-4-live, gemini-live-duplex-1, gpt-realtime-2.1, gpt-realtime-2.1-mini, qwen3.8-omni-flash-realtime, gemini-3.5-flash-lite, gemini-3.1-flash-lite, gpt-6-luna
- PER_MINUTE dict for time-billed models: gemini-live-duplex-1 at 0.105 per session minute
- DECISIONS_PER_M_INPUT = 0.10 for OpenAI Decisions API; STT_PER_MIN for gpt-4o-mini-transcribe (0.003) and gpt-4o-transcribe (0.006)
- Usage dataclass tracks token counts by modality with cost(model) and total() methods
- LiveEvent dataclass represents session events with kinds: transcript_in, transcript_out, audio_out, tool_call, tool_cancel, interrupted, activity, turn_complete, usage, error, closed
- LiveBackend is a Protocol with a name attribute (e.g., "gemini-live:gemini-4-live")

## Concepts
- live session types
- multimodal model backend
- token usage cost tracking
- Protocol interface

## Files
- `src/freefall/live/base.py`

_Importance: 5 · Confidence: 1_
