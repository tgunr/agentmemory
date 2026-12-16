---
type: CommandRun
title: Verify email delivery via SSH
description: Testing SMTP mail flow on pro.local
resource: agentmemory://observation/obs_mxowyjfr_e2d1910565dd
tags: ["SMTP authentication", "msmtp", "SSH remote execution", "email testing", "commandrun"]
timestamp: 2026-12-15T16:26:14.631117+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

A remote command was run via SSH on pro.local to verify that the local sendmail wrapper (using msmtp) can successfully authenticate with Gmail and send an email. The test was successful with an exit code of EX_OK.

## Facts
- Command executed via SSH on pro.local to test mail delivery.
- SMTP host used: smtp.gmail.com
- Sender: davec@carltontc.com
- Recipient: admin@carltontc.com
- Authentication: AUTH PLAIN successful (235 2.7.0 Accepted)
- SMTP status: 250 2.0.0 OK
- Log file checked: ~/.msmtp.log

## Concepts
- SMTP authentication
- msmtp
- SSH remote execution
- email testing

## Files
- `~/.msmtp.log`

_Importance: 4 · Confidence: 1_
