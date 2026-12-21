---
type: CommandRun
title: Add model block to Hermes YAML config
description: post_tool_call terminal hook modifying ~/.hermes/profiles/default/config.yaml copy
resource: agentmemory://observation/obs_mta7673b_eb40046c1c4c
tags: ["YAML configuration editing", "ruamel.yaml", "config injection", "secret exposure", "commandrun"]
timestamp: 2026-08-26T14:36:46.052106+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A terminal command used Python with ruamel.yaml to inject a model configuration block into a copy of the Hermes default config YAML. The operation succeeded and was verified by re-parsing the YAML; the diff showed the new model block plus incidental formatting changes to existing entries. A secret value was inadvertently revealed in the diff output and should be treated as leaked/redacted.

## Facts
- Copied ~/.hermes/profiles/default/config.yaml to /tmp/test-tq-config.yaml
- Used /Users/davec/.hermes/hermes-agent/.venv/bin/python with ruamel.yaml (preserve_quotes=True) to inject a model block
- Model block: default=/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider=turboquant, base_url=http://127.0.0.1:8000/v1, context_length=131072
- Verification re-parse succeeded; tq14 still present in quick_commands
- Diff confirmed model block appended plus incidental YAML formatting changes (line wrapping, list indentation)
- AGENTMEMORY_SECRET value was exposed in diff output (redacted here per policy)

## Concepts
- YAML configuration editing
- ruamel.yaml
- config injection
- secret exposure

## Files
- `~/.hermes/profiles/default/config.yaml`
- `/tmp/test-tq-config.yaml`

_Importance: 5 · Confidence: 1_
