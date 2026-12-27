---
type: CommandRun
title: Checked local LLM endpoints and model usage stats
description: Probed 127.0.0.1:8081, 127.0.0.1:8001, pve.local:8080 and queried ~/.hermes/state.db for model/source usage and reasoning-token shares
resource: agentmemory://observation/obs_muuvvtkl_155e8e95f1ac
tags: ["LLM API endpoint reachability", "SQLite session_model_usage query", "reasoning token share", "model usage by source", "commandrun"]
timestamp: 2026-10-05T06:43:38.226446+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The agent checked which local/pve LLM endpoints were reachable and analyzed recent model usage from the Hermes state database. Only 127.0.0.1:8001 responded successfully; 8081 and pve.local:8080 were unreachable. Usage data shows kilo-auto/efficient dominating across desktop/kanban/tui/webui, with kilo-auto/efficient also having the highest reasoning-token share at 41.4%.

## Facts
- http://127.0.0.1:8081/v1/models returned HTTP 000 (FAIL/unreachable)
- http://127.0.0.1:8001/v1/models returned HTTP 200 (reachable)
- http://pve.local:8080/v1/models returned HTTP 000 (FAIL/unreachable)
- Model/source matrix from sessions joined with session_model_usage (last 30 days, task='', api_call_count>50): desktop/kilo-auto/efficient 17 sessions, 2536 calls; desktop/stepfun/step-3.7-flash:free 6 sessions, 699 calls; desktop/kilo-auto/free 3/660; desktop/free-mix 3/261; desktop/kilo-auto/balanced 2/160; desktop/all-free-cloud 1/124; desktop/Qwen3.5-0.8B-BF16 2/118; kanban/kilo-auto/efficient 11/1151; tui/kilo-auto/efficient 4/304; tui/kilo-auto/free 3/230; webui/kilo-auto/free 1/106; webui/stepfun/step-3.7-flash:free 1/93; webui/kilo-auto/efficient 1/51
- Reasoning-token share: kilo-auto/efficient 2,763,251 reasoning / 3,909,380 output = 41.4%; kilo-auto/free 345,315/1,061,219 = 24.6%; free-mix 77,909/930,822 = 7.7%; stepfun/step-3.7-flash:free 329,953/601,948 = 35.4%; kilo-auto/frontier 311,937/488,676 = 39.0%

## Concepts
- LLM API endpoint reachability
- SQLite session_model_usage query
- reasoning token share
- model usage by source

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
