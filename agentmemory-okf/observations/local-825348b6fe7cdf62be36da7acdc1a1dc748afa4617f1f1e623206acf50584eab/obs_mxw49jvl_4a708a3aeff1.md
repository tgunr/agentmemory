---
type: FileRead
title: Read OpenAI Realtime backend source code
description: sed -n '1,80p' on src/freefall/live/openai.py
resource: agentmemory://observation/obs_mxw49jvl_4a708a3aeff1
tags: ["OpenAI Realtime API", "WebSocket", "Server VAD", "Image context management", "Function calling", "fileread"]
timestamp: 2026-12-20T17:25:08.961526+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of the OpenAI Realtime backend implementation via terminal sed command. The file defines OpenAIRealtimeBackend which manages a persistent WebSocket connection to gpt-realtime-2.1, handling 24kHz audio input, screen frames as image items with 128K context window management, and function calling. Key constants control image billing rates and context retention to prevent context overflow.

## Facts
- File path: /Users/davec/Work/freefall/src/freefall/live/openai.py
- Class OpenAIRealtimeBackend implements OpenAI Realtime backend for gpt-realtime-2.1 model
- Uses persistent WebSocket with server VAD; barge-in cancels replies; audio at 24 kHz
- Screen frames sent as input_image conversation items; changed regions sent as crops; old images deleted to manage 128K context
- Class constants: max_fps=0.5, burst_fps=2.5, audio_rate=24000, prefers_crops=True, keep_images=2, vendor=openai, function_call_event="response.output_item.done"
- usage_from() helper parses input/output token details including text, audio, and image tokens
- Imports include websockets.asyncio.client, certifi, ssl, and project config/types modules

## Concepts
- OpenAI Realtime API
- WebSocket
- Server VAD
- Image context management
- Function calling

## Files
- `src/freefall/live/openai.py`

_Importance: 4 · Confidence: 1_
