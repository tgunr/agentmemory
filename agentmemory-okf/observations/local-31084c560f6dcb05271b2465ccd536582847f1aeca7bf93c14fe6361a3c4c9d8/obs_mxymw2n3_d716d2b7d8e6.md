---
type: Error
title: Terminal command blocked as dangerous in single-query mode
description: Hermes turn without user approval triggered safety block on delete operation
resource: agentmemory://observation/obs_mxymw2n3_d716d2b7d8e6
tags: ["terminal command blocking", "dangerous command detection", "single-query mode", "Hermes turn", "config.yaml approvals", "ytdlp_playlist.log diagnostics", "error"]
timestamp: 2026-12-22T11:42:05.151178+00:00
source: agentmemory
session_id: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
importance: 5
confidence: 1
---
# Summary

A terminal command was blocked by the safety system because it contained a delete operation targeting a path under /Volumes/alpha/media/newmusic/. The command executed in single-query mode initiated by a Hermes turn without a user present to provide approval, so the dangerous operation was rejected. The error instructs the user to either use an alternative approach that avoids the delete command or enable single-query approvals in config.yaml.

## Facts
- Command attempted: rm -f /Volumes/alpha/media/newmusic/.write-test plus diagnostic greps on /tmp/ytdlp_playlist.log
- Block reason: delete in root path flagged as dangerous; single-query (-q) run started by Hermes turn, no user present to approve
- Suggested remediation: set approvals.single_query_mode: approve in config.yaml or avoid dangerous commands
- Duration: 441ms, exit_code: -1, status: blocked
- Task ID: d6c144f5-544c-42e4-85af-cc00ab83a9f0; Tool call ID: call_b48ff1f0275667e74fa89a90

## Concepts
- terminal command blocking
- dangerous command detection
- single-query mode
- Hermes turn
- config.yaml approvals
- ytdlp_playlist.log diagnostics

## Files
- `/Volumes/alpha/media/newmusic/.write-test`
- `/tmp/ytdlp_playlist.log`
- `config.yaml`

_Importance: 5 · Confidence: 1_
