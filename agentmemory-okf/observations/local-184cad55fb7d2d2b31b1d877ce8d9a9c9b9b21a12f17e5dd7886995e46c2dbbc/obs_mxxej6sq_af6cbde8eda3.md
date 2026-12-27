---
type: CommandRun
title: Himalaya CLI email search after 2026-12-19
description: Terminal command ran himalaya envelope search via cron task
resource: agentmemory://observation/obs_mxxej6sq_af6cbde8eda3
tags: ["himalaya email CLI", "email envelope search", "cron job monitoring", "syncoid-runner", "Sanoid/Syncoid monitoring", "commandrun"]
timestamp: 2026-12-21T15:00:20.906187+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 4
confidence: 1
---
# Summary

A terminal command searched the default himalaya email account for messages after 2026-12-19 and returned a paginated table of results. The output shows system cron emails from a Proxmox host (syncoid-runner backups), Sanoid/Syncoid monitoring alerts, and various commercial/subscription emails. The command completed successfully in 1150ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 40 -- 'after 2026-12-19' 2&>1 | tail -45
- Tool: terminal, task_id: cron:4146a8cc1cca:57d10675ab3e4314a1a1c4f273922e99, duration: 1150ms
- Status: ok, no error; returned a table of emails from 2026-12-19 to 2026-12-20
- Senders included davec@carltontc.com (cron/syncoid-runner jobs), root (Sanoid/Syncoid monitoring), Apple, Cloudflare, Quora, Amazon.com, Wikiloc, Harbor Freight
- Subjects included syncoid-runner cleanup jobs for datasets dpool, rpool/ROOT/pve-1, alpha/work, beta/ai, alpha/sources

## Concepts
- himalaya email CLI
- email envelope search
- cron job monitoring
- syncoid-runner
- Sanoid/Syncoid monitoring

_Importance: 4 · Confidence: 1_
