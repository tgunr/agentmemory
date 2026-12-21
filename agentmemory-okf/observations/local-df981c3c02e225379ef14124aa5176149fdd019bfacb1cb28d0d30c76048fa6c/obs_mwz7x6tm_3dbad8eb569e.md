---
type: CommandRun
title: Check disk usage on TimeMachine server via SSH
description: SSH df -h on root@10.1.2.1 shows tmpool at 81% capacity
resource: agentmemory://observation/obs_mwz7x6tm_3dbad8eb569e
tags: ["SSH disk monitoring", "ZFS filesystem usage", "SMB quota", "TimeMachine storage", "df command", "commandrun"]
timestamp: 2026-11-27T16:51:06.826625+00:00
source: agentmemory
session_id: local-df981c3c02e225379ef14124aa5176149fdd019bfacb1cb28d0d30c76048fa6c
importance: 4
confidence: 1
---
# Summary

An SSH command was run to check disk usage on the TimeMachine server at 10.1.2.1. The df -h output reveals the tmpool ZFS filesystem at /tmpool is 81% full with 499G remaining out of 2.6T, which is relevant for SMB quota and TimeMachine capacity monitoring. The command completed successfully in 385 ms.

## Facts
- Executed: ssh root@10.1.2.1 "df -h" 2>&1 | head -20
- Exit code: 0, status: ok, duration: 385 ms
- tmpool: 2.6T size, 2.1T used, 499G available, 81% use, mounted on /tmpool
- rpool/ROOT/pve-1: 1.5T size, 181G used, 12% use, mounted on /
- ZFS pools present: rpool, dpool, beta, tmpool, home, tank, alpha

## Concepts
- SSH disk monitoring
- ZFS filesystem usage
- SMB quota
- TimeMachine storage
- df command

_Importance: 4 · Confidence: 1_
