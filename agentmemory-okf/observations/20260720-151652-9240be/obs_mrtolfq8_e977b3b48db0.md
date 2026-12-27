---
type: CommandRun
title: Benchmarked qwen3-max via Kilo/OpenRouter API
description: Two sequential runs of the same prompt timed with curl
resource: agentmemory://observation/obs_mrtolfq8_e977b3b48db0
tags: ["LLM benchmarking", "API latency measurement", "OpenRouter", "commandrun"]
timestamp: 2026-07-20T20:32:43.227698+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

Timed two identical chat completion requests to the qwen3-max model through the Kilo/OpenRouter endpoint to measure latency. Both runs succeeded with response times of roughly 14.8s and 16.0s, indicating consistent but relatively slow inference for this prompt size.

## Facts
- Model tested: qwen3-max via https://api.kilo.ai/api/openrouter/chat/completions
- API key sourced from /Users/davec/.agentmemory/.env (OPENAI_API_KEY)
- Prompt loaded from /tmp/sem_prompt.txt; max_tokens set to 800
- Run 1 completed in 14.763138000s, run 2 in 15.956194000s
- Both requests returned successfully (exit code 0)

## Concepts
- LLM benchmarking
- API latency measurement
- OpenRouter

## Files
- `/Users/davec/.agentmemory/.env`
- `/tmp/sem_prompt.txt`

_Importance: 3 · Confidence: 1_
