---
type: FileRead
title: Read mirror-okf.sh snippet
description: Examining the export and remote build logic in the mirroring script
resource: agentmemory://observation/obs_mutjmsv4_0d541e8aaa2c
tags: ["SSH streaming", "gzip compression", "remote shell execution", "Proxmox VE", "mirror-okf.sh", "fileread"]
timestamp: 2026-10-04T08:12:55.835659+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 4
confidence: 1
---
# Summary

The user read the tail end of the mirroring script to understand how data is transferred and processed on the remote Proxmox node. This reveals a streaming compression pattern to minimize network overhead for large JSON files.

## Facts
- The script compresses a JSON export using gzip -1c and streams it via SSH to a remote Proxmox VE ($PVE) host.
- The remote host reconstructs the JSON at /tmp/okf-export-merged-$$.json.
- The script then executes a remote hook 'mirror-okf-remote.sh' to build the bundle on the remote host.
- Error handling distinguishes between BRIDGE_FAILED during transfer vs. during remote build.

## Concepts
- SSH streaming
- gzip compression
- remote shell execution
- Proxmox VE
- mirror-okf.sh

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 4 · Confidence: 1_
