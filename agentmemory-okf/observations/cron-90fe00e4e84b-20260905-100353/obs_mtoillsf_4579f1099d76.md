---
type: CommandRun
title: Failed SSH connection to backup server
description: Network unreachable when checking disk space on rsync.net
resource: agentmemory://observation/obs_mtoillsf_4579f1099d76
tags: ["SSH", "network connectivity", "backup monitoring", "commandrun"]
timestamp: 2026-09-05T15:05:27.176709+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

A diagnostic SSH command was run to check disk space on a remote backup server (rsync.net) via an intermediate host (pve.root). The connection to rsync.net on port 22 failed because the network is unreachable, returning exit code 255.

## Facts
- Command attempted a double SSH hop: pve.root -> backup@rsync.net to run "df -h ."
- Error: connect to host rsync.net port 22: Network is unreachable
- SSH return code was 255, indicating connection failure
- Terminal wrapper exit code was 0

## Concepts
- SSH
- network connectivity
- backup monitoring

_Importance: 3 · Confidence: 1_
