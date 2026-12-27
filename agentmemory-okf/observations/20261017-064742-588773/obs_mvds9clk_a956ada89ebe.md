---
type: discovery
title: syncoid does not support --dry-run option
description: Dry-run ZFS replication attempt on pve.root failed with unknown option error
resource: agentmemory://observation/obs_mvds9clk_a956ada89ebe
tags: ["syncoid ZFS replication", "syncoid command-line options", "ZFS send/recv replication", "discovery"]
timestamp: 2026-10-18T12:09:48.293606+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

An attempt to perform a dry-run ZFS replication using syncoid from alpha/sources to data1/sources on syncoid.polymicro.net failed because the installed syncoid version does not recognize the --dry-run flag. The command printed the usage message and available options instead, indicating this version of syncoid has no preview or dry-run mode.

## Facts
- Command executed: ssh pve.root 'syncoid --no-privilege-elevation --dry-run --sshkey /root/.ssh/id_rsa.pve.root alpha/sources root@syncoid.polymicro.net:data1/sources
- Error returned: Unknown option: dry-run
- syncoid printed usage/help instead of performing a dry-run
- Source dataset: alpha/sources
- Target dataset: root@syncoid.polymicro.net:data1/sources

## Concepts
- syncoid ZFS replication
- syncoid command-line options
- ZFS send/recv replication

## Files
- `/usr/local/bin/syncoid`

_Importance: 5 · Confidence: 1_
