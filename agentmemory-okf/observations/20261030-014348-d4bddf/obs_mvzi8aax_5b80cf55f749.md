---
type: CommandRun
title: Inspect ZFS dataset properties and syncoid-runner on pve
description: SSH into pve.root to check mountpoint/canmount and view script lines 120-260
resource: agentmemory://observation/obs_mvzi8aax_5b80cf55f749
tags: ["ZFS dataset properties", "syncoid-runner", "snapshot cleanup", "canmount", "mountpoint", "commandrun"]
timestamp: 2026-11-02T16:59:58.371032+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

SSH into pve.root retrieved ZFS mountpoint and canmount properties for nine datasets, showing most use canmount=off except tank/dpool/podman which uses canmount=on. The output also includes lines 120-260 of /usr/local/bin/syncoid-runner, revealing orphaned file checking logic and a cleanup_snapshots function that manages snapshot retention for local and remote datasets using SSH and subprocess.

## Facts
- HOST=pve
- tank/alpha/media/downloads: mountpoint=/tank/alpha/media/downloads (default), canmount=off (local)
- tank/alpha/media/photoprism: mountpoint=/tank/alpha/media/photoprism (default), canmount=off (local)
- tank/beta/3cl: mountpoint=/tank/beta/3cl (default), canmount=off (local)
- tank/beta/3cl/3d: mountpoint=/tank/beta/3cl/3d (default), canmount=off (local)
- tank/beta/3cl/cnc: mountpoint=/tank/beta/3cl/cnc (default), canmount=off (local)
- tank/beta/3cl/design: mountpoint=/tank/beta/3cl/design (default), canmount=off (local)
- tank/beta/ai/data: mountpoint=/tank/beta/ai/data (default), canmount=off (local)
- tank/beta/ai/data/open-notebook: mountpoint=/tank/beta/ai/data/open-notebook (default), canmount=off (local)
- tank/dpool/podman: mountpoint=/tank/dpool/podman (default), canmount=on (default)
- /usr/local/bin/syncoid-runner lines 120-260 contain orphaned file checking and cleanup_snapshots function
- cleanup_snapshots supports remote datasets via SSH and uses subprocess.run for ZFS commands

## Concepts
- ZFS dataset properties
- syncoid-runner
- snapshot cleanup
- canmount
- mountpoint

## Files
- `/usr/local/bin/syncoid-runner`

_Importance: 4 · Confidence: 1_
