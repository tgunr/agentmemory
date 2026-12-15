---
type: CommandRun
title: Test API rate limits for Inkling models
description: Executing connectivity and rate limit probe via Python script
resource: agentmemory://observation/obs_mt4jc288_6a3a6d8f7a19
tags: ["API rate limiting", "HTTP 429 error", "LLM model parameters", "Rate limit exceeded", "commandrun"]
timestamp: 2026-08-22T15:30:38.018546+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 4
confidence: 1
---
# Summary

A Python script was executed to probe the availability and parameter support of various Inkling models via the Kilo AI gateway. The probe confirmed that all tested free models have reached their daily rate limits (HTTP 429).

## Facts
- Tested models: thinkingmachines/inkling:free and thinkingmachines/inkling-small:free
- Tested parameters: include_reasoning, empty dict, and reasoning_effort: none
- All requests returned HTTP 429: Rate limit exceeded
- Error message confirms daily limit reached for both model variants via Thinking Machines

## Concepts
- API rate limiting
- HTTP 429 error
- LLM model parameters
- Rate limit exceeded

_Importance: 4 · Confidence: 1_
