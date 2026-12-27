---
type: file_edit
title: Patched hermes-config-audit skill with token-overhead diagnostics
description: skill_manage patch added Notes section on fixed overhead and token-cost knobs
resource: agentmemory://observation/obs_muqihugz_b39ee1cfe7d2
tags: ["token overhead diagnosis", "context compression threshold", "MCP server catalog", "kanban token limits", "cron session leaks", "file_edit"]
timestamp: 2026-10-02T05:17:46.496242+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

The hermes-config-audit skill's Notes section was expanded with operational guidance on diagnosing and reducing token spend. The patch covers fixed overhead from schemas and system prompts, the measure_token_overhead.py diagnostic script, compression threshold behavior, max_turns as a cost multiplier, kanban limits, and cron session leaks. This matters because misconfigured thresholds and high max_turns can silently balloon session costs with no useful output.

## Facts
- Skill name: hermes-config-audit; action: patch; result: success=true, 1 operation applied
- Added documentation on measuring token overhead via measure_token_overhead.py reading request_dump_*.json files
- Fixed overhead sources: tool schemas + system prompt resent every request; tool_search embeds full MCP catalog
- compression.threshold is a fraction, silently floored; ContextCompressor raises thresholds under 512K window to >=0.75 and caps floor-bound values at 85% of effective window
- agent.max_turns multiplies per-request cost (schemas + system prompt each turn); kanban.max_in_progress and kanban.failure_limit are global brakes
- Cron sessions pay full fixed overhead on near-empty context; no-agent script jobs cost nothing

## Concepts
- token overhead diagnosis
- context compression threshold
- MCP server catalog
- kanban token limits
- cron session leaks

## Files
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/measure_token_overhead.py`
- `~/.hermes/sessions/request_dump_*.json`
- `agent/context_compressor.py`

_Importance: 5 · Confidence: 1_
