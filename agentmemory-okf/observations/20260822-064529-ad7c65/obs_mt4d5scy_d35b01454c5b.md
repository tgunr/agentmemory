---
type: CommandRun
title: Attempt to fetch Hermes configuration via curl
description: Testing local Hermes endpoint for profile and quick commands
resource: agentmemory://observation/obs_mt4d5scy_d35b01454c5b
tags: ["JSON decoding error", "REST API configuration", "Hermes config", "piping to interpreter security risk", "commandrun"]
timestamp: 2026-08-22T12:37:47.599039+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

The user attempted to inspect the Hermes configuration profile and quick commands by querying a local endpoint. The attempt failed because the received payload was not valid JSON, likely due to an empty response from the server.

## Facts
- The command attempted to pipe JSON from http://127.0.0.1:60999/hermes/config into a python3 processor.
- The command failed with a JSONDecodeError: Expecting value: line 1 column 1 (char 0).
- The error indicates the endpoint returned an empty response or non-JSON content.
- Security scan flagged the command for piping curl directly to an interpreter.

## Concepts
- JSON decoding error
- REST API configuration
- Hermes config
- piping to interpreter security risk

## Files
- `http://127.0.0.1:60999/hermes/config`

_Importance: 3 · Confidence: 1_
