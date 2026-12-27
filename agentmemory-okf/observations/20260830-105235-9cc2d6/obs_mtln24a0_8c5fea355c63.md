---
type: CommandRun
title: Set Hermes model provider and default to Kilocode
description: Configured ~/.hermes/config.yaml model to kilocode provider with kilo-auto/frontier default
resource: agentmemory://observation/obs_mtln24a0_8c5fea355c63
tags: ["Hermes config", "Kilocode provider", "cron job provider snapshot", "model provider switch", "commandrun"]
timestamp: 2026-09-03T14:46:57.574443+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Hermes CLI was used to switch the global model provider to Kilocode and the default model to kilo-auto/frontier, then verified by reading config.yaml. The config write succeeded, but three enabled unpinned cron jobs carry stale provider/model snapshots that will fail closed on their next run, requiring inspection and pinning.

## Facts
- Set model.provider = kilocode in /Users/davec/.hermes/config.yaml
- Set model.default = kilo-auto/frontier in /Users/davec/.hermes/config.yaml
- Verified model config: provider kilocode, default kilo-auto/frontier, base_url https://api.kilo.ai/api/gateway, context_length 131072, ollama_num_ctx 65536, api_key not-needed
- Warning: 3 enabled unpinned cron jobs have stored provider_snapshot/model_snapshot values differing from new global provider/model
- Those 3 cron jobs will fail closed on next run unless pinned via hermes cron edit <job_id> --provider <provider> --model <model>

## Concepts
- Hermes config
- Kilocode provider
- cron job provider snapshot
- model provider switch

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
