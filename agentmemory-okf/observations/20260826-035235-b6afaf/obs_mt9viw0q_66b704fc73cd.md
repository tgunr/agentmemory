---
type: file_edit
title: Change turboquant8 API port from 8008 to 8000
description: Updated Hermes profile develop config.yaml
resource: agentmemory://observation/obs_mt9viw0q_66b704fc73cd
tags: ["YAML configuration editing", "local LLM API endpoint", "Hermes profile configuration", "file_edit"]
timestamp: 2026-08-26T09:10:42.838991+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The turboquant8 local model provider endpoint in the Hermes develop profile was updated to use port 8000 instead of 8008, redirecting API calls to the correct local MLX server instance. The edit was a single-line YAML value replacement within the turboquant8 provider block.

## Facts
- Changed api URL for turboquant8 provider from http://127.0.0.1:8008/v1 to http://127.0.0.1:8000/v1
- File modified: /Users/davec/.hermes/profiles/develop/config.yaml
- Patch succeeded with lint status ok
- Warning issued: file was previously read with partial/paginated view, full re-read recommended before overwriting

## Concepts
- YAML configuration editing
- local LLM API endpoint
- Hermes profile configuration

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
