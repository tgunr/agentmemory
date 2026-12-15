---
type: Error
title: Terminal command timeout
description: himalaya envelope list command failed due to timeout
resource: agentmemory://observation/obs_mxo71m4h_35f4540ac40a
tags: ["command timeout", "CLI automation", "himalaya", "error"]
timestamp: 2026-12-15T04:20:48.065880+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The attempt to list Gmail envelopes using the himalaya CLI timed out after 140 seconds. This suggests the command requires more time or should be run in the background to complete successfully.

## Facts
- Command: himalaya envelope list --account gmail --json --page-size 10
- Exit code: 124 (Timeout)
- Execution duration: 140345ms
- Timeout threshold: 140s

## Concepts
- command timeout
- CLI automation
- himalaya

_Importance: 3 · Confidence: 1_
