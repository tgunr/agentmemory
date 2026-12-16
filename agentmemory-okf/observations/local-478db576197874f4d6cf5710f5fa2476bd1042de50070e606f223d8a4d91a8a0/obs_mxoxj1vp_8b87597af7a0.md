---
type: CommandRun
title: Test mail delivery via Postfix on PVE
description: SSH command to sendmail and check postfix logs
resource: agentmemory://observation/obs_mxoxj1vp_8b87597af7a0
tags: ["Postfix SMTP relay", "STARTTLS", "mail delivery failure", "proxmox-mail-forward", "commandrun"]
timestamp: 2026-12-15T16:42:11.653460+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 5
confidence: 1
---
# Summary

A test email was sent from the Proxmox VE host to diagnose mail delivery issues. The attempt failed because the SMTP relay (Gmail) requires STARTTLS encryption, which is not configured in the current Postfix setup.

## Facts
- Sent a test email via /usr/sbin/sendmail on host pve.root
- Postfix attempted to relay to smtp.gmail.com:587
- Gmail rejected the connection with error: 530-5.7.0 Must issue a STARTTLS command first
- Logs show proxmox-mail-forward successfully interacting with postfix

## Concepts
- Postfix SMTP relay
- STARTTLS
- mail delivery failure
- proxmox-mail-forward

## Files
- `pve.root`

_Importance: 5 · Confidence: 1_
