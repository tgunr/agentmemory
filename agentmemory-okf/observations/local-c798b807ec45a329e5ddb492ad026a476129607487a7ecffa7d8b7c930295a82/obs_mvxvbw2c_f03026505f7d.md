---
type: CommandRun
title: Inspect Hermes binary sys.path configuration
description: Analyzing how Hermes manages its internal python path
resource: agentmemory://observation/obs_mvxvbw2c_f03026505f7d
tags: ["python sys.path injection", "hermes-agent", "runtime environment manipulation", "commandrun"]
timestamp: 2026-11-01T13:31:09.195050+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

The user ran a grep command on the hermes binary to understand how it modifies the Python search path. This reveals that the agent injects a specific local directory into sys.path to manage its own dependencies and environment.

## Facts
- Hermes injects its own directory into sys.path: '/Users/davec/.hermes/hermes-agent'
- The binary uses a closure-based approach to manipulate sys.path at runtime
- The command used grep on the hermes executable to extract path injection logic

## Concepts
- python sys.path injection
- hermes-agent
- runtime environment manipulation

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
