---
type: CommandRun
title: ZFS filesystem listing under /home
description: Terminal command listing ZFS datasets and mountpoints
resource: agentmemory://observation/obs_mxykomvm_99fd587c04ff
tags: ["ZFS", "ZFS datasets", "mountpoints", "filesystem listing", "commandrun"]
timestamp: 2026-12-22T10:40:18.898013+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal command listed ZFS filesystems and their mountpoints under /home, revealing the dataset hierarchy for user davec including ai, hermes (mounted as .hermes), and hermes-backups sub-datasets. The command completed successfully with exit code 0. This maps logical directory paths to ZFS datasets for storage administration.

## Facts
- Command: zfs list -o name,mountpoint filtered for /Users and /home, plus zfs list -t filesystem filtered for users|davec
- Exit code 0, status ok, duration 2699ms
- home mounted at /home
- home/davec mounted at /home/davec (1.90T total, 458G used)
- home/davec/ai mounted at /home/davec/ai
- home/davec/hermes mounted at /home/davec/.hermes
- home/davec/hermes-backups mounted at /home/davec/hermes-backups
- Other datasets: home/mcp, home/nextcloud, home/projects, home/root, home/windows

## Concepts
- ZFS
- ZFS datasets
- mountpoints
- filesystem listing

_Importance: 3 · Confidence: 1_
