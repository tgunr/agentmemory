---
type: CommandRun
title: Probe model context length for kilo-auto/efficient
description: Testing get_model_context_length across various provider strings
resource: agentmemory://observation/obs_mvw8dzyj_c7d0a960a64a
tags: ["model context length", "provider identification", "get_model_context_length", "commandrun"]
timestamp: 2026-10-31T10:01:10.214835+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

A probe script was executed to verify how the agent retrieves context length metadata for the kilo-auto/efficient model. The results show consistent 1M token context limits across all tested provider naming conventions.

## Facts
- The model 'kilo-auto/efficient' consistently returns a context length of 1,000,000 tokens.
- The probe tested multiple provider identifiers: 'kilocode', '', 'Kilo Code', 'custom:kilocode', and 'kilo'.
- The test confirmed the behavior works both with an explicit base_url (https://api.kilo.ai/api/gateway) and without.

## Concepts
- model context length
- provider identification
- get_model_context_length

## Files
- `/tmp/probe_ctx2.py`
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 4 · Confidence: 1_
