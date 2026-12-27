---
type: CommandRun
title: SSH connectivity test to 192.168.88.128 succeeds
description: BatchMode SSH to davec@192.168.88.128, hostname pro.local
resource: agentmemory://observation/obs_mtdacvje_fa205d91e413
tags: ["SSH connectivity test", "BatchMode authentication", "known_hosts", "commandrun"]
timestamp: 2026-08-28T18:29:15.047394+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

An SSH connection test to 192.168.88.128 as user davec succeeded using BatchMode with a 6-second timeout. The remote host responded with SSH-IPV4-OK and reported its hostname as pro.local, confirming IPv4 SSH reachability and key-based authentication. The ED25519 host key was permanently added to known_hosts.

## Facts
- Ran: ssh -o BatchMode=yes -o ConnectTimeout=6 davec@192.168.88.128 "echo SSH-IPV4-OK; hostname"
- Output: SSH-IPV4-OK, hostname pro.local
- Exit code 0; ED25519 host key added to known_hosts

## Concepts
- SSH connectivity test
- BatchMode authentication
- known_hosts

## Files
- `~/.ssh/known_hosts`

_Importance: 4 · Confidence: 1_
