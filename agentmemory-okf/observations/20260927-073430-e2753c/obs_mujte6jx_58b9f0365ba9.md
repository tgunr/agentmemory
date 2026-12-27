---
type: discovery
title: Queried models.dev for Kilo and StepFun model IDs
description: models.dev API returned available provider model identifiers
resource: agentmemory://observation/obs_mujte6jx_58b9f0365ba9
tags: ["model discovery", "Kilo auto models", "StepFun models", "models.dev API", "discovery"]
timestamp: 2026-09-27T12:48:28.072683+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

The command fetched the models.dev API and filtered Kilo-related provider entries to identify available Kilo auto and StepFun model IDs. The local kilo models list grep produced no matching output before the API results.

## Facts
- Provider ID "kilo" exposes kilo-auto/balanced, kilo-auto/efficient, kilo-auto/free, kilo-auto/frontier, and kilo-auto/small.
- Provider ID "kilo" exposes StepFun models stepfun/step-3.7-flash:free, stepfun/step-3.5-flash, and stepfun/step-3.7-flash.
- The curl command to models.dev required approval because its .dev TLD triggered a lookalike-TLD security scan; it was approved.

## Concepts
- model discovery
- Kilo auto models
- StepFun models
- models.dev API

## Files
- `/tmp/modelsdev.json`

_Importance: 4 · Confidence: 1_
