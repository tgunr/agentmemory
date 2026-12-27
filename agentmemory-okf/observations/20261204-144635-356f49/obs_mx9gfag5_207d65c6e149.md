---
type: conversation
title: Samba mount access skill documentation retrieved
description: skill_view returned samba-mount-access v1.0.0 by hermes-curator
resource: agentmemory://observation/obs_mx9gfag5_207d65c6e149
tags: ["Samba mount access", "macOS TCC sandbox", "SSH backend write restriction", "/Volumes/projects", "/Volumes/davec", "/Volumes/AI", "conversation"]
timestamp: 2026-12-04T20:46:50.021008+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 5
confidence: 1
---
# Summary

The agent viewed the samba-mount-access skill documentation, which explains how to handle Samba write failures, hangs, and slow performance from the Hermes agent on macOS. The core constraint is that the SSH backend is TCC-blocked from writing to Samba mounts, so the recommended workaround is to SSH to the share's backing server and operate on the native filesystem there, which is dramatically faster and more reliable than GUI workarounds.

## Facts
- Skill: samba-mount-access, version 1.0.0, author hermes-curator, license MIT; tags include samba, mount, macos, filesystem, tcc, ssh-backend, volumes
- Four independent volumes documented: /Volumes/work (local 4TB SSD), /Volumes/davec (Samba home share on pve.local), /Volumes/projects (Samba projects share), /Volumes/AI (Samba //davec@SAMBA/ai; macOS case-insensitive)
- SSH terminal backend cannot write to Samba mounts or even local /Volumes/Work due to macOS TCC sandbox (EPERM "Operation not permitted"); reads work fine; genuine share-perm denials show EACCES "Permission denied"
- Preferred fix: SSH to the share's backing host (e.g. ssh pve.local) and mutate the native filesystem directly (e.g. /home/davec) instead of writing through Samba
- SwiftPM builds on /Volumes/davec require --build-path /tmp to avoid a Samba rename-File-exists bug
- Direct rsync from SSH backend into /Volumes/AI/cache/huggingface/hub/ succeeded, so /Volumes/AI is not blanket-TCC-blocked

## Concepts
- Samba mount access
- macOS TCC sandbox
- SSH backend write restriction
- /Volumes/projects
- /Volumes/davec
- /Volumes/AI

## Files
- `/Volumes/projects`
- `/Volumes/davec`
- `/Volumes/AI`
- `/Volumes/work`

_Importance: 5 · Confidence: 1_
