---
type: CommandRun
title: Search emails for 2026-12-23 via himalaya
description: Filtered envelope search excluding marketing senders
resource: agentmemory://observation/obs_my0bkku7_71ade8bef14d
tags: ["email search", "himalaya CLI", "Proxmox syncoid backup", "verification code", "commandrun"]
timestamp: 2026-12-23T16:00:45.439775+00:00
source: agentmemory
session_id: local-4ef6c85285180029ceb0f06f760907e98b9753aaf273e9b4e250c45eaa15fc51
importance: 3
confidence: 1
---
# Summary

Ran a filtered himalaya email search for 2026-12-23. Notable items: multiple X login verification codes, Proxmox syncoid backup cron reports, a Smithery security notice, Klarna payment email, and several marketing/promo emails. Output truncated before full list.

## Facts
- Command: himalaya envelope search --account default --page-size 60 -- 'date 2026-12-23', piped through grep -v to filter spam/marketing senders
- Multiple X verification codes received: 038332 (13:19-13:20 UTC) and 991698 (13:14-13:18 UTC)
- Proxmox syncoid cron emails from davec@carltontc.com for datasets beta/design, rpool/ROOT/pve-1, dpool, alpha/music (syncoid-runner --cleanup)
- Security notice from Smithery Security Team about account details
- Klarna payment-related email "Just want to pay and be done?"
- Substack notification: Michael Spencer posted new notes
- SiriusXM holiday promo email
- Polymaker 3D printing promo email
- Tom Bills email "Two brothers and a guitar"
- Output was truncated after ~21 visible rows

## Concepts
- email search
- himalaya CLI
- Proxmox syncoid backup
- verification code

_Importance: 3 · Confidence: 1_
