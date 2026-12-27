---
type: FileRead
title: Read lines 150-174 of moa_loop.py showing _RefAccounting dataclass
description: /Users/davec/.hermes/hermes-agent/agent/moa_loop.py
resource: agentmemory://observation/obs_mugd8l3e_74a25ec7ae62
tags: ["dataclass slots", "reference accounting", "moa_loop", "fileread"]
timestamp: 2026-09-25T02:52:54.597661+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read a slice of the MOA loop agent source revealing the _RefAccounting dataclass used for per-reference usage, cost, and trace accounting. The file is large (1481 lines) and the read was truncated, with a hint to continue at offset 175. This matters because it shows how reference worker costs are tracked and priced at the advisor's own rate.

## Facts
- File has 1481 total lines and is 77870 bytes; read was truncated at line 174
- Constants seen: _RUNTIME_CACHE_TTL_SECONDS = 300.0 and _MAX_REFERENCE_WORKERS = 8
- _RefAccounting is a @dataclass(slots=True) tracking per-reference usage, cost, and trace
- Fields include usage, cost_usd, cost_status, cost_source, messages, output, model, provider, temperature
- Cost is priced at the advisor's own rate and summed in dollars; trace fields populated only when tracing is on

## Concepts
- dataclass slots
- reference accounting
- moa_loop

## Files
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`

_Importance: 5 · Confidence: 1_
