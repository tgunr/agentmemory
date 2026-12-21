---
type: subagent
title: Patched zfs-storage-admin skill with ZFS quota guidance
description: skill_manage post_tool_call observation
resource: agentmemory://observation/obs_mw58gzc4_0a3baa1f70e7
tags: ["ZFS storage administration", "ZFS snapshots and quotas", "zfs list", "zfs receive -F", "provider quota vs in-guest visibility", "subagent"]
timestamp: 2026-11-06T17:13:24.962303+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A knowledge skill for ZFS storage administration was patched to replace a minimal bullet about emergency pool imports with expanded guidance on provider quota vs in-guest ZFS visibility, snapshot bookkeeping versus reclaimable space, incremental send bases, and the impact of zfs receive -F re-seeds on provider snapshot retention. The edit was applied successfully with no file path returned.

## Facts
- Tool: skill_manage, action: patch, skill name: zfs-storage-admin
- Old string was a single bullet about importing a rescue/emergency pool shadowing the running root
- New string adds detailed guidance on provider quotas counting invisible host-side snapshot space on rsync.net bhyve VMs
- New string distinguishes snapshot-count clutter from snapshot-space usage and lists commands: zfs list -d 1 -o name,used -r <pool>, zfs list -t snapshot -H -o name | wc -l
- New string advises keeping newest syncoid_pve_*/syncoid_offsite_* snapshot pairs as incremental-send bases
- Operation succeeded: operations_applied=1, success=true, file_path=null

## Concepts
- ZFS storage administration
- ZFS snapshots and quotas
- zfs list
- zfs receive -F
- provider quota vs in-guest visibility

_Importance: 5 · Confidence: 1_
