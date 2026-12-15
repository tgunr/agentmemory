---
type: CommandRun
title: Failed dry run of Hermes suspend/resume scripts
description: Attempted to execute shell scripts for mini-service lifecycle management
resource: agentmemory://observation/obs_mt5kilc7_d7d66d0302d9
tags: ["process lifecycle management", "SIGTERM propagation", "hermes gateway", "gateway management", "commandrun"]
timestamp: 2026-08-23T08:51:28.516366+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 5
confidence: 1
---
# Summary

The attempt to test the suspend and resume scripts via a dry run failed because the commands were executed within the gateway process. The system prevents self-management to avoid the gateway killing its own control processes. Management tasks must be run from a separate shell using `hermes gateway restart`.

## Facts
- Command attempted to chmod and dry-run ~/.hermes/scripts/suspend-mini.sh and resume-mini.sh
- Execution failed with exit code 1
- Error message indicates a safety mechanism prevents gateway management from within the gateway process itself
- The gateway sends SIGTERM to child processes, which would kill the management command

## Concepts
- process lifecycle management
- SIGTERM propagation
- hermes gateway
- gateway management

## Files
- `~/.hermes/scripts/suspend-mini.sh`
- `~/.hermes/scripts/resume-mini.sh`

_Importance: 5 · Confidence: 1_
