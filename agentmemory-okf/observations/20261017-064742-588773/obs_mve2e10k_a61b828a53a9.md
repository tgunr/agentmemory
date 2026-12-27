---
type: Error
title: Memory add failed due character limit
description: Offsite ZFS capacity note not stored; batch replacement required
resource: agentmemory://observation/obs_mve2e10k_a61b828a53a9
tags: ["ZFS replication", "syncoid", "offsite capacity", "snapshot anchors", "memory limit", "error"]
timestamp: 2026-10-18T16:53:22.695522+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

The memory add was rejected because the store is near its 2200-character limit. The intended note records marginal offsite capacity for data1/sources and required retention of May 31 snapshot anchors; it must be combined with pruning or shortening existing entries in a single batch.

## Facts
- Attempted entry described offsite host syncoid.polymicro.net (216.218.240.176) pool data1 at ~71% capacity with ~518G free.
- data1/sources catch-up push needs ~463-502G, leaving marginal free space.
- May 31 anchors autosnap_2026-05-31_04:03:29_daily and autosnap_2026-05-31_04:03:29_yearly must be kept for incremental resume.
- data1/data snapshots hold 0B unique data, so pruning them frees nothing.
- Memory usage was 2111/2200 chars; the 311-char entry would exceed the limit by 225 chars.
- Existing entries cover 10GbE TCP tuning, open-webui/podman DNS, syncoid-runner cleanup bug, monitor script deployment, stale syncoid config, and timer disabling.
- The entry can only be added by one operations batch that removes or shortens stale entries and adds this entry.

## Concepts
- ZFS replication
- syncoid
- offsite capacity
- snapshot anchors
- memory limit

_Importance: 5 · Confidence: 1_
