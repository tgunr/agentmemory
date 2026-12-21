---
type: CommandRun
title: Queried kilo.ai gateway for multimodal model capabilities
description: Python script via terminal filtered API models by name and printed modalities/parameters
resource: agentmemory://observation/obs_mxw4aeoy_4ee20a6e853c
tags: ["model gateway API", "multimodal model capabilities", "input/output modalities", "supported parameters", "commandrun"]
timestamp: 2026-12-20T17:25:48.898460+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A Python one-liner queried the kilo.ai model gateway API and printed input/output modalities and supported parameters for ten audio/video-capable models. The results show which models are multimodal (text+audio+image+video) versus audio-only or text+video, and reveal parameter differences such as reasoning controls and structured outputs. This matters for selecting models with the right modality support for audio-centric tasks.

## Facts
- Command ran in /Users/davec using /Users/davec/Work/freefall/.venv/bin/python with PYTHONPATH empty
- API endpoint: https://api.kilo.ai/api/gateway/models, timeout 30s
- Matched models: google/lyria-4, google/gemini-omni-1.2-flash, google/gemini-omni-1.1-flash, qwen/qwen3.8-omni-flash, google/lyria-3-pro-preview, google/lyria-3-clip-preview, openai/gpt-audio, openai/gpt-audio-mini, mistralai/voxtral-small-24b-2507, google/gemini-omni-flash-preview
- Input modalities observed include text, audio, image, video, pdf, file; output modalities include text, audio, video
- Supported parameters include max_tokens, temperature, seed, top_p, response_format, reasoning, reasoning_effort, structured_outputs, tools, tool_choice, logprobs, logit_bias, frequency_penalty, presence_penalty, stop, include_reasoning
- Exit code 0, duration 1026ms, no error; command auto-approved by saved 'always' approval for heredoc script execution

## Concepts
- model gateway API
- multimodal model capabilities
- input/output modalities
- supported parameters

## Files
- `/Users/davec/Work/freefall/.venv/bin/python`

_Importance: 4 · Confidence: 1_
