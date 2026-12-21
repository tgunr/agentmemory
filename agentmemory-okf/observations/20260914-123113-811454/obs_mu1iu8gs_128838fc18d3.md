---
type: CommandRun
title: Remote systemd status check via SSH
description: ssh pve.local checking hermes-dashboard/dashboard service status
resource: agentmemory://observation/obs_mu1iu8gs_128838fc18d3
tags: ["systemd service status", "SSH remote command execution", "hermes-dashboard", "commandrun"]
timestamp: 2026-09-14T17:33:10.096042+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

An SSH command was run against pve.local to check whether the hermes-dashboard or dashboard systemd service is active. Neither service produced visible status output, and the command succeeded with exit code 0 only because of the || true fallback. This suggests the service may not exist or is not running on the remote host.

## Facts
- Executed SSH command against pve.local to check systemd service status
- Checked hermes-dashboard service first, fell back to dashboard service
- Both status commands wrapped with 2>/dev/null and || true to suppress errors
- Command returned empty output and exit code 0 due to the true fallback

## Concepts
- systemd service status
- SSH remote command execution
- hermes-dashboard

_Importance: 3 · Confidence: 1_
