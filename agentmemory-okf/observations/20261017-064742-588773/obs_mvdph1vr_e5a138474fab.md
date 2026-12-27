---
type: Error
title: SSH to syncoid.polymicro.net failed: hostname unresolved
description: DNS resolution failure when checking ZFS data1 pool status
resource: agentmemory://observation/obs_mvdph1vr_e5a138474fab
tags: ["DNS resolution failure", "SSH connectivity", "ZFS pool monitoring", "error"]
timestamp: 2026-10-18T10:51:48.804298+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

The SSH command to syncoid.polymicro.net failed because the hostname could not be resolved via DNS. No ZFS pool information was retrieved. The host may be offline, misconfigured, or require a different network/VPN context.

## Facts
- Command attempted SSH to syncoid.polymicro.net to query ZFS data1 pool and datasets
- ssh: Could not resolve hostname syncoid.polymicro.net: nodename nor servname provided, or not known
- Exit code 255
- Target was querying zfs list and zpool list for data1 pool

## Concepts
- DNS resolution failure
- SSH connectivity
- ZFS pool monitoring

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_
