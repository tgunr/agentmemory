---
type: CommandRun
title: himalaya envelope list shows 15 recent emails
description: Cron task executed terminal command to list emails via himalaya CLI
resource: agentmemory://observation/obs_my2vpppj_4db4bf052394
tags: ["himalaya email CLI", "ZFS syncoid cron backups", "Sanoid monitoring", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T11:00:09.703345+00:00
source: agentmemory
session_id: local-93dabe4ee6308cf14c6af27060964f2c082b676b55d4317db080b6ff1129c7b3
importance: 4
confidence: 1
---
# Summary

A terminal command ran himalaya to list the 15 most recent emails in the default account. The output reveals automated ZFS syncoid backup cron notifications from a Proxmox server (root@pve), alongside Sanoid monitoring alerts and personal emails. This command was executed within a cron task context, likely as part of automated email monitoring or processing.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 15 2>&1 | tail -40
- Exit code: 0, status: ok, duration: 1297ms
- 15 emails listed with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most emails are cron syncoid backup jobs from root@pve / davec@carltontc.com for datasets: rpool/ROOT/pve-1, alpha/sources, beta/ai, alpha/data, alpha/work, dpool
- Other senders include USAA, Instagram, ConservativeSense.com, and The 713 Evening | Houston Chronicle
- Sanoid/Syncoid monitoring emails present: Critical Issues and Warnings
- Task ID: cron:4146a8cc1cca:5dece541d8d54dcdb334674ac126884b

## Concepts
- himalaya email CLI
- ZFS syncoid cron backups
- Sanoid monitoring
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
