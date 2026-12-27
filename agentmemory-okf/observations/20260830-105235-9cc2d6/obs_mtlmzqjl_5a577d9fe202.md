---
type: CommandRun
title: Grep model provider config references in auth.py
description: Ran grep for model.provider/model.default/"model" in ~/.hermes/hermes-agent/hermes_cli/auth.py
resource: agentmemory://observation/obs_mtlmzqjl_5a577d9fe202
tags: ["model provider config", "config.yaml model.provider", "session-scoped model", "commandrun"]
timestamp: 2026-09-03T14:45:06.462871+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Inspected auth.py to verify whether the model picker reads config.model.provider and config.model.default. The grep confirms relevant logic exists around config.yaml model.provider handling and model config retrieval, supporting session-scoped model application.

## Facts
- Command exited with code 0 and found matches at lines 576, 836, 848, 860, 944, 2465, 2484, 2488
- Line 2488: model_cfg = cfg.get("model")
- Line 2484 comment: "Check config.yaml model.provider and other explicit provider slots"
- Line 2465: "model.provider in config.yaml matches"
- Context indicates model is session-scoped and applied via quick_commands, not a user slash command

## Concepts
- model provider config
- config.yaml model.provider
- session-scoped model

## Files
- `~/.hermes/hermes-agent/hermes_cli/auth.py`

_Importance: 4 · Confidence: 1_
