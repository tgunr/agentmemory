---
type: CommandRun
title: Compared ZFS snapshots for Podman storage over SSH
description: Inspected source dpool/podman and destination tank/dpool/podman on pve.root
resource: agentmemory://observation/obs_mvcydtse_09b38e37b069
tags: ["ZFS snapshots", "Podman storage", "SSH remote inspection", "zfs list", "commandrun"]
timestamp: 2026-10-17T22:13:28.713926+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

This read-only inspection checked whether Podman-related ZFS snapshots existed on both the source and destination ZFS pools. The source had 24 snapshots across three date groups, and the destination began with a matching oldest snapshot, but the full comparison was cut off.

## Facts
- Executed an SSH command to pve.root that listed ZFS snapshots recursively for dpool/podman and tank/dpool/podman.
- Source dpool/podman contains 24 snapshot entries using long hexadecimal names with numeric identifiers after @.
- Observed source snapshot creation dates: Oct 15 2025 3:53 for 2 snapshots, Oct 18 2025 10:03 and 10:09 for 14 snapshots, and Oct 29 2025 7:22 and 7:23 for 8 snapshots.
- Destination listing began with tank/dpool/podman/2e4018e909ea5fa77763f395b09d7472ce2429c4f3764e790a1df25ad48433b3@557528872 with creation Oct 15 2025 3:53, matching the oldest source snapshot shown.
- The output was truncated before a complete source-destination snapshot diff could be confirmed.

## Concepts
- ZFS snapshots
- Podman storage
- SSH remote inspection
- zfs list

## Files
- `dpool/podman`
- `tank/dpool/podman`

_Importance: 3 · Confidence: 1_
