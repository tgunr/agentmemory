---
type: decision
title: User confirms /Volumes/AI is SAMBA over 10GbE to ZFS; merge HF cache first
description: Clarification on moving 8.7 GB copy to a network share vs. local SSD
resource: agentmemory://observation/obs_mtspnhgi_07258b9c964d
tags: ["SAMBA mount", "network share", "ZFS volume", "10GbE", "HF cache relocation", "symlink", "merge-first workflow", "decision"]
timestamp: 2026-09-08T13:33:56.839510+00:00
source: agentmemory
session_id: 20260908_080657_4397c7
importance: 6
confidence: 1
---
# Summary

The agent asked how to proceed with moving an 8.7 GB HF cache copy since /Volumes/AI turned out to be a SAMBA network share rather than a local SSD. The user clarified that the share is backed by a ZFS volume over 10 GB Ethernet and instructed to merge first, so the planned merge-plus-symlink relocation to /Volumes/AI should proceed.

## Facts
- /Volumes/AI is a SAMBA mount (network share), not a local SSD
- The SAMBA mount runs over a 10 GB Ethernet link to a ZFS volume
- User chose "Merge first" — proceed to move the 8.7 GB copy to /Volumes/AI anyway (merge + symlink, as originally asked)
- Alternatives offered were: symlink only and leave the stale 8.7 GB copy, or put the HF cache on local SSD /Volumes/work
- Moving 8.7 GB to the SAMBA mount will be slower but is acceptable given the 10GbE link

## Concepts
- SAMBA mount
- network share
- ZFS volume
- 10GbE
- HF cache relocation
- symlink
- merge-first workflow

## Files
- `/Volumes/AI`
- `/Volumes/work`

_Importance: 6 · Confidence: 1_
