---
type: discovery
title: Kanban Task: Configure Gmail sendmail relay on PVE.local
description: Detailed task specifications for Proxmox mail configuration
resource: agentmemory://observation/obs_mxox8tek_f051c5d19552
tags: ["SMTP relay", "Postfix configuration", "msmtp", "Proxmox VE", "sendmail", "SASL authentication", "discovery"]
timestamp: 2026-12-15T16:34:14.108292+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

Retrieved details for an active Kanban task regarding mail relay configuration on a Proxmox host. The task outlines specific steps for both msmtp and Postfix configurations to ensure system notifications reach Gmail.

## Facts
- Target host: pve.local (Debian-based Proxmox)
- Objective: Configure /usr/sbin/sendmail to relay via Gmail SMTP
- Two implementation options: msmtp or Postfix
- msmtp requirements: apt install msmtp msmtp-mta mailutils, smtp.gmail.com:587, TLS/STARTTLS
- Postfix requirements: relayhost=[smtp.gmail.com]:587, SASL authentication via /etc/postfix/sasl_passwd
- Sender email: davec@carltontc.com

## Concepts
- SMTP relay
- Postfix configuration
- msmtp
- Proxmox VE
- sendmail
- SASL authentication

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/sasl_passwd`
- `/etc/msmtprc`

_Importance: 6 · Confidence: 1_
