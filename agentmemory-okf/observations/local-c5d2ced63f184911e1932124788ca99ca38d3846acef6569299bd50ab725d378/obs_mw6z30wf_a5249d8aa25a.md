---
type: Observation
title: Update samba-mount-access skill documentation
description: Patching technical details regarding macOS SMB stale directory entries
resource: agentmemory://observation/obs_mw6z30wf_a5249d8aa25a
tags: ["macOS SMB client", "stale directory entry", "SMB session reconnect", "dentry corruption", "smbutil", "macOS SMB client stale directory entry", "observation"]
timestamp: 2026-11-07T22:26:09.613201+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 3
confidence: 1
---
# Summary

The 'samba-mount-access' skill was updated with more detailed technical diagnostic information. This explains why macOS users encounter "ghost" files/folders on SMB mounts that cannot be deleted via Finder or terminal, identifying the mechanism as a client-side stale dentry issue involving .DS_Store.

## Facts
- Stale directory entries in macOS SMB clients are often caused by session reconnects.
- Diagnosis can be performed using `smbutil statshares -a | grep SESSION_RECONNECT_COUNT`.
- The issue is client-side: `rm` on Mac may return exit 0 without changing the inode, while `ssh` to the server removes it immediately.
- The root cause is often a corrupted dentry associated with `.DS_Store` files, which carry `com.apple.FinderInfo`.
- A bad dentry causes `unlink` to become a silent no-op while `readdir` continues to serve the cached entry.

## Concepts
- macOS SMB client
- stale directory entry
- SMB session reconnect
- dentry corruption
- smbutil
- macOS SMB client stale directory entry

_Importance: 3 · Confidence: 1_
