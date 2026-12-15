---
type: CommandRun
title: Inspect TERMINAL_CWD logic
description: Grep search in runtime_cwd.py
resource: agentmemory://observation/obs_mxnsj5bo_63d3260b6701
tags: ["working directory resolution", "environment variables", "session override", "TERMINAL_CWD", "commandrun"]
timestamp: 2026-12-14T21:34:31.860616+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user ran grep commands to understand how the agent determines its current working directory. The investigation revealed a hierarchy involving session overrides, the TERMINAL_CWD environment variable, and os.getcwd().

## Facts
- TERMINAL_CWD is the runtime carrier for the configured working directory.
- _resolve_configured_cwd prioritizes session overrides before falling back to TERMINAL_CWD.
- resolve_context_cwd uses _resolve_configured_cwd with override_is_final=True.
- process_cwd() falls back to os.getcwd() if no configured directory is found.

## Concepts
- working directory resolution
- environment variables
- session override
- TERMINAL_CWD

## Files
- `/Users/davec/.hermes/hermes-agent/agent/runtime_cwd.py`

_Importance: 5 · Confidence: 1_
