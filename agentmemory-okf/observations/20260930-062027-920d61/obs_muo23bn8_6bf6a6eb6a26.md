---
type: CommandRun
title: Inspected kilo_bench.json benchmark results for 13 models
description: python3 one-liner loading /tmp/kilo_bench.json and printing keys + truncated JSON
resource: agentmemory://observation/obs_muo23bn8_6bf6a6eb6a26
tags: ["LLM benchmarking", "kilo_bench", "Hermes Agent session management", "TUI", "OpenRouter models", "commandrun"]
timestamp: 2026-09-30T12:03:02.706592+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

A Python one-liner inspected /tmp/kilo_bench.json, revealing a benchmark dictionary of 13 OpenRouter-style models evaluated on questions about Hermes session merging and resuming sessions from the TUI. The first model, stealth/space-bunny-alpha, returned answers with timing and token metrics; its response text appears uncertain about Hermes Agent (Nous Research) TUI commands like /resume. This is raw evaluation data being examined, not a code change.

## Facts
- Loaded /tmp/kilo_bench.json as a Python dict with 13 model keys
- Models include stealth/space-bunny-alpha, poolside/laguna-s-2.1:free, nvidia/nemotron-3-ultra-550b-a55b:free, dots-studio/dots-3-note-preview:free, inclusionai/ling-3.0-flash-sante:free, qwen/qwen3.8-27b:free, liquid/lfm-2.5-2.6b:free, nvidia/nemotron-3.5-lightning:free, thinkingmachines/inkling-small:free, poolside/laguna-xs-2.1:free, cohere/north-mini-code:free, nvidia/nemotron-3-super-120b-a12b:free, stepfun/step-3.7-flash:free
- Each model result maps question text to fields: ok, ans, secs, in, out, params (include_reasoning: true)
- stealth/space-bunny-alpha answered Hermes session-merge and TUI resume questions in 1.4s with 179 input / 68 output tokens
- Answer text references Nous Research Hermes Agent, TUI commands such as /resume, /help, /model, /clear, /sessions, and session storage in ~/.hermes/sessions
- Command completed with exit_code 0

## Concepts
- LLM benchmarking
- kilo_bench
- Hermes Agent session management
- TUI
- OpenRouter models

## Files
- `/tmp/kilo_bench.json`

_Importance: 4 · Confidence: 1_
