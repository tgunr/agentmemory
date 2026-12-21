---
type: FileRead
title: Read config.yaml lines 200-279: compression, kanban, auxiliary settings
description: Partial read of /Users/davec/.hermes/config.yaml (869 lines total, offset 200, limit 80)
resource: agentmemory://observation/obs_mrxfonsy_d278a87e97ce
tags: ["YAML configuration", "memory compression settings", "auxiliary model providers", "kanban orchestration", "failure retry thresholds", "prompt caching", "Ollama local models", "fileread"]
timestamp: 2026-07-23T11:34:21.821960+00:00
source: agentmemory
session_id: 20260723_062742_cf43a2
importance: 3
confidence: 1
---
# Summary

Read a middle slice of the Hermes agent configuration file covering retry/hard-stop limits, memory compression, kanban orchestration, caching, and auxiliary model providers. It establishes which models back each auxiliary task (vision via Kilocode Gemini 3 Flash, compression via local Ollama qwen2.5-coder:14b) and the compression/context-protection parameters. The remaining auxiliary.mcp section and later config blocks still need to be read.

## Facts
- Failure thresholds: soft limits exact_failure=2, same_tool_failure=3, idempotent_no_progress=2; hard_stop_after exact_failure=5, same_tool_failure=8, idempotent_no_progress=5
- compression: enabled=true, threshold=0.5, target_ratio=0.2, protect_last_n=20, protect_first_n=3, hygiene_hard_message_limit=400, abort_on_summary_failure=false, codex_gpt55_autoraise=true, model=qwen3:1.7b, provider=ollama-launch
- kanban: dispatch_in_gateway=true, dispatch_interval_seconds=60, failure_limit=2, worker_log_rotate_bytes=2097152, worker_log_backup_count=1, auto_decompose=true, auto_decompose_per_tick=3, dispatch_stale_timeout_seconds=14400, orchestrator_profile and default_assignee empty
- prompt_caching: cache_ttl=5m
- openrouter: response_cache=true, response_cache_ttl=300, min_coding_score=0.65
- bedrock: region empty; discovery enabled=true with refresh_interval=3600 and empty provider_filter; guardrail_identifier/version empty, stream_processing_mode=async, trace=disabled
- auxiliary.vision: provider=kilocode, model=google/gemini-3-flash-preview, timeout=120, download_timeout=30
- auxiliary.web_extract: provider=auto, model empty, timeout=360
- auxiliary.compression: provider=ollama-launch, model=qwen2.5-coder:14b, timeout=120, context_length=128000
- auxiliary.skills_hub and auxiliary.approval: provider=auto, model empty, timeout=30
- auxiliary.mcp section begins at line 279 and was cut off by the read limit; more content from offset=280

## Concepts
- YAML configuration
- memory compression settings
- auxiliary model providers
- kanban orchestration
- failure retry thresholds
- prompt caching
- Ollama local models

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
