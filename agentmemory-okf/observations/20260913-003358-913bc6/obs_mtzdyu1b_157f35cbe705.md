---
type: CommandRun
title: Disabled cron jobs using kilo-auto frontier/efficient models
description: Post-tool hook via execute_code
resource: agentmemory://observation/obs_mtzdyu1b_157f35cbe705
tags: ["cron job management", "model family token-cost control", "kilo-auto/frontier", "kilo-auto/efficient", "jobs.json configuration", "commandrun"]
timestamp: 2026-09-13T05:41:14.250153+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 6
confidence: 1
---
# Summary

A Python script filtered cron jobs by model family (frontier/balanced/efficient) in ~/.hermes/cron/jobs.json, disabled 2 enabled jobs matching those models, left 1 already-disabled job untouched, and persisted changes with a timestamped backup. This is a token-cost control action disabling kilo-auto model variants.

## Facts
- Script read ~/.hermes/cron/jobs.json and found 4 jobs matching model family 'frontier', 'balanced', or 'efficient'
- 2 jobs newly disabled: a9b330e497a5 'Morning briefing' (kilo-auto/frontier) and d83aeb5238b5 'Workday start reminder' (kilo-auto/frontier)
- 1 job already disabled (not re-disabled): 4146a8cc1cca 'Important-mail monitor' (kilo-auto/frontier)
- 1 job matched via snapshot only: 5e2a5b13364c 'Delete old HF cache backup' (snapshot=kilo-auto/efficient)
- Disabled jobs set enabled=False, state='disabled', paused_at timestamp, and paused_reason='Disabled by user: model family disabled (frontier/balanced/efficient token-cost control)'
- Backup created at jobs.json.bak-disable-kilo-models; modified file saved as 18132 bytes at /Users/davec/.hermes/cron/jobs.json

## Concepts
- cron job management
- model family token-cost control
- kilo-auto/frontier
- kilo-auto/efficient
- jobs.json configuration

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`

_Importance: 6 · Confidence: 1_
