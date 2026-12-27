---
type: CommandRun
title: Hermes fallback check reveals kilocode model mismatch
description: Live endpoint health check via hermes CLI
resource: agentmemory://observation/obs_mxudjshl_09e21c4b82eb
tags: ["hermes fallback check", "model mismatch", "LLM provider routing", "live endpoint health check", "commandrun"]
timestamp: 2026-12-19T12:09:30.873995+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal command executed the hermes fallback check to verify live LLM provider endpoints. The subq provider passed all checks with 322 ms latency, while kilocode failed due to a model mismatch where deepseek/deepseek-v4.1-flash-1214 answered instead of the requested kilo-auto/efficient.

## Facts
- Command: export PATH="$HOME/.hermes/bin:$PATH"; timeout 120 hermes fallback check --live 2>&1 | tail -20
- Duration: 16078 ms, exit code: 0, status: ok
- Provider subq/subq-savant-latest: Config ok, Auth ok, Live ok, Latency 322 ms, Status ready
- Provider kilocode/kilo-auto/efficient: Config ok, Auth ok, Live FAIL, Latency 1704 ms, Status model_mismatch
- Model mismatch detail: requested 'kilo-auto/efficient' but 'deepseek/deepseek-v4.1-flash-1214' answered

## Concepts
- hermes fallback check
- model mismatch
- LLM provider routing
- live endpoint health check

_Importance: 5 · Confidence: 1_
