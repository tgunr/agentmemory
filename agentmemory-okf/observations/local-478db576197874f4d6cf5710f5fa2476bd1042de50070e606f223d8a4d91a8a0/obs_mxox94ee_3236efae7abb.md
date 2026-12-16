---
type: FileRead
title: Read Gmail SMTP Implementation Plan
description: Reviewing deployment strategy for different hosts
resource: agentmemory://observation/obs_mxox94ee_3236efae7abb
tags: ["SMTP relay", "Postfix SASL", "msmtp", "Google App Password", "STARTTLS", "fileread"]
timestamp: 2026-12-15T16:34:28.358002+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

The user read the 'gmail-smtp-plan.md' file to understand the bifurcated strategy for configuring mail relaying. The plan accounts for the different MTA requirements of a Debian-based Proxmox host versus a macOS client.

## Facts
- Plan specifies SMTP settings: smtp.gmail.com, port 587 (STARTTLS), or port 465 (implicit TLS).
- Auth requires Google App Password for user davec@carltontc.com.
- Host pve.root (Debian/PVE) will use Postfix with SASL relayhost to avoid breaking PVE notifications.
- Host mini (macOS) will use msmtp from Homebrew due to SIP protections on /usr/sbin/sendmail.
- Risk identified: Google Workspace admins might have disabled App Passwords, requiring OAuth2 instead.

## Concepts
- SMTP relay
- Postfix SASL
- msmtp
- Google App Password
- STARTTLS

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_7634bf1a/gmail-smtp-plan.md`

_Importance: 6 · Confidence: 1_
