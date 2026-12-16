---
type: Search
title: Search for 'auxiliary' pattern in .hermes directory
description: Locating configuration and documentation related to auxiliary tasks
resource: agentmemory://observation/obs_mufmju5c_b1e8ce2c31c6
tags: ["auxiliary tasks", "model configuration", "VRAM contention", "compression summarization", "Apple FM", "hermes config", "search"]
timestamp: 2026-09-24T14:25:49.914857+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 7
confidence: 1
---
# Summary

Performed a global search for the term 'auxiliary' within the .hermes directory to understand how auxiliary tasks and models are configured. Discovered critical distinctions between main model settings and auxiliary/compression settings, specifically regarding performance bottlenecks and provider configurations.

## Facts
- The term 'auxiliary' is heavily used in `.hermes/config.yaml` and various skill documentation.
- 'auxiliary' tasks include vision, compression, and session_search.
- A critical configuration pitfall exists where `compression.model` affects the main model, while `auxiliary.compression.model` controls the summarizer.
- Apple FM (AFM) is recommended as an auxiliary backend to avoid GPU/VRAM contention.
- Setting the wrong model for `auxiliary.compression.model` (e.g., a large model like qwen2.5-coder:14b) can cause extreme latency due to CPU swapping.

## Concepts
- auxiliary tasks
- model configuration
- VRAM contention
- compression summarization
- Apple FM
- hermes config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/references/slow-compression-diagnosis.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`

_Importance: 7 · Confidence: 1_
