---
type: CommandRun
title: Failed hermes model list command
description: Attempted to list models using hermes CLI
resource: agentmemory://observation/obs_mxms2fo8_9718abca5af7
tags: ["CLI argument error", "gateway restart", "mixed sys.modules", "hermes cli", "commandrun"]
timestamp: 2026-12-14T04:33:45.944465+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 4
confidence: 1
---
# Summary

The user attempted to list models via the hermes CLI, but the syntax was incorrect. Additionally, the CLI warning suggests the system is in a potentially inconsistent state due to a pending gateway restart following a code update.

## Facts
- The command `hermes model list` failed with an error: unrecognized arguments: list
- The hermes CLI output indicates a warning that a previous update requires a gateway restart to avoid mixed sys.modules
- Suggested fix for the warning is running `hermes update` or `hermes gateway restart`

## Concepts
- CLI argument error
- gateway restart
- mixed sys.modules
- hermes cli

_Importance: 4 · Confidence: 1_
