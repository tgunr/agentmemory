---
type: CommandRun
title: Queried Time Machine mounts and sparsebundle on pro.local
description: SSH command inspected mounts, LastDestinationID, and disk images
resource: agentmemory://observation/obs_mxg5oaqa_7adcd12d6929
tags: ["Time Machine", "sparsebundle", "SMB backup destination", "APFS snapshot", "commandrun"]
timestamp: 2026-12-09T13:20:17.746635+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

The command confirmed the active Time Machine destination and its mounted sparsebundle on pro.local. It also showed local read-only APFS snapshots and the configured last destination ID.

## Facts
- Time Machine SMB destination is mounted at /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine (smbfs, nobrowse).
- Local APFS Time Machine snapshots are mounted for 2026-12-09 and 2026-12-01.
- LastDestinationID is FAECB0D4-63FF-4006-A098-111EF90A069E.
- pro.sparsebundle image path is /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-9925-4D2E-99B1-DE19A04D2A98/timemachine/pro.sparsebundle and mounts as /Volumes/Backups of pro 1.
- hdiutil output also included unrelated simulator and Firefox disk images.

## Concepts
- Time Machine
- sparsebundle
- SMB backup destination
- APFS snapshot

_Importance: 4 · Confidence: 1_
