---
type: file_write
title: Diagnostic SSH port forwarding script written
description: Created /tmp/diag-fwd.sh to reproduce app gateway dial behavior
resource: agentmemory://observation/obs_mtdasmpo_24dcb4736680
tags: ["SSH port forwarding", "SSH ControlMaster / ControlPersist", "bash diagnostic script", "aplicación gateway dial", "file_write"]
timestamp: 2026-08-28T18:41:30.104865+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A bash diagnostic script was written to reproduce the exact SSH local port forwarding (-L 127.0.0.1:LP:127.0.0.1:RP) used by the real app gateway connection. It establishes master connections with control sockets to two internal hosts to isolate forwarding behavior, capturing exit codes and socket existence for troubleshooting.

## Facts
- Wrote 1110 bytes to /tmp/diag-fwd.sh (resolved: /private/tmp/diag-fwd.sh)
- Script tests SSH -L forwarding to 192.168.88.128 (pro) and 10.1.2.1 (pve) using ControlMaster/ControlPersist
- Uses local port 41239 forwarded to remote port 18789 via user davec
- ExitOnForwardFailure=yes, BatchMode=yes, ConnectTimeout=10, StrictHostKeyChecking=accept-new
- File verified after write; linting skipped for .sh files

## Concepts
- SSH port forwarding
- SSH ControlMaster / ControlPersist
- bash diagnostic script
- aplicación gateway dial

## Files
- `/tmp/diag-fwd.sh`

_Importance: 5 · Confidence: 1_
