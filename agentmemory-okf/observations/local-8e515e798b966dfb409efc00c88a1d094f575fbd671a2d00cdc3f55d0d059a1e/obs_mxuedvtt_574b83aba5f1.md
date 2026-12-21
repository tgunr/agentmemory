---
type: CommandRun
title: Terminal command blocked due to recursive delete in single-query mode
description: Hermes turn attempting workspace copy and venv setup was flagged as dangerous
resource: agentmemory://observation/obs_mxuedvtt_574b83aba5f1
tags: ["terminal command safety blocking", "recursive delete protection", "single-query mode Hermes turn", "uv venv Python 3.14", "commandrun"]
timestamp: 2026-12-19T12:32:54.881207+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 5
confidence: 1
---
# Summary

A terminal command was blocked by the safety system because it contained a recursive delete operation (rm -rf) while running in single-query mode initiated by a Hermes turn. The command aimed to replicate an amazon-access workspace, remove cache directories, create a Python 3.14 virtual environment, and install pytest. No changes were made; the user must either find an alternative approach avoiding recursive deletes or enable single-query approvals in config.yaml.

## Facts
- Tool: terminal, task_id: bd41b94d-126a-48bc-8d50-666e103cb071
- Command blocked: recursive delete (rm -rf) flagged as dangerous
- Mode: single-query (-q) started by Hermes turn, no user present to approve
- Intended actions: copy amazon-access workspace, clean __pycache__ and .pytest_cache, create uv venv with Python 3.14, install pytest
- Resolution hint: set approvals.single_query_mode: approve in config.yaml to allow dangerous commands
- Exit code: -1, status: blocked, duration: 136ms

## Concepts
- terminal command safety blocking
- recursive delete protection
- single-query mode Hermes turn
- uv venv Python 3.14

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
