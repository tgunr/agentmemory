---
type: Error
title: ModuleNotFoundError in webui log
description: Investigation of OpenAI client initialization failure
resource: agentmemory://observation/obs_mvjmblo0_e9ee13e81489
tags: ["ModuleNotFoundError", "pydantic_core", "Python virtual environment", "OpenAI client initialization", "error"]
timestamp: 2026-10-22T14:10:12.505150+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 7
confidence: 1
---
# Summary

Logs indicate that the webui is failing to initialize the OpenAI client because of a missing or broken pydantic_core installation. This suggests a corrupted virtual environment or a platform-incompatible binary for pydantic_core.

## Facts
- RuntimeError: Failed to initialize OpenAI client
- ModuleNotFoundError: No module named 'pydantic_core._pydantic_core'
- The error occurs within a virtual environment at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/e38336c73d7e4f31a9d82fae8574653e/venv
- The failure chain: openai -> pydantic -> pydantic_core -> _pydantic_core

## Concepts
- ModuleNotFoundError
- pydantic_core
- Python virtual environment
- OpenAI client initialization

## Files
- `~/.hermes/logs/webui.log`
- `/Users/davec/.hermes/hermes-agent/agent/process_bootstrap.py`

_Importance: 7 · Confidence: 1_
