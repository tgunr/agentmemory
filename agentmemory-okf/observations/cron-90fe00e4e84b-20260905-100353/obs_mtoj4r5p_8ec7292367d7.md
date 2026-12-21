---
type: CommandRun
title: Sendmail fallback test succeeds
description: Testing email delivery via /usr/sbin/sendmail
resource: agentmemory://observation/obs_mtoj4r5p_8ec7292367d7
tags: ["sendmail", "email fallback testing", "mail transfer agent", "commandrun"]
timestamp: 2026-09-05T15:20:20.598894+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A terminal command tested the sendmail fallback mechanism by piping a formatted email message to /usr/sbin/sendmail. The command completed successfully with exit code 0, confirming that sendmail accepts and processes mail for davec@polymicro.net from the backup-check@hermes sender.

## Facts
- Command: printf email piped to /usr/sbin/sendmail -i -f davec@polymicro.net davec@polymicro.net
- Email From header: backup-check@hermes; envelope sender: davec@polymicro.net
- Subject: hermes sendmail test 10:22; body: sendmail fallback test
- Exit code: 0 (success); output: sendmail rc=0

## Concepts
- sendmail
- email fallback testing
- mail transfer agent

## Files
- `/usr/sbin/sendmail`

_Importance: 5 · Confidence: 1_
