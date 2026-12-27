---
type: CommandRun
title: ZFS pool data1 at 96% capacity, 0B available
description: Remote check via pve.root to syncoid.polymicro.net
resource: agentmemory://observation/obs_mtoildrj_ed1c66e2f1e3
tags: ["ZFS pool capacity", "storage monitoring", "commandrun"]
timestamp: 2026-09-05T15:05:16.777548+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 7
confidence: 1
---
# Summary

Queried the remote ZFS pool data1 through the Proxmox host. The pool is ONLINE but at 96% capacity with only 56.2G free and 0B reported available on the dataset, indicating imminent risk of write failures. There is 384G of expandable space, suggesting a possible remediation path.

## Facts
- Pool data1: SIZE 1.77T, ALLOC 1.71T, FREE 56.2G, FRAG 30%, CAP 96%, HEALTH ONLINE
- Dataset data1 USED 1.71T, AVAIL 0B
- EXPANDSZ 384G (potential expansion capacity available)
- Pool is critically full (96%); ZFS recommends staying below ~80-90%

## Concepts
- ZFS pool capacity
- storage monitoring

_Importance: 7 · Confidence: 1_
