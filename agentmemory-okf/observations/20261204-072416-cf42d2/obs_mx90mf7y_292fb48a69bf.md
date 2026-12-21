---
type: discovery
title: Samba mount access: SSH backend writes blocked by TCC; use ssh to share host
description: Skill doc samba-mount-access v1.0.0 (hermes-curator) documenting macOS Samba mounts and workarounds
resource: agentmemory://observation/obs_mx90mf7y_292fb48a69bf
tags: ["Samba mount", "macOS TCC sandbox", "EPERM vs EACCES", "SSH backend", "rsync", "guish.sh", "SwiftPM --build-path", "local staging + rsync", "discovery"]
timestamp: 2026-12-04T13:24:28.942918+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 6
confidence: 1
---
# Summary

An agent read the samba-mount-access skill to resolve Samba write failures/hangs on macOS. It established that the SSH terminal backend is TCC-denied all writes to Samba (and even local /Volumes/Work) with EPERM, so writes must be pushed to the share's native filesystem via ssh instead. This matters because SSH-based mutations are dramatically faster and avoid SMB quirks and TCC blocks, with rsync/guish.sh as fallbacks.

## Facts
- Four independent mounts: /Volumes/work = local 4TB SSD (fast, writable, use for local builds); /Volumes/davec = Samba share (user home); /Volumes/projects = separate Samba mount where projects live (/Volumes/projects/<PROJECT_NAME>); /Volumes/AI = separate Samba share //davec@SAMBA/ai (server host literally named SAMBA, distinct from pve.local). macOS /Volumes is case-insensitive, so /Volumes/AI == /Volumes/ai.
- The agent's SSH terminal backend cannot write to Samba mounts — nor to /Volumes/Work, a local APFS volume — so the block is not volume-type-specific. Writes fail with EPERM "Operation not permitted" (TCC sandbox denial); a genuine share-perm denial shows EACCES "Permission denied" (different error). Backend reads of /Volumes/* work fine.
- Example failures: mkdir /Volumes/projects/GridFinity -> "Operation not permitted"; cp /Users/.../GridFinity /Volumes/projects/GridFinity -> "terminated with 1".
- Preferred fix (user-verified 2026-08-13): when the share is on an SSH-reachable box, do NOT push writes over Samba; ssh to the server and mutate the native filesystem, e.g. ssh pve.local 'rm -rf /home/davec/.openclaw'. Much faster and more reliable than the GUI-osascript workaround: a 399 MB directory delete hung 180 s over the mount with "Directory not empty"/"Not a directory" but completed in seconds via ssh pve.local.
- SwiftPM builds in /Volumes/davec need --build-path /tmp to dodge the rename-File-exists Samba bug.
- /Volumes/AI is not blanket-TCC-blocked: a direct rsync from the SSH backend into /Volumes/AI/cache/huggingface/hub/ succeeded, so test a real write before reaching for guish.sh.
- Known workarounds: guish.sh (GUI osascript) and local-stage+rsync. Related skills: macos-computer-use, project-new. Re-verified 2026-08-13.

## Concepts
- Samba mount
- macOS TCC sandbox
- EPERM vs EACCES
- SSH backend
- rsync
- guish.sh
- SwiftPM --build-path
- local staging + rsync
- macOS case-insensitive volumes

## Files
- `/Volumes/work`
- `/Volumes/davec`
- `/Volumes/projects`
- `/Volumes/AI`

_Importance: 6 · Confidence: 1_
