---
type: Error
title: Memory Save Failure
description: mcp__agentmemory__memory_save timed out
resource: agentmemory://observation/obs_mt8z9ig4_e5d085a29b22
tags: ["hermes cron drift_skip", "inference config drift", "unpinned inference configuration", "runtime error", "MCP timeout", "error"]
timestamp: 2026-08-25T18:07:37.635127+00:00
source: agentmemory
session_id: 20260825_122540_dae1d0
importance: 5
confidence: 0.9
---
# Summary

An attempt was made to document a critical bug where Hermes cron jobs fail with a RuntimeError due to unpinned inference configurations. The memory save operation failed because the agentmemory MCP tool timed out and its subprocess exited.

## Facts
- The attempt to save a bug report regarding Hermes cron job failures failed due to a TimeoutError.
- The MCP stdio subprocess for 'agentmemory' exited unexpectedly.

## Concepts
- hermes cron drift_skip
- inference config drift
- unpinned inference configuration
- runtime error
- MCP timeout

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 0.9_
