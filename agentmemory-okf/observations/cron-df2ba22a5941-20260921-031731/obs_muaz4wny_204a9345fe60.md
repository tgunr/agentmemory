---
type: CommandRun
title: SSH host port 22 connectivity check failed
description: Terminal backend degraded while testing 192.168.88.7:22
resource: agentmemory://observation/obs_muaz4wny_204a9345fe60
tags: ["SSH connectivity", "port 22 reachability", "terminal backend degradation", "commandrun"]
timestamp: 2026-09-21T08:19:17.465179+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260921_031731
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to test SSH reachability to 192.168.88.7 on port 22. The connection timed out and the terminal backend was reported degraded, so the host or sshd service needs verification before retrying.

## Facts
- Command performed a TCP reachability test with nc against 192.168.88.7 on port 22.
- Tool returned empty output and exit code -1 with status degraded.
- Reason reported: SSH connection to davec@192.168.88.7 timed out.
- Retry hint: verify 192.168.88.7 is up and reachable on port 22 and that sshd is running, then retry.

## Concepts
- SSH connectivity
- port 22 reachability
- terminal backend degradation

_Importance: 3 · Confidence: 1_
