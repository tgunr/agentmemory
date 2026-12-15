---
type: CommandRun
title: Inspect himalaya configuration and connectivity
description: Verifying binary version, SMTP config, and IMAP availability
resource: agentmemory://observation/obs_mtcwgqce_44430560d59c
tags: ["SMTP configuration", "IMAP backend", "email client configuration", "himalaya", "commandrun"]
timestamp: 2026-08-28T12:00:20.316734+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_070002
importance: 5
confidence: 1
---
# Summary

The user inspected the himalaya installation and its configuration. While SMTP is set up for sending, the lack of an IMAP backend prevents envelope listing and causes errors when attempting to save messages to a Sent folder.

## Facts
- himalaya version: v1.1.0 (macOS aarch64)
- SMTP backend configured: smtp.gmail.com:587 via start-tls
- SMTP authentication uses a command-based password provider
- IMAP backend is missing/unconfigured
- Running 'envelope list' fails with 'feature not available' due to lack of IMAP backend

## Concepts
- SMTP configuration
- IMAP backend
- email client configuration
- himalaya

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
