---
type: CommandRun
title: Listed agentmemory hook files locally and on pve
description: Local and remote hook directory inventory via SSH
resource: agentmemory://observation/obs_mu704h2l_ca3c7968fe3b
tags: ["agentmemory hooks", "shell scripts", "SSH filesystem inspection", "OKF bridge", "wrapper script", "file permissions", "commandrun"]
timestamp: 2026-09-18T13:35:52.169983+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

The agent inspected the local agentmemory hook directory and the corresponding remote directory on pve.local using a BatchMode SSH command. Both locations contain the same ten hook and bridge files by name and size, with only permission differences. This provides a baseline for later comparisons or edits.

## Facts
- Local directory /Volumes/AI/agentmemory-hooks/ contains 10 hook/bridge files totaling 945 lines.
- Local files include #agentmemory-wrapper.sh#, agentmemory-standalone.sh, agentmemory-stop.sh, agentmemory-wrapper.sh, agentmemory-wrapper.sh.bak, cleanup-stale-sessions.sh, mirror-okf.sh, okf-bridge.py, session-end.sh, and session-start.sh.
- Remote /beta/ai/agentmemory-hooks/ on pve.local has the same filenames and sizes; mirror-okf.sh is world-readable and okf-bridge.py is owner-only, while the other files are executable.
- The SSH command used BatchMode=yes and returned exit code 0.

## Concepts
- agentmemory hooks
- shell scripts
- SSH filesystem inspection
- OKF bridge
- wrapper script
- file permissions

## Files
- `/Volumes/AI/agentmemory-hooks/`
- `/Volumes/AI/agentmemory-hooks/#agentmemory-wrapper.sh#`
- `/Volumes/AI/agentmemory-hooks/agentmemory-standalone.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-stop.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh.bak`
- `/Volumes/AI/agentmemory-hooks/cleanup-stale-sessions.sh`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `/Volumes/AI/agentmemory-hooks/session-end.sh`
- `/Volumes/AI/agentmemory-hooks/session-start.sh`

_Importance: 3 · Confidence: 1_
