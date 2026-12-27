---
type: Error
title: TypeError during Hermes config.yaml patch in bash automation script
description: bash script log showing failed config patch after model quantization
resource: agentmemory://observation/obs_mta6ifof_3b438fb4ca5e
tags: ["TypeError", "config patching", "model quantization", "Hermes config", "bash automation", "error"]
timestamp: 2026-08-26T14:18:17.437273+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A bash automation script performed model quantization (already 4-bit, 9.0GB) and attempted to patch /Users/davec/.hermes/config.yaml, but crashed with a TypeError when concatenating an int and a string at stdin line 18. Despite the patch failure, the script printed a completion message directing the user to run /tq14 then /reset.

## Facts
- Script executed /tmp/bash.sh with venv at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Disk free: 32G; HF snapshot fetched 18 files; model already 4-bit quantized at 9.0GB
- tq_switch.sh rewritten with :8080 False
- Patching /Users/davec/.hermes/config.yaml failed with TypeError: unsupported operand type(s) for +: 'int' and 'str' at stdin line 18
- Script reported DONE and instructed to run /tq14 then /reset in DEFAULT profile

## Concepts
- TypeError
- config patching
- model quantization
- Hermes config
- bash automation

## Files
- `/Users/davec/.hermes/pastes/paste_1_214028.txt`

_Importance: 5 · Confidence: 1_
