---
type: CommandRun
title: Sanoid/Syncoid monitoring warnings email read
description: himalaya message read for account default message 369767
resource: agentmemory://observation/obs_mxvsof7r_5244a1e555ed
tags: ["email monitoring", "syncoid", "sanoid", "Proxmox VE backup replication", "commandrun"]
timestamp: 2026-12-20T12:00:47.365255+00:00
source: agentmemory
session_id: local-ff6f5732b2087811565b6601539732c6265b75a2c9e1a3d2148a00c2344b57cc
importance: 5
confidence: 1
---
# Summary

A monitoring email was read via himalaya CLI showing Sanoid/Syncoid backup warnings on a Proxmox VE host (pve). Multiple destinations on root@syncoid.polymicro.net are inaccessible and several snapshot pools are missing snapshots, indicating backup replication failures that need investigation.

## Facts
- Date: Sun, 20 Dec 2026 00:00:30 -0600
- From: root <davec@carltontc.com> To: root@localhost
- Subject: Sanoid/Syncoid Monitoring: Warnings
- Command: /opt/homebrew/bin/himalaya message read --account default 369767 2>& | head -40
- Exit code: 0
- Warning: Destination root@syncoid.polymicro.net:data1/data not accessible
- Warning: No snapshots found on destination tank/alpha/media
- Warning: Destination root@syncoid.polymicro.net:data1/repository not accessible
- Warning: No snapshots found on destination tank/alpha/sites
- Warning: Destination root@syncoid.polymicro.net:data1/sources not accessible
- Warning: No snapshots found on destination tank/dpool

## Concepts
- email monitoring
- syncoid
- sanoid
- Proxmox VE backup replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
