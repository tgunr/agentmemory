---
type: Error
title: Test of ruamel model-block write failed (TypeError on str)
description: Temporary-copy test of set_hermes_model logic in tq_switch.sh
resource: agentmemory://observation/obs_mta74foy_9b1a2b25ec16
tags: ["ruamel.yaml", "YAML config migration", "Hermes model config", "error"]
timestamp: 2026-08-26T14:35:23.887360+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A trial run of the YAML model-block injection logic failed before writing, indicating the existing config's model field is stored as a string rather than a mapping. The approach must be adjusted to replace the scalar model value with a CommentedMap instead of mutating it in place.

## Facts
- bash -n syntax check on /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh passed (SYNTAX OK)
- Python ruamel.yaml test raised TypeError: 'str' object does not support item assignment at d["model"] = m
- Second verification load returned None, so no model block was written to /tmp/test-tq-config.yaml
- Config path under test: ~/.hermes/profiles/default/config.yaml copied to /tmp/test-tq-config.yaml

## Concepts
- ruamel.yaml
- YAML config migration
- Hermes model config

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/tmp/test-tq-config.yaml`

_Importance: 5 · Confidence: 1_
