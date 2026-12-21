---
type: discovery
title: Viewed samba-mount-access skill documentation
description: Hermes skill view for Samba mount write constraints on macOS
resource: agentmemory://observation/obs_mu755c8b_d0ac187ccf16
tags: ["samba mount access", "macOS TCC sandbox", "SSH backend write blocking", "local-stage+rsync", "guish.sh", "discovery"]
timestamp: 2026-09-18T15:56:30.630547+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 5
confidence: 1
---
# Summary

The agent viewed the samba-mount-access skill, which documents why Samba writes from the Hermes SSH backend fail with TCC EPERM errors and how to work around them. It distinguishes four independent volumes and recommends SSHing to the share's backing host to operate on the native filesystem, avoiding both the TCC write-block and SMB protocol issues like rm -rf hangs and rename bugs.

## Facts
- Skill name: samba-mount-access, version 1.0.0, author hermes-curator, license MIT
- Tags: samba, mount, macos, filesystem, tcc, ssh-backend, volumes
- Four independent mounts: /Volumes/work (local SSD), /Volumes/davec (Samba home share), /Volumes/projects (Samba project share), /Volumes/AI (separate share //davec@SAMBA/ai)
- SSH terminal backend cannot write to Samba mounts due to macOS TCC sandbox (EPERM "Operation not permitted"), even on local APFS /Volumes/Work
- Reads work fine; genuine share-perm denial is EACCES "Permission denied", distinct from TCC EPERM
- Preferred fix: SSH to backing host (e.g. pve.local) and mutate native filesystem directly to bypass TCC and SMB quirks
- Workarounds: guish.sh and local-stage+rsync for pushing edited files
- SwiftPM builds on /Volumes/davec need --build-path /tmp due to Samba rename-File-exists bug

## Concepts
- samba mount access
- macOS TCC sandbox
- SSH backend write blocking
- local-stage+rsync
- guish.sh

## Files
- `skill:samba-mount-access`

_Importance: 5 · Confidence: 1_
