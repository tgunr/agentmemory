---
type: CommandRun
title: Himalaya email read reveals Sanoid/Syncoid backup warnings
description: Terminal command read message 369826 via himalaya CLI
resource: agentmemory://observation/obs_mxx96uwb_33c90bcb1067
tags: ["himalaya CLI email client", "Sanoid/Syncoid ZFS replication monitoring", "ZFS snapshots and destinations", "Proxmox VE backup warnings", "commandrun"]
timestamp: 2026-12-21T12:30:47.531703+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to read email message 369826, which contained a Sanoid/Syncoid monitoring report. The report lists multiple warnings about inaccessible ZFS replication destinations and missing snapshots on a Proxmox VE (pve) host, indicating potential backup failures. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369826
- Email from root <davec@carltondc.com> to root@localhost with subject "Sanoid/Syncoid Monitoring: Warnings"
- Warnings on pve include inaccessible destinations: root@syncoid.polymicro.net:data1/data, data1/repository, data1/sources
- Missing snapshots on destinations: tank/alpha/media, tank/alpha/sites, tank/dpool
- Command exit code: 0, status: ok, duration: 1057ms

## Concepts
- himalaya CLI email client
- Sanoid/Syncoid ZFS replication monitoring
- ZFS snapshots and destinations
- Proxmox VE backup warnings

_Importance: 4 · Confidence: 1_
