---
type: CommandRun
title: Remote diagnostic check of Postfix and MX records
description: SSH command execution on 10.1.2.1 for mail server status
resource: agentmemory://observation/obs_mxoqou7t_93b9a8661ca5
tags: ["Postfix mail server", "MX records", "Spamhaus PBL", "IP reputation", "mail bounce", "commandrun"]
timestamp: 2026-12-15T13:30:44.345979+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

The user executed a remote diagnostic command via SSH to check Postfix status, MX records, and recent mail logs. The logs reveal that outbound emails are being rejected because the sending IP (98.96.55.218) is listed in the Spamhaus Policy Block List (PBL).

## Facts
- MX records for carltontc.com and carltoncrafted.com point to Google and Cloudflare services.
- Postfix mail logs show a bounced email to davec@mac.com.
- Bounce reason: 550 5.7.1 Mail from IP 98.96.55.218 was rejected due to listing in Spamhaus PBL.
- The hostname of the mail server appears to be pve.polymicro.net.

## Concepts
- Postfix mail server
- MX records
- Spamhaus PBL
- IP reputation
- mail bounce

## Files
- `/var/log/mail.log`

_Importance: 6 · Confidence: 1_
