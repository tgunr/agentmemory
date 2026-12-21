---
type: conversation
title: Kilo models cannot be used with Freefall Live
description: User asked if Live can use Kilo models; answer explains gateway limitations and alternatives
resource: agentmemory://observation/obs_mxw4apko_2e11fa94b43e
tags: ["Freefall Live backend", "Kilo gateway", "realtime speech-to-speech", "push-to-talk", "Whisper Turbo", "local pipeline", "conversation"]
timestamp: 2026-12-20T17:26:03Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

The user asked whether Freefall Live can use Kilo models. The answer is no: Kilo's gateway offers no realtime speech-to-speech session and rejects WebSocket upgrades, while Freefall's LiveProviders.forApp only accepts Gemini Live, OpenAI Realtime, Qwen-Omni Realtime, and a test fake. Push-to-talk with local Whisper transcription works with Kilo today, and a custom local pipeline Live backend is theoretically possible but requires significant implementation work.

## Facts
- Freefall Live backends only support: gemini-live:* , openai-realtime:* , qwen:* (DashScope), and a test fake; LiveProviders.forApp only accepts those vendors
- Kilo gateway catalog has 474 models but no realtime/duplex model; audio-capable ones are ordinary chat models (openai/gpt-audio, qwen/qwen3.8-omni-flash audio-in→text, google/lyria audio out)
- Kilo gateway rejects WebSocket upgrades on wss://api.kilo.ai/api/gateway/realtime and …/v1/realtime with HTTP 405; it only serves /chat/completions, /responses, /messages
- Push-to-talk (hold ⌃Space) works with Kilo today: local Whisper Turbo (1.0 GB, in ~/Library/Application Support/Freefall/models) transcribes speech, text goes to kilo-auto/efficient with screen frame
- A local pipeline Live backend (mic → VAD → local STT → kilo-auto/efficient → macOS say) is the only way to get continuous listening with Kilo, but requires implementing live/pipeline.py LiveBackend protocol and app changes to allow a local live vendor

## Concepts
- Freefall Live backend
- Kilo gateway
- realtime speech-to-speech
- push-to-talk
- Whisper Turbo
- local pipeline

## Files
- `~/Library/Application Support/Freefall/models`
- `live/pipeline.py`

_Importance: 5 · Confidence: 1_
