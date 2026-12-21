---
type: CommandRun
title: Check himalaya CLI availability and version
description: Located himalaya binary and confirmed version 1.1.0 with feature flags
resource: agentmemory://observation/obs_mtr5t40v_31d6e778fca0
tags: ["himalaya CLI", "email client", "IMAP", "SMTP", "PGP", "Homebrew", "CLI version check", "commandrun"]
timestamp: 2026-09-07T11:30:40.922519+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_063024
importance: 3
confidence: 1
---
# Summary

The agent verified that the himalaya email CLI is installed via Homebrew at /opt/homebrew/bin/himalaya. The output confirms version v1.1.0 with smtp, wizard, pgp-commands, imap, maildir, and sendmail features compiled in. This establishes the available email capabilities on this macOS ARM64 machine for subsequent email-related tasks.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- Version is v1.1.0
- Build features: +smtp +wizard +pgp-commands +imap +maildir +sendmail
- Build target: macos aarch64; git revision unknown
- Command exited with code 0

## Concepts
- himalaya CLI
- email client
- IMAP
- SMTP
- PGP
- Homebrew
- CLI version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
