---
type: Error
title: Terminal command timed out
description: himalaya envelope list execution failed
resource: agentmemory://observation/obs_mxo77bhd_ab9cbaff3fee
tags: ["CLI timeout", "himalaya", "Gmail API", "error"]
timestamp: 2026-12-15T04:25:14.209092+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The attempt to list Gmail envelopes using the himalaya CLI timed out after the configured 90-second limit. The command reached its maximum duration without returning data.

## Facts
- Command: himalaya envelope list --account gmail --json --page-size 5
- Exit code: 124 (Timeout)
- Timeout duration: 90s
- Workdir: /tmp

## Concepts
- CLI timeout
- himalaya
- Gmail API

_Importance: 3 · Confidence: 1_
