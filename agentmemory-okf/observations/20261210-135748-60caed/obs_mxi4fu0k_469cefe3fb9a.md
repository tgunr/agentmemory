---
type: discovery
title: Samba mount access skill retrieved for macOS writes
description: skill_view loaded samba-mount-access v1.0.0 covering TCC write failures and SSH-based fixes.
resource: agentmemory://observation/obs_mxi4fu0k_469cefe3fb9a
tags: ["Samba mount", "macOS TCC sandbox", "SSH backend", "SwiftPM build path", "rsync staging", "guish.sh GUI workaround", "SMB latency", "discovery"]
timestamp: 2026-12-10T22:21:15.572654+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 4
confidence: 1
---
# Summary

A skill_view loaded the samba-mount-access guidance to diagnose Samba write failures from the Hermes agent on macOS. The key finding is that the SSH backend is TCC-blocked from writing to Samba mounts, and the reliable fix is to SSH to the backing server and edit the native filesystem. This matters because direct-mount and GUI writes hang or fail with misleading EPERM errors.

## Facts
- /Volumes/work is a LOCAL 4TB SSD (not Samba), fast and fully writable for local builds.
- /Volumes/davec is a separate Samba mount (the user's home share); SwiftPM builds there need --build-path /tmp to dodge a rename-File-exists Samba bug.
- /Volumes/projects is a separate Samba mount, not the same share as /Volumes/davec; projects live at /Volumes/projects/PROJECT_NAME.
- /Volumes/AI is a separate Samba share //davec@SAMBA/ai served by a host literally named SAMBA (distinct from pve.local); macOS /Volumes is case-insensitive so /Volumes/AI equals /Volumes/ai; it is NOT local APFS.
- An rsync from the SSH backend into /Volumes/AI/cache/huggingface/hub/ succeeded, so /Volumes/AI is not blanket-TCC-blocked; test a real write before using guish.sh.
- The SSH terminal backend cannot write to Samba mounts, nor to /Volumes/Work local APFS, so the restriction is not volume-type-specific; reads of /Volumes/* work fine.
- Write failures show "Operation not permitted" (EPERM / TCC sandbox denial of the backend process), distinct from genuine share-perm denials showing "Permission denied" (EACCES).
- Preferred fix: SSH to the share's backing host and mutate the native filesystem there (e.g. ssh pve.local 'rm -rf /home/davec/.openclaw') instead of pushing writes through Samba; a 399 MB directory delete that hung 180 s with Directory not empty / Not a directory over the mount completed in seconds via ssh pve.local.
- Workarounds include guish.sh (GUI osascript) and local-stage+rsync; documented in references/auto-mount.md for replicating auto-mount (LaunchAgent + keychain) onto another Mac.

## Concepts
- Samba mount
- macOS TCC sandbox
- SSH backend
- SwiftPM build path
- rsync staging
- guish.sh GUI workaround
- SMB latency

_Importance: 4 · Confidence: 1_
