---
type: CommandRun
title: Postfix Mail Delivery Diagnostics
description: Investigating SMTP bounce reasons and testing non-root mail delivery
resource: agentmemory://observation/obs_mxoxjiyc_e247fdb3c111
tags: ["Postfix SMTP", "Spamhaus PBL", "STARTTLS", "mail queue", "SMTP bounce", "commandrun"]
timestamp: 2026-12-15T16:42:33.780257+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 5
confidence: 1
---
# Summary

The command analyzed the mail queue and Postfix logs to diagnose delivery failures. It identified two distinct issues: a reputation-based rejection by iCloud (Spamhaus PBL) and a TLS requirement failure with Gmail, while confirming successful delivery for specific test cases.

## Facts
- iCloud delivery (mx01.mail.icloud.com) failed with 550 5.7.1: rejected due to Spamhaus PBL listing (IP 98.96.55.218).
- Gmail delivery (smtp.gmail.com) failed with 530 5.7.0: Must issue a STARTTLS command first.
- A manual test sent as user 'davec' to admin@carltontc.com via Gmail relay was successful (250 2.0.0 OK).
- Local delivery to root via proxmox-mail-forward is functioning correctly.

## Concepts
- Postfix SMTP
- Spamhaus PBL
- STARTTLS
- mail queue
- SMTP bounce

## Files
- `pve`

_Importance: 5 · Confidence: 1_
