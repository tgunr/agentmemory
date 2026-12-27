---
type: CommandRun
title: SSH Nextcloud mount point check on remote host
description: Ran findmnt via SSH to verify Nextcloud filesystem mount
resource: agentmemory://observation/obs_mw538gzz_99f008faeb61
tags: ["SSH remote command execution", "findmnt mount point inspection", "Nextcloud storage mount", "commandrun"]
timestamp: 2026-11-06T14:46:49.868722+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

Executed an SSH command against root@10.1.2.1 to list mount points containing "nextcloud". The remote host has /home/nextcloud mounted with source home/nextcloud, confirming the Nextcloud data directory is a mounted filesystem.

## Facts
- Command: ssh -o BatchMode=yes root@10.1.2.1 'findmnt -o TARGET,SOURCE | grep -i nextcloud | head -3'
- Exit code: 0, no error
- Output shows /home/nextcloud mounted from source home/nextcloud

## Concepts
- SSH remote command execution
- findmnt mount point inspection
- Nextcloud storage mount

_Importance: 3 · Confidence: 1_
