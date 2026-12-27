---
type: CommandRun
title: SSH connectivity check for syncoid.polymicro.net failed (DNS unresolved)
description: grep of SSH configs and ssh probe in pveroot workspace
resource: agentmemory://observation/obs_mvdpjqe4_5fdee3aafe5d
tags: ["DNS resolution failure", "SSH connectivity", "syncoid replication", "commandrun"]
timestamp: 2026-10-18T10:53:53.882084+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A connectivity probe attempted to resolve and connect to syncoid.polymicro.net over SSH. The hostname could not be resolved by DNS, and no relevant SSH config entries were found, so syncoid-based replication/transfer is currently unavailable from this host.

## Facts
- No matching syncoid or polymicro entries found in /root/.ssh/config or /etc/ssh/ssh_config
- ssh -o BatchMode=yes -o ConnectTimeout=5 root@syncoid.polymicro.net failed with "Could not resolve hostname: nodename nor servname provided, or not known"
- Command exit code reported as 0 due to piping through head

## Concepts
- DNS resolution failure
- SSH connectivity
- syncoid replication

## Files
- `/root/.ssh/config`
- `/etc/ssh/ssh_config`

_Importance: 3 · Confidence: 1_
