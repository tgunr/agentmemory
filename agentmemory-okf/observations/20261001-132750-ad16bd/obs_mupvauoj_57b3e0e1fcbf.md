---
type: CommandRun
title: Read Hermes config auxiliary model and approval settings
description: sed -n '25,120p' ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mupvauoj_57b3e0e1fcbf
tags: ["Hermes agent configuration", "auxiliary LLM routing", "approval policy", "Bedrock discovery", "YAML config", "commandrun"]
timestamp: 2026-10-01T18:28:29.007924+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

Inspected the Hermes configuration file lines 25-120 and captured approval settings plus many auxiliary model routes. The config shows a smart approval mode with a 600-second timeout and multiple kilocode/kilo-auto-free providers, while compression uses a local Apple FM endpoint. The output was truncated at bedrock.guardrail because of the requested line range.

## Facts
- verbose is false and verify_on_stop is false.
- approvals mode is smart with timeout 600; cron_mode is deny; destructive_slash_confirm is false; mcp_reload_confirm is true.
- Most auxiliary entries list empty api_key and base_url.
- auxiliary.approval, kanban_decomposer, mcp, session_search, skills_hub, title_generation, triage_specifier, and tts_audio_tags use provider kilocode with model kilo-auto/free and timeouts 30, 60, 30, 45, 45, 20, 120, and 30 respectively.
- auxiliary.compression uses provider apple-fm, model system, base_url http://localhost:8001/v1, context_length 128000, and timeout 120.
- auxiliary.curator, monitor, profile_describer, and web_extract use provider auto with empty model and empty api_key/base_url; their timeouts are 600, 60, 60, and 360 respectively.
- auxiliary.vision uses provider kilocode, model stepfun/step-3.7-flash:free, download_timeout 30, and timeout 120.
- bedrock.discovery is enabled with provider_filter [] and refresh_interval 3600.
- The sed output ended at bedrock.guardrail, so that value was not shown due to the line range 25-120.

## Concepts
- Hermes agent configuration
- auxiliary LLM routing
- approval policy
- Bedrock discovery
- YAML config

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
