---
type: CommandRun
title: Verify himalaya CLI installation and version
description: Confirmed himalaya v1.1.0 is available at /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_mtojidta_86345b43b91a
tags: ["himalaya CLI", "email client tooling", "Homebrew", "IMAP/SMTP support", "commandrun"]
timestamp: 2026-09-05T15:30:56.439870+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_103009
importance: 2
confidence: 1
---
# Summary

A terminal check confirmed the himalaya email CLI is installed via Homebrew on macOS (aarch64) and reports version v1.1.0 with SMTP, IMAP, maildir, sendmail, PGP-commands, and wizard support. This establishes the available feature set for subsequent email-related tasks.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- Version is v1.1.0
- Compiled with features: +smtp +wizard +pgp-commands +imap +maildir +sendmail
- Build target: macos aarch64; git revision unknown
- Command exited with code 0

## Concepts
- himalaya CLI
- email client tooling
- Homebrew
- IMAP/SMTP support

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
