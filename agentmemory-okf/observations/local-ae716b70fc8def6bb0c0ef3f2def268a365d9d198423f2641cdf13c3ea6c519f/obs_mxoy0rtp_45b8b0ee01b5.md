---
type: CommandRun
title: Verify SMTP/Postfix mail delivery logs
description: Checking PVE postfix and msmtp logs across multiple hosts
resource: agentmemory://observation/obs_mxoy0rtp_45b8b0ee01b5
tags: ["Postfix mail logs", "msmtp", "SMTP relay", "journalctl", "commandrun"]
timestamp: 2026-12-15T16:55:58.429899+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

The command aggregated logs from the PVE host (10.1.2.1), the local system, and a remote host (192.168.88.128) to trace specific email delivery IDs. The output confirms that both Postfix and msmtp are successfully relaying mail through Gmail's SMTP server.

## Facts
- Postfix message IDs 61B2AB8212 and 7C27BB8188 were successfully sent via relay smtp.gmail.com:587.
- Postfix status for both IDs was 'sent' with DSN 2.0.0 OK.
- msmtp logs on local and remote (192.168.88.128) hosts show successful TLS/auth connections to Gmail.
- Logs confirmed successful handoffs for both root and davec users.

## Concepts
- Postfix mail logs
- msmtp
- SMTP relay
- journalctl

## Files
- `~/.msmtp.log`

_Importance: 4 · Confidence: 1_
