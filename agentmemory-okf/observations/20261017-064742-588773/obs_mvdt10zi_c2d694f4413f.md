---
type: CommandRun
title: ZFS snapshot destruction timed out on syncoid.polymicro.net
description: Double SSH hop via pve.root to destroy data1/sources snapshots
resource: agentmemory://observation/obs_mvdt10zi_c2d694f4413f
tags: ["ZFS snapshot management", "SSH command execution", "Command timeout", "Storage cleanup", "commandrun"]
timestamp: 2026-10-18T12:31:19.608973+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A command was run to destroy all ZFS snapshots under data1/sources except one specific autosnap, using a double SSH hop through pve.root to syncoid.polymicro.net. The command began destroying snapshots but timed out after 120 seconds, leaving the operation incomplete and preventing the final snapshot count and pool status from being retrieved.

## Facts
- Executed via terminal tool with 120s timeout; command hit timeout (exit code 124)
- SSH chain: pve.root → root@syncoid.polymicro.net
- Target dataset: data1/sources on ZFS pool data1
- Excluded snapshot: autosnap_2026-05-31_04:03:29
- Output lists snapshots from 2024-2025 marked for destruction
- Operation incomplete; remaining snapshot count and pool status not retrieved
- Workdir: /Users/davec/.hermes/profiles/systems/workspace/pveroot

## Concepts
- ZFS snapshot management
- SSH command execution
- Command timeout
- Storage cleanup

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 5 · Confidence: 1_
