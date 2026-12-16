---
type: FileRead
title: Read Gmail SMTP Sendmail Plan
description: Reviewing architecture for SMTP relaying via Gmail
resource: agentmemory://observation/obs_mxovy1jz_41746970aaa8
tags: ["SMTP relay", "Postfix SASL", "msmtp", "Google App Password", "STARTTLS", "fileread"]
timestamp: 2026-12-15T15:57:51.839191+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 7
confidence: 1
---
# Summary

The file outlines a heterogeneous SMTP configuration strategy. It avoids a "one size fits all" approach to prevent breaking Proxmox notifications on the Debian host and system protections on macOS.

## Facts
- Gmail SMTP settings: smtp.gmail.com, port 587 (STARTTLS) or 465 (implicit TLS).
- pve.root (Debian) will use Postfix with a SASL relayhost to avoid breaking Proxmox VE notifications.
- mini (macOS) will use msmtp via Homebrew to avoid conflicts with SIP-protected Apple Postfix.
- Authentication requires a 16-character Google App Password.
- Risk identified: Google Workspace admins may have disabled App Passwords, requiring OAuth2 instead.

## Concepts
- SMTP relay
- Postfix SASL
- msmtp
- Google App Password
- STARTTLS

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_7634bf1a/gmail-smtp-plan.md`

_Importance: 7 · Confidence: 1_
