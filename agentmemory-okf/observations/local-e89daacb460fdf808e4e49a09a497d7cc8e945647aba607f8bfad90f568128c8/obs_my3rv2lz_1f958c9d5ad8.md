---
type: CommandRun
title: himalaya version and account list checked via terminal
description: Ran `/opt/homebrew/bin/himalaya --version` and account list
resource: agentmemory://observation/obs_my3rv2lz_1f958c9d5ad8
tags: ["himalaya email client", "IMAP SMTP", "macos aarch64", "commandrun"]
timestamp: 2026-12-26T02:00:07.415172+00:00
source: agentmemory
session_id: local-e89daacb460fdf808e4e49a09a497d7cc8e945647aba607f8bfad90f568128c8
importance: 3
confidence: 1
---
# Summary

A terminal command verified the installed himalaya email client version and listed configured accounts. It confirmed v2.1.0 on macOS aarch64 with IMAP/SMTP backends for two accounts, default being the default account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, no error

## Concepts
- himalaya email client
- IMAP SMTP
- macos aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
