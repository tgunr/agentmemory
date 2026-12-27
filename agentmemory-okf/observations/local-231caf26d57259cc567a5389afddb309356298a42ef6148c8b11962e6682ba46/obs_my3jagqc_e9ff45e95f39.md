---
type: CommandRun
title: himalaya email CLI version and envelope listing
description: Ran himalaya v2.1.0 on macos aarch64 to list 15 envelopes from default account
resource: agentmemory://observation/obs_my3jagqc_e9ff45e95f39
tags: ["himalaya", "email CLI", "IMAP", "envelope listing", "commandrun"]
timestamp: 2026-12-25T22:00:09.012511+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to check its version and list the first 15 email envelopes from the default account. The command succeeded with exit code 0, displaying message headers such as ID, flags, subject, sender, date, and size. This confirms the himalaya email client is installed and functional on macos aarch64.

## Facts
- Tool: /opt/homebrew/bin/himalaya, version v2.1.0 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64, git revision unknown
- Command: himalaya envelope list --account default --page-size 15, exit code 0, duration 1905ms
- Listed 15 emails including cron jobs from root@pve, Facebook security alert, and holiday marketing emails
- Email subjects include "Merry Christmas & Happy Holidays from All of Us!" and "Did you just log in near Conroe on a new device?"

## Concepts
- himalaya
- email CLI
- IMAP
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
