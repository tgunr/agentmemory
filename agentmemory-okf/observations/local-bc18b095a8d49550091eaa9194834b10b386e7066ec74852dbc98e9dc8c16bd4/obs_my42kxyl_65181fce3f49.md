---
type: CommandRun
title: List recent email envelopes via himalaya CLI
description: himalaya v2.1.0 envelope list, default account, page-size 20
resource: agentmemory://observation/obs_my42kxyl_65181fce3f49
tags: ["email monitoring", "Sanoid/Syncoid", "himalaya CLI", "ZFS replication", "commandrun"]
timestamp: 2026-12-26T07:00:10.605413+00:00
source: agentmemory
session_id: local-bc18b095a8d49550091eaa9194834b10b386e7066ec74852dbc98e9dc8c16bd4
importance: 3
confidence: 1
---
# Summary

Ran himalaya to fetch the latest 20 email envelopes from the default account. The inbox is dominated by Proxmox/ZFS syncoid cron reports and Sanoid monitoring alerts, plus an Apple shipment notification and newsletters. Output was truncated at the configured page size.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya (macos aarch64)
- Command succeeded with status ok in ~3.9s; no error
- Recent inbox includes Sanoid/Syncoid Monitoring: Critical Issues and Warnings from root (2026-12-26)
- Apple Store shipment notification for order W1657508753 received 2026-12-26
- Multiple syncoid-runner cron emails from davec@carltontc.com for datasets dpool, rpool/ROOT/pve-1, alpha/*, beta/*
- Other items: Brian Roemmele newsletter, CL search alert for "milling machine", Nextdoor trending, Ruben Foreverspin reply
- Output truncated after ~20 entries (page-size 20)

## Concepts
- email monitoring
- Sanoid/Syncoid
- himalaya CLI
- ZFS replication

_Importance: 3 · Confidence: 1_
