---
type: Observation
title: Loaded Samba mount access skill for macOS
description: Skill guidance for writing to Samba mounts and avoiding TCC/EPERM issues
resource: agentmemory://observation/obs_mx8zw8xm_55461b8e121e
tags: ["Samba mount access", "macOS TCC sandbox", "SSH backend filesystem operations", "EPERM vs EACCES errors", "guish.sh workaround", "local-stage plus rsync", "SwiftPM build path workaround", "observation"]
timestamp: 2026-12-04T13:04:07.738654+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 6
confidence: 1
---
# Summary

The agent loaded a skill documenting macOS Samba mount access, focusing on why SSH-terminal writes fail with TCC EPERM errors and how to work around them. The key guidance is to avoid mutating through SMB and instead SSH to the share's backing server to operate on its native filesystem, with GUI or staged rsync fallbacks.

## Facts
- The skill covers creating, moving, or mutating files on Mac Samba-mounted network volumes, including /Volumes/projects and /Volumes/davec.
- The mounts are independent: /Volumes/work is a local 4TB SSD; /Volumes/davec and /Volumes/projects are separate Samba mounts; /Volumes/AI is another Samba share from server host SAMBA and is not local APFS.
- The agent SSH terminal backend cannot write to Samba mounts or even local /Volumes/work; writes fail with Operation not permitted (EPERM), indicating macOS TCC sandbox denial, not share permission EACCES. This was re-verified 2026-08-13.
- Reads from /Volumes/* by the backend work, and a direct rsync into /Volumes/AI/cache/huggingface/hub/ succeeded, so /Volumes/AI is not blanket-TCC-blocked; test a real write before using guish.sh.
- Preferred fix when the Samba share is reachable by SSH: ssh to the backing server and mutate the native filesystem there, e.g. ssh pve.local 'rm -rf /home/davec/.openclaw'; this is much faster and more reliable than GUI osascript.
- A 399 MB directory delete hung for 180 s with Directory not empty / Not a directory over the mount, but completed in seconds via ssh pve.local.
- SwiftPM builds on /Volumes/davec need --build-path /tmp to dodge a rename-File-exists Samba bug.
- The skill also references guish.sh and local-stage plus rsync workarounds, and auto-mount replication via LaunchAgent and keychain in references/auto-mount.md.

## Concepts
- Samba mount access
- macOS TCC sandbox
- SSH backend filesystem operations
- EPERM vs EACCES errors
- guish.sh workaround
- local-stage plus rsync
- SwiftPM build path workaround

## Files
- `references/auto-mount.md`

_Importance: 6 · Confidence: 1_
