---
type: CommandRun
title: ZFS tank dataset usage inspection
description: SSH zfs list/df on root@10.1.2.1; no Time Machine datasets visible in filtered output
resource: agentmemory://observation/obs_mxg04ly7_8965bf2c83af
tags: ["ZFS", "storage capacity", "dataset usage", "Time Machine", "commandrun"]
timestamp: 2026-12-09T10:45:01.087489+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

Inspected ZFS dataset usage on the remote host to assess storage consumption and look for Time Machine-related datasets. The tank pool has substantial free space, with most usage concentrated under tank/alpha, especially media, data, applications, and OS X datasets. The filtered command output did not show any Time Machine datasets or snapshots, but it was truncated before the snapshot tail.

## Facts
- tank pool shows 13.0T used and 6.84T available; root dataset mounted at /tank.
- tank/alpha is the largest top-level dataset at 5.01T used.
- Heavy datasets include alpha/data 725G, alpha/applications 479G, alpha/debian 210G, alpha/archive 162G, alpha/osx 190G, alpha/multimedia 250G, and alpha/media 1.47T.
- Within alpha/media, large consumers include movies 520G, tv 427G, music 328G, and pictures 140G.
- df shows several tank datasets with about 6.9T available; plex-transcoding uses 464M.
- No timemachine-named datasets or snapshots appeared in the filtered output; output was truncated at 100 lines.

## Concepts
- ZFS
- storage capacity
- dataset usage
- Time Machine

_Importance: 4 · Confidence: 1_
