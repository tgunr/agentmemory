---
type: CommandRun
title: Check himalaya CLI installation and version
description: Verified himalaya is installed via Homebrew on macOS ARM
resource: agentmemory://observation/obs_mtqf19wj_269c2c1bcd70
tags: ["himalaya CLI", "email CLI tool", "IMAP/SMTP", "Homebrew installation", "version check", "commandrun"]
timestamp: 2026-09-06T23:01:12.161608+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_180058
importance: 2
confidence: 1
---
# Summary

Confirmed that the himalaya email CLI is available on the system at /opt/homebrew/bin/himalaya, running version v1.1.0. The enabled features include SMTP, IMAP, maildir, sendmail, wizard, and PGP commands, indicating full email protocol support for subsequent operations.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- Version: himalaya v1.1.0
- Compiled feature flags: +smtp +wizard +pgp-commands +imap +maildir +sendmail
- Build: macos aarch64; git revision unknown
- Command exit code 0, run from /Users/davec

## Concepts
- himalaya CLI
- email CLI tool
- IMAP/SMTP
- Homebrew installation
- version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
