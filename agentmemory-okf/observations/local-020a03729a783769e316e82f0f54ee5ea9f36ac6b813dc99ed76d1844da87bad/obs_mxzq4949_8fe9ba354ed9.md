---
type: CommandRun
title: Checked himalaya CLI version and configured email accounts
description: Terminal command execution for himalaya email client inspection
resource: agentmemory://observation/obs_mxzq4949_8fe9ba354ed9
tags: ["himalaya CLI", "email client configuration", "IMAP SMTP", "commandrun"]
timestamp: 2026-12-23T06:00:11.817449+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect the himalaya email CLI, confirming version 2.1.0 with extensive backend support including IMAP, SMTP, and JMAP. The account list shows two configured accounts (default and gmail), both using IMAP and SMTP backends, with default marked as the primary account. This verifies the email client environment is properly configured and operational.

## Facts
- himalaya version: v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code: 0, no error
- Command executed: /opt/homebrew/bin/himalaya --version and /opt/homebrew/bin/himalaya account list

## Concepts
- himalaya CLI
- email client configuration
- IMAP SMTP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
