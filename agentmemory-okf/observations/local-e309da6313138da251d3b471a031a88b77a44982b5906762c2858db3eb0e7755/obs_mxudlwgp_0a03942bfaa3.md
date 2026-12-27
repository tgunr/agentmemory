---
type: CommandRun
title: Inspect Hermes profile model configuration
description: Terminal command run in /home/davec/.hermes/profiles/default
resource: agentmemory://observation/obs_mxudlwgp_0a03942bfaa3
tags: ["LLM provider configuration", "model config", "kilocode", "commandrun"]
timestamp: 2026-12-19T12:11:09.337777+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

An agent inspected the Hermes default profile configuration to determine which LLM provider and model are active. The active model config points to the kilocode provider at https://api.kilo.ai/api/gateway with model kilo-auto/free and a 256k context window, while a separate builtin provider is set at line 115. This matters because it establishes the current inference endpoint and model defaults for the agent's memory system.

## Facts
- Command listed /home/davec/.hermes/profiles/default/ and grepped config.yaml for model/provider/base_url settings
- config.yaml line 115: provider: builtin
- Model section at lines 336-340: default: kilo-auto/free, provider: kilocode, base_url: https://api.kilo.ai/api/gateway, context_length: 256000
- Directory contains multiple config.yaml backups (bak-20260827, bak-naspath, bak.optimize, bak.tqfix, bak-tqrestore, bak.agentmemory-fix)
- Command exit code 0, no error, duration 397ms

## Concepts
- LLM provider configuration
- model config
- kilocode

## Files
- `/home/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
