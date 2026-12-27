---
type: CommandRun
title: Agent memory health check and hook script inventory
description: Verified local agentmemory service and inspected OKF mirror hooks
resource: agentmemory://observation/obs_mu73p2om_15fa84ed5fe0
tags: ["agent memory health check", "vector database", "shell mirror/backup scripts", "commandrun"]
timestamp: 2026-09-18T15:15:52.148356+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 4
confidence: 1
---
# Summary

Ran a terminal health check against the local agentmemory service and listed relevant hook scripts. The service is responsive with a vector index of size 2049 and a viewer on port 3113. No OKF export temp files are present, but two executable mirror shell scripts exist in /Volumes/AI/agentmemory-hooks/, suggesting an active backup or synchronization workflow for agent memory data.

## Facts
- curl to http://127.0.0.1:3111/agentmemory/livez returned status ok, vector size 2049, viewerPort 3113, viewerSkipped false
- No /tmp/okf-export-* files exist
- /Volumes/AI/agentmemory-hooks/mirror-okf-remote.sh is 2691 bytes, owned by davec:staff, mode -rwx------, dated Sep 18 08:45
- /Volumes/AI/agentmemory-hooks/mirror-okf.sh is 6603 bytes, owned by davec:staff, mode -rwx------, dated Sep 18 08:49
- Command exit code was 0 with no errors

## Concepts
- agent memory health check
- vector database
- shell mirror/backup scripts

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf-remote.sh`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 4 · Confidence: 1_
