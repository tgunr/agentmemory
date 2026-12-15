---
type: Error
title: Terminal command timeout
description: Shell command failed due to execution timeout
resource: agentmemory://observation/obs_mxo7awyz_0e204762b90d
tags: ["command timeout", "bash printf date", "exit code 124", "error"]
timestamp: 2026-12-15T04:28:02.027113+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 2
confidence: 1
---
# Summary

A terminal command intended to print epoch and formatted timestamps timed out after 15 seconds. The execution hit the predefined timeout limit, resulting in exit code 124.

## Facts
- Command: echo EPOCH:$EPOCHSECONDS; printf 'LOCAL:%(%Y-%m-%dT%H:%M:%S%z)T\n' $EPOCHSECONDS; printf 'UTC:%(%m-%m-%dT%H:%M:%SZ)T\n' $(($EPOCHSECONDS))
- Exit code: 124
- Timeout threshold: 15 seconds
- Workdir: /tmp

## Concepts
- command timeout
- bash printf date
- exit code 124

_Importance: 2 · Confidence: 1_
