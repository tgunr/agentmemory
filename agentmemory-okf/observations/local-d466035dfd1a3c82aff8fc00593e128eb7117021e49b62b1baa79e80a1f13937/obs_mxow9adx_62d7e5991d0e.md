---
type: task
title: Task Retrieval: Configure Gmail sendmail relay on PVE.local
description: Kanban task details for mail relay configuration
resource: agentmemory://observation/obs_mxow9adx_62d7e5991d0e
tags: ["SMTP relay", "Postfix configuration", "msmtp", "Proxmox mail notification", "Debian system administration", "task"]
timestamp: 2026-12-15T16:06:36.501992+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The system retrieved a specific Kanban task (t_68fd8b9d) outlining the requirements to set up a Gmail SMTP relay on a Proxmox host. The task provides two implementation paths: configuring msmtp or modifying existing Postfix settings.

## Facts
- Target host: pve.local (Debian-based Proxmox)
- Goal: Configure /usr/sbin/sendmail to use Gmail SMTP relay
- Options: Use msmtp (msmtp-mta) or Postfix relayhost
- SMTP details: smtp.gmail.com:587, TLS/STARTTLS required
- User: davec@carltontc.com

## Concepts
- SMTP relay
- Postfix configuration
- msmtp
- Proxmox mail notification
- Debian system administration

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/sasl_passwd`
- `/etc/msmtprc`
- `/usr/sbin/sendmail`

_Importance: 5 · Confidence: 1_
