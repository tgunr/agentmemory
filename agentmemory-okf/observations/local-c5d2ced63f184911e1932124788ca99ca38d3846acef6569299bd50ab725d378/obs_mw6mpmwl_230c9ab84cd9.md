---
type: file_edit
title: Patch samba-mount-access skill with SMB .DS_Store deletion workaround
description: Skill patch for stale SMB .DS_Store deletion guidance
resource: agentmemory://observation/obs_mw6mpmwl_230c9ab84cd9
tags: ["macOS SMB", "stale directory entry", ".DS_Store", "rmdir ENOENT", "smbutil", "SMB session reconnect", "TCC Operation not permitted", "Hermes desktop app", "file_edit"]
timestamp: 2026-11-07T16:39:49.554405+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 6
confidence: 1
---
# Summary

A skill_manage patch added troubleshooting content to the samba-mount-access skill for a macOS SMB client issue where a folder containing only a stale .DS_Store entry cannot be deleted through Finder or rmdir. The documented workaround is to mv the ghost entry before removing it, because force unmount/remount and GUI deletions do not clear the stale client handle. It also clarifies TCC restrictions for Hermes execution contexts and recommends server-side verification.

## Facts
- skill_manage patch succeeded for skill samba-mount-access and inserted a new section before the existing "## Auto-mount replication across Macs" heading; the response returned success true with operations_applied 1.
- The new section documents a macOS SMB client bug: a folder with only a stale .DS_Store entry appears empty, rmdir returns 'Directory not empty', and rm .DS_Store returns ENOENT while ls -a still lists the entry; stat and cat may still work.
- Suggested diagnostics include ls -lO /Volumes/<share>/<dir>, lsof +D /Volumes/<share>/<dir> (expected empty), and touch probe && rm probe to confirm deletes are allowed.
- Recommended fix is to rename the ghost entry, not unlink it: cd /Volumes/<share>/<dir> && mv .DS_Store moved.ds && rm moved.ds && rmdir .
- Force unmount and remount does not clear the entry because it exists server-side; verify with the native path using ssh root@pve 'ls -ld /beta/design/Furniture'.
- The patch also notes that Hermes desktop app terminal mutations land on the mount, while TCC Operation not permitted is specific to the headless SSH/launchd backend; do not use guish.sh in GUI-session context.

## Concepts
- macOS SMB
- stale directory entry
- .DS_Store
- rmdir ENOENT
- smbutil
- SMB session reconnect
- TCC Operation not permitted
- Hermes desktop app
- headless SSH/launchd
- skill patch

_Importance: 6 · Confidence: 1_
