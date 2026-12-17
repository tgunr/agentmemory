---
type: FileRead
title: Read syncoid-runner-local source code
description: Inspecting snapshot cleanup logic
resource: agentmemory://observation/obs_mvdpotvs_8d2407dce2d6
tags: ["snapshot retention", "snapshot cleanup", "cron generation", "data synchronization", "fileread"]
timestamp: 2026-10-18T10:57:51.685252+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The user read a segment of the syncoid-runner-local script to understand how snapshot retention and cleanup are handled. This section covers the conditional logic for local and remote snapshot purging and the hook for cron job generation.

## Facts
- The script includes logic for cleaning up both local and remote snapshots based on retention policies.
- Local cleanup uses parse_retention and cleanup_snapshots on ds['source'].
- Remote cleanup uses parse_retention and cleanup_snapshots on ds['destination'] if a colon is present.
- There is a TODO for implementing orphaned file cleanup.
- A cron generation mode exists that forces QUIET_MODE to False.

## Concepts
- snapshot retention
- snapshot cleanup
- cron generation
- data synchronization

## Files
- `/tmp/syncoid-runner-local`

_Importance: 4 · Confidence: 1_
