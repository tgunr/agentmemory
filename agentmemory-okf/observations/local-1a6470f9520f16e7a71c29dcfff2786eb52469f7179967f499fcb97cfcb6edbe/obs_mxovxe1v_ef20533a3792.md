---
type: decision
title: Gmail SMTP Relay Implementation Plan
description: Strategy for configuring mail relay across heterogeneous hosts (pve.root and mini)
resource: agentmemory://observation/obs_mxovxe1v_ef20533a3792
tags: ["SMTP relay", "Postfix SASL", "msmtp", "STARTTLS", "Google App Passwords", "relayhost", "decision"]
timestamp: 2026-12-15T15:57:21.379270+00:00
source: agentmemory
session_id: local-1a6470f9520f16e7a71c29dcfff2786eb52469f7179967f499fcb97cfcb6edbe
importance: 7
confidence: 1
---
# Summary

The user has formulated a dual-strategy plan for SMTP relay. Instead of a uniform tool, the plan adapts to the specific OS constraints: Postfix for the Debian-based Proxmox host and msmtp for the macOS host, ensuring system stability and avoiding permission conflicts.

## Facts
- SMTP Host: smtp.gmail.com via port 587 (STARTTLS) or 465 (Implicit TLS)
- Authentication: Google App Password for davec@carltontc.com
- pve.root (Debian/PVE): Will use existing Postfix as a SASL relayhost to avoid breaking PVE notifications
- mini (macOS): Will use msmtp via Homebrew (/opt/homebrew/bin/msmtp) to avoid SIP-protected /usr/sbin/sendmail
- Risk: Google Workspace admin restrictions on App Passwords may require OAuth2 instead

## Concepts
- SMTP relay
- Postfix SASL
- msmtp
- STARTTLS
- Google App Passwords
- relayhost

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/sasl_passwd`
- `/etc/postfix/sasl_passwd.db`
- `/etc/aliases`

_Importance: 7 · Confidence: 1_
