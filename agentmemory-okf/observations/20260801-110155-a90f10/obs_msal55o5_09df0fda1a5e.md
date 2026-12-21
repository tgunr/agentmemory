---
type: CommandRun
title: llamacpp provider not found in Hermes CLI config
description: Diagnostic Python check in /Volumes/AI/hermes-agent venv
resource: agentmemory://observation/obs_msal55o5_09df0fda1a5e
tags: ["provider resolution", "Hermes CLI config", "llamacpp provider", "commandrun"]
timestamp: 2026-08-01T16:28:09.674815+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The agent ran a diagnostic Python snippet inside the Hermes CLI virtual environment to check whether the llamacpp provider is configured. Both the raw config lookup and resolve_user_provider returned None, meaning llamacpp is not currently registered or present in the providers configuration. This matters because any code path depending on that provider will fail to resolve it.

## Facts
- Working directory: /Volumes/AI/hermes-agent
- Python command loaded config via hermes_cli.config.load_config() and inspected cfg['providers']['llamacpp']
- Provider entry for 'llamacpp' is None (key absent or null in config)
- resolve_user_provider('llamacpp', prov) returned None
- Exit code 0, no error output

## Concepts
- provider resolution
- Hermes CLI config
- llamacpp provider

## Files
- `/Volumes/AI/hermes-agent/hermes_cli/config.py`
- `/Volumes/AI/hermes-agent/hermes_cli/providers.py`

_Importance: 4 · Confidence: 1_
