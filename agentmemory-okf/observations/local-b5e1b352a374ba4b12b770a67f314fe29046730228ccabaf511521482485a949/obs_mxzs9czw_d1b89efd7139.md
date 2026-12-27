---
type: CommandRun
title: Checked himalaya email client version and accounts
description: Ran terminal command to query himalaya v2.1.0 and account list
resource: agentmemory://observation/obs_mxzs9czw_d1b89efd7139
tags: ["himalaya email client", "IMAP SMTP account configuration", "macOS aarch64 build", "commandrun"]
timestamp: 2026-12-23T07:00:09.356871+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to inspect the himalaya email client installation on macOS. The command returned version v2.1.0 with IMAP/SMTP/JMAP/Gmail support and listed two configured accounts: default and gmail, both using IMAP and SMTP backends, with default set as the primary account.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya --version and account list
- himalaya version: v2.1.0, build: macos aarch64
- Compiled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Accounts: default (backends: imap, smtp, default: yes) and gmail (backends: imap, smtp)
- Exit code: 0, no error, duration 813 ms

## Concepts
- himalaya email client
- IMAP SMTP account configuration
- macOS aarch64 build

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
