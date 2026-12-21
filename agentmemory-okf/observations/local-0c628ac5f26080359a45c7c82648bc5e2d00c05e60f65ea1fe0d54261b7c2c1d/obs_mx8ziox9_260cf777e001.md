---
type: CommandRun
title: Grep found restart mechanics in gateway run.py
description: Searched ~/.hermes/hermes-agent/gateway/run.py for restart-related symbols
resource: agentmemory://observation/obs_mx8ziox9_260cf777e001
tags: ["service restart mechanism", "supervisor retry logic", "exit code 75", "via_service flag", "commandrun"]
timestamp: 2026-12-04T12:53:35.277285+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

A terminal grep searched the Hermes gateway run.py for restart-related code and found the _restart_via_service field, a request_restart call with via_service=True, and logic around exit code 75 that triggers supervisor retries instead of parking the unit. This reveals the agent's service restart and retry mechanism.

## Facts
- Command: grep -rn "via_service\|request_restart\|RESTART_TOKEN\|exit.*78\|exit.*75\|EX_CONFIG\|def request_restart" ~/.hermes/hermes-agent/gateway/run.py 2>/dev/null | head -30
- File path: /Users/davec/.hermes/hermes-agent/gateway/run.py
- Line 3335: _restart_via_service: bool = False
- Line 4751: runner.request_restart(detached=False, via_service=True)
- Line 4844: comment about exit 75 causing supervisor retry in 5s and next claim losing the same race
- Line 4883: docstring about printing refusal and exiting 75 so supervisor retries instead of parking unit
- Command exit code: 0, no error

## Concepts
- service restart mechanism
- supervisor retry logic
- exit code 75
- via_service flag

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
