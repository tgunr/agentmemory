---
type: file_edit
title: Patched local-llm-inference-benchmark skill: add Qwen3 smoke-test guidance
description: SKILL.md in skill 'local-llm-inference-benchmark' patched with 1 replacement
resource: agentmemory://observation/obs_mtbn5coa_9a043de98db2
tags: ["wedged-but-alive server detection", "Qwen3 thinking model smoke test", "LLM benchmark verification", "/api/generate vs /v1/chat/completions", "file_edit"]
timestamp: 2026-08-27T14:51:46.664735+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The skill's pre-benchmark verification step was extended to cover Qwen3 thinking-model quirks: chat/completions may return empty content with only a reasoning block, so /api/generate should be used for a fast visible-text check. This prevents false wedged-but-alive diagnoses when benchmarking reasoning models.

## Facts
- Skill patched: local-llm-inference-benchmark (SKILL.md)
- Added guidance: Qwen3 thinking variants can return empty content with a reasoning block (finish_reason: length) on /v1/chat/completions even with disable-thinking hints
- Recommended /api/generate endpoint (response field) as a faster visible-text smoke test instead of the chat wrapper
- Non-thinking model tags offered as alternative for quick verification
- A 200 with populated response/content proves the server generates; empty body proves it is wedged
- Existing wedged-but-alive guidance (TurboQuant on :8000) retained

## Concepts
- wedged-but-alive server detection
- Qwen3 thinking model smoke test
- LLM benchmark verification
- /api/generate vs /v1/chat/completions

## Files
- `skills/local-llm-inference-benchmark/SKILL.md`

_Importance: 5 · Confidence: 1_
