---
type: CommandRun
title: Kilo API gateway model listing for free/efficient models
description: Terminal command queried the Kilo gateway models endpoint and filtered IDs containing 'efficient' or 'free'.
resource: agentmemory://observation/obs_muqicc5x_81a2aae5d491
tags: ["Kilo API gateway", "model listing", "free models", "context length", "Bearer token auth", "model routing", "commandrun"]
timestamp: 2026-10-02T05:13:29.490112+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

A terminal call fetched the Kilo gateway model catalog using a Bearer token from ~/.hermes/.env and printed only models with 'efficient' or 'free' in their IDs. Ten models were returned with context lengths and null max_tokens, indicating available free/low-cost options for routing.

## Facts
- Command issued a GET to https://api.kilo.ai/api/gateway/v1/models with a Bearer token extracted from ~/.hermes/.env (KILOCODE key).
- Python parser selected models whose id contains 'efficient' or 'free'.
- kilo-auto/efficient: context_length 1000000, max_tokens None.
- kilo-auto/free: context_length 256000, max_tokens None.
- poolside/laguna-s-2.1:free: context_length 262144, max_tokens None.
- nvidia/nemotron-3-ultra-550b-a55b:free: context_length 1000000, max_tokens None.
- dots-studio/dots-3-note-preview:free: context_length 512000, max_tokens None.
- apodex/apodex-1.1-mini:free: context_length 262144, max_tokens None.
- inclusionai/ling-3.0-flash-sante:free: context_length 262144, max_tokens None.
- qwen/qwen3.8-27b:free: context_length 262144, max_tokens None.
- liquid/lfm-2.5-2.6b:free: context_length 65536, max_tokens None.
- nvidia/nemotron-3.5-lightning:free: context_length 1000000, max_tokens None.
- Command exited with code 0 in cwd /Users/davec.

## Concepts
- Kilo API gateway
- model listing
- free models
- context length
- Bearer token auth
- model routing

## Files
- `~/.hermes/.env`

_Importance: 3 · Confidence: 1_
