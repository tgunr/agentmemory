---
type: discovery
title: Kilo gateway exposes 467 models; filtered list returned
description: Queried https://api.kilo.ai/api/gateway/v1/models with Bearer token from ~/.agentmemory/.env
resource: agentmemory://observation/obs_mwurcmv4_ef4ca95b3050
tags: ["Kilo gateway", "model catalog", "OpenAI-compatible API", "Anthropic Claude", "Qwen", "discovery"]
timestamp: 2026-11-24T13:56:09.280594+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal query retrieved the full model catalog from the Kilo gateway. The filtered subset shows 467 total models, dominated by Anthropic Claude and Qwen families plus two kilo-auto tiers; notably no GPT-4o or Llama entries appeared. This establishes which model IDs are selectable for downstream agent configuration.

## Facts
- Total models available: 467
- Filter keywords used: kilo-auto, claude, sonnet, haiku, gpt-4o, llama, qwen
- kilo-auto variants present: kilo-auto/efficient, kilo-auto/free
- Anthropic models present: claude-opus-5.5, claude-fable-5.2, claude-haiku-5.5, claude-sonnet-5.5, claude-fable-5.1, claude-opus-5, claude-sonnet-5, claude-fable-5, claude-opus-4.8, plus latest aliases (~claude-fable-latest, ~claude-haiku-latest, ~claude-sonnet-latest, ~claude-opus-latest)
- Qwen models present: numerous qwen3.x variants (max, omni, flash, 27b, 35b-a3b, plus, max-prime, etc.)
- No gpt-4o or llama models matched the filter in the returned subset
- Auth token sourced via grep '^OPENAI_API_KEY=' from ~/.agentmemory/.env

## Concepts
- Kilo gateway
- model catalog
- OpenAI-compatible API
- Anthropic Claude
- Qwen

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
