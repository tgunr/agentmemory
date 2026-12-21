---
type: conversation
title: Cheapest live model pricing comparison
description: Qwen3.8 Omni Flash Realtime vs Gemini Live vs OpenAI Realtime per-minute costs
resource: agentmemory://observation/obs_mxw4em08_a395d5e91b63
tags: ["live model pricing comparison", "Qwen3.8 Omni Flash Realtime", "Gemini Live", "OpenAI Realtime", "DashScope", "live_provider config", "conversation"]
timestamp: 2026-12-20T17:29:05Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

The user asked which of three live models is lowest cost. The answer compares per-token and per-minute pricing for Qwen3.8 Omni Flash Realtime, Gemini Live, and OpenAI Realtime variants, showing Qwen is cheapest but experimental/untested, while Gemini Live is the cheapest proven working option in the app.

## Facts
- Qwen3.8 Omni Flash Realtime (DashScope) is cheapest by a wide margin: ~$0.006/min (~$0.35/hr) vs Gemini Live ~$0.024/min, gpt-realtime-2.1-mini ~$0.030/min, gpt-realtime-2.1 ~$0.116/min
- Per-1M-token prices: qwen audio in $0.93/out $1.87/image $0.23/text $0.70; gemini-live-1 audio in $3/out $12/image $1/text $4.50; gpt-2.1 audio in $32/out $64/image $5/text $24; gpt-2.1-mini audio in $10/out $20/image $0.80/text $2.40
- gemini-live-duplex-1 is flat-rate at $0.105/min
- Qwen backend is experimental and untested; function calling never confirmed, app never offers it; CLI-side config: live_provider = "qwen:qwen3.8-omni-flash-realtime" in ~/.config/freefall/config.toml with DASHSCOPE_API_KEY
- Gemini Live is the default and proven path; AI Studio free tier may make light use $0; OpenAI cheaper variant is openai-realtime:gpt-realtime-2.1-mini
- Pricing source: src/freefall/live/base.py

## Concepts
- live model pricing comparison
- Qwen3.8 Omni Flash Realtime
- Gemini Live
- OpenAI Realtime
- DashScope
- live_provider config

## Files
- `src/freefall/live/base.py`
- `~/.config/freefall/config.toml`

_Importance: 5 · Confidence: 1_
