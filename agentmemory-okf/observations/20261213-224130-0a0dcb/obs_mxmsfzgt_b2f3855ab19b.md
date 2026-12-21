---
type: CommandRun
title: gzip benchmark on 23M log and agentmemory dir sizes
description: Measured gzip -1 throughput and disk usage of agentmemory backups/images
resource: agentmemory://observation/obs_mxmsfzgt_b2f3855ab19b
tags: ["gzip compression benchmark", "disk usage measurement", "log compression", "smart approval", "commandrun"]
timestamp: 2026-12-14T04:44:18.125735+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 3
confidence: 1
---
# Summary

Ran a quick gzip -1 benchmark on a 23M agentmemory log, which compressed to 841K in 0.03s real time, demonstrating that level-1 gzip is essentially free for this workload. Also measured agentmemory storage directories: backups at 44K and images at 648K. This informs decisions about compressing logs/backups with negligible CPU cost.

## Facts
- gzip -1 on /tmp/agentmemory.stdout.log (23M) produced an 841K archive
- Timing: real 0.03s, user 0.02s, sys 0.00s — compression is very cheap at level 1
- ~/.agentmemory/backups is 44K; ~/.agentmemory/images is 648K
- Exit code 0; command flagged as delete in root path but auto-approved by smart approval
- Test archive and stderr files were removed after the run

## Concepts
- gzip compression benchmark
- disk usage measurement
- log compression
- smart approval

## Files
- `/tmp/agentmemory.stdout.log`
- `/Users/davec/.agentmemory/backups`
- `/Users/davec/.agentmemory/images`

_Importance: 3 · Confidence: 1_
