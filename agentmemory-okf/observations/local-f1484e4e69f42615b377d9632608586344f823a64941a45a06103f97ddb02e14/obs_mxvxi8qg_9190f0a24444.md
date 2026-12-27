---
type: CommandRun
title: Port listener inspection for ports 3111/3112/3113
description: Diagnosed which processes own the III-related local ports
resource: agentmemory://observation/obs_mxvxi8qg_9190f0a24444
tags: ["port inspection", "process tree", "commandrun"]
timestamp: 2026-12-20T14:15:57.111454+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

Checked which processes bind ports 3111, 3112, and 3113. The iii process (PID 15343) owns ports 3111 and 3112, and spawned a node child (PID 15880, dist/index.mjs) that owns port 3113.

## Facts
- PID 15343 (iii) listens on 127.0.0.1:3111 and 127.0.0.1:3112
- PID 15880 (node dist/index.mjs) listens on 127.0.0.1:3113 and is a child of PID 15343
- PID 24899 is the python tool runner itself, unrelated to the listeners

## Concepts
- port inspection
- process tree

_Importance: 3 · Confidence: 1_
