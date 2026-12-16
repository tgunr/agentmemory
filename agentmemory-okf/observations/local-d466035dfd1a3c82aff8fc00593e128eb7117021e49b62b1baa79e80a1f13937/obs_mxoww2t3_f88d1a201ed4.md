---
type: CommandRun
title: Test mail delivery via msmtp
description: Executing sendmail command to verify SMTP configuration
resource: agentmemory://observation/obs_mxoww2t3_f88d1a201ed4
tags: ["msmtp", "SMTP authentication", "TLS 1.3", "mail delivery test", "commandrun"]
timestamp: 2026-12-15T16:24:19.767590+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

The user ran a shell command to test mail functionality on macOS. The msmtp client successfully connected to Gmail's SMTP server, authenticated, and transmitted a test message, confirming the mail configuration is working.

## Facts
- Used msmtp via sendmail command to send mail to admin@carltontc.com
- SMTP server: smtp.gmail.com on port 587
- Authentication: Successful (235 2.7.0 Accepted) using PLAIN auth
- TLS: Connection established using TLS 1.3
- Configuration file used: /Users/davec/.msmtprc
- Hostname identified as Mini.local

## Concepts
- msmtp
- SMTP authentication
- TLS 1.3
- mail delivery test

## Files
- `/Users/davec/.msmtprc`
- `/Users/davec/.msmtp.log`

_Importance: 3 · Confidence: 1_
