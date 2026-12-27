---
type: CommandRun
title: himalaya envelope list returned 25 recent emails
description: Ran via terminal: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25
resource: agentmemory://observation/obs_mxzzrj1a_9e72c0ca09dc
tags: ["himalaya email client", "syncoid ZFS replication", "cron email monitoring", "commandrun"]
timestamp: 2026-12-23T10:30:14.302016+00:00
source: agentmemory
session_id: local-bb290ec3fb6861301bc4e2814b65a0f0f7b3976508b107364f0a7dafaeaccd02
importance: 4
confidence: 1
---
# Summary

The terminal command ran successfully and returned a table of recent emails from the default himalaya account. The inbox contains automated cron/syncoid ZFS replication notifications, Sanoid monitoring alerts, and various commercial/holiday emails. This matters for tracking backup job status and system health on the Proxmox/TrueNAS host.

## Facts
- Command completed successfully in 1695 ms with no error
- Task ID: cron:4146a8cc1cca:91ea5221947840049c796aff00de08dc
- Listed emails 370029 through 370013 (truncated)
- Multiple cron emails from davec@carltontc.com for syncoid-runner on datasets alpha/data, beta/ai, alpha/sources, alpha/work, rpool/ROOT/pve-1, dpool, alpha/music
- Sanoid/Syncoid monitoring emails from root with Critical Issues and Warnings subjects
- Commercial emails from Harvey Tools, USAA, Fidelity Investments, Polymaker, Harbor Freight, Bill O'Reilly
- Security notice regarding Smithery account details was present but truncated

## Concepts
- himalaya email client
- syncoid ZFS replication
- cron email monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
