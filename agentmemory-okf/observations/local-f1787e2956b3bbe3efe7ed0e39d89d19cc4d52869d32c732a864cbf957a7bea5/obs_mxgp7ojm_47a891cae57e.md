---
type: CommandRun
title: Checked sparsebundle band counts and tmpool ZFS usage
description: Remote SSH check on 10.1.2.1 for Time Machine backup metadata
resource: agentmemory://observation/obs_mxgp7ojm_47a891cae57e
tags: ["sparsebundle", "Time Machine backup bands", "SSH BatchMode", "ZFS dataset usage", "remote filesystem inspection", "commandrun"]
timestamp: 2026-12-09T22:27:14.818440+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 3
confidence: 1
---
# Summary

Ran a remote SSH diagnostic to count Time Machine sparsebundle bands for pro and iMacM1, check mapped bands for pro, list older sparsebundles, and query tmpool ZFS usage. The command completed successfully, showing 710 pro bands and 1660 iMacM1 bands with 710 mapped bands, while tmpool reports 1.48T used and 1.07T available.

## Facts
- SSH command ran with BatchMode=yes as root@10.1.2.1 with a 180 second timeout and exited 0.
- /tank/backup/pro.sparsebundle/bands contains 710 bands.
- /tank/backup/iMacM1.sparsebundle/bands contains 1660 bands.
- /tank/backup/pro.sparsebundle/mapped contains 710 entries.
- /tmpool/timemachine/Mini.sparsebundle is the sparsebundle listed by the old /tmpool/timemachine/*.sparsebundle check.
- ZFS dataset tmpool shows used 1.48T and avail 1.07T.

## Concepts
- sparsebundle
- Time Machine backup bands
- SSH BatchMode
- ZFS dataset usage
- remote filesystem inspection

## Files
- `/tank/backup/pro.sparsebundle/bands`
- `/tank/backup/iMacM1.sparsebundle/bands`
- `/tank/backup/pro.sparsebundle/mapped`
- `/tmpool/timemachine/Mini.sparsebundle`

_Importance: 3 · Confidence: 1_
