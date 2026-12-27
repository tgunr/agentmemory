---
type: FileRead
title: delete_profile function implementation in profiles.py
description: Shows deletion workflow including tombstone, multiplexer notify, and identity purge
resource: agentmemory://observation/obs_mupx9ozb_57b48c014781
tags: ["profile deletion", "tombstone pattern", "multiplexer notification", "gateway service cleanup", "fileread"]
timestamp: 2026-10-01T19:23:34.197295+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

The delete_profile function implements a careful multi-step deletion sequence: service disable, process termination, tombstoning, multiplexer notification, identity purge, and MCP transport cleanup to avoid ENOTEMPTY/rmtree failures and directory resurrection.

## Facts
- Function signature: delete_profile(name: str, yes: bool = False) -> Path at line 1728 in hermes_cli/profiles.py
- Raises ValueError when attempting to delete the "default" profile
- Checks gateway running status and wrapper script existence before deletion
- Requires typed confirmation matching profile name unless yes=True
- Disables gateway service and unregisters it before stopping processes
- Stops gateway process, profile backends, and bot desktop before directory removal
- Calls mark_named_profile_deleted (tombstone) before rmtree to prevent stale resurrects
- Notifies multiplexer and purges identity as delete-only operation
- Stops profile's MCP transports and releases cached stderr handles

## Concepts
- profile deletion
- tombstone pattern
- multiplexer notification
- gateway service cleanup

## Files
- `hermes_cli/profiles.py`

_Importance: 6 · Confidence: 1_
