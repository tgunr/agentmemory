---
type: conversation
title: Grok Voice realtime model lacks screen input for Freefall
description: Comparison of live models and Freefall integration status
resource: agentmemory://observation/obs_mxxd1r9c_5f1ef778ea27
tags: ["realtime voice API", "OpenAI-Realtime-compatible WebSocket", "screen frame input", "Freefall Live integration", "xAI Grok Voice", "conversation"]
timestamp: 2026-12-21T14:18:48Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

The user asked whether Grok has a real-time model; the response confirmed Grok Voice exists but clarified it does not solve Freefall's needs because it accepts audio and text only, with no screen frame input. A comparison table positions Grok Voice against Gemini Live, OpenAI Realtime, Qwen-Omni, and Kilo. Freefall currently has no xAI integration, and adding it would still yield a voice-only agent without screen awareness, making the local Kilo pipeline the only viable path for screen-enabled Live without a new paid vendor.

## Facts
- Grok Voice model: grok-voice-latest → grok-voice-3.0; endpoint wss://api.x.ai/v1/realtime?model=grok-voice-latest
- OpenAI-Realtime-compatible WebSocket protocol; tool calling supported; sub-second latency (~0.8s to first audio); 28 voices; 20+ languages
- Pricing: $0.08/min ($4.80/hr) plus $0.004 per text input, pay-as-you-go on XAI_API_KEY
- Grok Voice takes audio and text only — no image input; image understanding flag only allows viewing pictures from web search, not realtime input_image support
- Freefall Live sends ~1 fps screen frames to the Live model; Grok Live would be a blind voice agent with no screen capability
- Comparison table: Gemini Live (Google, sees screen, ~$0.02–0.03/min), gpt-realtime-2.1/mini (OpenAI, sees screen, ~$0.12/~$0.03/min), qwen3.8-omni-flash-realtime (Alibaba DashScope, sees screen per docs, ~$0.006/min), grok-voice-3.0 (xAI, no screen, $0.08/min), Kilo gateway (no realtime endpoint)
- Freefall has no xAI support today: nothing in providers/, no XAI_API_KEY in key list, no live vendor
- Adding xAI support would require a thin OpenAIRealtimeBackend subclass plus key/allow-list/disclosure plumbing, but result remains voice-only with no screen
- Local pipeline on Kilo remains the only route for "no new paid vendor, and Live actually works"; Qwen-Omni is the cheapest hosted option with screen

## Concepts
- realtime voice API
- OpenAI-Realtime-compatible WebSocket
- screen frame input
- Freefall Live integration
- xAI Grok Voice

_Importance: 5 · Confidence: 1_
