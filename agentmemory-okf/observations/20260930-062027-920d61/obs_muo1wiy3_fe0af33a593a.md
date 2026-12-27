---
type: CommandRun
title: Cron model config inspected in ~/.hermes/config.yaml
description: Ran grep to check moa default_preset and cron provider selection
resource: agentmemory://observation/obs_muo1wiy3_fe0af33a593a
tags: ["model configuration", "cron jobs", "MOA provider", "YAML config", "preset selection", "commandrun"]
timestamp: 2026-09-30T11:57:45.574824+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The user inspected ~/.hermes/config.yaml to understand how the free-mix preset is configured for MOA and where provider selection happens for cron jobs. The moa section defaults to free-mix with two free nous reference models, but the cron section shows an empty provider field, raising questions about how cron jobs select their model provider.

## Facts
- config.yaml moa section sets default_preset: free-mix at line 2
- free-mix preset references two nous models: stepfun/step-3.7-flash:free and meituan/longcat-2.0:free, both enabled
- cron section at line 845 has provider: '' (empty string)
- grep for "free-mix" matched config.yaml lines 2 and 4 only

## Concepts
- model configuration
- cron jobs
- MOA provider
- YAML config
- preset selection

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
