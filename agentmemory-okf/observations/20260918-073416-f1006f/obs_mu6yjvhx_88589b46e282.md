---
type: FileRead
title: Read OKF Mirror implementation details
description: Reviewing the automated AgentMemory to OKF submodule mirroring process
resource: agentmemory://observation/obs_mu6yjvhx_88589b46e282
tags: ["git submodule", "OKF (Open Knowledge Format)", "automated mirroring", "cron job orchestration", "local git transport", "fileread"]
timestamp: 2026-09-18T12:51:51.472152+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 7
confidence: 1
---
# Summary

The file outlines the operational recipe for an automated mirror that synchronizes the live AgentMemory service into a version-controlled OKF (Open Knowledge Format) markdown bundle. This ensures the memory is diffable and portable via a git submodule without requiring external hosting like GitHub.

## Facts
- The system uses a local bare git repo at /Volumes/AI/agentmemory-okf.git as the origin for the mirror.
- The mirror is implemented as a git submodule within the main /Volumes/AI/agentmemory repository.
- The automation involves: exporting JSON from /agentmemory/export -> transforming via okf-bridge.py -> committing/pushing to the bare repo -> bumping the submodule pointer in the parent repo.
- Git requires `protocol.file.allow=always` for the local file transport used in this setup.
- A Hermes cron job (`agentmemory-okf-mirror`, ID `9dfd463ca7d0`) runs this nightly at 03:00.

## Concepts
- git submodule
- OKF (Open Knowledge Format)
- automated mirroring
- cron job orchestration
- local git transport

## Files
- `references/okf-mirror.md`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 7 · Confidence: 1_
