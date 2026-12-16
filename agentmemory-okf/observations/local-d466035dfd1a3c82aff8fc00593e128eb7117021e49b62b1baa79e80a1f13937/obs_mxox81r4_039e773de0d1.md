---
type: task
title: Gmail sendmail relay configuration completed
description: Implementation of msmtp relay for macOS hosts
resource: agentmemory://observation/obs_mxox81r4_039e773de0d1
tags: ["msmtp relay", "sendmail shim", "SMTP STARTTLS", "macOS permission constraints", "task"]
timestamp: 2026-12-15T16:33:38.272994+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 6
confidence: 1
---
# Summary

The task to set up a Gmail-based sendmail relay was successful. Due to macOS security constraints preventing writes to /etc/postfix, msmtp was installed via Homebrew and shimmed into the user's local bin. Delivery was verified on both Mini.local and pro.local.

## Facts
- Configured msmtp 1.8.34 on Mini.local and pro.local using smtp.gmail.com:587 with STARTTLS.
- Created a ~/.local/bin/sendmail shim to bypass Apple Postfix due to macOS write restrictions on /etc/postfix.
- Verified delivery via IMAP [Gmail]/All Mail for davec@carltontc.com.
- Configuration uses ~/.msmtprc with 0600 permissions.
- Hermes email gateway (iCloud) remains unaffected by this change.

## Concepts
- msmtp relay
- sendmail shim
- SMTP STARTTLS
- macOS permission constraints

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_931bf912/gmail-sendmail-relay-report.md`
- `~/.msmtprc`
- `~/.local/bin/sendmail`

_Importance: 6 · Confidence: 1_
