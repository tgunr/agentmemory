---
type: CommandRun
title: Analyze hermes desktop logs via SSH
description: Tail and filter error logs from pro.local
resource: agentmemory://observation/obs_mvwzfk7i_93e04004ad5a
tags: ["SSH connection timeout", "SSH control socket", "log analysis", "half-open connection", "commandrun"]
timestamp: 2026-10-31T22:38:12.746857+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 4
confidence: 1
---
# Summary

The command attempted to retrieve recent errors from the hermes desktop logs via SSH. The output reveals connection failures, specifically involving control socket issues and SSH timeouts related to the host mini.local.

## Facts
- SSH connection to davec@mini.local failed due to control socket issues and timeouts.
- Logs indicate SSH operations are timing out or being cancelled when the Desktop application quits.
- Errors are occurring during GET /api/profiles requests.

## Concepts
- SSH connection timeout
- SSH control socket
- log analysis
- half-open connection

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 4 · Confidence: 1_
