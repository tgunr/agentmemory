---
type: CommandRun
title: Inspected Hermes MOA config and cron usage of free-mix preset
description: Ran in ~/.hermes; queried config.yaml MOA block, cron references, and Nous API reachability
resource: agentmemory://observation/obs_muo1zecz_40c7a218fa6f
tags: ["MOA configuration (mixture of agents)", "free-mix preset", "Nous inference API", "cron jobs provider=moa", "commandrun"]
timestamp: 2026-09-30T11:59:59.598196+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes MOA configuration to confirm which free models and aggregator are active, verified cron jobs explicitly route through provider=moa with preset free-mix, and confirmed the Nous inference API is reachable (HTTP 200). This establishes the current free-model routing setup used by scheduled jobs.

## Facts
- MOA default_preset: free-mix; active_preset: None
- degraded_reference_policy: loud; fanout: user_turn
- aggregator: kilocode/kilo-auto/free
- reference_models: nous/stepfun/step-3.7-flash:free, nous/meituan/longcat-2.0:free, kilocode/kilo-auto/free
- presets: free-mix, all-free-cloud, default
- free-mix preset references and aggregator match top-level MOA block
- cron/usage_audit.jsonl and cron/jobs.json use provider: moa / model: free-mix
- Nous inference API /v1/models reachable via API key: HTTP 200

## Concepts
- MOA configuration (mixture of agents)
- free-mix preset
- Nous inference API
- cron jobs provider=moa

## Files
- `~/.hermes/config.yaml`
- `cron/usage_audit.jsonl`
- `cron/jobs.json`

_Importance: 5 · Confidence: 1_
