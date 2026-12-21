---
type: CommandRun
title: Syncoid config/cron command failed due missing workdir
description: Remote Syncoid configuration deployment attempt via terminal tool
resource: agentmemory://observation/obs_mvdprkgk_e7bf3ef9fe3e
tags: ["scp", "ssh", "Syncoid", "syncoid-runner", "cron generation", "configuration deployment", "shell working directory failure", "commandrun"]
timestamp: 2026-10-18T10:59:59.442292+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A terminal command tried to deploy a local Syncoid config to a remote host and regenerate cron entries. It failed immediately because the workspace working directory was missing, so no successful deployment or cron output was observed.

## Facts
- The configured working directory /Users/davec/.herbesystems/workspace/pveroot did not exist, causing bash to report a cd error.
- The command attempted to copy /tmp/syncoid.conf-local to pve.root:/etc/syncoid/syncoid.conf.
- The command intended to run /usr/local/bin/syncoid-runner --generate-cron --force on pve.root and display the last 20 output lines.
- The terminal returned exit code 126 with only the cd error in the output, so the remote copy and cron regeneration likely did not execute.

## Concepts
- scp
- ssh
- Syncoid
- syncoid-runner
- cron generation
- configuration deployment
- shell working directory failure

## Files
- `/tmp/syncoid.conf-local`
- `/etc/syncoid/syncoid.conf`
- `/usr/local/bin/syncoid-runner`

_Importance: 3 · Confidence: 1_
