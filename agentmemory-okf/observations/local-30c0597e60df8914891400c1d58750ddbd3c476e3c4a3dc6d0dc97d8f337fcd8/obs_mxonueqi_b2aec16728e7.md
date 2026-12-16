---
type: Error
title: Terminal command blocked by security policy
description: Recursive delete attempt failed due to safety restrictions
resource: agentmemory://observation/obs_mxonueqi_b2aec16728e7
tags: ["command security policy", "recursive delete", "single-query mode", "error"]
timestamp: 2026-12-15T12:11:05.370373+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

An attempt to clean up specific files in the audit directory using 'rm -rf' was intercepted by the safety engine. The agent must find a safer way to manage files or modify the configuration to allow dangerous commands in single-query mode.

## Facts
- The command attempted to copy a workspace directory and then perform a recursive removal (rm -rf) of specific files within an 'audit' directory.
- Execution was blocked because the command was flagged as dangerous (recursive delete) during a single-query run without explicit user approval.
- The system requires 'approvals.single_query_mode: approve' in config.yaml to allow such commands in this mode.

## Concepts
- command security policy
- recursive delete
- single-query mode

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de`
- `/Users/davec/.hermes/kanban/workspaces/t_db00fc3f/audit`

_Importance: 5 · Confidence: 1_
