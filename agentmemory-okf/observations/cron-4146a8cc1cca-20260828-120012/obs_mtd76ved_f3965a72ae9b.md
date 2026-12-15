---
type: CommandRun
title: Investigate himalaya configuration and functionality
description: Checking binary version, config file, and testing envelope listing
resource: agentmemory://observation/obs_mtd76ved_f3965a72ae9b
tags: ["email client configuration", "SMTP backend", "IMAP backend", "himalaya", "commandrun"]
timestamp: 2026-08-28T17:00:36.082217+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_120012
importance: 5
confidence: 1
---
# Summary

The user verified the installation and configuration of the himalaya email client. While SMTP authentication appears functional, the IMAP functionality is missing or unconfigured, causing envelope listing and message saving operations to fail.

## Facts
- himalaya version is v1.1.0 on macOS aarch64
- Configured account 'default' uses SMTP (smtp.gmail.com:587) with STARTTLS
- himalaya envelope list command failed with "feature not available, or backend configuration for this functionality is not set"
- A known issue exists where himalaya fails to "add message" if no IMAP backend is configured for the Sent folder

## Concepts
- email client configuration
- SMTP backend
- IMAP backend
- himalaya

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
