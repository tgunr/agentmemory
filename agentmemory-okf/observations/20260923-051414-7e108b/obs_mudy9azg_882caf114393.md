---
type: FileRead
title: Auto models routing documentation read
description: Read /tmp/kilo_llms.txt lines 28735-28813 covering kilo-auto tiers
resource: agentmemory://observation/obs_mudy9azg_882caf114393
tags: ["AI model routing", "LLM gateway", "auto model selection", "kilo-auto tiers", "fileread"]
timestamp: 2026-09-23T10:18:01.560900+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

Read the Auto models section of Kilo AI Gateway documentation from /tmp/kilo_llms.txt. The content details four auto model tiers (frontier, efficient, free, small) with their routing logic, resolved models, and usage examples including cURL requests to the Kilo API gateway.

## Facts
- kilo-auto/frontier resolves to anthropic/claude-opus-4.7 for plan/general/architect/orchestrator/ask/debug modes, and anthropic/claude-sonnet-4.6 for build/explore/code/default modes
- kilo-auto/efficient classifies task difficulty and falls back to z-ai/glm-5.3-flash when no confident routing decision can be made
- kilo-auto/free routes dynamically to available free models, may route to NVIDIA free endpoints, and logs prompts/outputs for provider service improvement
- kilo-auto/small uses google/gemma-4-26b-a4b-it for paid balance accounts and google/gemma-4-26b-a4b-it:free for no-balance/free accounts
- Frontier tier uses the x-kilocode-mode request header for mode-specific routing
- Example API endpoint: https://api.kilo.ai/api/gateway/chat/completions
- Content transitions to Quickstart section for Vercel AI SDK, OpenAI SDK, Python, and cURL

## Concepts
- AI model routing
- LLM gateway
- auto model selection
- kilo-auto tiers

## Files
- `/tmp/kilo_llms.txt`

_Importance: 4 · Confidence: 1_
