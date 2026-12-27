---
type: CommandRun
title: Read syncoid warning email via himalaya
description: Terminal command read email message 370126 about ZFS replication warnings
resource: agentmemory://observation/obs_my2l0vsq_e4a4df9761dc
tags: ["email monitoring", "Sanoid/Syncoid ZFS replication", "himalaya email client", "commandrun"]
timestamp: 2026-12-25T06:00:55.034590+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read email message 370126, revealing Sanoid/Syncoid monitoring warnings about inaccessible ZFS replication destinations and missing snapshots on several datasets. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370126 | head -70
- Email from: root <davec@carltontc.com> to root@localhost
- Subject: Sanoid/Syncoid Monitoring: Warnings; Date: Thu, 24 Dec 2026 00:00:34 -0600
- Warnings on pve: syncoid destinations not accessible (data1/data, data1/repository, data1/sources) and no snapshots on tank/alpha/media, tank/alpha/sites, tank/dpool
- Exit code 0, status ok, duration 2241 ms

## Concepts
- email monitoring
- Sanoid/Syncoid ZFS replication
- himalaya email client

_Importance: 5 · Confidence: 1_
