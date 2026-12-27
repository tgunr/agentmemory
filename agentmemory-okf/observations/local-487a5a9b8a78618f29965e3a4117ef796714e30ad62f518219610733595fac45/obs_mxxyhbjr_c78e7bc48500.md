---
type: CommandRun
title: SSH probe finds Hermes state.db locations on remote host
description: Remote host 10.1.2.1 (pve) has state.db in .hermes and a dated backup
resource: agentmemory://observation/obs_mxxyhbjr_c78e7bc48500
tags: ["SSH remote file discovery", "Hermes state database", "state.db", "commandrun"]
timestamp: 2026-12-22T00:18:46.071218+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A terminal command used SSH to probe remote host 10.1.2.1 for Hermes state database files. It confirmed the hostname is "pve" and located state.db in both the active /home/davec/.hermes directory and a dated backup directory, revealing where Hermes persists state on that host.

## Facts
- SSH command to root@10.1.2.1 with ConnectTimeout=8 returned hostname "pve"
- Found /home/davec/.hermes/state.db and /home/davec/.hermes.bak.20260727/state.db
- Command exit code 0, duration 12436 ms, no error

## Concepts
- SSH remote file discovery
- Hermes state database
- state.db

## Files
- `/home/davec/.hermes/state.db`
- `/home/davec/.hermes.bak.20260727/state.db`

_Importance: 4 · Confidence: 1_
