---
type: CommandRun
title: Investigate MCP environment variable interpolation
description: Searching codebase for environment variable expansion patterns
resource: agentmemory://observation/obs_mtbetbmx_fa5b18f0fd31
tags: ["environment variable interpolation", "os.path.expandvars", "configuration management", "managed overlay", "commandrun"]
timestamp: 2026-08-27T10:58:28.488670+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

The user searched the hermes-agent source code to understand how environment variables are resolved within MCP configurations. The results indicate that expansion happens in the gateway layer, specifically within the config loading process and webhook filter handling.

## Facts
- The gateway uses os.path.expandvars for path and script values in webhook_filters.py.
- gateway/run.py contains multiple references to a "canonical gateway loader" that performs ${VAR} expansion.
- gateway/config.py uses _enable_from_env to load configurations for various platforms (Telegram, Discord, Signal, etc.).
- The expansion mechanism is described as a "managed overlay + ${VAR} expansion" process.

## Concepts
- environment variable interpolation
- os.path.expandvars
- configuration management
- managed overlay

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/webhook_filters.py`
- `/Users/davec/.hermes/hermes-agent/gateway/config.py`

_Importance: 5 · Confidence: 1_
