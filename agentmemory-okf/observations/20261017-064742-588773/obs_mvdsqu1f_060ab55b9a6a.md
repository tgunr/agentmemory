---
type: CommandRun
title: ZFS snapshot cleanup command timed out after 180s
description: Nested SSH via pve.root to syncoid.polymicro.net
resource: agentmemory://observation/obs_mvdsqu1f_060ab55b9a6a
tags: ["ZFS snapshot destroy", "SSH proxy command", "Command timeout", "ZFS pool capacity check", "commandrun"]
timestamp: 2026-10-18T12:23:24.043498+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A ZFS snapshot cleanup command executed through a nested SSH connection timed out at 180 seconds. The command intended to destroy all snapshots under data1/sources except one specific autosnap, then report remaining snapshots and pool capacity. No destructive action was confirmed to have completed before the timeout.

## Facts
- Command timed out after 180 seconds with exit code 124
- SSH chain: pve.root -> root@syncoid.polymicro.net (BatchMode=yes, ConnectTimeout=8)
- Target operation: destroy ZFS snapshots under data1/sources, excluding autosnap_2026-05-31_04:03:29
- Command was to list remaining snapshots and pool free space after destruction
- Working directory: /Users/davec/.hermes/profiles/systems/workspace/pveroot
- Hint: increase timeout= (max 600s foreground) or use background=true with notify_on_complete=true

## Concepts
- ZFS snapshot destroy
- SSH proxy command
- Command timeout
- ZFS pool capacity check

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 5 · Confidence: 1_
