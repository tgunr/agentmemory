---
type: Error
title: skill_manage write_file failed: parameter named content instead of file_content
description: Tool call attempted to document live model switch mechanism
resource: agentmemory://observation/obs_mta7r2eq_e2f787e3c49b
tags: ["file write API parameter naming", "TurboQuant model switching", "Hermes config.yaml editing", "model_edit.py surgical YAML editing", "error"]
timestamp: 2026-08-26T14:52:59.757978+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

A skill_manage write_file call failed because the parameter was named "content" instead of the required "file_content". The payload documented a verified live model-switch mechanism linking TurboQuant serve on :8000 with Hermes's global config.yaml via model_edit.py and a gateway bounce. No file was written; the fix is to correct the parameter name and retry.

## Facts
- skill_manage action write_file was called with "content" parameter, but the tool requires "file_content"
- Returned error: "file_content is required for 'write_file'.", success: false
- Intended content documented /tq14, /tq27, /tq-stop live model switch verified 2026-08-26
- TurboQuant serve runs on :8000 and reads marker ~/.hermes/turboquant-current-model
- ai.hermes.gateway reads GLOBAL ~/.hermes/config.yaml model: block (no --profile flag)
- tq_switch.sh uses model_edit.py to surgically edit model: sub-keys while preserving other keys like ollama_num_ctx
- ruamel.yaml exists only in hermes venv, not turboquant venv; ruamel YAML().load(path) treats string as content, must use stream
- Gateway restart uses launchctl kickstart user/$(id -u)/ai.hermes.gateway; gui/ domain fails silently over SSH

## Concepts
- file write API parameter naming
- TurboQuant model switching
- Hermes config.yaml editing
- model_edit.py surgical YAML editing

## Files
- `~/.hermes/config.yaml`
- `model_edit.py`
- `~/.hermes/turboquant-current-model`

_Importance: 3 · Confidence: 1_
