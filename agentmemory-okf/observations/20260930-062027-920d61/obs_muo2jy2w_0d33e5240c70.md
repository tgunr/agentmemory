---
type: CommandRun
title: Configured Hermes MOA reference models via config set
description: Set moa.reference_models to three free models; verified via hermes moa list
resource: agentmemory://observation/obs_muo2jy2w_0d33e5240c70
tags: ["Hermes MOA configuration", "hermes config set", "free-mix profile", "commandrun"]
timestamp: 2026-09-30T12:15:58.263781+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The user configured Hermes MOA to use three free reference models from nous and kilocode providers via hermes config set. Despite an unrecognized key warning, the config was written to /Users/davec/.hermes/config.yaml. Verification with hermes moa list confirmed free-mix is active with the three reference models and kilocode:kilo-auto/free as the aggregator model.

## Facts
- Command: hermes config set moa.reference_models '[{"provider": "nous", "model": "stepfun/step-3.7-flash:free", "enabled": true}, {"provider": "nous", "model": "meituan/longcat-2.5-preview:free", "enabled": true}, {"provider": "kilocode", "model": "kilo-auto/free", "enabled": true}]'
- Config saved to /Users/davec/.hermes/config.yaml
- Warning: 'moa.reference_models' is not a recognized config key; saved anyway, Hermes may not read it
- free-mix profile active with reference models: nous:stepfun/step-3.7-flash:free, nous:meituan/longcat-2.5-preview:free, kilocode:kilo-auto/free
- Aggregator: kilocode:kilo-auto/free (acting model, runs every step)
- Exit code: 0

## Concepts
- Hermes MOA configuration
- hermes config set
- free-mix profile

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
