---
type: file_edit
title: Updated samba-mount-access skill with TCC and small-file write guidance
description: skill_manage applied 3 patches to samba-mount-access documentation
resource: agentmemory://observation/obs_mu6ypoqs_42ee245ef328
tags: ["Samba mount", "TCC (Transparency Consent Control)", "small-file write performance", "guish.sh", "rsync", "file_edit"]
timestamp: 2026-09-18T12:56:22.659086+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Three patch operations were applied to the samba-mount-access skill via skill_manage. The updates expanded troubleshooting guidance for Samba mount write issues, added diagnosis for small-file write performance problems (TCC vs Samba latency), and provided best practices for bulk file writes including staging on local SSD and using rsync. All three operations succeeded.

## Facts
- Skill name: samba-mount-access
- Action: patch (3 operations, all successful)
- Patch 1: Updated description to mention Samba write failures, hangs, crawls; TCC vs small-file latency; guish.sh and local-stage+rsync
- Patch 2: Added bulk small-file writes section diagnosing ~160ms/file shell redirect and ~400ms/file Python writes on Samba vs ~0.05ms on local APFS
- Patch 2: Added guidance to stage on /Volumes/work or /tmp then rsync to Samba mount; do not git add -A on partial Samba trees
- Patch 3: Distinguished Permission denied (share ACL) from Operation not permitted (TCC); added liveness proof via file-count delta before killing writers

## Concepts
- Samba mount
- TCC (Transparency Consent Control)
- small-file write performance
- guish.sh
- rsync

_Importance: 5 · Confidence: 1_
