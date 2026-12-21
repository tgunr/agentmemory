---
type: CommandRun
title: Queried Kilo AI gateway for models with audio/video/speech modalities
description: POST tool call observation, task local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
resource: agentmemory://observation/obs_mxw49kht_8456dedb984d
tags: ["model discovery", "API gateway", "output modalities", "audio/video model capabilities", "commandrun"]
timestamp: 2026-12-20T17:25:09.761006+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Discovered available models via the Kilo AI API gateway, filtering 474 total models for audio, video, speech, and realtime capabilities. Only a few models (Lyria 4, Gemini Omni variants, Gemini image variants) report non-text output modalities; most keyword matches are nominal. This informs which models can support multimodal audio/video features in the target application.

## Facts
- Ran Python/httpx script against https://api.kilo.ai/api/gateway/models using KILO_API_KEY
- Total models returned: 474
- Filtered models by keywords: realtime, audio, omni, live, speech, tts, voice
- google/lyria-4 has output modalities ['text', 'audio']
- google/gemini-omni-1.2-flash and 1.1-flash have ['text', 'video']
- google/gemini-3.1-flash-image and lite-image variants have ['image', 'text']
- nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free has ['text']
- Most matching models still report only ['text'] modalities
- Command executed in /Users/davec with venv at /Users/davec/Work/freefall/.venv/bin/python
- Output was truncated after approximately 40 filtered entries

## Concepts
- model discovery
- API gateway
- output modalities
- audio/video model capabilities

## Files
- `/Users/davec/Work/freefall/.venv/bin/python`

_Importance: 4 · Confidence: 1_
