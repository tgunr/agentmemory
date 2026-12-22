---
type: CommandRun
title: Inspected API server run admission and error handling code
description: Terminal command in hermes-agent gateway platforms directory
resource: agentmemory://observation/obs_mxuanlgz_bf51eabb307b
tags: ["API server run admission", "OpenAI-compatible API", "Session authority FIFO", "Idempotency keys", "JSON error responses", "commandrun"]
timestamp: 2026-12-19T10:48:29.555180+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

The agent inspected API server source code to understand run admission and error handling in the Hermes agent gateway. The code reveals OpenAI-compatible /v1/runs endpoint logic including user message extraction, authority-based admission with idempotency, and standardized JSON error responses via `_openai_error` and `_json_error`.

## Facts
- Ran `sed -n '755,800p' api_server_runs.py` and grep for `_openai_error\|def _json_error` in `api_server.py`
- Output shows `_run_user_message(raw_input, _openai_error)` handling POST /v1/runs input extraction with 400 errors for missing input
- Output shows `_admit_run_to_authority` async function admitting /v1/runs turns to session authority FIFO with idempotency scope and key handling
- `_openai_error` defined at line 709 in api_server.py; `_json_error` wrapper at lines 719-720; `store_error_response(_openai_error, exc)` at line 2981
- Command completed successfully: exit_code 0, duration 140ms, no error

## Concepts
- API server run admission
- OpenAI-compatible API
- Session authority FIFO
- Idempotency keys
- JSON error responses

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_
