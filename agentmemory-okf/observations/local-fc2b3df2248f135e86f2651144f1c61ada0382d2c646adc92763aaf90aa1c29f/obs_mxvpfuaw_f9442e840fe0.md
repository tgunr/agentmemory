---
type: CommandRun
title: Himalaya email client version and account configuration
description: Terminal command to check himalaya version and configured accounts
resource: agentmemory://observation/obs_mxvpfuaw_f9442e840fe0
tags: ["himalaya email client", "IMAP SMTP account configuration", "email client setup", "commandrun"]
timestamp: 2026-12-20T10:30:08.166513+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 3
confidence: 1
---
# Summary

Ran himalaya --version and himalaya account list via terminal to verify the email client installation and configured accounts. Version 2.1.0 is installed with multiple backend features enabled. Two accounts exist: a default IMAP/SMTP account marked as default, and a Gmail IMAP/SMTP account.

## Facts
- himalaya v2.1.0 installed via Homebrew on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Git revision unknown; build is macos aarch64
- Two accounts configured: default (imap, smtp, set as default) and gmail (imap, smtp)
- Command exit code was 0 with no errors

## Concepts
- himalaya email client
- IMAP SMTP account configuration
- email client setup

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
