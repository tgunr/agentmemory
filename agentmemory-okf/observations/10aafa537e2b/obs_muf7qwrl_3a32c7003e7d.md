---
type: FileRead
title: Read usage and provider status functions in server.py
description: tui_gateway/server.py lines 1970-2036, truncated
resource: agentmemory://observation/obs_muf7qwrl_3a32c7003e7d
tags: ["provider usage status bar readout", "agent usage extraction", "context compression breakdown", "cron collector feed", "fileread"]
timestamp: 2026-09-24T07:31:25.659470+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

Read a section of server.py containing worker attachment logic, a cached provider usage feed reader for the status bar, and an agent usage extractor. The provider usage function reads kilo_usage_status.json written by a no-agent cron script and only attaches when the session provider matches. Usage extraction pulls token/call metrics from the agent object and optionally merges context compression breakdown fields.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- Line 1971 calls _attach_worker(sid, session, new_worker) to store a worker post-turn restart, avoiding orphaning from close_on_disconnect reap
- Line 1974 defines _PROVIDER_USAGE_FEED dict cache with keys path, mtime, data
- _provider_usage_fields(model, provider) at line 1977 returns status-bar provider usage readout from cron collector feed scripts/kilo_usage_status.json
- The cron script scripts/kilo_usage.py is registered cron with no_agent (zero LLM tokens) and polls the paid provider's balance API
- _get_usage(agent) at line 2016 extracts input/output/reasoning/prompt/completion/total/calls from agent attributes with fallback field names
- Line 2028 imports context_usage_fields from agent.context_breakdown when agent.context_compressor exists, and tracks compression_count
- Cache-hit ratio and rolling latency/tps are computed with contextlib.suppress(Exception), omitted when no data

## Concepts
- provider usage status bar readout
- agent usage extraction
- context compression breakdown
- cron collector feed

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 2 · Confidence: 1_
