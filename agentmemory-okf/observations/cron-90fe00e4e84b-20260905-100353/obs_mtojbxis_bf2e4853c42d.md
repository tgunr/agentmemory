---
type: CommandRun
title: himalaya send test email via SMTP with debug grep
description: Verified email sending pipeline by piping a composed message into himalaya template send --debug
resource: agentmemory://observation/obs_mtojbxis_bf2e4853c42d
tags: ["SMTP email sending", "himalaya CLI", "debug logging", "commandrun"]
timestamp: 2026-09-05T15:25:55.422248+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to test sending an email through himalaya's SMTP pipeline. A MIME message was constructed via printf and piped into `himalaya template send --debug`, with output filtered for SMTP/MIME/body keywords. The only matching line confirmed the SMTP message was being sent, indicating the email sending path is functional.

## Facts
- Command ran at 2026-09-05T15:25:55.422248+00:00 with exit code 0
- Email composed: From backup-check@hermes, To davec@polymicro.net, Subject "hermes bodytest 10:33"
- Email body contained "body line one" and "body line two"
- Debug output filtered with grep -iE for smtp/mime/body/content/multipart
- Only matching log line: "INFO email::email::message::send::smtp: sending smtp message"

## Concepts
- SMTP email sending
- himalaya CLI
- debug logging

## Files
- `/tmp`

_Importance: 3 · Confidence: 1_
