---
type: CommandRun
title: Copy syncoid-runner from remote host
description: Transferring binary via scp for local use
resource: agentmemory://observation/obs_mvdpoq1b_4064baa6540c
tags: ["scp", "remote file transfer", "syncoid", "commandrun"]
timestamp: 2026-10-18T10:57:46.700770+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

The user successfully copied the 'syncoid-runner' binary from the remote 'pve.root' server to the local /tmp directory. This is likely a prerequisite for running or inspecting the runner locally.

## Facts
- Command: scp pve.root:/usr/local/bin/syncoid-runner /tmp/syncoid-runner-local
- Remote host: pve.root
- Destination: /tmp/syncoid-runner-local
- Exit code: 0 (success)

## Concepts
- scp
- remote file transfer
- syncoid

## Files
- `/tmp/syncoid-runner-local`
- `/usr/local/bin/syncoid-runner`

_Importance: 3 · Confidence: 1_
