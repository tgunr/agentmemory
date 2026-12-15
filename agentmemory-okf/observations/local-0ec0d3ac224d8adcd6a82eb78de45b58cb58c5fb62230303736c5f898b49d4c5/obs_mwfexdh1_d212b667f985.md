---
type: CommandRun
title: Search for effort tier and output capacity logic
description: Investigating how agent effort and output limits are managed
resource: agentmemory://observation/obs_mwfexdh1_d212b667f985
tags: ["output capacity management", "effort tiering", "error signal parsing", "SIGKILL return codes", "commandrun"]
timestamp: 2026-11-13T20:11:49.232728+00:00
source: agentmemory
session_id: local-0ec0d3ac224d8adcd6a82eb78de45b58cb58c5fb62230303736c5f898b49d4c5
importance: 5
confidence: 1
---
# Summary

The user searched for patterns related to 'effort' and 'output capacity' to understand how the agent manages resource constraints and model capabilities. Found references to SIGKILL return codes and logic for parsing output capacity errors in the model metadata.

## Facts
- _OUTPUT_CAP_EXCEEDED_RETURNCODE is defined as 137 (SIGKILL) in agent/context_references.py.
- agent/model_metadata.py contains logic for _OUTPUT_CAP_SIGNALS and _PARSEABLE_OUTPUT_CAP_SIGNALS.
- Grok models are noted to have no effort dial if they aren't in the allowlist in agent/model_metadata.py.

## Concepts
- output capacity management
- effort tiering
- error signal parsing
- SIGKILL return codes

## Files
- `agent/context_references.py`
- `agent/model_metadata.py`

_Importance: 5 · Confidence: 1_
