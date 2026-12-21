---
type: file_edit
title: Patched zfs-storage-admin skill with offsite quota triage section
description: references/sanoid-syncoid.md updated via skill_manage
resource: agentmemory://observation/obs_mw53h7gr_0f80f4e23b3b
tags: ["ZFS storage administration", "syncoid offsite quota triage", "destination_2 offsite write path", "file_edit"]
timestamp: 2026-11-06T14:53:37.417323+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the zfs-storage-admin skill in references/sanoid-syncoid.md, inserting an "Offsite quota triage" runbook section. The section details how to diagnose offsite ZFS quota alerts using syncoid.conf destination_2 paths, inspect target state through a jump host, distinguish live data from provider-side snapshot retention, handle paused destinations, and execute a prune ladder for over-quota accounts. The edit succeeded with one operation applied.

## Facts
- skill_manage applied a patch operation to references/sanoid-syncoid.md
- Added "Offsite quota triage" section covering destination_2 in syncoid.conf, target state inspection via jump host, snapshot retention vs live data, paused destinations, and prune ladder
- Operation succeeded: operations_applied=1, success=true
- Replaced "## Verification after changing mount policy" header with new content followed by same header

## Concepts
- ZFS storage administration
- syncoid offsite quota triage
- destination_2 offsite write path

## Files
- `references/sanoid-syncoid.md`

_Importance: 5 · Confidence: 1_
