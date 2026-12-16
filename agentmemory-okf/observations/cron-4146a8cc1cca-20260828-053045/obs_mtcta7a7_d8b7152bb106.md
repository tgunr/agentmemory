---
type: FileRead
title: Read himalaya configuration
description: Inspecting SMTP settings in config.toml
resource: agentmemory://observation/obs_mtcta7a7_d8b7152bb106
tags: ["SMTP configuration", "himalaya mail client", "IMAP backend limitation", "start-tls", "fileread"]
timestamp: 2026-08-28T10:31:16.828455+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 3
confidence: 1
---
# Summary

The user read the himalaya configuration file to understand the SMTP setup and existing limitations. The configuration reveals an SMTP backend for Gmail but notes a known issue where the absence of an IMAP backend prevents saving sent messages.

## Facts
- Default account email is davec@polymicro.net
- SMTP host is smtp.gmail.com on port 587 using start-tls
- Authentication uses a command-based password retrieval via echo
- Himalaya lacks IMAP backend support for Sent folder saving, causing "cannot add message" errors

## Concepts
- SMTP configuration
- himalaya mail client
- IMAP backend limitation
- start-tls

## Files
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
