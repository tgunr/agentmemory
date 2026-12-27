---
type: CommandRun
title: Case-insensitive cd test on macOS epoxy project directory
description: Terminal command verifying lowercase and uppercase directory access
resource: agentmemory://observation/obs_mtd9lzbq_db31da6d0cb5
tags: ["macOS case-insensitive filesystem", "directory navigation", "commandrun"]
timestamp: 2026-08-28T18:08:20.244438+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to test case-insensitive directory navigation on the epoxy project path under /Volumes/projects. Both lowercase 'epoxy' and uppercase 'Epoxy' cd commands succeeded, confirming the macOS volume is case-preserving but case-insensitive. Session environment variables HERMES_SESSION_ID and HERMES_SESSION_KEY are set to 20260828_130314_2620de, while HERMES_PROFILE is unset.

## Facts
- cd /Volumes/projects/epoxy succeeded -> /Volumes/projects/epoxy
- cd /Volumes/projects/Epoxy succeeded -> /Volumes/projects/Epoxy
- HERMES_SESSION_ID=20260828_130314_2620de
- HERMES_SESSION_KEY=20260828_130314_2620de
- HERMES_PROFILE is empty
- Exit code 0, no error

## Concepts
- macOS case-insensitive filesystem
- directory navigation

## Files
- `/Volumes/projects/epoxy`

_Importance: 3 · Confidence: 1_
