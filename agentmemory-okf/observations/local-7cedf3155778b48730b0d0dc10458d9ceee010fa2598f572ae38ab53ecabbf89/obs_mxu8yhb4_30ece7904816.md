---
type: CommandRun
title: himalaya version and account list check
description: Terminal command executed to verify himalaya email client configuration
resource: agentmemory://observation/obs_mxu8yhb4_30ece7904816
tags: ["himalaya email client", "IMAP SMTP account configuration", "commandrun"]
timestamp: 2026-12-19T10:00:58.144157+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 3
confidence: 1
---
# Summary

Ran himalaya --version and account list to verify the email client installation and configured accounts. Output confirmed version 2.1.0 with broad backend support and two IMAP/SMTP accounts, with default set as the primary account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp, default=no)
- Command exit code: 0, no errors

## Concepts
- himalaya email client
- IMAP SMTP account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
