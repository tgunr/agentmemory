---
type: CommandRun
title: Inspect agent memory log file sizes
description: Checking disk usage of stdout and stderr logs
resource: agentmemory://observation/obs_mxalfiz2_1af52869d39c
tags: ["log file rotation", "disk space management", "logging verbosity", "commandrun"]
timestamp: 2026-12-05T15:54:45.326634+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 6
confidence: 0.9
---
# Summary

The user ran a directory listing to check the sizes of agent memory logs. The stdout log has grown excessively large to 145GB, indicating a potential logging loop or massive data output issue.

## Facts
- /tmp/agentmemory.stdout.log is 145GB
- /tmp/agentmemory.stderr.log is 178KB

## Concepts
- log file rotation
- disk space management
- logging verbosity

## Files
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`

_Importance: 6 · Confidence: 0.9_
