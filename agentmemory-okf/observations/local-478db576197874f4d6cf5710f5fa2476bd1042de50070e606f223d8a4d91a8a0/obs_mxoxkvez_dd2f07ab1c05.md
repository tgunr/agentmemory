---
type: CommandRun
title: Postfix SMTP Configuration and Test
description: Verifying IPv4 preference and mail delivery via Gmail relay
resource: agentmemory://observation/obs_mxoxkvez_dd2f07ab1c05
tags: ["Postfix configuration", "SMTP relay", "IPv4 preference", "STARTTLS", "mail delivery testing", "commandrun"]
timestamp: 2026-12-15T16:43:36.587873+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

The user executed a series of commands to force Postfix to use IPv4 for SMTP connections and verified the fix with a test email. The logs confirm that the test email was successfully relayed through Gmail's SMTP server, resolving previous connection and STARTTLS issues.

## Facts
- Set `smtp_address_preference = ipv4` via `postconf`
- Postfix reload successful (version 3.10.13)
- Mail test to admin@carltontc.com sent successfully (status=sent)
- Gmail relay used: smtp.gmail.com:587
- Previous errors showed `530-5.7.0 Must issue a STARTTLS command first` (bounced)
- Mail queue is currently empty

## Concepts
- Postfix configuration
- SMTP relay
- IPv4 preference
- STARTTLS
- mail delivery testing

## Files
- `/etc/postfix/main.cf`

_Importance: 6 · Confidence: 1_
