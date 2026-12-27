---
type: CommandRun
title: Poll syncoid-runner.service on pve.root via SSH, timed out at 300s
description: Remote wait loop for a systemd service ended with exit 124 before printing results
resource: agentmemory://observation/obs_mvcymqw6_9a0772ea8fe9
tags: ["systemd service state polling", "SSH remote command execution", "syncoid-runner.service", "syncoid replication / dpool log", "tool timeout exit code 124", "commandrun"]
timestamp: 2026-10-17T22:20:24.865842+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 2
confidence: 1
---
# Summary

A remote SSH command waited on the syncoid-runner.service systemd unit for up to 300 seconds before reporting its state and the size of the syncoid dpool log. The command was cut off by the tool timeout and produced no diagnostic output, so the service's final state remains unknown from this run. Next steps would be raising the timeout (foreground max 600s) or running it in the background with notify_on_complete.

## Facts
- Command runs over SSH as root on host pve.root (workdir /Users/davec/.hermes/profiles/systems/workspace/pveroot).
- Polls `systemctl show syncoid-runner.service -p ActiveState --value` up to 30 times, sleeping 10s while the state is active or activating, then breaks otherwise.
- Intended output: final ActiveState, Result, ExecMainStatus, and size of /var/log/syncoid/dpool.log.
- Tool execution timed out after 300s (exit code 124); no service status or log output was returned.
- The loop's maximum wait (30 x 10s = 300s) coincides with the tool timeout, so the service likely stayed active/activating the entire time or the output never flushed before the cap.

## Concepts
- systemd service state polling
- SSH remote command execution
- syncoid-runner.service
- syncoid replication / dpool log
- tool timeout exit code 124

## Files
- `/var/log/syncoid/dpool.log`

_Importance: 2 · Confidence: 1_
