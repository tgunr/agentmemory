---
type: CommandRun
title: Fetched model catalog from inference API via curl
description: curl -s --max-time 30 https://inference-api.nousresearch.com/v1/models | head -c 4000
resource: agentmemory://observation/obs_mt4gzox3_fecf267425f9
tags: ["model catalog API", "LLM pricing per token", "context_length / max_completion_tokens", "reasoning model effort levels", "OpenRouter-style /v1/models response schema", "commandrun"]
timestamp: 2026-08-22T14:25:01.666465+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 2
confidence: 1
---
# Summary

A terminal call fetched the remote inference model catalog to inspect available models, their context windows, and pricing. The output was truncated at 4000 characters, so only the first two model entries were captured; the listing itself succeeded.

## Facts
- Command queried the /v1/models endpoint of https://inference-api.nousresearch.com and exited 0 (no error).
- Response was JSON with a "data" array of model entries; output truncated by head -c 4000.
- First listed model: meta/muse-spark-1.2-contributor (Meta Muse Spark 1.2 Contributor), context_length 1048576, supports text/image/video/file/audio input and text output, reasoning mandatory with efforts xhigh/high/medium/low/minimal (default medium).
- Pricing for Muse Spark contributor tier: prompt 0.0000000800, completion 0.0000001600, web_search 0.0020000000, input_cache_read 0.0000000016 per token.
- Second listed model: deepseek/deepseek-v4-flash-vision-exp (experimental vision variant of DeepSeek V4 Flash 0731), context_length 1048576, max_completion_tokens 384000, reasoning optional with efforts max/high/low (default high).
- DeepSeek vision model pricing: prompt 0.0000001760, completion 0.0000005280, with tiered overrides for 100ms/400ms/600ms/1000ms windows; input_cache_read 0.0000000056.
- Both entries show aliases equal to their canonical slugs with a -202608xx date suffix.

## Concepts
- model catalog API
- LLM pricing per token
- context_length / max_completion_tokens
- reasoning model effort levels
- OpenRouter-style /v1/models response schema

_Importance: 2 · Confidence: 1_
