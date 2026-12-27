---
type: CommandRun
title: Checked for ZFS receive process via nested SSH
description: Ran ps aux on syncoid.polymicro.net through pve.root relay
resource: agentmemory://observation/obs_mvdx3uqb_ff1f3e4a4ef6
tags: ["ZFS receive", "nested SSH", "remote process monitoring", "commandrun"]
timestamp: 2026-10-18T14:25:29.931996+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check whether a ZFS receive, mbuffer, or syncoid process was active on the remote host syncoid.polymicro.net, reached via an SSH hop through pve.root. The command confirmed a zfs receive operation on dataset data1/sources is currently running under root (PID 9091), indicating an active or stalled replication stream.

## Facts
- Nested SSH chain: local -> pve.root -> root@syncoid.polymicro.net
- Found running process: root PID 9091 executing "zfs receive -s -F data1/sources"
- Process started at 07:12, CPU 35.0%, state D (uninterruptible sleep)
- Command exit code: 0, no error output

## Concepts
- ZFS receive
- nested SSH
- remote process monitoring

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot`

_Importance: 4 · Confidence: 1_
