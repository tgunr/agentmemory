---
type: CommandRun
title: Himalaya config inspected for send folder and version
description: grep on ~/.config/himalaya/config.toml plus himalaya --version
resource: agentmemory://observation/obs_mtoj5nkv_ad397321b912
tags: ["Himalaya email client configuration", "SMTP send folder", "TOML config file", "commandrun"]
timestamp: 2026-09-05T15:21:02.618327+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

A terminal grep was run against the Himalaya email client configuration to identify the Sent folder setting and account sections, followed by a version check. The output confirms the default account uses a send backend with folder "Sent Messages" and that Himalaya v1.1.0 is installed on macOS aarch64 with SMTP, IMAP, and PGP support.

## Facts
- Config file has sections [accounts.default] at line 1, [accounts.default.backend] at line 6, [accounts.default.message.send.backend] at line 15
- Line 23 sets folder = "Sent Messages" under the send backend
- himalaya v1.1.0 with features smtp, wizard, pgp-commands, imap, maildir, sendmail
- Build: macos aarch64, git revision unknown
- Command exited with code 0 and no error

## Concepts
- Himalaya email client configuration
- SMTP send folder
- TOML config file

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
