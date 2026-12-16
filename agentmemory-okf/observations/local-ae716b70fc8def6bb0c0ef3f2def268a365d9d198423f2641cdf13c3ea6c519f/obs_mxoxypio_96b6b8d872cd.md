---
type: CommandRun
title: Inspect Postfix Mail Logs via SSH
description: Remote journalctl and mailq execution on pve node
resource: agentmemory://observation/obs_mxoxypio_96b6b8d872cd
tags: ["Postfix mail server", "journalctl", "SMTP relay", "mailq", "Proxmox mail forwarding", "commandrun"]
timestamp: 2026-12-15T16:54:22.128261+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

The user ran a remote command to diagnose Postfix mail status. The logs show various messages being successfully sent through Gmail relays or delivered locally via Proxmox mail forwarding utilities.

## Facts
- Command executed via SSH to 10.1.2.1
- Filtered journalctl logs for specific message IDs and status patterns (sent/bounced)
- Observed successful mail delivery (status=sent) to gmail.com relays
- Observed local delivery via /usr/libexec/proxmox-mail-forward
- Message ID 99D04B531A was sent to admin@carltontc.com via smtp.gmail.com

## Concepts
- Postfix mail server
- journalctl
- SMTP relay
- mailq
- Proxmox mail forwarding

## Files
- `10.1.2.1`

_Importance: 4 · Confidence: 1_
