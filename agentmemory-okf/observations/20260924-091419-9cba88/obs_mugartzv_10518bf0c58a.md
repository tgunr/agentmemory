---
type: CommandRun
title: Retrieved Hermes auxiliary LLM config
description: Command `hermes config get auxiliary` completed with exit code 0
resource: agentmemory://observation/obs_mugartzv_10518bf0c58a
tags: ["Hermes auxiliary configuration", "LLM provider routing", "vision model settings", "local compression endpoint", "timeout configuration", "commandrun"]
timestamp: 2026-09-25T01:43:53.753516+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 2
confidence: 1
---
# Summary

The command dumped the Hermes auxiliary configuration, showing how vision, compression, and various background tasks route to model providers. The main non-default detail is the local Apple FM compression endpoint on localhost:8001 with a 128k context length, while many auxiliary services point at free KiloCode models or the auto provider. This configuration is relevant for understanding model routing, timeouts, and local service dependencies.

## Facts
- transient_retries is 2 and free_only is false; openrouter_model and stream_only_base_urls are empty/default.
- vision uses provider kilocode with model stepfun/step-3.7-flash:free, timeout 120 seconds, download_timeout 30 seconds, and empty base_url/api_key.
- compression uses provider apple-fm with model system and base_url http://localhost:8001/v1, context_length 128000, and timeout 120 seconds.
- Most auxiliary services use provider kilocode with model kilo-auto/free, including skills_hub, approval, mcp, tts_audio_tags, triage_specifier, and kanban_decomposer.
- title_generation is enabled with model_upgrade_enabled true and uses kilocode/kilo-auto/free with timeout 20 seconds; background_review is enabled with provider auto and timeout 120 seconds.
- Several auxiliary entries use provider auto with blank model/base_url/api_key, including review, memory_query_rewrite, profile_describer, goal_judge, curator, monitor, moa_reference, moa_aggregator, and web_extract; curator and moa entries have long timeouts up to 900 seconds and web_extract timeout 360 seconds.

## Concepts
- Hermes auxiliary configuration
- LLM provider routing
- vision model settings
- local compression endpoint
- timeout configuration

_Importance: 2 · Confidence: 1_
