---
type: CommandRun
title: Failed kilo run command
description: Attempting to run system model via kilo
resource: agentmemory://observation/obs_mujtia1u_37f64fff212a
tags: ["CLI error", "model execution", "data format error", "kilo CLI", "commandrun"]
timestamp: 2026-09-27T12:51:39.231041+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

The attempt to execute a specific prompt using the apple-fm/system model via the kilo CLI failed. The system returned a format error, suggesting an issue with the request payload or the model input structure.

## Facts
- Command: kilo run -m apple-fm/system "Reply with exactly: FM-OK"
- Error: Invalid request: The data couldn’t be read because it isn’t in the correct format.
- The command failed due to a data format error during the model execution request.

## Concepts
- CLI error
- model execution
- data format error
- kilo CLI

_Importance: 5 · Confidence: 1_
