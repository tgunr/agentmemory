---
type: CommandRun
title: Inspect Hermes Configuration
description: Reading specific ranges of ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxnsir0f_97d2e55b9f7b
tags: ["YAML configuration", "container resource limits", "guardrails", "commandrun"]
timestamp: 2026-12-14T21:34:13.311413+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The user executed sed commands to extract specific line ranges from the Hermes configuration file. This was done to inspect the container resource allocations and the tool loop guardrail settings.

## Facts
- backend is set to local
- container_memory is 5120 MB
- container_disk is 51200 MB
- tool_loop_guardrails are configured for failure thresholds (exact_failure: 5, same_tool_failure: 8)
- resume_skip_tool_only is set to true

## Concepts
- YAML configuration
- container resource limits
- guardrails

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
