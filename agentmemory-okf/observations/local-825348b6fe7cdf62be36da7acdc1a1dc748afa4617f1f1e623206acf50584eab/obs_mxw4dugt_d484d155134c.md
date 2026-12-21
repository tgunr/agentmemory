---
type: CommandRun
title: Read heads of Qwen and Gemini live backend modules
description: terminal: sed on src/freefall/live/qwen.py and gemini.py in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw4dugt_d484d155134c
tags: ["Qwen Omni realtime backend", "Gemini Live backend", "DashScope API", "OpenAI Realtime API event shape", "WebSocket realtime audio/video streaming", "commandrun"]
timestamp: 2026-12-20T17:28:29.309973+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command displayed the first 60 lines of src/freefall/live/qwen.py and first 40 lines of src/freefall/live/gemini.py, revealing the architecture of two live provider backends: Qwen Omni (DashScope, OpenAI Realtime-shaped events) and Gemini Live (realtimeInput/toolCall with built-in session resumption and compression). This matters for understanding how the app routes realtime audio/video and tool use across vendors.

## Facts
- qwen.py defines QwenOmniBackend(OpenAIRealtimeBackend) for Alibaba Model Studio qwen3.8-omni-flash-realtime; marked experimental and untested, no DashScope key available at write time
- Qwen uses DashScope realtime endpoint wss://dashscope-intl.aliyuncs.com/api-ws/v1/realtime with OpenAI Realtime event shape; images via input_image_buffer.append (raw base64 JPEG, max 2/sec, after audio); auth Authorization: Bearer $DASHSCOPE_API_KEY
- Qwen session_update supports modalities text/audio, input_audio_format pcm16, server_vad turn detection, gummy-realtime-v1 transcription; function_call_event is response.function_call_arguments.done
- gemini.py defines Gemini Live backend (default gemini-live-1) built on providers.gemini_live.GeminiLiveSession; audio/video via realtimeInput, function calls as toolCall/toolResponse
- GeminiLiveSession handles 1 fps video cap, context window compression past 2-minute audio+video cap, session resumption past 10-minute socket cap and 120s idle close

## Concepts
- Qwen Omni realtime backend
- Gemini Live backend
- DashScope API
- OpenAI Realtime API event shape
- WebSocket realtime audio/video streaming

## Files
- `src/freefall/live/qwen.py`
- `src/freefall/live/gemini.py`

_Importance: 4 · Confidence: 1_
